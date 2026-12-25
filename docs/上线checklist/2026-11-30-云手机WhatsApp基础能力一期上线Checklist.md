# 云手机 WhatsApp 基础能力一期上线 Checklist

> 首次写入工具：Codex
> 最近写入工具：Codex
> 日期：2026-11-30
> 参考分支：`feature/zlc/20261130-cloud-phone`
> 影响范围：新增 `whatsapp-crm-cloudphone` 模块、云机账号能力、消息任务、入站补偿、MQ 事件及两套 Job 入口。

## 版本记录

| 版本 | 日期 | 修改人 | 修改摘要 |
|---|---|---|---|
| v1.0 | 2026-12-01 | Codex | 补充 `cloudphone.clients` Map 配置结构及 Basic Auth 示例 |
| v1.1 | 2026-12-01 | Codex | 统一 CloudPhone 事件 Topic 为历史 `rocketmq.consumer.*` 配置结构 |

## 1. 数据与中间件变更

### 1.1 数据库变更与数据影响

| 表名 | 关键字段 | 读取／写入 | 结构变更 | 业务用途及逻辑变化 |
|---|---|---|---|---|
| `cp_instance` | `provider_key,pad_code,health,allocation,owner_operation_id,lease_epoch,lease_until,proxy_id` | 读写 | 新增表 | 云机资源池、固定代理和设备独占租约 |
| `cp_account` | `phone,instance_id,registration_status,business_status,wa_status,extra` | 读写 | 新增表 | WhatsApp 手机号、云机绑定和三维状态 |
| `cp_proxy` | `host,port,credential_ref,capacity,enabled` | 读写 | 新增表 | 运维预置代理及容量 |
| `cp_operation` | `phone,instance_id,type_code,operation_state,session_key,active_key,next_run_at,extra` | 读写 | 新增表 | 注册、登录、发送、联系人、补采和恢复任务 |
| `cp_operation_log` | `operation_id,action_code,before_status,after_status,reason_code` | 写／读 | 新增表 | 操作和状态变更审计 |
| `cp_device_call_log` | `operation_id,api_name,provider_task_id,call_state` | 写／读 | 新增表 | 每次 VMOS 调用的排查证据 |
| `cp_message` | `previous_message_id,conversation_seq,chain_state,bubble_time_text,delivery_status` | 读写 | 新增表 | 收发消息、顺序链和回执 |
| `cp_contact` | `phone,snapshot_no,row_no,contact_phone,contact_name` | 读写 | 新增表 | WhatsApp 联系人快照 |
| `cp_message_outbox` | `message_id,message_version,event_type,publish_state` | 读写 | 新增表 | MQ 可靠投递 |
| `cp_conversation_checkpoint` | `phone,peer_phone,checkpoint_json` | 读写 | 新增表 | 每会话补偿检查点 |

**执行环境与时机：** 测试、预发、生产均须先于应用发布执行；不得在 Job 启停前遗漏。

**SQL 脚本：** `/Users/opay-20260271/code-temp/whatsapp_crm/doc/sql/2026-12-01-cloudphone-v1.sql`

**初始化／迁移：** 初期为新增空表，无历史迁移；DDL 使用 `CREATE TABLE IF NOT EXISTS`，但生产执行前仍须由 DBA 审核字符集、索引及容量。

### 1.2 Redis

无新增 Redis Key 或结构调整。

### 1.3 RocketMQ

| Topic／Tag | 中文用途 | 变更类型 | 生产服务／Producer Group | 消费服务／Consumer Group | 消息及消费逻辑变化 |
|---|---|---|---|---|---|
| `whatsapp_crm_cloudphone_message_events` | 收到消息、出站发送状态变化、账号状态变化 | 新增 | `whatsapp-crm-api`／复用 `rocketmq.producer.group` | Maria／`maria_cloudphone_message_event_consumer`；CRM 后续内部消费时另建独立 Group | CRM 从 `cp_message_outbox` 投递；上游按 `eventId` 去重，发送状态按 `messageVersion` 防旧事件覆盖，账号状态以账号查询为最终快照 |

**上线操作：** 创建 Topic、Producer Group 和上游 Consumer Group；确认生产服务具备发送权限、上游具备订阅权限；Topic 名必须与 Apollo `rocketmq.consumer.cloudphoneMessageEvent.topic` 一致。

## 2. Apollo 配置

**Namespace：`application`（实际 namespace 按部署确认）**

