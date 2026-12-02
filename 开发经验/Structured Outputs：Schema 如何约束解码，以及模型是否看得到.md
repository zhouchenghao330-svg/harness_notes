---
created: 2026-09-30
tags:
  - 开发经验
  - LLM
  - Structured-Outputs
  - vLLM
  - XGrammar
  - 推理服务
---

# Structured Outputs：Schema 如何约束解码，以及模型是否看得到

> `response_format` 中的 Schema 不必直接拼进模型的输入 Token 序列。它可以作为独立的解码约束，决定每一步哪些输出 Token 合法；模型则在合法候选中决定更可能生成什么。**格式合法与内容正确是两件事。**

记录来源：2026-09-30 关于 OpenAI API、vLLM、XGrammar 与模型输入序列的讨论，前七节为公开资料支持的机制笔记；2026-11-27 补充真实 Strata 部署、JSON 校验降级及 AI-Human / AI-Business-Backend 的 Provider 级结构化输出适配验证。

## 1. 最初的问题

调用 API 时可以把 JSON Schema 放在 `response_format` 或结构化输出参数中，但 Transformer 最终处理的是 Token 序列。那么 Schema 到底去了哪里？

可能的直觉是：

```text
system prompt + user query + schema + “请按此格式回答”
```

这是一种可能的提示方式，却不是实现格式约束的必要条件。需要分开看**模型收到的提示**和**采样器收到的约束**。

## 2. 解码约束怎样起作用

以 vLLM 使用 XGrammar 作为结构化输出后端为例，可以把流程简化为：

```text
messages ──> chat template / tokenizer ──> Transformer ──> logits ─┐
                                                                  ├─> 屏蔽非法 Token ─> 采样 ─> 下一个 Token
response_format / JSON Schema ──> 约束后端 ──> 当前合法 Token 集合 ─┘
```

每一步，模型根据提示词和已生成的前缀给出整个词表的分数。约束后端根据 Schema 和同一输出前缀，判断哪些 Token 仍能组成合法结果；非法 Token 的分数在采样前被屏蔽。

$$
\ell'_t(i)=
\begin{cases}
\ell_t(i), & i\in A(\text{schema},y_{<t})\\
-\infty, & i\notin A(\text{schema},y_{<t})
\end{cases}
$$

这里的 $A$ 是当前前缀下的合法 Token 集合。例子中常说“对象开头只能生成 `{`”，只是示意；实际 Token 可能包含空白、多个字符等，合法集合由具体 tokenizer 和语法状态决定。

这意味着：**强制符合结构**不要求模型先把整个 Schema 当作普通文字读进去。vLLM 的公开代码会把 `response_format` 规范化为结构化输出参数，再交给相应后端；XGrammar 路径会把语法约束生成的 bitmask 应用到 logits。后端可以配置或自动选择，不能把每一个 vLLM 部署都笼统说成必然使用 XGrammar。

## 3. 模型没看到 Schema，为什么仍会填写字段？

假设输出被约束成：

```json
{"sentiment":"positive","score":95}
```

生成到 `{"sentiment":"` 后，这段**已生成的前缀**会进入后续自回归上下文。模型此时能够看到字段名 `sentiment`，并根据用户输入给合法候选打分。如果枚举只允许 `positive` 与 `negative`，语法约束排除其他值，模型仍需在两者之间做语义选择。

可以记成：

- **约束后端**决定当前“能输出什么”。
- **模型**决定合法候选中“更想输出什么”。
- 已生成的结构会成为后续输入的一部分，但这不等于原始 Schema 的全部内容都已进入提示词。

## 4. 结构约束和语义说明要分开

Schema 的 `type`、`required`、`enum` 等可限制结果形状和候选值。字段的 `description`，例如“置信度 0 表示完全不确定，100 表示非常确定”，主要是在解释**该填什么含义**。如果这段说明只给了约束后端、没有通过任何途径进入模型上下文，单靠语法遮罩不能让模型理解这层含义。

因此，在 vLLM 的使用场景中，若需要稳定的字段语义，最好在提示词中说明输出任务、字段含义和缺失信息的处理方式；也要检查实际使用的模型、模板和服务端是否另有提示处理。vLLM 文档也建议在提示中交代 Schema 及字段如何填写。

