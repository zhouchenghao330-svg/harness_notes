---
created: 2026-09-21
tags:
  - 开发经验
  - LLM
  - Reasoning
  - Chat-Template
  - vLLM
  - 上下文工程
---

# 推理模型中文思考控制：Chat Template、预填与参数映射

> 最终正文是中文，不代表 reasoning 一定是中文。要稳定控制推理语言，需要同时核对应用层语言合同、请求参数、服务端 Chat Template 和真正的生成起点。排查时不要只搜索业务 Prompt，要查看模型服务最终渲染出的 token 输入。

记录来源：2026-09-21 对 AI Human Runtime 与 Qwen38 vLLM 服务的真实排查、模板修改和流式生成验证；2026-11-27 补充 Inkling 2 Mini / Strata 的实例级中文思考改造与 API 验证，并在 75 的 Inkling 和 31 的 Qwen Flash Next 两个实例上进行历史 token 一致性与 Prefix Cache 对照实验。

## 1. 问题现象

同一个推理模型出现了不稳定行为：

- 最终回答始终是中文。
- 简单问候的思考过程是中文。
- 换成工具能力等问题后，思考过程变成英文。

业务 Prompt 已经基本是中文，所以直觉上容易把问题归因于模型本身，或者继续在 System Prompt 中重复“请使用中文”。但真实链路里，模型看到的内容并不只来自业务代码：

```text
业务角色 Prompt
    + 应用层语言合同
    + Provider 请求参数
    + 服务端 Chat Template 注入内容
    + assistant 生成起点
    → 最终 token 输入
```

只检查第一层，很容易漏掉服务端在请求到达后追加的英文指令。

## 2. 正文语言和思考语言是两个约束

很多语言合同只写：

```text
最终回复使用中文。
```

这对 reasoning 模型并不完整。模型可能用英文推理，再把最终结论写成中文。如果产品会把 reasoning 展示给用户，就必须把它纳入显式输出合同：

```text
思考过程和最终回答都必须使用中文。
```

机器可读协议应排除在自然语言翻译范围之外：

- JSON 键
- 枚举值
- 工具名称
- 参数名和字段名
- ID
- XML/JSON 工具调用格式

否则为解决语言问题而翻译工具协议，可能破坏 parser 和工具执行。

## 3. 为什么只改 System Prompt 仍可能不稳定

System Prompt 中的中文要求通常距离实际生成位置较远。服务端还可能在它之前或之后加入英文模板，例如：

```text
Reasoning effort is set to xhigh. Please think carefully...
```

而最终生成边界可能只是：

```text
<|im_start|>assistant
<think>
```

模型开始生成时没有明确的中文续写形态，不同问题就可能激活不同语言习惯。因此可以在确认模板格式后，把生成边界改为：

```text
<|im_start|>assistant
<think>
我先用中文思考：
```

这叫 reasoning prefix prefill。它不是把英文思考翻译成中文，而是在模型生成前提供一个中文起点。它通常比只在前文声明语言更直接，但仍然是概率性引导，不是严格解码约束。

## 4. 不要猜真实提示词：直接检查渲染结果

排查这类问题时，仓库全文搜索只能回答“应用代码有没有这句话”，不能回答“模型最终看到了什么”。

对 vLLM 可以组合使用：

1. `/openapi.json`：确认当前服务真正接受哪些请求字段。
2. `/tokenize`：取得 Chat Template 渲染后的 token。
3. `/v1/chat/completions/render`：查看 Chat Completions 请求的渲染结果。
4. `/detokenize`：把 token 还原成可读提示词。
5. `/v1/chat/completions`：验证非流式和流式真实生成。

推荐最小对照：

```text
不传 effort
thinking_effort=low
reasoning_effort=low
```

比较三种请求的渲染文本，能直接判断参数是否进入 Chat Template。

## 5. 参数名必须在模型适配层映射

这次真实服务表现为：

| 请求 | 模板读取结果 |
|---|---|
| 不传 effort | 使用默认 `xhigh` |
| `thinking_effort=low` | 仍然使用默认 `xhigh` |
| `reasoning_effort=low` | 正确使用 `low` |

应用配置写的是“思考强度”，但不同模型服务可能使用不同字段。正确做法不是让 Runtime 上层到处判断供应商，而是在 Provider 请求边界做映射：

```text
内部统一配置 thinking_effort
          ↓ 模型适配层
qwen38  → reasoning_effort
qwen35  → thinking_effort
```

这样业务 Runtime 继续使用统一概念，协议差异留在适配层。模型切换、服务升级或别名变化时，只需重新验证并修改映射。

参数被静默忽略尤其危险：请求可能不会报错，却会回退到模板默认值。此次默认 `xhigh` 曾在 1200 个输出 Token 内全部用于思考，导致最终正文为空。参数兼容性不仅关系到推理质量，也关系到延迟、成本和正文空间。

## 6. 一套更稳的分层方案

### 应用层

- 按 locale 生成对应语言的输出合同。
- 同时约束 reasoning 和 final content。
- 保留 JSON、工具名和字段名等机器协议。
- 重组 System Prompt 时先移除旧合同，保证幂等注入。

### Provider 适配层

- 使用内部统一的强度配置。
- 根据实际模型服务映射参数名。
- 关闭思考时不发送 effort。
- 用请求载荷测试锁定字段行为。

### 模型服务层

- 把 Chat Template 自带的英文 reasoning 指令改成目标语言。
- 为所有支持的 effort 档位提供一致说明。
- 在 `<think>` 起点增加目标语言 prefill。
- 如果 prefill 包含不经 API 返回的文字，历史 assistant reasoning 的渲染必须恢复实际提供过的前缀；不能只修改生成起点。
- 不随意翻译工具调用协议。

### 部署层

- 标准模型权重与定制 Chat Template 分开管理。
- 部署时覆盖模板、校验哈希、重启服务并做冒烟测试。
- 不同地区或语言使用不同模板制品或独立服务。