| Key | 中文说明 | 变更类型 | 默认值 | 生产环境配置值 |
|---|---|---|---|---|
| `cloudphone.provider.base-url` | VMOS OpenAPI 地址 | 新增 | `https://api.vmoscloud.com` | 待确认 |
| `cloudphone.provider.sdk-base-url` | H5 SDK 区域域名 | 新增 | `https://openapi-hk.armcloud.net` | 按实例区域配置 |
| `cloudphone.provider.access-key` | VMOS Access Key | 新增 | 空 | 必须配置，禁止提交到 Git |
| `cloudphone.provider.secret-key` | VMOS Secret Key | 新增 | 空 | 必须配置，禁止提交到 Git |
| `cloudphone.clients.<clientId>` | Basic 调用方 `clientId -> clientSecret` 映射；每个上游配置一个独立条目 | 新增 | 空 | 按上游服务创建，禁止使用测试凭证 |
| `cloudphone.send-verify.interval-millis` | 发送后轮询间隔 | 新增 | `3000` | 待联调确认 |
| `cloudphone.send-verify.max-times` | 发送后最大轮询次数 | 新增 | `5` | 待联调确认 |
| `cloudphone.send-verify.deadline-millis` | 发送后轮询总时限 | 新增 | `20000` | 待联调确认 |
| `cloudphone.compensation.max-chats-per-run` | 单轮补偿最大会话数 | 新增 | `5` | 待容量确认 |
| `cloudphone.compensation.max-messages-per-run` | 单轮补偿最大消息数 | 新增 | `100` | 待容量确认 |
| `cloudphone.compensation.max-pages-per-chat` | 单会话最大 dump／滑动页数 | 新增 | `3` | 待真机确认 |
| `cloudphone.compensation.max-duration-millis` | 单轮补偿最大占用时长 | 新增 | `20000` | 待真机确认 |
| `cloudphone.compensation.checkpoint-tail-size` | 检查点保留消息数 | 新增 | `10` | 待确认 |
| `cloudphone.account.default-profile` | 默认执行方案 | 新增 | `ADB_UI_FIRST` | 按账号策略设置 |
| `cloudphone.account.version` | 方案版本 | 新增 | `v1` | 固定并纳入发布记录 |
| `cloudphone.remote.session-millis` | H5 会话最长时间 | 新增 | `1800000` | 待确认 |
| `cloudphone.document.storage-prefix` | 云手机 PDF 私有 OBS 前缀 | 新增 | `cloudphone/outbound` | 与素材、模板和入站附件路径隔离 |
| `cloudphone.document.max-bytes` | 单个 PDF 最大字节数 | 新增 | `20971520` | 按 WhatsApp／VMOS 实测确认 |
| `cloudphone.document.retention-millis` | PDF 私有对象保留期 | 新增 | `604800000` | 按存储生命周期确认 |
| `cloudphone.post-operation.max-chats-per-run` | 操作后补查最大会话数 | 新增 | `2` | 待容量确认 |
| `cloudphone.post-operation.max-messages-per-run` | 操作后补查最大消息数 | 新增 | `20` | 待容量确认 |
| `cloudphone.post-operation.max-pages-per-chat` | 单会话最大屏幕页数 | 新增 | `2` | 待真机确认 |
| `cloudphone.post-operation.max-duration-millis` | 单次操作后补查最大时长 | 新增 | `5000` | 待真机确认 |
| `cloudphone.post-operation.list-back-attempts` | 返回聊天列表最大重试次数 | 新增 | `4` | 待真机确认 |
| `cloudphone.post-operation.list-settle-millis` | 每次返回操作等待时间 | 新增 | `300` | 待真机确认 |

**Namespace：`rocketmq.yml`**

| Key | 中文说明 | 变更类型 | 默认值 | 生产环境配置值 |
|---|---|---|---|---|
| `rocketmq.consumer.cloudphoneMessageEvent.enabled` | 是否启用 CRM 内部消费者；当前只生产消息，设为 `false` | 新增 | `false` | `false`；后续 CRM 增加内部消费时再启用 |
| `rocketmq.consumer.cloudphoneMessageEvent.topic` | CloudPhone 消息事件 Topic；生产端和未来 CRM 消费端共用 | 新增 | `whatsapp_crm_cloudphone_message_events` | 与 RocketMQ Topic 完全一致 |
| `rocketmq.consumer.cloudphoneMessageEvent.consumerName` | 未来 CRM 内部 Consumer Group；必须与 Maria Consumer Group 区分 | 新增 | `whatsapp_crm_cloudphone_message_event_consumer` | 启用 CRM 内部消费者时写入实际 Group |

**RocketMQ 配置结构：**

```properties
# 复用现有 Producer Group
rocketmq.producer.group=<existing-producer-group>

# CloudPhone 消息事件
rocketmq.consumer.cloudphoneMessageEvent.enabled=false
rocketmq.consumer.cloudphoneMessageEvent.topic=whatsapp_crm_cloudphone_message_events
rocketmq.consumer.cloudphoneMessageEvent.consumerName=whatsapp_crm_cloudphone_message_event_consumer
```

Maria 的 Consumer Group 由 Maria 自己配置，不写入 CRM Apollo。后续 CRM 增加自身消费逻辑时，使用独立的 `whatsapp_crm_cloudphone_message_event_consumer`，与 Maria Group 各自接收一份完整消息。

**`cloudphone.clients` 结构示例：**

Apollo Properties 格式：

```properties
# Map key 为上游 clientId，value 为该上游独立生成的 clientSecret
cloudphone.clients.maria=<maria-client-secret>
cloudphone.clients.<other-upstream>=<other-upstream-client-secret>
```

Apollo YAML 格式：

```yaml
cloudphone:
  clients:
    maria: "<maria-client-secret>"
    <other-upstream>: "<other-upstream-client-secret>"
```

