# 2026-12-20 AI 生成物料 Utility 风格 Prompt 部署测试记录

> 首次写入工具：Codex
> 最近写入工具：Codex

## 版本记录

| 版本 | 日期 | 修改人 | 修改摘要 |
| --- | --- | --- | --- |
| v1.0 | 2026-12-20 | Codex | 初稿：Utility 风格 Prompt 部署与测试 |

## 基本信息

- 测试环境：印尼测试环境
- 测试目的：验证 AI 生成物料选择 `UTILITY_STYLE` 时，Body 与 Header 图片 Prompt 真正切换为“Keep MARKETING Purpose, Wear UTILITY Skin”，并验证普通生成模式不受影响。
- 测试入口：本地前端 `http://localhost:1024/#/content-manage/material-group`（用户明确要求使用本地前端）
- 用户指定用例或页面：部署测试
- 后端仓库：`/Users/opay-20260271/IdeaProjects/crm-projects/whatsapp_crm`
- 本地前端仓库：`/Users/opay-20260271/IdeaProjects/crm-projects/whatsapp-crm-ui`
- 开发分支（启动时自动锁定，仅允许在此分支修改）：`feature/zlc/20261216-ai-generation-and-library`
- 分支锁定时间：2026-12-20 13:27:29
- 起始提交：`2b5f541b8`
- 测试开始时间：2026-12-20 13:27:29
- 测试结束时间：2026-12-20 13:53:30

## 整体总结

- 总结更新时间：2026-12-20 13:54:00
- 总体结论：部分通过（部署成功；Utility 模式 Prompt 切换与数据落库通过；发现 Utility Body 存在虚构账户/额度状态风险，Header 图片存在文字拼写/渲染异常）
- 部署结果：`whatsapp-crm-api` 部署成功，`IN-VE-TEST` / `test3` / 节点 `10.89.14.140`，状态 Running，版本 `test3`
- 修复与回归：已实现 Utility 风格 Prompt 切换，单测 10/10 通过，编译打包通过；部署后完成 Body/Header 真实生成回归
- 用例总数：6
  - 通过（成功）：4 / 不通过（失败）：1 / 待确认：1 / 未判定：0
  - 执行状态：已执行：6 / 阻塞：0 / 跳过：0 / 未执行：0
  - 阻塞原因：缺少权限：0 / 登录问题：0 / 环境或服务异常：0 / 测试数据或依赖：0 / 其他：0
- 关键成果：Utility 模式现在拥有独立 Body/Image System/User Prompt；普通模式与 Utility 模式规则快照分离；Apollo 配置缺失时自动使用内置 Prompt
- 失败/不通过项（用例 ID + 原因 + 下一步）：UT-05 Header Utility 图片存在明显文字拼写/渲染异常，部分底部条款指引贴近边缘；需调整图片 Prompt 或后处理约束后回归
- 待确认项（用例 ID + 原因 + 需要确认什么）：UT-04 Utility Body 出现“limit sudah aktif”“limit telah dialokasikan”等未由输入提供的账户/额度状态事实，需确认是否进一步强化 Prompt 并复测
- 未判定/阻塞/跳过/未执行项（用例 ID + 原因 + 下一步）：无
- 缺少权限项（权限名称、来源平台/扩展、影响用例、是否需用户手动授权）：无
- 剩余风险与建议：4 个 Utility Apollo Key 当前未配置，实际走内置 Prompt；需继续观察 Utility Prompt 对“不得虚构账户/额度状态”的约束效果，以及图片模型对小字号文字的渲染稳定性

## 部署触发判定

- 当前锁定开发分支：`feature/zlc/20261216-ai-generation-and-library`
- 未提交改动检查（命令与结果）：`git status --porcelain=v1` 返回 4 个修改文件，均属于本次 Utility Prompt 改动
- 未推送提交检查（上游分支、命令与结果）：`origin/feature/zlc/20261216-ai-generation-and-library`；`git rev-list --count @{upstream}..HEAD` 返回 `0`，无未推送提交
- 是否需要部署：是（存在未提交改动）
- 判定时间：2026-12-20 13:27:29
- 跳过部署说明（直接测试时填写）：不适用

## 改动影响与部署模块

| 记录时间 | 改动模块或文件 | 影响分析 | 是否部署 | 对应部署模块 | 依据 |
| --- | --- | --- | --- | --- | --- |
| 2026-12-20 13:27:29 | `whatsapp-crm-data`：`PromptTemplateRenderer.java`、`AiMaterialGenerationServiceImpl.java` | AI 生成物料异步生成链路直接依赖，Body/Header Prompt 选择逻辑变化 | 是 | `whatsapp-crm-api` | `whatsapp-crm-api` 通过 controller 调用 `AiMaterialGenerationService`，本次不涉及 job/mq 入口 |
| 2026-12-20 13:27:29 | 单测文件 | 仅测试代码，不影响运行模块 | 否 | 无 | 随 `whatsapp-crm-data` 编译验证 |

