# ChatPRD：Skill 驱动的产品专家
你好👋
ChatPRD 是一组面向产品经理、业务分析师和交付团队的 Skills。它把需求分析、PRD 编写、PRD 评审、交互检查、原型生成和质量验收连接成一条可追溯的产品工作流，也支持产品战略分析和路线图规划。

它不是一个“输入一句话就直接画页面”的生成器，而是一套带有分工、质量闸门、版本管理和问题回退机制的产品协作方法。

## 一、背景与问题

企业产品从一个模糊想法走到可开发原型，通常要经过需求澄清、方案设计、文档评审、交互补全、原型实现和验收等多个阶段。实际工作中常见以下问题：

- PRD 看起来章节齐全，但缺少信息架构、页面清单、页面流转和逐页面说明，无法真正指导设计与开发。
- PRD 编写者同时承担评审，容易遗漏逻辑矛盾、追踪关系和关键风险。
- 过早生成原型，导致原型阶段自行补需求、改页面形态，最终出现“页面能看，但需求不可追溯”的问题。
- 只验证正常路径，忽略加载、失败、空态、权限变化、回滚和恢复等生产环境必须处理的状态。
- 客户已有 UI 规范或设计系统没有被正确继承，原型虽然功能可用，却与客户现有产品割裂。
- 需求变更后直接覆盖旧版本，无法说明“为什么改、改了什么、当前基线是哪一版”。

这些问题的根源往往不是缺少某一份文档，而是缺少一条职责清晰、阶段可检查、问题可回退的完整流程。

## 二、解决方案

ChatPRD 将产品工作拆成多个职责单一的 Skill，并用总控 Skill 进行编排：

```text
requirement-analysis
  -> create-prd
  -> L3/L4 页面契约结构校验
  -> prd-review
  -> interaction-check（pre_prototype）
  -> prototype-generation
  -> interaction-check（post_prototype）
```

这条链路遵循四个原则：

1. **先澄清，再生成**：先识别角色、场景、规则、边界和风险，再进入 PRD。
2. **生成与检查分离**：生成 Skill 负责产物，检查 Skill 只报告问题，不自行修改被检查对象。
3. **页面级可追溯**：复杂需求通过 `REQ-ID → PAGE-ID → AC-ID` 连接需求、页面和验收标准。
4. **问题回到正确阶段**：PRD 问题回到 `create-prd`，原型问题回到 `prototype-generation`，修订后重新检查。

除需求到原型主链路外，ChatPRD 还提供一条独立的产品规划链路：

```text
product-strategy-analysis
  -> product-roadmap-generator
```

前者回答“做什么、为什么做、为什么现在做”，后者回答“先做什么、后做什么、何时交付”。

## 三、包含的 Skills

| Skill | 适合解决的问题 | 主要输入 | 主要输出 |
| --- | --- | --- | --- |
| `requirement-analysis` | 需求还比较模糊，需要先梳理和追问 | 业务想法、会议纪要、用户反馈、待开发功能 | 需求分析报告、范围边界、风险和待确认问题 |
| `create-prd` | 需求已经澄清，需要生成或修订 PRD | 已确认需求、需求分析报告、上一轮修订清单 | Markdown PRD；L3/L4 包含完整页面契约与追踪矩阵 |
| `prd-review` | 需要独立评审 PRD 是否完整、合理、可追溯 | PRD 文件、可选评审轮次 | PRD 评审报告、P0/P1/P2 问题清单 |
| `interaction-check` | 需要在原型前检查交互契约，或在原型后验收真实交互与视觉 | PRD；或 PRD、可运行原型、截图和 UI 参考 | 原型前检查报告，或原型后交互与视觉检查报告 |
| `prototype-generation` | 已有通过评审和前检的页面级 PRD，需要生成可运行原型 | 最新 PRD、页面契约、追踪矩阵、UI 参考、原型范围 | 可运行原型、PAGE/REQ 映射、视觉契约 |
| `product-requirement-to-prototype` | 希望从模糊需求一路推进到经过检查的生产级原型 | 需求背景、目标产物、输出目录、原型范围、UI 参考 | 全流程产物、版本记录、截图证据和最终状态 |
| `product-strategy-analysis` | 需要判断产品或公司下一步应该选择什么方向 | 分析对象、时间跨度、目标和约束 | 战略选择、机会优先级、行动路径与风险 |
| `product-roadmap-generator` | 战略方向已经确定，需要转成季度、版本或发布计划 | 产品目标、受众、痛点、资源、时间和格式 | Markdown、CSV 或两种格式的产品路线图 |