**配置说明：** 代码通过 `Map<String, String> clients` 接收该配置，鉴权时按 Basic Auth 中的 `clientId` 查询对应 Secret。不能只配置 `cloudphone.clients` 本身，必须配置 `cloudphone.clients.<clientId>` 条目；Map 为空或 clientId 未配置时，上游请求会返回 `401 UNAUTHENTICATED`。

Maria 请求头中的 Basic 值按以下规则生成：

```text
Authorization: Basic Base64("maria:<maria-client-secret>")
```

示例：

```bash
printf '%s' 'maria:<maria-client-secret>' | base64
```

生成结果用于：

```http
Authorization: Basic <base64-result>
```

真实 Secret 仅保存在 Apollo 和上游密钥配置中，不写入本文档或代码仓库。

## 3. XXL-Job

| 执行器 | Job Handler | 中文说明 | 本次操作 | Cron | 参数 | 初始状态及启用时机 |
|---|---|---|---|---|---|---|
| 两套 Job 执行器 | `CloudPhoneInventoryJob` | 同步 VMOS 实例库存 | 新增 | 建议每 5 分钟，待确认 | 无 | 先停用；DDL、VMOS 密钥和实例权限确认后启用 |
| 两套 Job 执行器 | `CloudPhoneDispatchJob` | 领取发送/核验等持久化任务 | 新增 | 建议每 5 秒，待确认 | 批量限制由代码固定 20 | 先停用；VMOS 真机流程验收后启用 |
| 两套 Job 执行器 | `CloudPhoneInboundJob` | 按账号执行有界入站补偿 | 新增 | 建议每 1 分钟，待确认 | 单轮最多 5 个账号 | 先停用；通知和整屏读取验收后启用 |
| 两套 Job 执行器 | `CloudPhoneOutboxPublishJob` | 发布 RocketMQ 消息 | 新增 | 建议每 10 秒，待确认 | 无 | Topic 和 Producer 权限确认后启用 |
| 两套 Job 执行器 | `CloudPhoneAccountStatusJob` | 生成账号状态核验任务 | 新增 | 建议每 5–10 分钟，待确认 | 单轮最多 20 个账号 | 先停用；账号状态页识别和 H5 投屏互斥验收后启用 |

**首次执行／历史回补：** 首次库存同步只新增或更新实例，不自动创建账号；入站首次补偿只建立基线，不回放历史。两套 Job 只能启用其中一套，避免重复调度。

## 4. 服务发布顺序与关键观测

| 步骤 | 具体操作 | 完成判据 |
|---|---|---|
| 1 | DBA 审核并执行 `doc/sql/2026-12-01-cloudphone-v1.sql` | 10 张 `cp_*` 表存在，索引和唯一键正确 |
| 2 | 配置 VMOS Access Key、Secret Key、RocketMQ Topic、Basic clients 和 Apollo 参数 | 配置中心无明文密钥，命名和值完整 |
| 3 | 创建 RocketMQ Topic 和 Group | 生产端、上游消费端均能看到权限 |
| 4 | 发布 API、Job、Job2 服务 | 服务启动，无 Mapper 扫描和 Bean 冲突 |
| 5 | 先启用 `CloudPhoneInventoryJob` | 实例池出现真实云机，重复执行不重复建档 |
| 6 | 验证 Basic 鉴权、账号列表和 Monitor 查询 | 无凭证返回 401，有凭证可读取授权资源 |
| 7 | 启用 `CloudPhoneDispatchJob`，用测试账号低频发送 | 产生 operationId/messageId，云机任务和消息气泡均可查询 |
| 8 | 启用 `CloudPhoneInboundJob`，构造通知缺失和聊天页打开场景 | 会话检查点、新消息、`previous_message_id`、MQ 事件均可核对 |
| 9 | 启用 `CloudPhoneOutboxPublishJob` | 消息入库后上游收到事件，重投可按 eventId 去重 |
| 10 | 启用 `CloudPhoneAccountStatusJob` | 定时生成 `REFRESH_ACCOUNT` 状态核验任务，限制/封禁状态可写入并产生 `ACCOUNT_STATUS_CHANGED` |
| 11 | 发布 `indonesia-whatapp-crm-monitor` 前端 | 左侧出现“云手机管理”，可访问 `/cloud-phone/index` |
| 12 | 验证 Monitor 调试接口可访问 | `/dev/api/cloudphone/*` 路由已发布，页面请求不再经过 `/admin/api/*` SSO Filter，能够直接到达 CRM API |
| 13 | 验证 Monitor 页面功能 | 实例池、代理、任务排查、调用明细、审计、账号状态、H5 远程登录和实例恢复可正常请求 |

**上线关键观测日志：**

| 观测时机 | 服务／Job | 日志关键字 | 正常表现 | 异常信号及处理 |
|---|---|---|---|---|
| 库存同步 | `CloudPhoneInventoryJob` | `CloudPhone inventory sync` | `count` 与 VMOS 实例数一致 | 连续失败时停用 Job，检查 VMOS 签名和权限 |
| 发送调度 | `CloudPhoneDispatchJob` | `CloudPhone dispatch` | 任务进入 RUNNING/WAITING_PROVIDER/SUCCEEDED | `RESULT_UNCERTAIN`、`NEEDS_REVIEW` 增多时停止发送 |
| 入站补偿 | `CloudPhoneInboundJob` | `CloudPhone inbound compensation` | 新消息按检查点写入，无重复 | 出现 `GAP_RECORDED` 时保留证据并降低并发 |
| MQ 发布 | `CloudPhoneOutboxPublishJob` | `CloudPhone outbox publish` | Outbox PENDING→PUBLISHED | 连续 RETRY 时检查 Topic、ACL、Producer Group |
| 账号状态核验 | `CloudPhoneAccountStatusJob` | `CloudPhone account status refresh scheduling` | 定时生成状态核验任务，状态变化写审计和 MQ | 大量 `ACCOUNT_STATUS_UNKNOWN` 时核对 WhatsApp 版本和页面文案 |