## 7. 验证矩阵

至少覆盖以下场景：

| 场景 | 需要确认 |
|---|---|
| 普通非流式回复 | reasoning 和正文语言、finish reason、正文非空 |
| SSE 流式回复 | reasoning delta 与 content delta 都能正确解析 |
| 工具调用 | reasoning 语言正确，工具名和参数没有被翻译 |
| 同轮工具循环与多次模型调用 | 原样回传 API 返回的 reasoning，核对下一请求实际 token 序列与上一请求的完整前缀、`cached_tokens`、首 token 延迟 |
| 主/辅助请求交替 | 主请求 A、独立辅助 B、主请求 A 后续，确认 slot 路由与双方缓存复用；短辅助和实际长度的长辅助分别测 |
| `low/medium/xhigh` | 三档都进入模板，且说明语言正确 |
| 关闭思考 | 不发送 effort，模板正确闭合或跳过 reasoning |
| 长上下文 | 不因 reasoning 耗尽输出空间而丢失正文 |
| 模型切换 | 请求字段与目标服务 OpenAPI、模板变量一致 |
| 服务重启 | 模板确实重新加载，健康检查和真实生成都通过 |

不能把“模板文件改对了”当成完成。Chat Template 通常在服务启动时加载，修改后需要重启；也不能只看 `/health`，服务健康不代表模型语言与工具调用行为正确。

## 8. 部署与维护风险

直接修改权重目录适合快速验证，但不是长期资产管理方案。重新拉取权重、覆盖目录或迁移服务器后，模板修改可能消失。

更稳的发布流程是：

```text
拉取标准权重
→ 覆盖已版本化的业务 Chat Template
→ 校验哈希
→ 重启模型服务
→ render/detokenize 检查
→ 普通回复、流式回复、工具调用冒烟测试
```

还要明确模板的作用域。服务端 Chat Template 通常是整个模型实例的全局配置，不会自动根据每次请求的 locale 切换。中国业务版写死中文是可接受的简化，但国外业务应使用另一份模板或另一套模型服务。

## 9. 可复用排查清单

遇到“正文语言正确但思考语言错误”时：

1. 确认前端展示的是模型原始 reasoning，还是应用拼接或翻译后的内容。
2. 检查应用层语言合同是否明确覆盖 reasoning。
3. 全文搜索英文句子；搜不到时立即转向服务端模板。
4. 用 render/tokenize + detokenize 查看真实模型输入。
5. 对照测试不同 effort 参数名，确认哪个真正影响模板。
6. 检查 `<think>` 后的实际生成起点。
7. 修改模板前备份，只改自然语言说明，不破坏工具协议。
8. 重启模型服务，做流式、非流式和工具调用验证。
9. 检查输出 Token 预算，避免高强度 reasoning 挤掉正文。
10. 将定制模板纳入部署资产，避免服务器手工状态不可复现。

## 10. Inkling 2 Mini / Strata 实测补充（2026-11-27）

适用范围：75 服务器的 `inkling2` 服务，Inkling 2 Mini SQ-20，Strata 0.2.22 / `strata-inkling` 0.1.69，单张 RTX 4090、128K 上下文、DSpark。以下结论来自该版本的真实渲染、实际 tokenizer 和 API 生成测试，不应直接套用到其他版本。

### 10.1 与 Qwen 不同：语言控制仍需要预填，但通道协议不同

修改前用相同模型对普通问答和自动工具调用进行对照测试：

| 请求方式 | 普通问题 reasoning | 工具问题 reasoning |
|---|---|---|
| 仅中文用户消息 | 英文（0 个汉字） | 英文（0 个汉字） |
| System Prompt 明确要求用中文思考 | 英文（0 个汉字） | 英文（0 个汉字） |

把语言要求移到更接近生成位置，也未能稳定得到中文 reasoning。证明最终正文为中文、甚至模型知道应该使用中文，都不等于它会用中文进行推理。

两个模型的区别在于生成边界：

| 项目 | Qwen38 / vLLM（前述经验） | Inkling 2 Mini / Strata |
|---|---|---|
| 思考通道 | `<think>` / `</think>` | `<|message_model|><|content_thinking|>` / `<|end_message|>` |
| 正文通道 | 思考结束后生成正文 | `<|message_model|><|content_text|>` |
| 工具调用 | Qwen 模板自己的工具协议 | 模型角色、工具名、`<|content_invoke_tool_json|>`、JSON 和结束标记 |
| 默认 effort | 前次实测为 `xhigh` | 当前 Strata 默认为 `low`（0.2） |
| 预填后的解析 | 需结合 Qwen parser 验证 | 默认 parser 等待模型自己生成通道起始 token，预填后必须同步解析状态 |

Inkling 原始模板不会在启用思考时补 assistant 起始标记；模型一般会自己输出思考通道的起始 token。不能直接把 Qwen 的 `<think>` 生搬进 Inkling。

### 10.2 effort 映射：保留模型训练时的英文控制标记

在当前 Strata 版本里，`inkling_dialect.template_kwargs()` 将请求强度转成模型模板读取的 `reasoning_effort`，模板实际输出以下独立 system 消息：

```text
<|message_system|><|content_text|>Thinking effort level: 0.2<|end_message|>
```

这个英文短语与数值是模型控制协议的一部分，**不要为了中文思考把它翻译成“思考强度”**；应该另外添加中文自然语言合同。实际渲染对照结果：

| OpenAI 请求字段 | 模板实际强度 | 中文预填 |
|---|---:|---|
| 不传 effort | 0.2（low） | 有 |
| `thinking_effort=xhigh` | 0.2（字段未被映射） | 有 |
| `reasoning_effort=low` | 0.2 | 有 |
| `reasoning_effort=medium` | 0.7 | 有 |
| `reasoning_effort=xhigh` | 0.99 | 有 |
| `reasoning: {effort: high}` | 0.9 | 有 |
| `chat_template_kwargs: {reasoning_effort: minimal}` | 0.1 | 有 |
| `reasoning_effort=none` | 0 | 无 |