更严格的职责划分和回退关系见 [BOUNDARY-MAP.md](BOUNDARY-MAP.md)。

## 四、快速开始

### 1. 安装 Skills

在支持 Codex Skill 的环境中，将下面 8 个目录分别复制到 `~/.codex/skills/`，并保留各目录中的 `SKILL.md`、`agents/`、`references/` 和 `scripts/`：

```text
requirement-analysis/
create-prd/
prd-review/
interaction-check/
prototype-generation/
product-requirement-to-prototype/
product-strategy-analysis/
product-roadmap-generator/
```

建议整套安装。尤其是 `product-requirement-to-prototype`，它需要调用其余需求到原型 Skills 才能完成全流程。安装后新建一个 Codex 任务，使 Skill 列表重新加载。

### 2. 在对话中调用

使用 `$Skill名称` 明确指定要调用的 Skill，并在后面提供任务信息、附件路径和期望输出。

例如，只做需求分析：

```text
使用 $requirement-analysis 分析下面的需求，先输出需求分析报告，不要直接写PRD：

我们希望为汽车经销商建设一套CRM线索管理功能，统一管理线上和线下线索，
并支持查重、分配、跟进和转化。
```

例如，从需求走完整流程：

```text
使用 $product-requirement-to-prototype，把下面的需求推进到经过前后质量检查的可运行原型。

需求背景：为汽车经销商建设CRM线索管理功能。
输出目录：./outputs/汽车CRM线索管理
原型范围：full
客户UI参考：./references/customer-ui/
目标视口：1440×900
请保留每轮PRD、评审、回改记录和原型截图。
```

例如，分析产品战略：

```text
使用 $product-strategy-analysis，分析我们是否应该在未来两年进入企业AI知识助手市场。
目标是寻找新的增长曲线，同时考虑数据合规、交付成本和现有客户基础。
```

例如，生成产品路线图：

```text
使用 $product-roadmap-generator，把已经确定的企业AI知识助手方向转成未来12个月的产品路线图，
输出 md+csv。请先通过对话补齐目标、资源和时间信息，再生成正式文件。
```

## 五、按场景选择 Skill

### 场景 A：我只有一个模糊想法

先使用 `requirement-analysis`。它会判断需求类型和复杂度，梳理角色、场景、流程、规则、数据、权限、风险以及待确认问题，不会直接把不确定信息写进完整 PRD。

推荐提示词：

```text
使用 $requirement-analysis 梳理这个产品想法。请重点识别业务目标、用户角色、核心流程、
范围边界、权限和重大风险；信息不足时列出需要我确认的问题。
```

### 场景 B：需求已确认，我要一份可交付 PRD

使用 `create-prd`。它会根据产品类型和 L1-L4 复杂度裁剪文档深度。对于 L3/L4 需求，会强制生成：

- 产品信息架构；
- 全量页面清单；
- 页面流转图与流转明细；
- 逐页面需求说明；
- `REQ-ID → PAGE-ID → AC-ID` 追踪矩阵。

推荐提示词：

```text
使用 $create-prd，基于 ./需求分析报告.md 生成结构化B端PRD并保存到当前目录。
如果判断为L3/L4，请完整输出页面契约和REQ—页面—验收追踪矩阵。
```