## 5. 回滚方案

**触发条件：** VMOS 实例身份异常、发送结果持续 UNKNOWN、入站重复/大量缺口、RocketMQ 投递阻塞、业务账号被错绑或误封时启用。

1. 立即停用 `CloudPhoneDispatchJob`、`CloudPhoneInboundJob`、`CloudPhoneOutboxPublishJob`、`CloudPhoneAccountStatusJob`，停止新增设备操作、新消息分发和账号状态核验。
2. 将 `cloudphone.send-verify.max-times` 与补偿预算维持现有安全值，禁止通过调大预算强行跑完积压。
3. 回退 API／Job 服务版本，恢复前一版 Apollo 配置；不得删除已写入的消息、任务、审计和检查点。
4. 对于已进入 `WAITING_PROVIDER`、`WAITING_RECONCILE`、`NEEDS_REVIEW` 的任务，保持实例隔离，先查询原 VMOS taskId 和原消息，禁止直接重发。
5. 核对 `cp_account`、`cp_instance`、`cp_message`、`cp_message_outbox` 的账号绑定、链顺序和事件状态后，再恢复 Job。
6. 新增表默认保留，不支持直接 DROP；如需清理，单独提交数据清理审批。

## 6. 用户必须执行的联调前置项

- 提供测试与生产 VMOS Access Key、Secret Key、区域和实例权限。
- 提供至少 2 台已授权测试云机、WhatsApp 测试号和可联系测试联系人。
- 确认目标 WhatsApp 版本、Android 镜像、界面语言和 H5 SDK 版本。
- 在真实云机验证：通知缺失、聊天窗口一直打开、同一分钟四条消息、H5 结束补采、媒体文件映射。
- 创建并授权 `whatsapp_crm_cloudphone_message_events` 及对应 Producer/Consumer Group。
- 为上游创建 Basic `clientId/clientSecret`，配置到 `cloudphone.clients`。
- 由 DBA 执行 DDL，并确认 10 张表、索引和字符集。
- 准备 OBS 私有文档路径 `cloudphone/outbound`，确认与素材、模板、入站附件路径隔离，并配置专用读写权限、生命周期和安全扫描策略。
- 在 Monitor 前端部署环境配置 `VUE_APP_BASE_API` 指向包含云手机接口的 CRM API 服务。
- 确认 Monitor 页面路由 `/cloud-phone/index` 和接口前缀 `/dev/api/cloudphone/*` 已加入网关白名单；`/dev/api` 不注册管理员 SSO Filter 和 admin 拦截器。
- 确认 `/dev/api/cloudphone/*` 仅用于内部调试，不向公网或普通业务调用方开放；普通上游仍只能使用 `/cloudphone/*` Basic Auth 接口。
- 与 VMOS 确认 `uploadFile` multipart 请求的 V2 签名方式和调用权限。
- 准备测试 PDF，覆盖中文名、长文件名、同名文件、含空格文件名及大小边界。
- 确认 `uploadFileV3`、`fileTaskDetail` 的接口权限、文件保留期和云机 `/Download/` 目录可写。
- 确认目标 WhatsApp 版本支持的文件大小上限和文档选择器可读取云机 Download 目录。
- 配置 `cloudphone.document.storage-prefix`、`max-bytes`、`retention-millis`；确认 API 与两套 Job 使用同一 `PrivateDocumentStorage` 实现和 OBS 配置。
- 确认 API 层负责私有存储落盘，应用 Service 只接收 `StoredDocument.storageKey` 引用；如外部项目直连 Service，验证其自定义 `PrivateDocumentStorage` Bean 能按同一 key 打开和删除文件。
- 配置 `cloudphone.post-operation.max-chats-per-run`、`max-messages-per-run`、`max-pages-per-chat`、`max-duration-millis`、`list-back-attempts`、`list-settle-millis`；确认发送、登录完成和资料刷新后都会执行补查并确认回到 WhatsApp 聊天列表。
- 真机验证聊天页、附件选择器、联系人页和资料页操作后均能稳定返回聊天列表；无法识别列表时必须记录 `LIST_STATE_UNCONFIRMED`，不能按成功结束。
- 验证发送成功、VMOS 命令失败、点击结果未知三种场景都会在释放租约前补查目标会话；命令失败场景不查询发送状态、不重发，但仍完成补查和列表校验。
- 在两套 Job 调度中心新增 `CloudPhoneAccountStatusJob`，建议 5–10 分钟执行一次；确认状态核验任务不会与发送、补查、H5 投屏并发生成冲突。
- 使用测试账号分别验证 `SEND_RESTRICTED`、`TEMP_BANNED`、`BANNED`、`LOGGED_OUT` 和 `ACCOUNT_MISMATCH` 页面识别，核对 `cp_account.wa_status`、`extra.accountStatus`、`extra.restriction`、操作审计和 `ACCOUNT_STATUS_CHANGED` MQ。
- 验证发送、PDF 和添加联系人在限制状态下于 API 受理前返回 `WA_SEND_RESTRICTED`/`WA_TEMP_BANNED`/`WA_ACCOUNT_BANNED`，且 Job 执行前二次门禁仍能阻断。
- Monitor 部署包必须包含 `public/vendor/armcloud-rtc-1.7.0/index.es.js`；验证 H5 远程页可加载 SDK、打开实例画面、完成登录、调用 complete 核验，并在离开页面时调用 `clearStsToken` 和 `dissolveRoom`。
- 为 PDF 增加病毒扫描、真实文件类型校验和上传文件名清理。
- 上游消费 `MESSAGE_RECEIVED` 时按轻量信号处理：只读取 `phone`、`peerPhone`，收到后调用 `GET /cloudphone/messages` 拉取消息，不得期待 MQ 内包含 messageId、正文、媒体或消息链字段。
- 上游按拉取结果自行去重；补偿任务可能修复 `previousMessageId` 和 `conversationSeq`，MQ 不作为消息详情或最终顺序的事实来源。
- 真机验证同名 PDF 连续发送不会选择旧文件，文档气泡状态和 `previous_message_id` 正确。