所以 Inkling2 的 Provider 请求边界应使用 `reasoning_effort`；不能因为内部统一字段叫 `thinking_effort` 就直接透传。当前源码还支持 `chat_template_kwargs.enable_thinking=false` 等关闭方式。强度映射与语言控制是独立问题，不应通过改变 effort 来代替语言控制。

### 10.3 真正生效的实例级修改：中文合同 + 思考通道预填 + 解析器同步

实际运行时模板来自转换后的 tokenizer 目录，不是原始下载权重目录。Strata 启动时从 `run-config.json` 的 `tokenizer` 路径读取 `chat_template.jinja`。原始 ModelScope 模板与安装时的运行模板 SHA-256 相同；修改只落在运行时实例，原始权重及原始模板不动。

在原始 `Thinking effort level` 消息后追加单独的中文语言合同：自然语言思考使用中文，最终回答默认中文（用户明确指定其他语言时除外），工具名、JSON 键、参数名、枚举值、ID、代码等机器协议保留原样。

启用思考时，将实际生成起点改为：

```text
<|message_model|><|content_thinking|>我先用中文思考：
```

这里要特别注意一个 Qwen 与 Inkling 的差异：`InklingOutputParser` 的 dialect 初始状态是 `idle`，等模型**生成** `<|content_thinking|>` 才进入思考通道。若模板先把这个标记放进输入，模型会直接续写中文，标记不会再作为输出 token 到达 parser；只改 Jinja 会导致后续生成内容被错误归类为正文。

本次在实例内的 `serve/server.py` 做了小范围适配：

- `Service.render_prompt()` 仅在识别到自定义模板标记时显式允许预填；模板本身默认不开启预填，避免单独升级 Strata/保留旧模板造成通道错位。
- `Service.prepare()` 在强制工具调用时跳过中文思考预填，保持原工具调用起点。
- `_run()` 只有在 `thinking=True`、不是强制调用，并且实际输入 token 尾部**精确匹配**中文预填时，才同步现有 parser 的思考通道状态。该前缀通过真实 tokenizer 验证为 9 个 token；不是简单字符串猜测。
- `reasoning_effort=none` 或不需要思考的请求仍走 Strata 原有的非思考边界逻辑；历史消息渲染（`add_generation_prompt=false`）不添加新一轮预填。

这样做的重点不是把已有英文 reasoning 翻译成中文，而是引导模型从中文生成，并保持原有 reasoning/content/tool_calls 的边界。预填本身属于输入 token，不计入本轮生成的 reasoning 内容。

### 10.4 重启后的实际验证

最终部署版本再次重启后，从局域网 OpenAI 兼容 API 发起以下真实请求：

| 场景 | reasoning 结果 | 正文/工具结果 |
|---|---|---|
| 普通问答 low | 中文（103 个汉字、0 个拉丁字母） | 中文正文，`stop` |
| 普通问答 medium | 中文（180 个汉字；I/O、CPU 保留原文） | 中文正文，`stop` |
| 普通问答 xhigh | 中文（140 个汉字、0 个拉丁字母） | 中文正文，`stop` |
| SSE low | 中文，54 个 reasoning delta | 34 个 content delta，正常 `[DONE]` |
| 自动工具调用 | 中文自然语言，保留 `get_weather` / `city` | `tool_calls` 正常，参数 `{"city":"北京"}` |
| 工具结果后续轮 | 中文 | 根据模拟工具结果输出中文最终回答 |
| 强制工具调用 | 无 reasoning | 直接产生正确 `tool_calls` |
| `reasoning_effort=none` | 无 reasoning | 正常输出“测试成功” |

上述测试均未在 reasoning 或 content 中泄漏 Inkling 的控制标记。服务仍为 `inkling2`、128K 上下文，并保持单卡 DSpark 推理配置不变。中文预填仍然是概率性引导，不等于对任何语言、任何复杂任务都能严格保证纯中文；正常术语与程序标识符也应继续保留原文。

### 10.5 部署资产与升级/回滚

服务器实例文件：

```text
/mnt/data/wj-runtime/inkling2/run-config.json
/mnt/data/wj-runtime/inkling2/strata/packs/inkling2/tokenizer/chat_template.jinja
/mnt/data/wj-runtime/inkling2/strata/terminal/0.1.69/serve/server.py
/mnt/data/wj-runtime/inkling2/zh-reasoning/patch.py
```

`zh-reasoning/` 保存原始文件、候选文件和带原始 SHA-256 校验的补丁脚本。它是本次版本专用补丁；升级后应重新核对源码锚点、通道协议和 tokenizer，不可以直接对未知版本强行覆盖。模板默认关闭开放式预填，只有认识该模板的渲染器才开启，因此单独更换未适配的 Strata 时不会错误打开思考通道。

以下为最初中文思考补丁（2026-11-27 上午）的回滚方式。**后来增加 §11 历史还原和 slot 路由补丁后，应先按 §11 的逆序回滚，不能直接跳过新层。**

```bash
source /mnt/data/wj-runtime/inkling2/strata-env.sh
strata runtime stop --profile inkling2
/mnt/data/wj-runtime/inkling2/strata/terminal/0.1.69/python/bin/python3 \
  /mnt/data/wj-runtime/inkling2/zh-reasoning/patch.py rollback
strata runtime start --profile inkling2
```

本次新增的通用经验：**不仅检查实际生成起点，还要检查模型的通道起始控制 token 是由 prompt 提供还是由模型生成；如果前者改变了 parser 的初始状态，就要让输入边界与输出解析器同步，并验证强制工具调用和关闭思考两条旁路。**

## 11. 关键补充：中文预填的历史还原与 Prefix Cache（2026-11-27）