### 场景 C：我想检查一份已有 PRD

使用 `prd-review`。它只做评审和问题分级，不直接修改 PRD。若评审不通过，再把问题清单交给 `create-prd` 修订。

```text
使用 $prd-review 评审 ./02-需求说明文档-PRD-v1.md，输出P0/P1/P2问题、
页面基线覆盖率、追踪率和明确的评审结论，不要直接改写原文。
```

### 场景 D：我想在画原型前检查交互是否写清楚

使用 `interaction-check`，并指定 `check_stage=pre_prototype`：

```text
使用 $interaction-check，check_stage=pre_prototype，检查 ./02-需求说明文档-PRD-v2.md。
重点检查成功、失败、加载、空态、权限、状态迁移、回滚和跨页面一致性。
```

L3/L4 PRD 如果缺少页面基线，该阶段会直接返回“阻塞”，不会根据功能点猜测页面设计。

### 场景 E：我已有合格 PRD，需要生成原型

使用 `prototype-generation`。请同时提供最新 PRD、原型范围和客户 UI 参考。客户设计系统的优先级高于 Skill 默认样式。

```text
使用 $prototype-generation，根据 ./02-需求说明文档-PRD-v2.md 生成可运行原型。
prototype_scope=full
runtime_strategy=offline_single_file
客户UI参考位于 ./references/customer-ui/
请输出原型、PAGE与REQ映射、视觉契约和本地预览说明。
```

可用的原型范围：

- `core`：只实现核心任务链路；
- `selected`：实现指定页面；
- `full`：实现 PRD 页面清单中的完整范围。

可用的运行策略：

- `existing_react`：沿用已有 React 工程；
- `temporary_build`：临时构建可运行前端；
- `offline_single_file`：生成不依赖公共 CDN 的离线单文件原型。

### 场景 F：我想验收已经生成的原型

使用 `interaction-check`，并指定 `check_stage=post_prototype`。这一阶段需要可运行原型、最新 PRD、同视口截图，以及存在时的客户 UI 参考。

```text
使用 $interaction-check，check_stage=post_prototype。
PRD：./02-需求说明文档-PRD-v2.md
原型：./05-原型页面-v2.html
原型范围：full
客户UI参考：./references/customer-ui/
目标视口：1440×900
请实测核心流程，并输出视觉评分、真实实现率和P0/P1/P2问题。
```

### 场景 G：我希望一次完成需求到原型

使用总控 `product-requirement-to-prototype`。它会维护执行顺序、版本、质量闸门、问题回退和截图证据。适合正式项目交付，也适合不知道该先调用哪个 Skill 的用户。

如只需要某一阶段，也可以要求总控使用 `partial` 模式：

```text
使用 $product-requirement-to-prototype，以partial模式只完成prd和review。
输入材料：./会议纪要.md
输出目录：./outputs/会员运营需求
```

支持的阶段包括 `research`、`prd`、`review`、`precheck`、`prototype` 和 `postcheck`。

## 六、使用前最好准备什么

不要求一次提供所有材料，但信息越完整，返工越少。建议优先准备：

- 业务背景、当前问题和期望结果；
- 主要用户角色、使用场景和核心任务；
- 已知业务流程、规则、状态和异常；
- 范围内、范围外以及必须遵守的限制；
- 权限、敏感数据、跨系统依赖和审批要求；
- 已有 PRD、会议纪要、流程图或历史页面；
- 客户设计系统、UI 规范、参考页面或同视口截图；
- 期望输出目录、原型范围和交付格式。

关键业务规则不明确时，Skill 会提出必要问题或标记 `[待确认]`、`[假设]`、`[阻塞]`，不会把推断伪装成已确认事实。

## 七、质量闸门与回退机制

ChatPRD 不以“文件已生成”作为完成标准。

对于 L3/L4 需求，进入原型前至少要满足：