## 7. 自测与观测步骤

### 7.1 `cp_message_outbox` 的作用

`cp_message_outbox` 是 CRM 的**可靠消息 Outbox 表**，不是消息正文表，也不是聊天会话表。它用于把“业务状态已经落库、但还需要可靠发送到 RocketMQ”的事件先持久化，避免数据库更新成功但 MQ 发送失败、进程重启后事件丢失。

当前事件包括：

| `event_type` | 来源 | `message_id` | 用途 |
|---|---|---|---|
| `MESSAGE_RECEIVED` | 入站补偿 | 本次新消息 ID | 轻量通知上游“该账号与该号码有新消息可拉取” |
| `OUTBOUND_STATUS_CHANGED` | 发送调度 | 出站消息 ID | 通知发送状态变化 |
| `ACCOUNT_STATUS_CHANGED` | 账号状态核验 | 固定 `0` | 通知账号登录、限制、临时封禁、永久封禁等变化 |

`cp_message_outbox` 的关键字段：

| 字段 | 中文说明 |
|---|---|
| `message_id` | 关联消息 ID；账号状态事件为 `0` |
| `message_version` | 事件对应版本，当前账号状态事件固定为 `1` |
| `event_type` | 事件类型 |
| `event_key` | 稳定业务事件键，唯一索引防止同一事件重复写入 |
| `payload` | 已固定的事件 JSON |
| `publish_state` | `PENDING` 待发布、`CLAIMED` 已被发布 Job 领取、`RETRY` 等待重试、`PUBLISHED` 发布成功；`REVIEW` 为预留状态 |
| `attempt_count` | 已尝试发布次数 |
| `claim_token` | 本次发布者的领取凭证，用于避免多个 Job 实例同时发布同一行 |
| `claim_until` | 领取到期时间；超过该时间仍为 `CLAIMED` 时需要重点排查 |
| `next_run_at` | 下次允许发布的时间，`RETRY` 按退避时间更新 |
| `published_at` | Broker 确认 `SEND_OK` 的时间 |

正常生命周期：

```text
业务写入消息/状态
→ 写入 cp_message_outbox（PENDING）
→ CloudPhoneOutboxPublishJob 领取为 CLAIMED
→ RocketMQ syncSend 返回 SEND_OK
→ 更新为 PUBLISHED，写入 published_at
```

失败时：

```text
CLAIMED
→ RocketMQ 发送失败或未确认 SEND_OK
→ RETRY
→ attempt_count + 1
→ next_run_at 按退避时间后移
→ 下一轮 Job 重新发布
```

### 7.2 自测前准备

1. 在测试环境执行 `doc/sql/2026-12-01-cloudphone-v1.sql`。
2. 确认 `whatsapp_crm_cloudphone_message_events` Topic、Producer Group 和测试 Consumer Group 已创建并授权。
3. 配置 `cloudphone.provider.*`、`cloudphone.clients` 和文档中的新增 `application` 参数，并在 `rocketmq.yml` 配置 `rocketmq.consumer.cloudphoneMessageEvent.*`。
4. 准备至少 1 个已登录测试账号、1 个可联系测试号码、1 台在线云机。
5. 暂时停用所有云手机 Job，完成基础配置后再逐项启用。
6. 所有测试消息使用带明显标记的文本，例如 `SELFTEST-<时间戳>`，便于在表和日志中检索。

### 7.3 自测用例总览