## 分支准备记录

- 启动时锁定的唯一开发分支：`feature/zlc/20261216-ai-generation-and-library`
- 最终所在分支：`feature/zlc/20261216-ai-generation-and-library`

| 时间 | 操作 | 分支/提交 | 结果 | 说明 |
| --- | --- | --- | --- | --- |
| 2026-12-20 13:27:29 | 分支与状态检查 | `feature/zlc/20261216-ai-generation-and-library` / `2b5f541b8` | 通过 | 工作区 4 个本次改动文件，无未推送提交 |
| 2026-12-20 13:28:13 | `crm-ct` | 开发分支提交 `0e06dfeaf`；`test3` 合并提交 `3c8928f05` | 成功 | 无冲突；已推送开发分支和 `test3`；脚本已切回开发分支 |

### 合并冲突（无则填写“无”）

- 冲突发现时间：无
- 冲突解决时间：无
- 验证时间：无
- 冲突文件：无
- 双方原有功能与意图：无
- 合并方案：无
- 验证方式与结果：无

## 部署记录

- 部署前安全确认：目标模块仅限 `api/job/mq`，已确认不包含 `whatsapp-crm-otp`（OTP）：已确认本次只部署 `whatsapp-crm-api`，未选择 `whatsapp-crm-otp`
- 部署方式：页面 Deploy（AIops 应用详情页 `whatsapp-crm-api`）
- 部署前安全确认时间：2026-12-20 13:31:44

| 开始时间 | 结束时间 | 模块 | AIops 操作/入口（油猴单项/油猴一键部署/页面 Deploy） | 分支与参数 | 结果 | 关键日志/证据 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-20 13:31:44 | 2026-12-20 13:33:32 | `whatsapp-crm-api` | 页面 Deploy | `IN-VE-TEST` / `test3` / 节点 `10.89.14.140` / Remark `1` | 成功 | Jenkins `opay-build-jar #1043` 打包 60s；Node `10.89.14.140` successfully deployed 47s；The application deploy completed 108s；Application Status Running，Application Version `test3`，节点 `running` |

- 严禁部署 OTP 模块；一键部署时按 api、job、mq 分别记录实际部署结果。

### 部署失败与重试（无则填写“无”）

| 发现时间 | 排查完成时间 | 修复完成时间 | 重新部署开始时间 | 重新部署结束时间 | 模块 | 失败阶段（打包/启动/平台） | 排查入口（View details/Jenkins 控制台 URL 或 Node Operation、节点、服务目录/error 日志） | 关键错误与根因 | 修复内容/提交 | 重新部署结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 无 | 无 | 无 | 无 | 无 | 无 | 无 | 无 | 无 | 无 | 无 |

## 平台访问与操作日志

| 操作时间 | 平台 | URL/页面 | 操作类型 | 操作内容与目的 | 结果 | 关联用例/备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-20 13:27:29 | 本地仓库 | 后端仓库 | 查看 | 检查分支、工作区和未推送提交 | 锁定开发分支，存在本次未提交改动 | 部署触发判定 |
| 2026-12-20 13:28:13 | 本地仓库 | 后端仓库 | 提交/合并 | 执行 `crm-ct`，提交并同步 `test3` | 成功，开发分支 `0e06dfeaf`，`test3` `3c8928f05` | 阶段 1 |
| 2026-12-20 13:31:44 | AIops | `whatsapp-crm-api` 应用详情 | 部署 | 页面 Deploy，`IN-VE-TEST` / `test3` / 节点 `10.89.14.140` / Remark `1` | 成功，Running，版本 `test3` | UT-02 |
| 2026-12-20 13:34:20 | 本地前端 | `http://localhost:1024/#/content-manage/material-group` | 查看 | 启动本地开发服务并刷新最新页面 | `npm run dev` 启动成功，1024 监听 | UT-03/04/05 |
| 2026-12-20 13:44:00 | 本地前端 | 新建 AI 物料弹窗 | 新增/提交 | 创建 `utility_general_test_001`（GENERAL Body）和 `utility_body_test_001`（UTILITY_STYLE Body） | 批次 18、17 均 COMPLETED | UT-03/04 |
| 2026-12-20 13:50:00 | 本地前端 | 新建 AI 物料弹窗 | 新增/提交 | 创建 `utility_header_test_001`（UTILITY_STYLE Header-only） | 批次 19 COMPLETED | UT-05 |
| 2026-12-20 13:51:28 | 测试环境诊断 | `ai_material_generation_batch` / `ai_material_generation_item` | 查询 | 核验 batch 17/18/19 与 items 33-41 落库状态 | 通过 | UT-03/04/05 |
| 2026-12-20 13:53:00 | 测试环境 OBS URL | `whatsapp-crm-test.rupiahcepatweb.com/media/uploads/...` | 下载/查看 | 下载 batch 19 三张 Header 图片并人工检查视觉、文字与红线 | 发现文字拼写/渲染异常 | UT-05 |