### 11.1 之前方案遗漏了什么？

中文思考的 prefill 是**服务端模板提供给模型的逻辑输入前缀**，并非模型本轮新生成的文本。它不等于推理引擎的 Prefill 计算阶段。两者的关联在于：服务端在推理前渲染全部消息并 token 化，只有与既有缓存匹配的 token 前缀才可复用。

例如，第一轮实际输入末尾是：

```text
... <think>
我先用中文思考：
```

模型续写“先查询销售数据。”，API 的 `reasoning_content` 仅返回“先查询销售数据。”。若第二次请求原样回传 API 消息，且历史模板只输出这个 reasoning，则模型输入历史中变成：

```text
... <think>
先查询销售数据。</think>
```

这里缺了“我先用中文思考：”。即使业务 System Prompt、tools 和历史 message JSON 全部稳定，服务端最终渲染的 token 序列也发生了变化。错误不在业务 Agent 的 prefix-friendly 设计，而在生成边界与历史边界不对称。一般分块 KV Cache 可能保留不一致位置之前的块，但 Inkling 0.1.69 的 prompt-end checkpoint 要求原有前缀实际匹配，曾出现整次复用为 0 的情况。

2026-11-27 在 75 实测：原样回传历史 reasoning 的后续请求 `cached_tokens=0`；仅在测试回传中加回缺失的中文前缀后，命中 6332 / 6352（99.7%）。此对照不插入辅助模型请求，单独证明中文预填问题。之前 9 月的 Qwen/vLLM 交接没有记录这一还原机制或多轮缓存测试，不能从文档直接判断当时 Qwen 的实际命中率。

### 11.2 AI-Human 保持原有轮次策略

正在运行的 AI-Human worker 实际配置为 `inkling2` / `vllm_qwen` 兼容适配 / `current_turn`。源码与容器内代码均验证：

- 当前用户轮次内部，自动工具循环把每一步的原生 `reasoning_content`（而非 UI 聚合 thinking）回传给模型。
- 新用户轮次开始时，上一轮 reasoning 不再进入模型上下文，展示文本可单独持久化。这是主动的上下文管理，不是缓存 bug。
- DeepSeek 的原生 reasoning 协议可另选跨轮次回传；协议差异仍在 Provider 层，而非通用 Agent 中。

本次不改变 AI-Human 的代码、存储和用户轮次边界。下面才是模型服务端应满足的序列化不变量：

```text
实际上一轮输入 + 模型生成的已接纳历史
    ≈ 下一轮模板渲染的对应 token 序列
```

应在同轮工具回执、无裁剪或其它语义变化条件下验证上述不变量。新用户轮次、压缩、换工具 schema、effort 注入位置变化等仍可能合法改变前缀。

### 11.3 推荐实现：在历史渲染还原，不改 API reasoning

不要让前端每段思考都显示固定开场白，也不要让业务 Agent 硬编码某个部署的内部自然语言前缀。

| 环节 | 正确处理 |
|---|---|
| 开启思考的新生成起点 | 模型自己的思考通道标记 + “我先用中文思考：” |
| API `reasoning_content` / SSE | 只返回生成的 reasoning，不补固定起点、不泄漏控制标记 |
| 历史 assistant reasoning 渲染 | 对按本端点预填协议产生的非空 reasoning，在相同思考通道中恢复同一固定前缀 |
| 空 reasoning / 无思考 / 强制工具直接起点 | 不制造历史思考内容；保留模型各自的空思考和工具边界 |

固定前缀只在输入层声明一次协议，不在业务正文、reasoning 展示或 token 用量中重复拼接。当前两个运行实例使用确定性的私有模板协议：正常非空原生 reasoning 来自本端点开思考的中文预填；空思考不补前缀。外部导入的、来自其它模型的或旧模板历史并不能由字符串自身证明是否做过预填；不能把此实例约定当作通用的来源判断。补丁保留 `strata_skip_cn_thinking_replay` 的显式兼容开关；混合来源如需无损还原，应设计可追溯的逐消息来源/预填 metadata，而不是猜测或用字符串去重破坏真实 token 序列。

两个模型的实现区别：

- **75 / Inkling 2 Mini**：`<|message_model|><|content_thinking|>`；补丁 v3 为已有生成端补丁增加历史还原分支，排除 Strata 内部空思考 sentinel，历史还原开关独立于本次生成是否思考/是否强制工具；原有 parser 同步仍保留。
- **31 / Qwen3.8 Flash Next**：`<think>\n`；实际 Strata 0.1.66 pack 模板原来没有中文预填，基线工具循环缓存 9917 / 9943（99.7%），但 reasoning 为英文。增加稳定的中文语言合同，保留其原生 effort 标记和工具协议；同时修改生成起点与非空历史 reasoning 分支。Qwen parser 根据 thinking 状态从 reasoning 起步，无需把 Inkling 的通道播种逻辑移植过去。

### 11.4 并发 slot 是独立问题

Strata Qwen Flash Next 支持 RAM Conversation Cache，会话状态可从 RAM 还原。Inkling 当前的版本没有启用该机制，其独立 slot 是保持多路缓存的主要手段；单 slot 下主会话与辅助请求会互相覆盖。

75 的配置已从 1 slot 提升至 6 slots，保留 128K、FP8 KV、单张 4090 与 DSpark（仅 slot 0 使用 drafter）。6 slot 的实际启动日志报告全局 KV 20480 token 在显存、110592 token 映射主机内存，约 10692 MiB Host KV；不等于每个 slot 都有独占的 128K GPU KV。

仅打开 6 个 slot 仍不足以证明有效。实际 A/B/A 实验发现，原生 `_inkling_route()` 具有小于 2048 token 的短辅助请求分流规则，而实际 `pick_slot()` 的 DSpark 优先逻辑重新选择 slot 0；长辅助请求也没有进入独立 slot。测试的 103-token 辅助请求让 slot 0 从 8323 降到 105，slot 1–5 仍为空，随后 A 命中为 0。另一个约 8505-token 仿 SQL 辅助请求也使 A 命中为 0。不能误以为“6 并发已开”就等于“会话缓存已经隔离”。