| 编号 | 场景 | 主要操作 | 主要观测 |
|---|---|---|---|
| T01 | Basic 鉴权 | 调用 `/cloudphone/accounts` | 无凭证 401，有正确凭证 200 |
| T02 | Monitor 调试接口 | 访问 `/dev/api/cloudphone/accounts` | 路由可达，不返回 SSO 302 或 404 |
| T03 | 实例同步 | 执行 `CloudPhoneInventoryJob` | `cp_instance` 新增/更新 |
| T04 | 注册/登录 H5 | 注册或登录接口 + H5 complete | `cp_account`、`cp_operation`、审计 |
| T05 | 发送文本 | 提交发送并执行 Dispatch Job | `cp_operation`、`cp_message`、Outbox |
| T06 | 发送 PDF | multipart 上传 PDF | `media`、OBS、`cp_message`、Outbox |
| T07 | 添加联系人 | 提交添加联系人任务 | `cp_operation`、`cp_operation_log` |
| T08 | 入站消息 | 对方发消息并执行补偿 | `cp_message`、checkpoint、`MESSAGE_RECEIVED` |
| T09 | 账号限制/封禁 | 触发或模拟限制页 | `cp_account.wa_status`、`extra`、状态审计、MQ |
| T10 | 回到列表与操作后补查 | 发送成功后观察 `extra` | `whatsappListState`、`postReconcileState` |
| T11 | Monitor H5 远程 | 打开账号远程页并完成/断开 | `cp_operation`、token 回收、`dissolveRoom` |
| T12 | Outbox 重试 | 暂停 Broker 或 Consumer | `RETRY`、`attempt_count`、`next_run_at` |

### 7.4 分场景操作与观测

#### 7.4.1 T01 Basic 鉴权

操作：

```http
GET /cloudphone/accounts?page=1&size=20
Authorization: Basic base64(clientId:clientSecret)
```

观测：

- 不带 Authorization：应为 401，响应含 `UNAUTHENTICATED`。
- 错误 clientId/secret：应为 401。
- 正确凭证：应为 200。
- 日志应能根据 `traceId` 查到请求链路。

#### 7.4.2 T02 Monitor 鉴权

操作：

1. 通过 Monitor 本地或测试页面访问 `/dev/api/cloudphone/accounts`。
2. 确认请求直接到达 CRM API，不出现 SSO 登录重定向。
3. 确认网关仅允许受控环境访问 `/dev/api/cloudphone/*`。

观测：

- 未登录：SSO 重定向或 401。
- 非白名单：403。
- 白名单：200。

SQL：

```sql
SELECT id, phone, wa_status, business_status, wa_observed_at
FROM cp_account
ORDER BY id DESC
LIMIT 20;
```

#### 7.4.3 T03 实例库存同步

操作：

执行 `CloudPhoneInventoryJob`，参数可传测试标记。

观测 SQL：

```sql
SELECT id, provider_key, pad_code, health, version_check, allocation,
       proxy_status, owner_mode, lease_until, checked_at, update_time
FROM cp_instance
ORDER BY id DESC
LIMIT 50;
```

正常判据：

- 新实例首次出现并写入 `cp_instance`。
- 重复执行不产生重复 `provider_key + pad_code`。
- `health`、`version_check`、`checked_at` 更新。
- 日志出现：
  - `CloudPhone inventory sync started`
  - `CloudPhone inventory sync completed`

#### 7.4.4 T04 注册/登录 H5 与身份核验

操作：

1. 调用注册或登录接口获取 `RemoteAccess`。
2. 让用户在 H5 云机完成注册/登录。
3. 调用 complete 接口。
4. 执行 `CloudPhoneDispatchJob`。
5. 在 Monitor 任务排查页查看任务。

观测 SQL：

```sql
SELECT phone, instance_id, registration_status, business_status, wa_status,
       wa_observed_at, nickname, profile_observed_at, extra, update_time
FROM cp_account
WHERE phone = '+12025550123';

SELECT id, type_code, operation_state, stage_code, error_code,
       next_run_at, extra, update_time
FROM cp_operation
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 30;
```

正常判据：

- `cp_account.instance_id` 固定到目标实例。
- 完成核验后 `wa_status=LOGGED_IN`。
- 号码不一致时 `wa_status=ACCOUNT_MISMATCH`，并阻断后续发送。
- `cp_operation` 从 `RUNNING/WAITING_PROVIDER` 转为 `SUCCEEDED` 或明确的 `NEEDS_REVIEW`。
- `cp_operation_log` 可看到注册/登录/核验事件。

#### 7.4.5 T05 文本消息发送与状态查询

操作：

1. 调用 `POST /cloudphone/messages/send`。
2. 检查 API 返回的 `operationId`、`messageId`。
3. 执行 `CloudPhoneDispatchJob`。
4. 调用 `GET /cloudphone/operations/{operationId}` 和 `GET /cloudphone/messages?phone=...&messageId=...`。

观测 SQL：

```sql
SELECT id, type_code, operation_state, stage_code, error_code,
       extra, update_time
FROM cp_operation
WHERE id = 123456;

SELECT id, phone, peer_phone, direction, message_type, body_text,
       delivery_status, last_confirmed_at, message_version,
       previous_message_id, conversation_seq, chain_state, update_time
FROM cp_message
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 30;
```

正常判据：