结构正确不等于事实正确。约束可以使 `age` 是整数，却不能证明 `23` 是真实年龄。若输入不足、Schema 又要求必须填写整数，模型可能猜值。设计 Schema 时可考虑允许 `null` 或表示“未知”的枚举，并在提示中定义使用条件。

## 5. vLLM 与 OpenAI 能确认到什么程度

### vLLM

公开实现显示，Chat Completions 的 `response_format` 会被转换为 `StructuredOutputsParams`。这条结构化输出路径是解码约束通道，不能从 API 字段的存在推断出服务端必然追加了一条“请按此 Schema 回答”的系统提示。实际模型输入仍应以所用版本、Chat Template 和请求渲染结果为准。

### OpenAI

OpenAI 公开说明了两部分：训练模型更好地理解复杂 Schema，以及用动态约束解码保证合法输出。公开资料没有明确交代 Schema 在内部是否、以及怎样被序列化成模型看到的 Token。因此不能断言它一定被拼在 system/developer 消息后，也不能断言模型完全没收到 Schema 相关信息。可确认的是：可靠的格式约束并非仅靠一句提示词。

OpenAI 文档也列出例外与边界，例如拒绝回答、输出被截断，以及 JSON 值本身仍可能出错。

## 6. 不要把工具调用与 `response_format` 混为一谈

工具调用涉及模型**选择哪个工具、怎样填写参数**。不少开源模型的 Chat Template 会把工具名、描述和参数 Schema 渲染进模型输入，使模型在生成前就能读到工具定义；服务端也可以对工具参数再施加结构化解码约束。

所以可能同时存在两条路径：

```text
工具定义 ──> Chat Template ──> 模型理解工具及参数含义
参数 Schema ──> 约束后端 ──> 限制生成的参数格式
```

具体是否如此，取决于模型模板、工具解析器和服务端实现，不能把某一套工具调用流程套用到所有 `response_format` 请求。

## 7. 排查与设计时的检查顺序

1. 先确认 API 字段：`json_object`、`json_schema`、工具参数约束并不等价；也要确认当前服务支持的 JSON Schema 子集。
2. 查看请求经过服务端后生成的实际提示文本或 Token，判断 Schema 或工具定义是否进入了模型输入。
3. 查看结构化输出后端及其配置，确认语法约束是否真正作用于采样。
4. 分开测试：JSON 是否合法、是否符合 Schema、字段值在业务上是否正确。
5. 处理拒绝、截断、信息不足等情况，避免把“格式合法”误当成“结果可信”。

## 8. 更换推理引擎的真实踩坑：接口兼容不等于 Structured Outputs 能力兼容（2026-11-27）

### 8.1 问题从何而来？

将推理服务从 vLLM 换成 Strata 之后，模型仍然能够正常响应 OpenAI 兼容的 Chat Completions 接口，业务端仍然可以发送 `response_format = json_schema` 和 `strict: true`。但真实 SQL 生成过程中出现了 `502 structured_output_failed`，有时又能成功。这容易被误解为模型服务不稳定，或者新模型的 JSON 生成能力突然下降。

真正的问题是：**API 字段的拼写没有变，但该字段在新推理引擎中的语义和实现路径变了。** Structured Outputs 是一个分层能力，不是一个布尔开关。

本次实际核对了两个运行实例：

- 31：Qwen3.8 Flash Next IQ3_S，Strata engine/control 0.1.66。
- 75：Inkling 2 Mini SQ-20，Strata Inkling engine/control 0.1.69。

在 31 服务端的能力声明中，结构化输出的实现明确为 `method: "prompt_and_validate"`、`constrained_decoding: false`、`stream_buffered: true`。75 的实际校验路径也是提示词引导和生成后检查，而非解码约束。成功生成某个对象并不能证明采样器约束了 token；模型完全可能凭提示词和自身能力输出正确 JSON。

### 8.2 一份 JSON Schema，可能经过三种截然不同的路径