75 的补充调度补丁将 solo/GEN 判断与 batch/BGEN 实际选 slot 统一使用同一选择函数：

1. 优先选择与当前 token 前缀兼容的实际 checkpoint（不仅比较 system prompt）。
2. slot 0 没有值得保护的长缓存时，优先使用它以享受 DSpark。
3. slot 0 已持有长会话且请求不属于该会话时，优先独立空 slot；没有空 slot 再淘汰较小/较旧的空闲会话。短和长辅助请求采用相同的保护原则。
4. 不抢占 busy slot；不更动其他模型家族的原生路由。

这个选择是缓存隔离与 slot 0 独有的 DSpark 加速之间的权衡，不是永久固定每个用户的 slot。超过 6 个独立会话、截断历史或改变 effort 等情况仍可能导致缓存被替换。

### 11.5 实际验证结果（2026-11-27）

测试使用真实 Chat Completions/SSE API、独立构造的长 System Prompt 和模拟工具结果，不调用生产业务数据。第一轮让模型自行调用工具；后续直接回传 API 原始 assistant reasoning 和工具回执，不在客户端手工加中文前缀。缓存计数来自响应的 `usage.prompt_tokens_details.cached_tokens`，与服务端 `/metrics` 的 `reused` 互相核对。

| 实例及场景 | 缓存命中 / 输入 token | 命中率 | 首 token 延迟 |
|---|---:|---:|---:|
| 75 旧中文预填，历史未还原 | 0 / 6345 | 0% | — |
| 75 实验客户端临时补前缀（因果对照） | 6332 / 6352 | 99.7% | — |
| 75 历史还原补丁，流式同轮直接继续 | 8332 / 8365 | 99.6% | 0.113 s（冷请求 2.060 s） |
| 75 历史还原补丁，非流式同轮直接继续 | 8332 / 8365 | 99.6% | 0.109 s |
| 75 仅开 6 slots，短/长辅助插入（路由修复前） | 0 / 8368；0 / 8356 | 0% | 2.014 / 2.025 s |
| 75 历史还原并统一路由后，102-token 辅助插入 | 8333 / 8366 | 99.6% | 0.113 s |
| 75 历史还原并统一路由后，8501-token 仿 SQL 辅助插入 | 8337 / 8370 | 99.6% | 0.107 s |
| 31 中文化前，流式同轮直接继续 | 9917 / 9943 | 99.7% | 0.159 s |
| 31 中文化后，流式同轮直接继续 | 9967 / 9998 | 99.7% | 0.273 s（冷请求 3.098 s） |
| 31 中文化后，9.9K token 独立辅助请求插入 | 9962 / 9993 | 99.7% | 0.522 s |

两套模板均验证普通中文低/中/高思考、SSE、自动工具调用、工具结果后续、强制工具调用和 none；开启思考时自然语言 reasoning 以中文为主、工具名和参数不翻译，没有控制标记泄漏。API 返回不会因为补丁固定增加“我先用中文思考：”。 Inkling 强制调用直接进入工具通道、无 reasoning；Qwen 开启思考的强制调用仍可先产生中文 reasoning，再进入工具通道，不能把两者的边界混为一谈。

路由修复后的短辅助测试中，slot 0 持有 8333 token，辅助请求进入 slot 1（104 token）；主任务继续时仍使用 slot 0。长辅助测试中的第二个主会话进入 slot 2（8337 token），辅助请求进入 slot 3（8503 token），回到主会话命中 8337 token，真正验证独立会话状态。六路并发冒烟测试的六个独立短请求全部 `finish_reason=stop`，实测峰值 running=6、active slots=6（约 2.85–3.01 s 完成）；这是配置实际可用的验证，而不是六路服务均可持续享受单路 DSpark 的承诺。

这些单次样本说明该协议可以保持高命中，并不是生产平均吞吐基准。31 仍启用 4 slots、128K、MTP 和 RAM Conversation Cache。

### 11.6 部署资产与回滚顺序

两个实例均在运行时 tokenizer/模板层修改，原模型权重不动，端口和模型名不变。备份、候选和补丁脚本均存放在服务器数据盘，使用原文件 SHA-256 与唯一源码锚点进行校验。

| 实例 | 生效模板 | 补丁 |
|---|---|---|
| 75 / `inkling2` | `/mnt/data/wj-runtime/inkling2/strata/packs/inkling2/tokenizer/chat_template.jinja` | `/mnt/data/wj-runtime/inkling2/zh-reasoning/patch-replay.py`、`patch-slot-routing.py` |
| 31 / `qwen3.8-flash-next-iq3_s` | `/data/models/strata-flash-next-iq3s/runtime/data/packs/iq3_s/tokenizer/chat_template.jinja` | `/data/models/strata-flash-next-iq3s/zh-reasoning/patch-replay.py` |

75 如需回滚，依次恢复 slot 路由、历史还原/并发配置，必要时才恢复最初的中文预填补丁。**若已安装 §11.7 循环保护，须先回滚该层。** 仅回滚路由时执行第一条 rollback 即可：

```bash
cd /mnt/data/wj-runtime/inkling2
source strata-env.sh
strata runtime stop --profile inkling2
strata/terminal/0.1.69/python/bin/python3 zh-reasoning/patch-slot-routing.py rollback
# 如需继续回滚历史还原及 6 slot 配置，再执行以下命令：
strata/terminal/0.1.69/python/bin/python3 zh-reasoning/patch-replay.py 75 rollback
# 如需恢复最初原始模板，再执行 §10.5 的 patch.py rollback
strata runtime start --profile inkling2
```