- API 受理后先写 `cp_operation` 和 `cp_message`。
- `cp_message.direction=OUTBOUND`，`message_type=TEXT`。
- Dispatch Job 后 `delivery_status` 从 `QUEUED` 更新为 `SENT`、`DELIVERED`、`READ` 或失败/待核验状态。
- `cp_message.extra` 中能看到 `postReconcileState`、`whatsappListState`。
- 无法确认聊天列表时任务为 `NEEDS_REVIEW`，错误码 `LIST_STATE_UNCONFIRMED`。

日志关键字：

- `CloudPhone dispatch started`
- `CloudPhone dispatch completed`
- `CloudPhone operation needs review`
- `CloudPhone conversation list state was not confirmed`

#### 7.4.6 T06 PDF 消息发送

操作：

```http
POST /cloudphone/messages/send-document
Content-Type: multipart/form-data
```

字段：`phone`、`recipient`、`caption?`、`file`。

观测 SQL：

```sql
SELECT id, phone, peer_phone, direction, message_type, caption_text,
       delivery_status, media, extra, update_time
FROM cp_message
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 20;
```

重点检查 `media` JSON：

- `storageType=OBS_PRIVATE`
- `storageKey` 不为空
- `deviceFileName`
- `size`
- `sha256`
- `md5`
- `mediaStatus`
- `storageCleanupState`

正常判据：

- API 层完成 PDF 类型、文件头和大小校验。
- Service 中不出现 `MultipartFile` 或本地绝对路径。
- VMOS `uploadFile` → `uploadFileV3` → `fileTaskDetail` 完成。
- 发送核验后 `delivery_status` 有可靠结果。
- OBS 对象确认后 `storageCleanupState=DELETED`；失败则为 `PENDING`，等待保留期策略。

日志关键字：

- `CloudPhone send-document entry`
- `CloudPhone document storage failed`
- `CloudPhone document cleanup deferred`

#### 7.4.7 T07 添加联系人

操作：

1. 调用 `POST /cloudphone/contacts/add`。
2. 执行 `CloudPhoneDispatchJob`。
3. 查询任务与审计。

观测 SQL：

```sql
SELECT id, type_code, operation_state, stage_code, error_code, extra, update_time
FROM cp_operation
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 20;

SELECT operation_id, phone, action_code, before_status, after_status,
       reason_code, detail, create_time
FROM cp_operation_log
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 30;
```

正常判据：

- 结果区分 `ALREADY_VISIBLE`、`SAVED_CONFIRMED`、`SAVE_UNCONFIRMED`。
- 超时或页面未确认时不能直接重复添加。
- 记录 WhatsApp 内可见性证据。

#### 7.4.8 T08 入站消息与补偿

操作：

1. 对方账号向测试 WhatsApp 账号发送带标记消息。
2. 触发通知或等待 `CloudPhoneInboundJob`。
3. 在消息查询接口按 `phone + peerPhone` 查询。

观测 SQL：

```sql
SELECT phone, peer_phone, checkpoint_json, update_time
FROM cp_conversation_checkpoint
WHERE phone = '+12025550123'
  AND peer_phone = '+12025550124';

SELECT id, phone, peer_phone, direction, message_type, body_text,
       bubble_time_text, previous_message_id, conversation_seq,
       chain_state, captured_at, update_time
FROM cp_message
WHERE phone = '+12025550123'
  AND peer_phone = '+12025550124'
ORDER BY conversation_seq ASC, id ASC
LIMIT 100;
```

正常判据：

- 首次补偿只建立检查点，不回放历史。
- 后续新增消息只插入一次。
- 同一分钟多条消息按页面顺序形成链。
- 通知摘要不能冒充完整消息正文。
- 入站 MQ 只产生轻量信号：

```sql
SELECT id, event_type, publish_state, payload, create_time
FROM cp_message_outbox
WHERE event_type = 'MESSAGE_RECEIVED'
ORDER BY id DESC
LIMIT 20;
```

#### 7.4.9 T09 账号限制、临时封禁、永久封禁

操作：

1. 使用测试账号进入相应 WhatsApp 限制页。
2. 在 Monitor 点击“刷新状态”或执行 `CloudPhoneAccountStatusJob`。
3. 查询账号、审计和 MQ。

观测 SQL：

```sql
SELECT phone, wa_status, wa_observed_at, extra, update_time
FROM cp_account
WHERE phone = '+12025550123';

SELECT operation_id, phone, action_code, before_status, after_status,
       reason_code, detail, create_time
FROM cp_operation_log
WHERE phone = '+12025550123'
  AND action_code = 'WA_STATUS_CHANGED'
ORDER BY id DESC
LIMIT 20;

SELECT id, event_type, event_key, publish_state, attempt_count,
       next_run_at, published_at, payload
FROM cp_message_outbox
WHERE event_type = 'ACCOUNT_STATUS_CHANGED'
ORDER BY id DESC
LIMIT 20;
```

正常判据：

- `wa_status` 写入 `SEND_RESTRICTED`、`TEMP_BANNED` 或 `BANNED`。
- `extra.accountStatus` 包含原因、证据、观测时间。
- 有倒计时时 `extra.restriction.until` 和 `timeSource` 写入。
- 发送、PDF、添加联系人 API 在受理前返回对应阻断码。
- Job 执行前二次检查仍能阻断。
- 状态变化产生 `ACCOUNT_STATUS_CHANGED`，且 `message_id=0`。