| 实现方式 | Schema 在哪里发挥作用？ | 非法 JSON / 字段错误如何处理？ |
| --- | --- | --- |
| 原生约束解码（例如已确认启用语法后端的 vLLM） | 在生成过程中决定合法 token 集合，必要时另外提供字段语义提示 | 不符合支持的语法规则的 token 在采样阶段被屏蔽；拒绝、截断、业务语义错误仍需处理 |
| 服务端 prompt + validate（本次 Strata） | Schema 被追加到提示词，模型自由生成，结束后由服务端提取、校验 | 合格则返回，失败则服务端报错；通常应用拿不到原始错误输出 |
| 应用端 prompt + validate（AI-Human `prompt_only`） | 应用将 Schema 加入送模副本；模型普通生成 | 原始文本由应用接收、解析、校验，可以把具体失败原因带回模型做有界修复 |

这三者的差异不仅在成功率，还在**失败发生在哪一层、谁可以看见原始输出、谁拥有修复和重试的控制权**。

Strata 当前版本的实际路径：

```text
response_format / JSON Schema
    ↓
prepare_format：追加 OUTPUT FORMAT REQUIREMENT 与完整 Schema 到 System Prompt
    ↓
正常模型生成（没有 logits 约束）
    ↓
structured_chunks：先缓冲输出
    ↓
validated_json：提取 JSON、解析、校验并序列化
    ├─ 成功 → 正常响应
    └─ 失败 → 502 structured_output_failed / SSE 结构化错误
```

`strict: true` 在该实现中是被接受的参数，不会因此自动获得 constrained decoding。服务端自身不会因 Schema 校验失败而自动重新运行模型。某些可选的字符串转义修复只是在内存中修复并重新解析文本，不是重新推理。

在 31 使用 `strict: true` 且故意仅给 1 个输出 token 的测试中，服务实际返回 HTTP 502，错误为 `structured output was incomplete (finish_reason=length)`，而不是重新生成。因此业务端如果观察到后续又调用了一次模型，要追查 SDK、应用层重试或显式修复逻辑，不能默认是推理服务在自动修复。

### 8.3 更隐蔽的问题：依赖缺失导致“严格 Schema”静默降级

这次在两台 Strata 的实际运行时 Python 环境中都发现缺少可选的 `jsonschema` 依赖。

源码 `serve/structured.py` 的 `jsonschema_modules()` 导入失败时返回空值，`prepare_format()` 随后使用 `_ObjectOnly` 校验器。日志会提示依赖缺失，但请求不一定报错。

做一个最小校验器对照：

```json
{
  "type": "object",
  "properties": {"required_value": {"type": "integer"}},
  "required": ["required_value"],
  "additionalProperties": false
}
```

| 模型原始输出 | 两台机器的实际服务端校验器 |
| --- | --- |
| `{"required_value":2}` | 通过 |
| `{"different":true}` | 通过（错误接受了缺失必填字段和额外字段） |
| `{"required_value":"wrong"}` | 通过（错误接受了字段类型） |
| `no JSON` | 拒绝，非合法 JSON |

这说明运行时依赖与版本也是能力契约的一部分。即使服务文档说支持 JSON Schema，即使请求包含 `strict: true`，仍然必须测试**故意违反 Schema 的合法 JSON 对象**，才能确认后置校验真的启用了。

安装 `jsonschema` 可以恢复 Strata 的服务端后置 Schema 校验，但不能增加约束解码能力，也不会自动增加模型重试能力。此次没有修改两个 Strata 的依赖：对 AI-Human 调用链而言，下一节的应用层校验策略更符合实际需求。

### 8.4 AI-Human + 配套后端的做法：按模型 Profile 配置能力，而不是按协议名硬编码

这次评审的本地改动将 `structured_output_mode` 设为后端每个 LLM Profile 的独立字段。因为模型连接协议只是请求兼容性信息，不能作为实际推理引擎能力的可靠证据。

```text
AI-Business-Backend / 模型管理
    ↓ 每个 LLM profile 保存 structured_output_mode
POST /api/internal/model-settings/ai-human
    ↓ models.llm.structured_output_mode
AI-Human 平台模型配置 / 本地 DB 或 env
    ↓ LLMClient / StructuredOutputSpec
统一请求适配
    ↓
初次生成 / 有界修复 → 本地 Schema 校验 → 业务校验 → 接纳或报错
```