31 如需回滚中文预填和历史还原：

```bash
cd /data/models/strata-flash-next-iq3s/runtime
export STRATA_SOURCE=modelscope
export STRATA_COMPONENTS_DIR="$PWD/components"
export XDG_DATA_HOME="$PWD/xdg-data" XDG_CONFIG_HOME="$PWD/xdg-config"
control/python/bin/python3.12 ../zh-reasoning/patch-replay.py 31 rollback
control/bin/strata runtime restart --profile launch-iq3_s-128k --startup-wait 1200
```

31 的 Flash Next 启动耗时可能较长，本次 GEMM 预热约 7.7 分钟；不应只根据短时端口不可用判定失败，需结合引擎装载日志和 runtime 最终 ready 状态。

### 11.7 实际运行中的中文重复思考与停止按钮异常（2026-11-27 下午）

通用机制、中文 N-gram 重复覆盖率、检测/恢复分层与验证方法另见 [[推理模型思考循环检测与恢复：从重复 Token 到重复推理段落]]。

历史还原和 slot 调度修复后，真实 Agent 工具循环曾出现另外一个问题：同一次 Inkling 请求在工具返回权限拒绝后，反复考虑同一个结论，长时间不进入正文。该请求已经命中 12694 / 12884（98.5%）输入 token，前六次模型调用正常完成；第七次单独持续生成 14288 token、约 251 秒，最后通过应用已有的跨进程取消服务终止。此时不是 Prefix Cache 失效，也不是 AI-Human 反复发送请求。不要因生成重复思考而修改或放宽工具权限约束。

根因：

- Inkling 使用原生思考通道：`InklingOutputParser.reasoning_now` 标识是否正在思考，父类 `state` 并不等于 `reasoning`。Strata 0.1.69 的通用 `reasoning_loop_recovery` 仅检测旧的 `parser.state == "reasoning"`，而且默认关闭。
- 通用重复识别按 `\w+` 分词，中文连续汉字通常被视作同一个词；其 2000-word 窗口和 64 字符短周期测试不足以及时识别中文跨句长循环。
- xhigh 的 Inkling 默认思考预算为 16384 token；预算用于正常复杂推理，不应该作为重复循环的唯一防护。此时请求可用输出上限是 118180，故不能依赖总输出上限快速停止。

实例级修复：`/mnt/data/wj-runtime/inkling2/zh-reasoning/patch-loop-guard.py`。保留模型原生 effort 和各档预算，开启 `reasoning_loop_recovery="recover"`；对 Inkling 使用 `reasoning_now` 和完整通道边界。中文检测将汉字按字符、其它语言按词切分，计算最近 1024 单位中出现至少三次的 16 单位片段覆盖率，保守阈值 0.65；一次推理最多主动恢复一次。触发后关闭 Inkling 原生思考消息、打开正文通道，让模型依据原有上下文给出结论；不注入新的工具调用，也不使用 Qwen 的 effort replacement 或思考闭合 tag。保留原生预算防护。

原始异常 reasoning 离线回测在约 1536 个字符时覆盖率达到 94.6%，最终为 100%。使用真实 tokenizer/parser 和 mock engine 的重复文本集成测试在 1024 生成 token 时正确触发、进入正文；短正常思考、非重复长文本不触发。此类保护是启发式，不保证所有语义循环都被检测，也不能替代模型输出质量评测。 重启服务后验证正常 xhigh 请求（486 生成 token）及真实长辅助请求交替缓存（8338 / 8371，99.6%）正常；一个无业务数据的刻意重复压力测试在 895 token 时已被原有输出保护结束，未达到新检测器阈值，不能把它算作新恢复逻辑在实际 GPU 上触发的证据。新恢复路径的确定性验证来自真实 tokenizer/parser 的 mock 集成测试与异常流的离线回测。

同一次故障中的停止按钮问题是独立的：AI-Human 开发模式运行 Uvicorn `--reload`，WatchFiles 检测到业务代码变化后，旧 API worker 开始 graceful shutdown，并等待仍在流式返回的 SSE 连接退出，因而新 HTTP 停止请求超时。应用的 Redis 跨进程取消服务本身仍工作。使用既有应用取消服务对目标 run 发出取消信号后，worker 正常发布 `run.cancelled` 与 `run.end`，数据库进入 `CANCELLED`，随后 API 完成重载并重新接受停止请求。排查类似问题时先分别确认 model live state、run DB/终止事件、API 是否处于 reload/drain，而不能把前端“正在停止”直接当成模型断连。生产环境不应依赖开发模式热重载；本次没有修改 AI-Human 配置。

75 的补丁回滚按最后应用的层优先：如果已经安装循环保护，先停服务并执行 `strata/terminal/0.1.69/python/bin/python3 zh-reasoning/patch-loop-guard.py rollback`，再按 §11.6 回滚 slot 路由和预填历史还原；只回滚循环保护时不需要回滚之前的缓存修复。

### 11.8 长上下文 Decode 性能与 GPU PCIe 链路（2026-11-27）

6 slots 和历史还原修复并不意味着任意长上下文仍具有单 slot、短上下文时的 Decode 吞吐。真实业务会话约 218 s，其中最后一次主模型请求 175.3 s：输入 22582 token、复用 13926 token、输出 4392 token、TTFT 2.634 s、平均 Decode 25.4 tok/s。该会话在 slot 3，不使用 slot 0 的 DSpark，并且输入已经超出当前 GPU resident KV 范围，长序列 decode 逐渐受 Host KV 读取影响。工具回包令最后一轮上下文显著增长；不应把全部耗时归因于缓存失效。

75 的 GPU 1 物理链路为 PCIe ×2，GPU 0 为 ×8。将同一份 Inkling 实例从 GPU 1 迁到 GPU 0，恢复 GPU 0 出厂默认/固件最大功率限制 450W（原为 350W）。实际负载时确认 GPU 0 为 PCIe Gen4 ×8；测试中约 250W、65°C，故本次性能提升不能单独归因于提高功率上限。权重、端口、128K、6 slots、DSpark 及现有补丁保持不变，GPU 1 已释放。