- 信息架构、页面清单、页面流转、逐页面契约和追踪矩阵齐全；
- 页面清单覆盖率、页面流转闭环率、页面契约完整率和 REQ—页面—AC 追踪率均为 100%；
- PRD 评审不存在未关闭的 P0/P1；
- 原型前交互检查通过。

原型最终通过还需要：

- 原型范围内 PAGE-ID 的入口、出口、关键状态和验收标准均有可检查证据；
- 原型后交互与视觉检查通过；
- 不存在未关闭的 P0/P1；
- 视觉评分不低于 12/15；
- 有客户 UI 参考时，客户 UI 强制闸门通过。

问题按对象回退：

```text
PRD结构或内容问题 -> create-prd修订 -> prd-review复评
PRD交互问题       -> create-prd修订 -> pre_prototype复检
原型交互或视觉问题 -> prototype-generation回改 -> post_prototype复检
```

## 八、默认产物

全流程默认输出到 `./outputs/<时间>-<需求简称>/`，可能包含：

```text
01-需求梳理和调研清单.md
02-需求说明文档-PRD-v{n}.md
02-页面契约结构检查-v{n}.json
03-评审结果报告-v{n}.md
04-开发前交互自查报告-v{n}.md
05-PAGE与REQ到原型映射-v{n}.md
05-视觉契约-v{n}.md
05-原型页面-v{n}.html
05-原型截图-v{n}-<页面状态>.png
06-原型后交互与视觉检查报告-v{n}.md
07-完整对话与操作记录.md
```

L1/L2 轻量需求会按实际复杂度裁剪，不会为了形式强行生成大而全的文档。

## 九、边界与注意事项

- `requirement-analysis` 负责分析，不默认生成完整 PRD。
- `create-prd` 负责生成和修订 PRD，不负责正式评审。
- `prd-review` 和 `interaction-check` 是检查 Skill，只报告问题，不直接改写 PRD 或原型。
- `prototype-generation` 必须以已确认的页面基线为依据，不应自行新增、删除、合并页面或改变页面形态。
- 请求原型成品时，默认应包含 `post_prototype` 检查；未检查的结果只能标记为“原型草稿”。
- 客户已有设计系统时优先使用客户标准；参考材料不可读取时应阻塞，而不是替换成默认 UI。
- 原型适合需求验证、交互讨论和开发参考，不等同于已完成生产系统开发、性能测试、安全测试或上线验收。
- 战略分析和产品路线图属于独立规划链路，不强制进入需求到原型流程。

## 十、项目结构

```text
ChatPRD-skill驱动的产品专家/
├── README.md
├── BOUNDARY-MAP.md
├── requirement-analysis/
├── create-prd/
├── prd-review/
├── interaction-check/
├── prototype-generation/
├── product-requirement-to-prototype/
├── product-strategy-analysis/
└── product-roadmap-generator/
```

每个 Skill 目录中的主要内容：

- `SKILL.md`：能力定位、触发场景、工作流、输出和边界；
- `agents/openai.yaml`：在 Codex 中显示的名称、简介和默认提示词；
- `references/`：该 Skill 按需读取的方法、检查项和输出规范；
- `scripts/`：结构校验等确定性辅助工具，仅部分 Skill 包含。

## 十一、推荐使用方式

- 初次体验：从 `$requirement-analysis` 开始，熟悉它如何澄清需求。
- 正式交付：使用 `$product-requirement-to-prototype`，明确输出目录、原型范围和 UI 参考。
- 已有材料：直接调用对应原子 Skill，减少不必要的全流程执行。
- 产品规划：先用 `$product-strategy-analysis` 确定方向，再用 `$product-roadmap-generator` 制定节奏。
- 每次需求变更：保留旧版文件，通过新版本和修改记录维持可追溯性。

ChatPRD 的目标不是替代产品经理做决策，而是把容易遗漏的分析、页面契约、检查和证据工作固化下来，让产品过程更完整、更一致，也更容易交接和复盘。