## 登录与权限记录

| 发生时间 | 场景 | 平台/来源域名或扩展 | 处理方式（含页面入口/点击操作） | 结果与耗时 | 阻塞类型（缺少权限/登录/环境等） | 影响用例/是否放弃 |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-20 13:27:29 | AIops 自动登录失效 | aiops-arch.rupiahcepatweb.com | 新标签页打开 AIops 自动登录后仍提示 `Confirm logout`，点击 `Re-Login` | 自动重新登录成功，跳转到 Address Navigation | 无 | 部署前置 |

## 测试环境配置与数据变更

### Job

- 是否修改：否
- 操作时间：不适用
- 用户确认时间：不适用
- 修改原因、变更内容、参数、回滚方式：不涉及
- 回滚执行时间：不适用

### Apollo

- 是否修改：否
- 操作时间：不适用
- 用户确认时间：不适用
- 配置项、原值/新值（不记录敏感值）、变更原因、回滚方式：本次代码内置默认 Prompt；4 个 Utility Key 为可选覆盖配置，未配置时自动走内置 Prompt。若后续需要运营可配置，另行确认。
- 回滚执行时间：不适用

### MySQL

- 是否写入测试数据：待测试后填写
- 造数开始时间：待测试后填写
- 造数完成时间：待测试后填写
- 造数目的、目标表、关键字段/主键、行数、SQL 摘要、执行结果、清理方式：待测试后填写
- 清理时间：待测试后填写
- 表结构或破坏性变更（如有，先记录用户确认时间）：无

## 测试场景选择

- 场景选择时间：2026-12-20 13:28:41
- 用户指定用例：部署测试
- 补充场景及选择依据（对应改动风险）：
  1. Body-only `GENERAL`：确认普通模式仍使用原 General Prompt。
  2. Body-only `UTILITY_STYLE`：确认实际生成使用 Utility Prompt，文案体现“营销目的保留 + 系统通知/状态提醒口吻”。
  3. Header-only `UTILITY_STYLE`：确认图片 Prompt 使用服务通知视觉方向，且保留 RupiahCepat、AFPI、Pindar Legal、OJK、二维码等红线。
  4. Body+Header 混合 `UTILITY_STYLE`：确认一次批次中 Body 与 Header 均使用 Utility 模式。
  5. MySQL 核验：确认 `ai_material_generation_batch.generation_mode`、`prompt_template_version`、`rule_snapshot` 和 item 落库正确。
- 未执行场景及原因：本次仅执行 Body-only 与 Header-only 的 Utility 回归；Body+Header 混合 Utility 场景因 Header 已出现图片文字质量问题，待修复后补测

## 关键数据核验记录

| 核验时间 | 用例 ID | 测试表 | 查询目的与关键字段/主键 | 预期结果 | 实际查询结果摘要 | 核验结论 | 证据/备注 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-20 13:47:05 | UT-03/UT-04/UT-05 | `ai_material_generation_batch` / `ai_material_generation_item` | batch 17/18/19，检查 generation_mode、prompt_template_version、rule_snapshot、status、item 落库 | batch 17/19 为 UTILITY_STYLE 且含 utility_style_guardrails；batch 18 为 GENERAL 且不含；item 状态 GENERATED | batch 17 COMPLETED，batch 18 COMPLETED，batch 19 COMPLETED；batch 17/18/19 prompt_template_version=1.1；batch 17 items 33-35、batch 18 items 36-38、batch 19 items 39-41 均为 GENERATED | 通过 | 测试 MySQL 只读核验 |

## 测试用例与结果

- 用例总数：6
- 执行状态统计：已执行：6 / 阻塞：0 / 跳过：0 / 未执行：0
- 测试结论统计：通过（成功）：4 / 不通过（失败）：1 / 待确认：1 / 未判定：0
- 阻塞原因统计：缺少权限：0 / 登录问题：0 / 环境或服务异常：0 / 测试数据或依赖：0 / 其他：0
- AI 用例修正或无效：0 / 结果说明：无