受控测试使用完全相同的无业务数据合成输入、无思考请求和 1024 token 输出上限，两次均无缓存命中，且均在非 DSpark slot 运行：

| 指标 | GPU 1（slot 4） | GPU 0（slot 1） |
| --- | ---: | ---: |
| 输入 token | 21564 | 21564 |
| 输出 token | 1024 | 1024 |
| TTFT | 5.800 s | 5.685 s |
| Decode | 47.2 tok/s | 58.8 tok/s |
| 总耗时 | 27.511 s | 23.229 s |
| 生成期间后段即时速度 | 约 41 tok/s | 约 56 tok/s |

Decode 增幅约 24.6%。GPU 0 测试时 PCIe Rx 约 5.5–6.2 GB/s；GPU 0 有少量桌面显存占用，启动日志的 resident KV 由 GPU 1 的 20480 token 变为 18176 token，迁移后仍有 Host KV offload。两次 slot 已占用状态不同，所以这是同输入/输出长度的实际对照而非严格独立变量实验，不能直接把增幅套到所有长业务请求。迁移后 A→8.5K 辅助 B→A 的缓存命中仍为 8344 / 8377（99.6%），TTFT 0.085 s，确认缓存修复保留。

启示：**Prefix Cache 优化的是 Prefill；长上下文 Decode、KV 驻留位置、PCIe 带宽、推测解码 slot 等是不同的性能维度。** 基准至少同时报告输入长度、输出长度、cache hit、slot、TTFT、Decode，并对真实业务上下文长度进行测试。

迁移配置备份：`/mnt/data/wj-runtime/inkling2/zh-reasoning/gpu0-migration-20261127-131837/`（`run-config.json` 和 `prepare-profile.py`）。若需要回滚到迁移前 GPU 1，停服务后复原这两份文件并重新启动；若继续回滚之前的循环保护/slot/预填补丁，先恢复此配置层以通过旧补丁的哈希校验。GPU 0 的 450W 是硬件默认上限，而非超频。

## 一句话记住

> 控制推理语言不能只靠业务 System Prompt：语言合同、effort 参数映射、生成起点、输出解析器、历史思考还原必须是一套一致的 token 协议。既要验证流式与工具调用，又要测同轮 A→A 的缓存和主/辅 A→B→A 的缓存；没有实际命中率的测试，不能把中文输出或并发数当作缓存友好的证明。

## 来源

- [Qwen38 中文思考问题完整交接](/Users/zhouchenghao/python_file/wj/ai-human/docs/handoff/2026-09-21-qwen38-chinese-reasoning-handoff.md)
- [AI Human 输出语言合同](/Users/zhouchenghao/python_file/wj/ai-human/app/core/localization/policy.py)
- [AI Human 语言合同归一化](/Users/zhouchenghao/python_file/wj/ai-human/app/core/localization/service.py)
- [AI Human reasoning 请求参数映射](/Users/zhouchenghao/python_file/wj/ai-human/app/agent_runtime/core/reasoning.py)
- [Company Qwen 请求封装](/Users/zhouchenghao/python_file/wj/ai-human/app/agent_runtime/core/company_qwen_client.py)
- [参数映射测试](/Users/zhouchenghao/python_file/wj/ai-human/tests/unit/test_mini_thinking_effort.py)
- [AI-Human 当前轮次 reasoning 投影](/Users/zhouchenghao/python_file/wj/ai-human/app/agent_runtime/reasoning_history.py)
- [Provider 思考历史策略](/Users/zhouchenghao/python_file/wj/ai-human/app/application/agent_host/model/model_messages.py)
- [同轮原生 reasoning 出站验证](/Users/zhouchenghao/python_file/wj/ai-human/tests/unit/test_reasoning_history.py)

注：模型权重目录中的 Chat Template 位于远端服务器，不是当前 Git 仓库文件。部署环境或模型版本变化后，应重新检查真实模板和 OpenAPI 契约。

## 2026-11-27 补充：75 恢复 Qwen3.8-27B vLLM 后的双重回填缺陷

从 Inkling 切回 75 原 Qwen3.8-27B-FP8（vLLM 0.25.1，TP2、128K、MTP 关闭）后，必须重新验证旧部署的模板及消息协议，不能直接继承此前 75 Inkling / 31 Strata 的测试结论。

### 两个独立问题

1. 75 的旧模板只在新生成起点注入 `我先用中文思考：\n`，历史非空 reasoning 没有恢复该前缀。
2. vLLM 0.25.1 实际 `chat_utils.py` 读取 `message.get("reasoning")`。**勘误：** 最初使用 `/tokenize` 时旧 `reasoning_content` 的确被忽略，但真实 Chat Completions 请求及其 `/v1/chat/completions/render` 路径会先由 `chat_completion/protocol.py:470-486` 将旧字段转换为 `reasoning`，因此不能断言此前实际推理没有回填原始思考。后续 Provider 自动适配仍有价值，但该版本的实际缓存断点主要是历史模板没有恢复中文预填。Strata 0.2.22 的 `serve/frontend.py` 则读取 `reasoning_content`，`serve/server.py` 同样用它返回 SSE 和非流式结果；llama.cpp 官方 `common/chat.cpp` 的历史字段也是 `reasoning_content`。不能把相同的 OpenAI-compatible Provider 标签视为协议完全相同。

改造前 `/tokenize` 对照：旧字段 335/342、规范字段 336/342、规范字段且还原中文预填 342/342。再次提醒：该诊断端点没有调用真实 Chat Completions 的旧字段转换器，因此前两项不能等价为实际生成路径结果。Prefix Cache 并非一定全部失效，差异之前的块仍可能复用。

### 最终修法