实际的四种模式：

| 配置 | 出站行为 | 选择依据 |
| --- | --- | --- |
| `json_schema_strict` | 发送 `response_format=json_schema`、`strict:true` 和完整 Schema | 已验证实际服务支持所需 Schema 及原生约束解码 |
| `json_object` | 发送 JSON 对象模式 | 服务只有 JSON 对象能力；当前实现不会自动追加完整 Schema，业务提示需明确字段或后续补齐 |
| `prompt_only` | 不发送 `response_format`；将相同 Schema 注入消息副本 | 服务没有可靠约束解码，或者希望在应用层控制校验失败与修复。31 / 75 的 Strata 推荐此模式 |
| `auto` | 保留历史的能力推断行为 | 旧配置兼容；不能依赖它识别伪装成 vLLM 协议的 Strata，应显式配置 |

Profile 配置的保存与分发由 `ai-business-backend` 完成；AI-Human 的 `select_llm_config()` 会选择平台托管配置（优先于本地 env/DB），独立模式值又会随运行时客户端和 SQL 专用模型客户端传播。老客户端编辑同一模型连接而不携带此字段时保留原模式，更换连接时回到 `auto`；避免无意继承上一引擎的能力。

核心实现可拆成三个动作：

1. **请求参数适配**：`structured_output_request_kwargs()` 决定是否以及怎样传递 `response_format`。
2. **Prompt 适配**：`prepare_structured_output_messages()` 在 `prompt_only` 下给送模消息副本加入完整 Schema；不修改业务 canonical history。输入预算检查也使用实际送模副本。
3. **本地接纳与恢复**：`invoke_structured_output()` 对返回文本统一解析，按 JSON Schema 或 Pydantic 模型校验，再执行调用方的业务 parser/validator；有修复 callback 时将原任务、原始错误输出与校验错误交给模型进行有界修复，重新校验后才接纳。

以只读 SQL 生成任务为例，`SQLDecision` 约束 `decision`、`sql`、`reason`、`clarification` 四个字段及额外字段；本地业务验证进一步要求 query/clarify 分支的字段关系正确。Prompt-only 不降低这些接纳条件。这里的结构正确同样不代表 SQL 自动具有合法权限、正确语义或可执行性，相关规则依然由业务执行层负责。

**Prompt-only 的独特价值：** 如果模型生成了错误格式，应用可以拿到原始文本与具体校验错误进行修复；若 Strata 提前发送 502，应用只能看到服务端错误，可能进入传输重试，而拿不到原始结果用于针对性修复。原有统一 guard 的默认传输重试及修复次数均为 1，但具体调用方可以覆盖，不能把此默认值当成整个系统所有工作流必然重试一次。

### 8.5 验证结果和适用范围

本次是本地代码评审，不是远端业务服务发布：

- AI-Human 相关单元/SQL Workflow 测试共 71 项通过；一项平台配置测试在 Mac 环境缺少 `webrtcvad`，改用容器依赖后通过。
- AI-Business-Backend 的模型 Profile、配置代理相关测试共 9 项通过。
- Alembic 新字段迁移为唯一 head；发布包含 DB 配置路径的新版时需要按既有迁移流程升级。
- Mock HTTP 测试验证：第一次返回 Schema 非法对象，应用校验后发出第二次修复请求；两次请求都没有 `response_format`，都携带 Schema 提示，返回合格对象后才接纳。修复请求包含真实原始错误输出。
- 本地运行中的 SQL 模型客户端已验证使用 75 的 Inkling2，实际 `structured_output_mode=prompt_only`。
- 31 的业务后端/AI-Human 远端容器为尚未发布本地改动的旧版本，本次没有部署或变更远端业务配置；发布两个消费者/配置提供者的配套改动后，再将对应 Strata Profile 显式选为 `prompt_only`，并按平台模型配置启动加载规则生效。

### 8.6 可复用的推理引擎迁移检查清单