| 用例 ID | 用例来源 | 开始时间 | 结束时间 | 关联改动/场景 | 权威验收依据 | 前置条件与测试数据 | 测试步骤 | AI 预期结果（参考） | 实际效果（页面/接口/日志/数据库） | 执行状态（已执行/阻塞/跳过/未执行） | 测试结论（通过/不通过/待确认/未判定） | 证据（请求/日志/截图/数据库） | 关联问题/回归结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UT-01 | 用户指定 | 2026-12-20 13:27:29 | 2026-12-20 13:28:13 | Utility Prompt 代码准备与单测 | 用户明确要求 Utility 风格保留营销目的并使用 Utility 外衣 | 开发分支 `feature/zlc/20261216-ai-generation-and-library`，4 个改动文件 | 执行 `PromptTemplateRendererTest`、`AiMaterialGenerationServiceImplTest`、Maven 打包 | 10 个测试通过，打包成功 | `Tests run: 10, Failures: 0, Errors: 0`；`BUILD SUCCESS` | 已执行 | 通过 | 单测与 Maven 日志 | 提交 `0e06dfeaf`；`test3` `3c8928f05` |
| UT-02 | 用户指定 | 2026-12-20 13:31:44 | 2026-12-20 13:33:32 | `whatsapp-crm-api` 部署 | 用户要求部署测试；部署测试 Skill 要求 `test3`、仅 api/job/mq、严禁 OTP | AIops `IN-VE-TEST`，节点 `10.89.14.140`，`test3` | 页面 Deploy 并核对状态与日志 | api 部署成功且 Running | Jenkins `opay-build-jar #1043` 成功；节点部署成功 47s；应用部署完成 108s；Application Status Running，Version `test3`，节点 `running` | 已执行 | 通过 | AIops 应用详情、Jenkins 控制台 | 未部署 job/mq/otp |
| UT-03 | AI 生成 | 2026-12-20 13:44:00 | 2026-12-20 13:47:05 | `GENERAL` Body 对照 | 用户明确要求普通生成与 Utility 风格区分；Utility 风格应真正切换 Prompt | 本地前端，素材包 936，Body-only，候选 3，`GENERAL`，生成说明 `utility_general_test_001`，自然语言 `Buat konten bergaya notifikasi resmi tentang limit pinjaman dan ajakan mengajukan pinjaman.` | 打开新建 AI 物料，选普通生成，提交并等待 | batch 为 GENERAL，不含 `utility_style_guardrails`，生成 3 条 Body | batch 18 COMPLETED；items 36-38 BODY/GENERATED；rule_snapshot 为 `compliance_red_line` + `no_unverified_financial_claims` | 已执行 | 通过 | 页面 AI 物料区域、MySQL batch 18/item 36-38 | 证明 GENERAL 分支与 Utility 分支规则快照不同 |
| UT-04 | AI 生成 | 2026-12-20 13:44:00 | 2026-12-20 13:47:05 | `UTILITY_STYLE` Body-only | 用户明确要求“Keep MARKETING Purpose, Wear UTILITY Skin”；营销目的保留，Utility 通知外衣 | 本地前端，素材包 936，Body-only，候选 3，`UTILITY_STYLE`，生成说明 `utility_body_test_001`，自然语言 `Buat konten bergaya notifikasi resmi tentang limit pinjaman dan ajakan mengajukan pinjaman.` | 打开新建 AI 物料，选 Utility 风格，提交并等待 | batch 为 UTILITY_STYLE，包含 `utility_style_guardrails`，生成 3 条 Utility 风格 Body | batch 17 COMPLETED；items 33-35 BODY/GENERATED；输出使用 `Informasi Sistem`、`Pemberitahuan Layanan`、`Pembaruan Informasi` 等通知口吻；但其中出现“limit sudah aktif”“limit telah dialokasikan”等未由输入提供的账户/额度状态 | 已执行 | 待确认 | 页面 AI 物料区域、MySQL batch 17/item 33-35 | 需确认是否进一步收紧“不得虚构账户/额度状态”约束 |
| UT-05 | AI 生成 | 2026-12-20 13:50:00 | 2026-12-20 13:53:30 | `UTILITY_STYLE` Header-only | 用户要求 Header 也使用 Utility 风格；图片必须保留 RupiahCepat/AFPI/Pindar Legal/OJK/条款指引/二维码红线 | 本地前端，素材包 936，Header-only，候选 3，`UTILITY_STYLE`，生成说明 `utility_header_test_001`，自然语言 `Buat header pinjaman bergaya notifikasi layanan resmi dengan nuansa tenang dan profesional.` | 打开新建 AI 物料，选 Header 图片 + Utility 风格，提交并等待 | batch 为 UTILITY_STYLE，生成 3 张 Header；图片整体为干净服务通知风格并包含全部品牌/合规元素 | batch 19 COMPLETED；items 39-41 HEADER_IMAGE/GENERATED，image_asset_id 438476/438477/438478；三张图均包含 RupiahCepat、AFPI、Pindar Legal、OJK 文案、右下角条款指引和二维码；但三张图正文均有明显文字拼写/渲染异常，部分底部条款文字贴近边缘 | 已执行 | 不通过 | 页面 Header 区域、MySQL batch 19/item 39-41、下载图片 `/tmp/utility_header_438476.png`、`/tmp/utility_header_438477.png`、`/tmp/utility_header_438478.png` | 图片内容风格方向通过，但文字质量与底部安全边距需修复后回归 |
| UT-06 | 用户指定 | 2026-12-20 13:27:29 | 2026-12-20 13:54:00 | 部署后版本与配置核对 | 部署测试 Skill 要求核对最终状态、版本、数据库与风险 | 测试环境 Apollo `prompt` namespace、AIops `whatsapp-crm-api` | 查看 Apollo `ai_generation.*` 与 AIops 应用状态 | 测试环境未配置 4 个 Utility Key 时使用内置 Utility Prompt；配置后支持热更新 | Apollo 当前仅见 4 个旧 `ai_generation.*` Key；本次未修改 Apollo；Utility Key 缺失走内置 Prompt，真实生成已体现 Utility 规则 | 已执行 | 通过 | Apollo 页面、AIops 应用详情 | 后续如需运营可调，需单独配置 4 个 Utility Key 并验证热更新 |