- **推理服务**：75 模板在历史非空 reasoning 分支恢复固定前缀，保留空思考和非思考原有渲染、API 返回原始生成内容。原文件及候选备份位于 `/mnt/data/wj-runtime/qwen38/zh-reasoning/chat_template.jinja.original` 与 `chat_template.jinja.candidate`；原 SHA-256 `f2d8be5daec30b17efd5d0a7aafb18454d690011763ed815a2731f97e4ef6d38`，新 SHA-256 `a8cbb21c804e69967979a35d916233e5882a90744ae69d1419c6ee0c862974f1`。如需回滚，在核对哈希后还原原模板并重启原 Qwen 容器。
- **AI-Human Provider 层**：内部 canonical reasoning 不变；`app/core/llm_history_protocol.py` 根据真实流式或非流式响应字段按端点/模型/协议学习。已知 Strata、llama.cpp 使用 `reasoning_content`；现代 vLLM 用 `reasoning`。恢复旧活动轮且尚无观察时，仅对本地兼容端点做一次版本与模型注册表探测，不将推理协议暴露为管理员配置。正常首轮生成不额外探测，真实响应优先。
- **思考参数**：vLLM/Strata/llama.cpp 兼容 `chat_template_kwargs.enable_thinking` 与 `reasoning_effort`，是否实际生效依赖模型模板；明确的引擎别名分别选择 `thinking_token_budget`、`reasoning_budget_tokens`、`thinking_budget_tokens`，Strata 源码兼容前者及 llama.cpp 的别名。Qwen38 原来不发送预算，修复不新增隐式预算。
- **预算**：两个 wire alias 归一到同一个内部字段计数，不能漏掉已发送的 reasoning，本轮与跨轮策略保持不变。

### 实测验收

通过真实 AI-Human ChatOpenAI 适配器调用模拟工具，再原样回放生成的 reasoning（不访问真实业务数据）：75 vLLM 自动发送 `reasoning`，首次 prompt 的 1932/1932 token 与后续请求前缀一致，后续正常输出 42；31 Strata 自动发送 `reasoning_content`，后续请求 cache read 2097/2124（98.7%），正常输出 42。75 API 本次未返回逐请求 cached token 统计，不能将 token 前缀一致直接写成 KV 命中率。llama.cpp 已按官方源代码核对消息解析字段，但未在本地运行实例上实测。

参考：[llama.cpp 官方消息解析实现](https://github.com/ggml-org/llama.cpp/blob/master/common/chat.cpp)。

## 2026-11-27 补充：Qwen 原生工具说明中文化与稳定前缀

75 使用 Qwen3.8-27B 后，真实 17:03 和 17:19 会话分别出现工具回合后整段英文思考（前一个会话两个英文段共 167 个英文词，后一个有 2,536 字符、仅 7 个汉字的思考段）。真实 vLLM render 核对中文 effort 指令与生成预填均正常，模板原有自然语言工具规则仍为英文。英文规则是可疑诱因，不应把单个语言漂移样本当成已证明的因果结论。

此次只翻译模板固定 System 前缀的原生工具说明，并明确自然语言思考使用中文；所有工具 Schema、函数/参数名、XML 标签、原生 parser、thinking 生成起点与历史预填还原保持不变。与生成起点的非对称预填不同，固定工具说明在每次渲染时位置和值都一致：模板切换重启会清空现有缓存一次，但之后同一系统与工具列表不变的回合不会因这项翻译产生新的断点。

- 原模板备份：`/mnt/data/wj-runtime/qwen38/zh-reasoning/tool-instructions-zh/chat_template.jinja.before`，SHA-256 `a8cbb21c804e69967979a35d916233e5882a90744ae69d1419c6ee0c862974f1`。
- 当前候选及已部署模板 SHA-256：`c8f0f0e870a7e8b7e8d74489d06aaf9e6ede6cb35e3c2283b6497ea4a0f1a10e`。
- 离线真实 tokenizer：low 303/303、medium 300/300、xhigh 316/316、非思考 270/270，且无工具的渲染与修改前完全相同。
- 真实 AI-Human xhigh 工具回合：依次调用模拟 announce、lookup，最后正常返回 42；三段 reasoning 均以中文为主，未出现整段英文。实际 render token 前缀分别 1959/1959、2298/2298，vLLM 全局计数器在两次后续请求窗口分别增加 1568 缓存命中 token。该次样本可确认前缀不再断裂且缓存工作，不承诺任何长业务推理始终 100% 中文或 KV 全命中。
- 回滚时先校验当前模板哈希，再恢复 `chat_template.jinja.before` 并重启 Qwen；不要直接还原更早的模板而丢弃历史思考修复。

### 后续勘误：不能将历史思考回填与中英文混合直接划等号

2026-11-27 17:40 的最新实际会话第一拍已有明显中英文混合，早于本轮工具历史回填；17:03 两段英文在工具回合后出现，说明语言漂移也可能随长工具上下文延续。真正的 Chat Completions render 实测，同一合成历史消息：旧字段 `reasoning_content` 与规范 `reasoning` 都渲染为 361 token 并包含历史思考；删除思考字段时为 345 token。单独 `/tokenize` 则旧字段为 345 token、规范字段为 361 token，验证上述路径差异。

使用当前模板、完全相同的模拟工具消息、xhigh、温度 1.0、固定 seed，仅通过 `qwen_skip_cn_thinking_replay` 切换历史预填恢复的 A/B 测试，旧/新 prompt 为 507/513 token：三组 seed 的英文词计数分别 5→2、18→0、6→36，都正常结束。历史前缀改变会改变模型条件分布，但未观察到一致的语言恶化趋势，不能将 Prefix Cache 命中本身视为中文/英文切换原因。要验证真实业务语言稳定性，应保留同一请求的实际 render 输入并做成对回归，而不是简单丢弃历史思考或翻译已经生成的 reasoning。