换引擎不能只验证普通聊天请求或一条成功 JSON 输出。对于 Structured Outputs，建议同时测试：

| 验证 | 为了排除什么误判 |
| --- | --- |
| 能力声明和动态采样源码 | 同名 API 字段不代表约束解码 |
| 真实安装的依赖与失败日志 | 后置校验可能因可选依赖缺失静默降级 |
| 合法 JSON 但违反 required / type / enum / additionalProperties | 能 parse JSON 不等于真的按 Schema 校验 |
| 输出截断、拒绝、无 JSON 和流式失败 | 确认服务端是报错、缓冲、原始输出还是自动修复 |
| Provider Profile 到出站请求的完整链路 | 避免协议能力误判，确保配置真正生效 |
| 初次生成及修复的 Schema、输出和错误来源 | 确认只有一个负责修复的层，不把应用重试误认成引擎约束 |
| 业务 parser/validator 和最终执行权限 | 格式正确不代表业务事实、权限或执行正确 |

类似的迁移陷阱还包括 reasoning 通道、Chat Template、参数映射、历史预填一致性、Prefix Cache、slot 调度、长上下文 Decode 以及思考循环恢复。相关实战见 [[推理模型中文思考控制：Chat Template、预填与参数映射]]、[[推理模型思考循环检测与恢复：从重复 Token 到重复推理段落]]。

## 一句话记住

> 原生 Structured Outputs 可以通过“模型给概率，语法约束给可行范围”实现；API 兼容不等于能力兼容。换引擎时要分别验证采样约束、提示词注入、后置校验与失败恢复，并按实际 Provider/模型 Profile 选择模式，始终保留应用接纳和业务校验。

## 来源

- [OpenAI：Introducing Structured Outputs in the API](https://openai.com/index/introducing-structured-outputs-in-the-api/)
- [OpenAI API：Structured model outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
- [vLLM：Chat Completion protocol 中的结构化输出提取](https://docs.vllm.ai/en/latest/api/vllm/entrypoints/openai/chat_completion/protocol/)
- [vLLM：`response_format` 转结构化输出参数](https://docs.vllm.ai/en/latest/api/vllm/entrypoints/generate/base/protocol/)
- [vLLM：结构化输出配置与后端选择](https://docs.vllm.ai/en/stable/api/vllm/config/structured_outputs/)
- [vLLM：结构化输出使用示例及提示词建议](https://docs.vllm.ai/en/v0.11.2/features/structured_outputs/)

### 本次部署与代码核对来源（2026-11-27）

- Strata 部署实例：31 `/data/models/strata-flash-next-iq3s/runtime/control/serve/server.py` 与 `serve/structured.py`；75 `/mnt/data/wj-runtime/inkling2/strata/terminal/0.1.69/serve/structured.py`。核对了实际 Python 依赖、校验器和 31 的 502 请求对照。
- [AI-Human：结构化输出协议适配与本地接纳](/Users/zhouchenghao/python_file/wj/ai-human/app/core/structured_output.py)
- [AI-Human：模型调用与修复](/Users/zhouchenghao/python_file/wj/ai-human/app/application/agent_host/model/model_access.py)
- [AI-Human：平台模型配置加载](/Users/zhouchenghao/python_file/wj/ai-human/app/core/platform_model_settings.py)
- [AI-Human：SQL 专用模型与业务校验](/Users/zhouchenghao/python_file/wj/ai-human/app/capabilities/business_integration/services/business_sql_generator.py)
- [AI-Human：Prompt-only 请求/修复测试](/Users/zhouchenghao/python_file/wj/ai-human/tests/unit/test_structured_output.py)
- [AI-Business-Backend：Profile 配置契约](/Users/zhouchenghao/python_file/wj/ai-business-backend/docs/model-structured-output.md)
- [AI-Business-Backend：Profile 模式分发测试](/Users/zhouchenghao/python_file/wj/ai-business-backend/tests/admin/test_model_catalog_profiles.py)

注：vLLM 的代码与默认后端会随版本变化。这里记录的是公开机制和核对方法；涉及某个真实部署时，仍应看该服务的版本与请求渲染结果。