- 不通过、待确认、未判定原因及后续动作：
  - UT-04 待确认：Utility Body 出现“limit sudah aktif”“limit telah dialokasikan”等账户/额度状态事实，输入仅要求生成通知风格文案，未提供该账户状态；建议进一步强化“不得虚构账户/额度状态”并复测。
  - UT-05 不通过：Header Utility 三张图正文存在明显文字拼写/渲染异常，且部分底部条款指引贴近边缘；需调整图片 Prompt 的文字质量和底部安全边距约束后重新生成回归。
- AI 用例被修正或判定无效的说明：无
- 修复后回归记录（回归时间、部署版本、用例、结果）：待处理 UT-04/UT-05 后回归

## 问题、修复与回归

| 发现时间 | 修复完成时间 | 重新部署时间 | 回归时间 | 问题 | 复现条件与证据 | 根因 | 修复方案与分支提交 | 再次部署模块 | 回归结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-20 12:44:00 | 2026-12-20 12:55:00 | 待部署 | 待回归 | `UTILITY_STYLE` 与 `GENERAL` 使用相同 Prompt，模式仅记录不生效 | 代码审查：Apollo User Prompt 无 `{{generationMode}}`，Utility 规则位于未执行的兜底分支 | Prompt 选择未按模式分流；Utility 规则仅存在于兜底分支 | 新增 4 个 Utility Apollo Key、内置 Utility System/User Prompt、按模式选择 Prompt、规则快照按模式区分；提交 `0e06dfeaf` | `whatsapp-crm-api` | 待回归 |

## 未解决阻塞与待支持事项

- 阻塞发生时间：待填写
- 最近更新时间：待填写
- 阻塞类型：缺少权限 / 登录问题 / 环境或服务异常 / 测试数据或依赖 / 其他
- 阻塞项（含登录、权限或环境阻塞）：待填写
- 影响用例：待填写
- 已尝试步骤与等待时长：待填写
- 需要用户或外部支持：待填写

## 清理、风险与最终结论

- 测试数据清理时间：待填写
- 配置/任务状态恢复时间：待填写
- 最终结论时间：待填写
- 测试数据清理：待填写
- 配置/任务状态恢复：待填写
- 剩余风险：4 个 Utility Key 当前未在测试环境 Apollo 配置，将走内置 Prompt；如需运营可调，需要单独配置并验证热更新；Header 图片文字质量受图片模型渲染影响，需通过 Prompt 或后处理保障
- 最终结论（与整体总结一致）：部分通过
- 聊天交付摘要（必须包含通过、不通过、待确认、未判定、跳过、未执行和缺少权限项）：部署成功；6 项用例通过 4、不通过 1、待确认 1、未判定 0；无缺少权限、阻塞、跳过或未执行项