#### 7.4.10 T10 回到列表与操作后补查

观测 SQL：

```sql
SELECT id, operation_state, stage_code, error_code, extra, update_time
FROM cp_operation
WHERE type_code IN ('SEND_TEXT', 'SEND_DOCUMENT', 'ADD_CONTACT')
ORDER BY id DESC
LIMIT 30;
```

重点观察 `extra`：

- `preOperationReconcileState`
- `preOperationReconcileNewMessages`
- `postReconcileState`
- `postReconcileNewMessages`
- `whatsappListState`
- `whatsappUiGuardAt`

正常判据：

- 发送前有检查点。
- 发送后执行目标会话补查。
- `whatsappListState=CONFIRMED`。
- 列表无法确认时任务不能标记成功。

#### 7.4.11 T11 Monitor H5 远程排查

操作：

1. 在 Monitor 账号状态页点击“远程登录”。
2. 确认 H5 首帧出现。
3. 人工操作 WhatsApp。
4. 点击“完成登录并核验”。
5. 离开页面，确认自动断开。

观测 SQL：

```sql
SELECT id, phone, type_code, operation_state, stage_code, session_key,
       caller_key, operator_key, trace_id, extra, update_time
FROM cp_operation
WHERE type_code = 'MONITOR_REMOTE_LOGIN'
ORDER BY id DESC
LIMIT 20;
```

正常判据：

- 返回 `sessionId`、`instanceId`、`operationId` 和 `sdkConfig`。
- 首帧出现后可以点击、滑动、输入。
- 完成按钮生成 `COMPLETE_LOGIN` 核验任务。
- 断开时调用 `clearStsToken` 和 `dissolveRoom`。
- 操作人来自 SSO 用户，而不是固定 `"monitor"`。

#### 7.4.12 T12 Outbox 发布与重试

查询状态汇总：

```sql
SELECT event_type, publish_state, COUNT(*) AS total
FROM cp_message_outbox
GROUP BY event_type, publish_state
ORDER BY event_type, publish_state;
```

查询待发布和异常：

```sql
SELECT id, message_id, event_type, publish_state, attempt_count,
       next_run_at, claim_token, claim_until, published_at, event_key
FROM cp_message_outbox
WHERE publish_state IN ('PENDING', 'RETRY', 'CLAIMED')
ORDER BY id ASC
LIMIT 100;
```

重点关注：

- `PENDING` 长期不下降：Outbox Job 未执行或未查到。
- `RETRY` 增长：Topic、ACL、Producer Group 或 Broker 异常。
- `CLAIMED` 且 `claim_until < 当前时间`：发布进程可能中断，需要人工恢复或补充 stale claim 回收任务。
- `PUBLISHED` 且 `published_at` 有值：成功。
- 同一 `event_key` 不应重复；唯一索引应阻止重复写入。

日志关键字：

- `CloudPhone outbox publish started`
- `CloudPhone outbox publish completed`

MQ 侧观测：

- `MESSAGE_RECEIVED`：消费者调用 `GET /cloudphone/messages` 拉取消息。
- `OUTBOUND_STATUS_CHANGED`：按 `messageId` 和 `messageVersion` 更新状态。
- `ACCOUNT_STATUS_CHANGED`：暂停/恢复账号写操作，并回查账号列表确认最终状态。

### 7.5 常用综合 SQL

查询账号与实例：

```sql
SELECT a.phone, a.instance_id, a.business_status, a.wa_status,
       a.wa_observed_at, i.pad_code, i.health, i.proxy_status,
       i.owner_mode, i.lease_until
FROM cp_account a
LEFT JOIN cp_instance i ON i.id = a.instance_id
WHERE a.phone = '+12025550123';
```

查询最近任务：

```sql
SELECT id, phone, instance_id, type_code, operation_state, stage_code,
       error_code, trace_id, next_run_at, update_time
FROM cp_operation
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 50;
```

查询最近消息：

```sql
SELECT id, phone, peer_phone, direction, message_type, body_text,
       caption_text, delivery_status, previous_message_id,
       conversation_seq, chain_state, update_time
FROM cp_message
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 50;
```

查询最近审计：

```sql
SELECT id, operation_id, phone, instance_id, operator_key, action_code,
       before_status, after_status, reason_code, trace_id, create_time
FROM cp_operation_log
WHERE phone = '+12025550123'
ORDER BY id DESC
LIMIT 50;
```

### 7.6 观测结论模板

每次自测建议记录：

```text
场景：
操作时间：
调用方/操作者：
phone：
recipient/peerPhone：
instanceId/padCode：
operationId：
messageId：
eventId/event_key：
数据库结果：
MQ 状态：
关键日志：
结论：通过 / 失败 / 待复核
```

出现以下情况必须停止继续启用 Job：

- `cp_message_outbox` 大量 `RETRY` 或长期 `PENDING`；
- 存在大量过期 `CLAIMED`；
- `cp_operation` 大量 `NEEDS_REVIEW/RESULT_UNCERTAIN`；
- `cp_account.wa_status` 与 WhatsApp 页面不一致；
- `cp_message` 出现重复入站消息或链路缺口；
- Monitor H5 会话断开后 `dissolveRoom` 未确认。
