# Jeepay 对账模块设计方案（业务锁定版）

> 业务前提已确认：公司内部支付中心，服务充电平台一条业务线；不持牌、不碰资金；普通商户直连（1 个 PID）；只对支付宝 `trade` 账单；只对充值支付与充值退款。
> 本文是后端方案，不含代码、不含前端。取代之前的 `jeepay-alipay-reconciliation-design.md`、`jeepay-recon-backend-design.md`、`jeepay-recon-p1-plan.md`（页面与排期部分作废）。
> 表结构以本文为准，`docs/sql/recon.sql` 需要按附录 A 调整。
> 文中出现的所有字段，中文含义见附录 C；SQL 块内也逐行加了中文注释。

---

## 0. 一句话

每天按商户的支付宝 PID 下载 T-1 的 `trade` 账单，解析成标准化账单行，与支付中心本地的充值支付单、充值退款单做全外连接匹配，产出差异工单；平台只做“发现 + 修自己的记录 + 告知业务线”，资金动作归业务线。

---

## 1. 业务边界

### 1.1 角色

| 角色 | 事实 |
|---|---|
| 支付中心 | 公司内部系统，不持牌、不碰资金，做支付接入 + 对账 |
| 充电平台 | 内部业务线，1 个支付宝 PID，钱进它自己的支付宝账户 |
| 调用关系 | 支付中心用充电平台的 appId + 应用私钥代调支付宝（内部系统授权） |

### 1.2 交易

| 项 | 事实 |
|---|---|
| 业务类型 | 电卡充值（商户订单号前缀 `DK`）、预付费充值（`YY`） |
| 权益付 | 不走支付宝，不在对账范围 |
| 线下充值 | 无 |
| 支付宝账号 | 1 个 PID → 1 个对账账号 → 每天 1 份账单 |
| 交易性质 | 只有充值，没有消费 |

### 1.3 退款

| 项 | 事实 |
|---|---|
| 发起方 | 充电平台调支付中心退款 API，支付中心代调支付宝 |
| 触发方式 | 系统自动退，无人工审核 |
| 次数 | 允许多次部分退款，无次数限制 |
| 起退金额 | 1 元（业务线规则，支付中心不校验） |
| 硬上限 | 累计退款 ≤ 原充值金额（支付中心校验） |
| 业务规则 | 已消费不可退（充电平台保证，支付中心不校验） |
| 路径 | 原路退回原 PID |

### 1.4 对账范围

- **做**：充值支付单、充值退款单
- **不做**：消费对账、余额对账、银行到账、结算、清分、出款
- **数据源**：支付宝 `trade` 账单，T+1
- **平台侧事实**：支付中心订单表

### 1.5 边界（明确不做，以及为什么）

1. **充值成功但余额没加上**：渠道对账发现不了——支付宝那边钱确实到账了、账单是对的。这属于“支付单 vs 余额流水”的内部账务核对。
2. **用户充电扣费错误**：内部账务，不在渠道对账。
3. **权益付**：不产生支付宝交易。
4. **商城等其他业务线**：暂不设计。

---

## 2. 架构分层

```text
调度层（Spring @Scheduled + 批次表驱动）
   │
   ├─ 获取层  BillSource：生产走支付宝 API，测试走本地文件回放
   ├─ 解析层  动态表头 → 标准化 → 汇总交叉校验
   ├─ 匹配层  支付行 / 退款行 / 汇总 / 上限
   ├─ 差异层  工单 + 生命周期 + owner
   ├─ 通知层  每日简报 + P0 即时推送
   └─ 查询层  业务线 API（只读 + 确认/异议）
```

| 层 | 放在哪 | 为什么 |
|---|---|---|
| 获取/解析/匹配（批处理） | `jeepay-payment` 新增 recon 包 | 只有 payment 有渠道配置与支付宝 SDK |
| 实体、Mapper | `jeepay-service` | 与现有分层一致 |
| 查询 API + 人工处理 | `jeepay-manager` | 运营侧应用，直接读 recon 表 |

**为什么批处理不放 MQ**：账单是文件，有下载→解析→匹配的严格阶段依赖，失败要整体重跑。MQ 适合事件驱动，不适合有阶段依赖的批文件。

---

## 3. 数据模型

### 3.1 商户与账号

- `t_mch_info` 增加一列 `pid`（支付宝收款账号）。PID 是商户固有属性，放商户表合理。
- 新增 `recon_account`：`mch_no`、`pid`、`bill_app_id`（用哪个应用的密钥下载账单）、`enabled`、`bill_types`、`last_success_at`。

**为什么还要一张小表**：PID 放商户表，但“用哪个 appId 下载、是否启用对账、最后一次成功时间”是对账运行配置，塞进核心商户表会越来越杂，而且商户模块和支付模块都要改它。

**为什么对账账号是 PID 不是 appId**：支付宝文档明确“指定 APPID 所对应 PID 下所有交易记录”。同一 PID 挂多个 appId，账单只有一份；按 appId 建账号会重复下载、重复计数。

### 3.2 六张对账表

#### 3.2.0 每张表在什么阶段插入、更新

| 表 | 插入时机 | 更新时机 | 删除 |
|---|---|---|---|
| `recon_account` | 后台新增对账账号 | 启停、`last_success_at`、`last_error` | 不删，只停用 |
| `recon_bill_batch` | 阶段 0 建批次 | 阶段 1 抢占；阶段 2～5 每次状态推进；失败/终态 | 不删 |
| `recon_bill_detail` | 阶段 2 解析，每 1,000 行批量插入 | 阶段 3 匹配，回填 `match_state`、`biz_type`、`matched_order_id` | 不删 |
| `recon_order_mark` | 阶段 3 匹配到本地单时 upsert；阶段 6 平台单边写 3 | 阶段 3 重复匹配更新 `last_batch_id`；阶段 6 补匹配修正结果 | 不删 |
| `recon_diff` | 阶段 6 差异，upsert 插入 | 阶段 6 再次出现；阶段 7 复核关闭/重开；人工处理 | 不删，只改状态 |
| `recon_error` | 阶段 6 通知；阶段 7 复核；人工操作 | **不更新，只追加** | 不删 |

> 字段级的写入值（哪个阶段写哪个字段、写成什么）见 4.13。

#### 3.2.1 `recon_account` — 对账账号

| 字段 | 类型 | 中文注释 |
|---|---|---|
| `id` | BIGINT | 主键 |
| `mch_no` | VARCHAR(64) | 平台商户号 |
| `pid` | VARCHAR(32) | 支付宝收款账号（PID） |
| `bill_app_id` | VARCHAR(64) | 下载账单使用的应用 appId |
| `bill_types` | VARCHAR(64) | 需要下载的账单类型，默认 `trade` |
| `enabled` | TINYINT | 是否启用：1 启用、0 停用 |
| `last_success_at` | DATETIME(3) | 最后一次下载成功时间 |
| `last_error` | VARCHAR(512) | 最后一次失败原因 |
| `created_at` | TIMESTAMP(3) | 创建时间 |
| `updated_at` | TIMESTAMP(3) | 更新时间 |

索引：`UNIQUE(mch_no, pid)`、`KEY(enabled)`。

#### 3.2.2 `recon_bill_batch` — 账单批次
平台商户号、渠道商户号、账单类型、账期、状态、重试次数

| 字段 | 类型 | 中文注释 |
|---|---|---|
| `id` | BIGINT | 主键 |
| `mch_no` | VARCHAR(64) | 平台商户号 |
| `pid` | VARCHAR(32) | 支付宝收款账号（PID） |
| `bill_type` | VARCHAR(20) | 账单类型，固定 `trade` |
| `bill_date` | DATE | 账期（账单所属日期） |
| `run_no` | INT | 同一天第几次跑，默认 1 |
| `state` | TINYINT | 批次状态：0 待处理、1 下载中、2 解析中、3 匹配中、4 完成、5 空账单、6 失败、7 可疑 |
| `file_name` | VARCHAR(256) | 渠道返回的原始文件名，可能为空 |
| `file_path` | VARCHAR(512) | 账单文件存储路径（OSS 或本地） |
| `file_md5` | CHAR(32) | 账单文件 MD5，用于防重复下载和防篡改 |
| `file_size` | BIGINT | 账单文件字节数 |
| `url_expire_at` | DATETIME(3) | 下载链接过期时间（30 秒） |
| `row_count` | INT | 解析出的明细总行数 |
| `trade_count` | INT | 支付行数 |
| `trade_amount` | BIGINT | 支付金额合计，单位分 |
| `refund_count` | INT | 退款行数 |
| `refund_amount` | BIGINT | 退款金额合计，单位分（取绝对值） |
| `error_code` | VARCHAR(64) | 渠道错误码 |
| `error_msg` | VARCHAR(512) | 渠道错误描述 |
| `retry_count` | INT | 已执行次数 |
| `next_retry_at` | DATETIME(3) | 下次可重试时间 |
| `started_at` | DATETIME(3) | 首次开始执行时间 |
| `finished_at` | DATETIME(3) | 结束时间（完成/空账单/失败/可疑） |
| `created_at` | TIMESTAMP(3) | 创建时间 |
| `updated_at` | TIMESTAMP(3) | 更新时间 |

索引：`UNIQUE(mch_no, pid, bill_type, bill_date, run_no)`、`KEY(state, next_retry_at)`、`KEY(mch_no, bill_date)`。

#### 3.2.3 `recon_bill_detail` — 账单明细
批次、商户和平台订单号、交易类型、订单金额、商家实收金额、服务费、匹配结论

| 字段 | 类型 | 中文注释 |
|---|---|---|
| `id` | BIGINT | 主键 |
| `batch_id` | BIGINT | 所属批次 ID |
| `mch_no` | VARCHAR(64) | 平台商户号 |
| `pid` | VARCHAR(32) | 支付宝收款账号（PID） |
| `bill_date` | DATE | 账期 |
| `row_no` | INT | 账单文件内行号，便于定位 |
| `txn_type` | TINYINT | 交易类型：1 交易、2 退款、0 未知（来自账单业务类型列） |
| `biz_type` | TINYINT | 产品类型：1 电卡充值、2 预付费充值、0 未知 |
| `biz_type_source` | TINYINT | 产品类型来源：1 订单号前缀、2 本地订单字段、3 未知 |
| `channel_txn_no` | VARCHAR(64) | 支付宝交易号 |
| `platform_txn_no` | VARCHAR(64) | 账单“商户订单号”，即平台支付单号 |
| `channel_refund_no` | VARCHAR(64) | 账单“退款批次号”，即平台退款单号 |
| `origin_channel_txn_no` | VARCHAR(64) | 退款行对应的原支付宝交易号 |
| `amount` | BIGINT | 订单金额，单位分，保留正负号 |
| `receipt_amount` | BIGINT | 商家实收金额，单位分 |
| `fee_amount` | BIGINT | 渠道服务费，单位分 |
| `amount_raw` | VARCHAR(32) | 账单原始金额字符串 |
| `status_code` | TINYINT | 标准化后的渠道状态码 |
| `status_raw` | VARCHAR(64) | 账单原始状态文本 |
| `trade_time` | DATETIME(3) | 交易创建时间 |
| `finish_time` | DATETIME(3) | 交易完成时间 |
| `row_hash` | CHAR(64) | 关键字段 + 原始行的哈希，用于去重 |
| `match_state` | TINYINT | 匹配结论：0 待匹配、1 已匹配、2 金额不符、3 单号不符、4 重复行、5 未知类型、6 本地无单、7 状态不符 |
| `matched_order_id` | VARCHAR(64) | 匹配到的支付单号或退款单号 |
| `raw_json` | JSON | 账单原始行键值，出问题时可复现 |
| `created_at` | TIMESTAMP(3) | 创建时间 |

索引：`UNIQUE(batch_id, row_hash)`、`KEY(batch_id, match_state)`、`KEY(platform_txn_no)`、`KEY(channel_txn_no)`、`KEY(channel_refund_no)`。

#### 3.2.4 `recon_order_mark` — 本地单覆盖标记

| 字段 | 类型 | 中文注释 |
|---|---|---|
| `order_id` | VARCHAR(64) | 支付单号或退款单号 |
| `order_type` | TINYINT | 单类型：1 支付、2 退款 |
| `mch_no` | VARCHAR(64) | 平台商户号 |
| `pid` | VARCHAR(32) | 支付宝收款账号（PID） |
| `match_result` | TINYINT | 覆盖结果：1 已匹配、2 有差异、3 已判定为平台单边 |
| `first_batch_id` | BIGINT | 第一次覆盖它的批次 ID；平台单边为 0 |
| `last_batch_id` | BIGINT | 最近一次覆盖它的批次 ID；平台单边为 0 |
| `bill_date` | DATE | 账期 |
| `created_at` | TIMESTAMP(3) | 创建时间 |
| `updated_at` | TIMESTAMP(3) | 更新时间 |

主键：`(order_id, order_type)`；索引：`KEY(match_result, bill_date)`、`KEY(mch_no, bill_date)`。

**为什么需要 `match_result=3`**：平台单边判定后写入标记，下次扫描不会再把它当候选，避免每天重复判定。

#### 3.2.5 `recon_diff` — 差异工单
平台商户号、渠道商户号、交易类型、渠道交易金额、平台交易金额、差异类型、工单处理状态

| 字段 | 类型 | 中文注释 |
|---|---|---|
| `id` | BIGINT | 主键 |
| `diff_key` | CHAR(64) | 差异唯一键：账期 + 商户 + 渠道 + 类型 + 业务键的哈希 |
| `settle_date` | DATE | 账期，不是跑批日 |
| `mch_no` | VARCHAR(64) | 平台商户号 |
| `pid` | VARCHAR(32) | 支付宝收款账号（PID） |
| `txn_type` | TINYINT | 交易类型：1 交易、2 退款 |
| `biz_type` | TINYINT | 产品类型：1 电卡充值、2 预付费充值、0 未知 |
| `match_result` | TINYINT | 匹配结果：1 已匹配但有金额/状态差异、2 渠道单边、3 平台单边 |
| `diff_type` | TINYINT | 差异类型：1 金额不符、2 状态不符、3 重复扣款、4 未知业务类型、5 汇总不平、6 单号不一致 |
| `state` | TINYINT | 处理状态：0 待处理、1 存疑、2 处理中、3 已自动修复、4 已人工处理、5 已忽略、6 自动关闭 |
| `severity` | TINYINT | 严重级别：1 P0、2 P1、3 P2 |
| `channel_txn_no` | VARCHAR(64) | 支付宝交易号，无则空串 |
| `platform_txn_no` | VARCHAR(64) | 平台支付单号或退款单号，无则空串 |
| `channel_refund_no` | VARCHAR(64) | 账单退款批次号，无则空串 |
| `origin_platform_txn_no` | VARCHAR(64) | 退款对应的原支付单号 |
| `platform_amount` | BIGINT | 平台金额，单位分，取正数 |
| `channel_amount` | BIGINT | 渠道金额，单位分，取正数 |
| `diff_amount` | BIGINT | 渠道金额 − 平台金额，单位分，带符号 |
| `fund_impact` | BIGINT | 渠道净额 − 平台净额，单位分；正数为长款，负数为短款 |
| `platform_status` | TINYINT | 平台状态标准码 |
| `channel_status` | TINYINT | 渠道状态标准码 |
| `match_rule` | TINYINT | 匹配方式：1 渠道单号、2 平台单号、3 商户单号、4 金额+时间、5 人工 |
| `first_batch_id` | BIGINT | 第一次发现它的批次 ID |
| `last_batch_id` | BIGINT | 最近一次确认它的批次 ID |
| `occurrences` | INT | 被重复发现的次数 |
| `first_seen_at` | DATETIME(3) | 第一次发现时间 |
| `last_seen_at` | DATETIME(3) | 最近一次确认时间 |
| `next_check_at` | DATETIME(3) | 存疑状态的下次复查时间 |
| `check_count` | INT | 已复查次数 |
| `owner_type` | TINYINT | 责任方：1 平台、2 业务线、3 双方 |
| `due_at` | DATETIME(3) | 超期时间：P0 +3 天、P1 +7 天、P2 +15 天 |
| `notified_at` | DATETIME(3) | 最近一次通知时间 |
| `notify_count` | INT | 已通知次数 |
| `overdue_notified_at` | DATETIME(3) | 超期升级通知时间 |
| `biz_feedback` | TINYINT | 业务线反馈：0 未反馈、1 已确认、2 有异议 |
| `biz_feedback_at` | DATETIME(3) | 业务线反馈时间 |
| `biz_feedback_remark` | VARCHAR(512) | 业务线反馈说明 |
| `owner` | VARCHAR(64) | 当前处理人 |
| `remark` | VARCHAR(1024) | 处理说明 |
| `resolved_at` | DATETIME(3) | 关闭时间 |
| `version` | INT | 乐观锁版本号 |
| `created_at` | TIMESTAMP(3) | 创建时间 |
| `updated_at` | TIMESTAMP(3) | 更新时间 |

索引：`UNIQUE(diff_key)`、`KEY(settle_date, pid, state)`、`KEY(state, next_check_at)`、`KEY(platform_txn_no)`、`KEY(channel_txn_no)`、`KEY(mch_no, settle_date)`、`KEY(biz_feedback, settle_date)`、`KEY(owner_type, due_at)`。

#### 3.2.6 `recon_error` — 处理流水

| 字段 | 类型 | 中文注释 |
|---|---|---|
| `id` | BIGINT | 主键 |
| `diff_id` | BIGINT | 关联的差异工单 ID |
| `action` | TINYINT | 动作：1 补单、2 退款、3 修正、4 转人工、5 忽略、6 重开、7 复查、8 业务线确认、9 业务线异议、10 通知、11 自动关闭 |
| `action_source` | TINYINT | 动作来源：1 系统、2 人工 |
| `result` | TINYINT | 执行结果：0 执行中、1 成功、2 失败 |
| `before_state` | VARCHAR(128) | 操作前状态快照 |
| `after_state` | VARCHAR(128) | 操作后状态快照 |
| `operator` | VARCHAR(64) | 操作人：`system` 或用户名 |
| `remark` | VARCHAR(1024) | 操作说明 |
| `created_at` | TIMESTAMP(3) | 创建时间 |

索引：`KEY(diff_id, created_at)`、`KEY(created_at)`。

**为什么拆六张**：

- 批次是重跑的最小单位（文件 MD5、行数、金额都在批次上）。
- 明细是事实（账单说了什么），差异是判断（和本地比哪里不一样）。判断会变，事实不变。
- 标记回答“这单被覆盖了吗”，平台单边没有账单行，只有标记。
- 差异是工单，处理流水是动作历史；合并就只能看到最后一次。

### 3.3 关键字段语义

**`settle_date` = 账期，不是跑批日。**
用跑批日，同一笔差异每天生成新工单，旧的永远关不掉。跑批日期用 `first_seen_at` 表达。

**`recon_diff.match_result` / `recon_diff.diff_type` / `recon_diff.state` 三列分开。**

| 列 | 回答 | 取值 |
|---|---|---|
| `recon_diff.match_result` | 有没有找到对手方 | 已匹配 / 渠道单边 / 平台单边 |
| `recon_diff.diff_type` | 哪里不一样 | 金额 / 状态 / 重复 / 未知类型 / 汇总不平 |
| `recon_diff.state` | 处理到哪一步 | 待处理 / 存疑 / 处理中 / 已修复 / 已忽略 / 自动关闭 |

原设计把 `BALANCED`、`AMOUNT_DIFF`、`DOUBT`、`LONG` 放一个字段，查询时无法区分“金额问题”和“状态问题”，而这两者处理动作完全不同。

**`fund_impact`：长款短款不落成类型。**
同一种“渠道有、平台无”，支付是长款、退款是短款，方向相反。落库只存事实，长短款用 `fund_impact = 渠道净额 − 平台净额` 的符号推导（支付记正、退款记负）。

**金额一律 `BIGINT` 分。**
平台表就是分。两套单位（元/分）迟早写错，在解析层一次转换，后续全整数。

**`biz_type`（电卡/预付费）不在支付宝账单里。**
账单只有 `out_trade_no`（= 平台支付单号）。推断链是：账单行 → `pay_order_id` → `t_pay_order.mch_order_no` → 前缀 `DK/YY`。匹配不到本地单时，账单里没有 `mch_order_no`，业务类型无法推断，只能标 `UNKNOWN` 交人工——不要指望账单里有业务类型。

**注意两个“商户订单号”不是一回事**：支付宝账单里的“商户订单号”是 `out_trade_no`，即平台支付单号；充电平台自己的订单号（`DK...`）存在 `t_pay_order.mch_order_no`。

### 3.4 状态码

`platform_status` / `channel_status` 存标准码（INIT/ING/SUCCESS/FAIL/CLOSED/REFUNDED/PARTIAL_REFUNDED/UNKNOWN），另存 `channel_status_raw` 原文。

**支付宝 `TRADE_CLOSED` 有两种含义**：未付款超时关闭、全额退款后关闭。直接映射成“关闭”，会把已全额退款的支付单判成状态不符。必须结合退款行/退款金额再判。

---

## 4. 主流程

### 4.0 八阶段总览

| 阶段 | 时间 | 做什么 | 写哪张表 |
|---|---|---|---|
| 0 准备 | 09:20 | 枚举账号，建当日批次 | `batch` insert |
| 1 抢占 | 09:20 | 多实例抢批次 | `batch` update |
| 2 下载 | 09:21 | 取链接、下载、存文件 | `batch` update |
| 3 解析 | 09:22 | 解压、解析、批量入库 | `detail` insert |
| 4 校验 | 09:23 | 汇总表 vs 明细 | `batch` update |
| 5 匹配 | 09:25 | 支付/退款匹配、汇总、上限 | `detail` update、`mark` upsert |
| 6 差异 | 匹配后 | diff_key upsert、定级、通知 | `diff` upsert、`error` insert |
| 7 复核 | 10:00 | 历史差异重判、关闭/升级 | `diff` update、`error` insert |
| 8 日报 | 10:30 | 汇总推送 | 只读 |

### 4.1 阶段 0：准备与建批次
定时任务每天10点执行1次（支付宝9点前生成账单），查需要对账的商户，生成T-1的对账批次

1. 调度触发，读 `recon_account`（`enabled=1`），得到商户、PID、下载用 appId。
2. 账单日取 T-1；对每个账号 × 每个 `bill_type` 生成候选。
3. 查该账号该日最大 `run_no`：
   - 无记录 → 插批次，`recon_bill_batch.state=0`，`recon_bill_batch.run_no=1`
   - 有记录且 `recon_bill_batch.state ∈ (4,5)` → 跳过（已完成或空账单）
   - 有记录且 `recon_bill_batch.state ∈ (0,1,2,3)` → 跳过（在跑或待跑）
   - 有记录且 `recon_bill_batch.state=6` → 跳过，等人工（终态，不再自动重试）
   - 有记录且 `recon_bill_batch.state=7` → 跳过，等人工
4. 12:00 仍未完成 → 告警“今日对账未完成”。

**写表**：`batch` insert。唯一键冲突说明别的实例已建，忽略。
**失败**：数据库异常 → 本轮结束，下一轮重来（无副作用）。

### 4.2 阶段 1：抢占与执行
第二个定时任务，每分钟执行一次，用来抢占对账批次任务；先捞取出批次表中的未开始，或者下载中、解析中、匹配中（这几种都要抢占，因为如果这三状态执行出现问题，会把锁释放，然后等待下次重试）且达到next_retry_at（避免快速重试导致渠道接口限流）
，然后获取批次号对应的分布式锁，抢到锁的，根据状态的不同进入后续流程
下载、解析、匹配都是在上一个阶段的末尾时改状态（比如下载完成后，改为解析中）
> 本节出现的字段均属于 `recon_bill_batch`。

**目标**：同一个批次同一时刻只被一个实例执行；失败批次按 `next_retry_at` 重试；状态只前进，不回退。

**锁**：Redisson，key 固定为 `recon:batch:{batchId}`。

- `tryLock()` 不指定租期，由 watchdog 自动续期；
- 任务结束、失败、异常，都在 `finally` 里 `unlock()`；
- 抢不到锁说明别的实例在跑，跳过；
- 不引入 `lock_owner`、`lock_time`、`lock_version`、`recover_count` 四个字段。

**状态定义**

| 状态 | 含义 | 能否被再次抢占 |
|---|---|---|
| 0 | 待处理 | 能 |
| 1 | 下载中 | 失败后 `next_retry_at` 到期可重试 |
| 2 | 解析中 | 失败后 `next_retry_at` 到期可重试 |
| 3 | 匹配中 | 失败后 `next_retry_at` 到期可重试 |
| 4 | 完成 | 不能 |
| 5 | 空账单 | 不能 |
| 6 | 失败（终态） | 不能，人工 |
| 7 | 可疑 | 不能，人工 |

**主流程（每 60 秒一轮，单轮最多 20 个批次）**

1. 捞候选：`state=0`，或 `state ∈ (1,2,3)` 且 `next_retry_at` 为空或已到；按 `id` 升序取 20 条。
2. 逐条执行 `tryLock("recon:batch:" + id)`，抢不到就跳过；抢到后 `retry_count+1`（执行次数）。
3. 抢到后按状态分派：

| 当前状态 | 动作 | 成功后 |
|---|---|---|
| 0 待处理 | 条件更新 `state=1`，然后下载 | `state=2`（解析中） |
| 1 下载中 | 下载 → 校验 → 存 OSS | `state=2` |
| 2 解析中 | 解压 → 解析 → 汇总校验 | `state=3`（匹配中） |
| 3 匹配中 | 匹配 → 汇总校验 → 重复检测 | `state=4`（完成） |


### 4.3 阶段 2：下载

> 本节出现的 `state`、`error_*`、`next_retry_at`、`file_*`、`url_expire_at` 均属于 `recon_bill_batch`。

1. 调账单下载地址接口（`bill_type=trade`，`bill_date`）。
2. 按错误码分支（见 8.1）：
   - 空账单 → `recon_bill_batch.state=5`，结束
   - 账单未生成 → 保持 `recon_bill_batch.state=1`，`next_retry_at=+30 分钟`，释放锁
   - 限流 → 保持 `recon_bill_batch.state=1`，`next_retry_at=+1 分钟`，释放锁
   - 配置错误 → `recon_bill_batch.state=6`（终态），直接告警
3. 记录 `url_expire_at`（30 秒，留 5 秒余量），链接直接访问即可获取文件（30秒是发起，传输可以更久）
4. 流式下载到临时文件，连接 5 秒、读取 20 秒。
5. 校验：HTTP 200、大小 > 0、ZIP 魔数。
6. 计算 MD5；与同账号同日已有批次比对，相同标记“重复文件”（仍继续，幂等）。
7. 上传 OSS 或本地目录，写 `file_path`（存储路径）、`file_md5`（文件哈希）、`file_size`（字节数）。
8. 一个 UPDATE 同时写文件信息和 `recon_bill_batch.state=2`（解析中）。

**失败**：链接过期或网络错 → 回到第 1 步重取，最多 3 次；仍失败 → 保持 `recon_bill_batch.state=1` + 退避 + 释放锁；超过重试上限 → `recon_bill_batch.state=6`。

### 4.4 阶段 3：解析
解压缩、读取数据；读汇总文件，校验交易金额、交易笔数等信息；校验通过后分批插入
解压缩、必需列校验、1000行一批进行插入（1000行的原因是压测算得，拿5万行数据压测（压缩前是1.4MB，解压缩后是4MB，数据来自于充电平台），做了500、1000、3000、5000、1万）
分析了解析耗时、行锁持续时间、sql大小，1000条是一个性能拐点
> 本节 `state`、`row_count`、`trade_*`、`refund_*`、`error_*`、`next_retry_at` 属于 `recon_bill_batch`；`match_state`、`biz_type`、`row_hash` 属于 `recon_bill_detail`。

1. 解压到临时目录（对账的是业务账单，非资金账单）。
2. 定位明细文件：文件名含“明细”优先，否则取最大的 CSV。
3. 探测编码：UTF-8(BOM) → GB18030；都失败 → 整批失败。
4. 定位表头：第一个包含“支付宝交易号”的行。
5. 列名映射（中英文别名）+ 必需列校验；缺列 → `recon_bill_batch.state=7` + 告警，不继续。
6. 流式逐行：
   - 跳过空行、`#` 开头的说明行、合计行
   - 金额 `BigDecimal` → 分
   - `txn_type` 映射：账单“业务类型”= 交易 → 1，退款 → 2，其他 → 0（原文也保留）
   - 计算 `row_hash`
   - 每 1,000 行批量 insert（唯一键去重）
7. 写 `row_count`（明细总行数）、`trade_count`（支付行数）、`trade_amount`（支付金额合计）、`refund_count`（退款行数）、`refund_amount`（退款金额合计），统计来自解析结果，不和插入行数做恒等式校验。
8. 解析和汇总校验都通过后，一个 UPDATE 同时写统计和 `recon_bill_batch.state=3`（匹配中）。

**失败**：任何异常 → 保持 `recon_bill_batch.state=2`，写 `error`、`next_retry_at`、释放锁；重解析时按 `(batch_id, row_hash)` 幂等插入，**不删明细**；超过上限 → `recon_bill_batch.state=6`。

### 4.5 阶段 4：校验

1. 读汇总 CSV，按关键词取交易笔数/金额、退款笔数/金额。
2. 与阶段 3 的统计比对。
3. 一致 → 与解析统计同一个 UPDATE 写 `recon_bill_batch.state=3`（匹配中）。
4. 不一致 → `recon_bill_batch.state=7`（可疑）+ 告警 + 保留原文件。宁可人工确认，不可带病匹配。
5. 明细 0 行 → `recon_bill_batch.state=5`（空账单）。

**为什么用渠道自己的汇总表**：这是发现“解析错列”最有效的控制点，比任何单元测试都直接。

### 4.6 阶段 5：匹配

> 本节 `state` 属于 `recon_bill_batch`；`match_state`、`biz_type`、`matched_order_id` 属于 `recon_bill_detail`；`match_result` 属于 `recon_order_mark`。

**本阶段用到的枚举**

| 字段 | 取值 |
|---|---|
| `txn_type` | 1 交易（用户充值付款）、2 退款（原路退回） |
| `biz_type` | 1 电卡充值、2 预付费充值、0 未知 |
| `detail.match_state` | 0 待匹配、1 已匹配、2 金额不符、3 单号不符、4 重复行、5 未知类型、6 本地无单 |
| `mark.match_result` | 1 已匹配、2 有差异、3 平台单边 |
| `match_rule` | 1 渠道单号、2 平台单号、3 商户单号、4 金额+时间、5 人工 |

1. 按批次取待匹配明细（`match_state=0` 待匹配），每批 500 条。
2. 支付行（`txn_type=1`）判定顺序：
   1. 按 `platform_txn_no`（账单“商户订单号”，即平台支付单号）查 `t_pay_order`
   2. 查不到 → 按 `channel_txn_no`（支付宝交易号）查 `t_pay_order.channel_order_no` 兜底
   3. 仍查不到 → 本地无单，`match_state=6`（渠道单边候选）
   4. 金额不等 → `match_state=2`（金额不符）
   5. 渠道单号不一致 → `match_state=3`（单号不符）
   6. 本地 `ING` → 状态不符（平台还在支付中，可补单）
   7. 本地 `CLOSED/FAIL` → 晚到支付（平台关了或失败了，渠道却成功）
   8. 本地 `SUCCESS/REFUND` → `match_state=1`（已匹配；REFUND 表示曾经成功、后来全额退款）
3. 回填更新明细表的 `biz_type`（产品类型）：从支付单 `mch_order_no` 取前缀，`DK` → 1 电卡、`YY` → 2 预付费；本地没有单则填 0（未知）。
4. 更新明细的 `match_state`（匹配结论）和 `matched_order_id`（匹配到的支付单号）；同时 upsert（INSERT...ON DUPLICATE KEY UPDATE...) `recon_order_mark.match_result`（覆盖标记）：1 已匹配 / 2 有差异。
5. 退款行（`txn_type=2`）判定：按 `channel_refund_no`（账单“退款批次号”，即平台退款单号）查 `t_refund_order`：
   - 查不到 → `match_state=6` 本地无单
   - 金额不等 → `match_state=2` 金额不符
   - 原支付单号不一致 → `match_state=3` 单号不符
   - 本地 `ING` → 状态不符（可补退款成功）
   - 本地 `FAIL/CLOSED` → 退款失败但渠道成功（P0）
   - 本地 `SUCCESS` → `match_state=1` 已匹配

**为什么退款能主键匹配**：Jeepay 退款时 `out_request_no = refundOrderId`（`AlipayRefundService.java:64`），账单的“退款批次号”就是它。把“金额+时间兜底”当主路径，会掩盖真正的数据问题。
6. 汇总校验：对本批涉及的每个支付单，比对退款合计、笔数、上限（三层校验见 5.1）。
7. 重复检测：同渠道交易号多行；同平台单号对应多个交易号。
8. `recon_bill_batch.state=4`（完成）。

**失败**：单行异常记录到明细后继续；批次级异常 → 保持 `recon_bill_batch.state=3` + `next_retry_at` + 释放锁；超过上限 → `recon_bill_batch.state=6`。

### 4.7 阶段 6：差异

> 本节写 `recon_diff`（差异工单）和 `recon_error`（处理流水）；SQL 里的字段已逐行标注中文。

**4.6 只产出候选对象，不落库。这一阶段才写 `recon_diff`。**

1. 收集候选：
   - 本批 `detail.match_state != 1` 的行
   - 汇总校验不平的支付单
   - 重复检测命中的单
   - 平台单边扫描结果（规则见 5.2）
2. 按类型算 `diff_key`（组成见 7.1）。
3. 逐条 upsert：

```sql
INSERT INTO recon_diff (
  diff_key,               -- 差异唯一键：账期+商户+渠道+类型+业务键的哈希
  settle_date,            -- 账期（账单所属日）
  mch_no,                 -- 平台商户号
  pid,                    -- 支付宝收款账号（PID）
  txn_type,               -- 交易类型：1 交易、2 退款
  biz_type,               -- 产品类型：1 电卡、2 预付费、0 未知
  match_result,           -- 匹配结果：1 已匹配有差异、2 渠道单边、3 平台单边
  diff_type,              -- 差异类型：1 金额、2 状态、3 重复、4 未知类型、5 汇总不平、6 单号不一致
  state,                  -- 处理状态：插入固定 0 待处理
  severity,               -- 严重级别：1 P0、2 P1、3 P2
  channel_txn_no,         -- 支付宝交易号，无则空串
  platform_txn_no,        -- 平台支付单号/退款单号，无则空串
  channel_refund_no,      -- 账单退款批次号，无则空串
  origin_platform_txn_no, -- 退款对应的原支付单号
  platform_amount,        -- 平台金额（分）
  channel_amount,         -- 渠道金额（分）
  diff_amount,            -- 渠道金额 - 平台金额（分，带符号）
  fund_impact,            -- 渠道净额 - 平台净额（分，正长款负短款）
  platform_status,        -- 平台状态标准码
  channel_status,         -- 渠道状态标准码
  match_rule,             -- 匹配方式：1 渠道单号、2 平台单号、3 商户单号、4 金额+时间、5 人工
  first_batch_id,         -- 第一次发现它的批次 ID
  last_batch_id,          -- 最近一次确认它的批次 ID
  occurrences,            -- 出现次数，插入固定 1
  first_seen_at,          -- 第一次发现时间
  last_seen_at,           -- 最近一次确认时间
  owner_type,             -- 责任方：1 平台、2 业务线、3 双方
  due_at                  -- 超期时间：P0+3天、P1+7天、P2+15天
) VALUES (
  ?, ?, ?, ?, ?, ?,
  ?, ?, 0, ?,
  ?, ?, ?, ?,
  ?, ?, ?, ?,
  ?, ?, ?,
  ?, ?,
  1, NOW(3), NOW(3),
  ?, ?
)
ON DUPLICATE KEY UPDATE
  occurrences     = occurrences + IF(last_batch_id = VALUES(last_batch_id), 0, 1), -- 出现次数：同批次重试不加
  platform_amount = VALUES(platform_amount),   -- 平台金额（分）
  channel_amount  = VALUES(channel_amount),    -- 渠道金额（分）
  diff_amount     = VALUES(diff_amount),       -- 差额（分）
  fund_impact     = VALUES(fund_impact),       -- 资金影响（分）
  platform_status = VALUES(platform_status),   -- 平台状态码
  channel_status  = VALUES(channel_status),    -- 渠道状态码
  last_seen_at    = NOW(3),                    -- 最近确认时间
  last_batch_id   = VALUES(last_batch_id),     -- 最近确认批次
  resolved_at     = IF(state = 6, NULL, resolved_at), -- 关闭后重开，清空关闭时间
  state           = IF(state = 6, 0, state);   -- 关闭后重开，回到待处理
```

4. `recon_diff.occurrences`（出现次数）必须写在 `recon_diff.last_batch_id`（最近覆盖批次）之前。MySQL 的 `ON DUPLICATE KEY UPDATE` 从左到右赋值，先改 `last_batch_id` 再算 `occurrences`，条件永远成立，永远加 0。
5. 金额和状态每次覆盖（平台第一次扫描得到渠道状态未知，第二天再扫就是更新；或者渠道侧补发账单数据）；`recon_diff.severity`（严重级别）、`recon_diff.owner_type`（责任方）、`recon_diff.due_at`（超期时间）只在插入时定，更新不碰，避免处理中的单被打回。
6. 已关闭（`recon_diff.state=6` 自动关闭）又出现：upsert 前先查一次 `recon_diff.state`，是 6 就写一条 `recon_error`（action=6 重开）。
7. 通知：P0 即时，其余进日报；同一差异 24 小时内只通知一次。
8. 写 `recon_error`（action=10 通知，来源=系统）。

### 4.8 阶段 7：复核
每天一次
> 本节字段均属于 `recon_diff`，写流水时写入 `recon_error`。

1. 取 `recon_diff.state ∈ (0,1,2)`（待处理/存疑/处理中）且 `recon_diff.last_seen_at`（最近确认时间）早于今天。
2. 逐条重判：
   - 平台单边：本地单是否已成功、是否已被覆盖
   - 渠道单边：本地是否已补单（标记存在）
   - 金额/状态/汇总：本地字段是否已修正
3. 已解决 → `recon_diff.state=6`（自动关闭），写 `recon_error` 流水。
4. 未解决 → `recon_diff.occurrences+1`、`recon_diff.check_count+1`、`recon_diff.next_check_at=+1 天`；超 `recon_diff.due_at` → 升级通知。
5. 存疑到期（`recon_diff.next_check_at ≤ now`）→ 复查；仍无法判定 → 转人工。

**为什么必须有这一步**：没有它，差异表只增不减，运营永远清不完。

### 4.9 阶段 8：日报

1. 汇总：批次完成率、账单笔数与金额、差异数（按类型/级别）、未闭环、超期、覆盖率。
2. 推送日报。正常日只发一条，异常日单独告警。

### 4.10 状态机

```text
批次（状态只前进）
0 待处理 ─► 1 下载中 ─► 2 解析中 ─► 3 匹配中 ─► 4 完成
                 │            │            │
                 │            │            └─ 失败：保持 3，设 next_retry
                 │            └────────────── 失败：保持 2，设 next_retry
                 └─────────────────────────── 失败：保持 1，设 next_retry

异常退出：1/2/3 锁过期 → 下一轮重新执行，状态不变
终态：5 空账单    6 失败（人工）    7 可疑（人工）

差异
0 待处理 ─► 1 存疑 ─► 2 处理中 ─► 3 已自动修复 / 4 已人工处理
                                  ↘ 5 已忽略
0/1/2 ─► 6 自动关闭（复核发现已解决）
6 ─► 0（关闭后又出现，重新打开）
```

### 4.11 事务边界

- 解析：每 1,000 行一个短事务（批量插入 + 提交）；失败只回滚当前块，已提交的块保留，重解析按 `(batch_id, row_hash)` 幂等插入。
- 匹配：单行事务（明细 + 标记），两者必须一致。
- 差异：单条 upsert 事务；通知异步，不进事务。
- 不做“整批一个大事务”：大文件会长时间持锁、undo 过大。

### 4.12 失败演练

| 场景 | 现象 | 处理 |
|---|---|---|
| 断网 | 下载失败 | 保持 `recon_bill_batch.state=1` 退避重试；超上限才 `recon_bill_batch.state=6` |
| 链接过期 | 403/410 | 重取地址，最多 3 次 |
| 文件损坏 | 解压失败 | 保持 `recon_bill_batch.state=2`，保留原文件 |
| 表头缺列 | 校验失败 | `recon_bill_batch.state=7`，告警 |
| 解析中断 | 进程挂 | Redisson 锁过期后下一轮重新执行 `recon_bill_batch.state=2`，重解析（幂等插入） |
| 匹配中断 | 进程挂 | Redisson 锁过期后下一轮重新执行 `recon_bill_batch.state=3`，重置 `match_state` 后重跑 |
| 重试次数超限 | 毒批次 | 转 `recon_bill_batch.state=6`，人工介入 |
| 匹配异常 | 单行报错 | 记录并继续 |
| 通知失败 | 钉钉 500 | 重试，不阻塞 |
| 人工重跑 | 点击重跑 | 新 `run_no`，旧批次保留 |

### 4.13 每阶段写字段清单

通用规则：

- 批次锁由 Redisson 管理（`recon:batch:{batchId}`），不在表里存锁字段。
- 所有更新都带条件（`WHERE id=? AND state=?`），不是无条件覆盖。
- 状态推进（1→2、2→3、3→4）用前置状态条件，防止重复推进。
- 明细唯一键、覆盖标记和差异的 upsert 保证重跑幂等。
- `updated_at` 由数据库维护，下表不列。

**字段中文对照（下表所有字段都在这里）**

| 字段 | 中文 |
|---|---|
| `mch_no` | 平台商户号 |
| `pid` | 支付宝收款账号 |
| `bill_type` | 账单类型（trade） |
| `bill_date` | 账期 |
| `run_no` | 同一天第几次跑 |
| `state` | 批次状态 |
| `file_name` | 渠道原始文件名 |
| `file_path` | 文件存储路径 |
| `file_md5` | 文件 MD5 |
| `file_size` | 文件字节数 |
| `url_expire_at` | 下载链接过期时间 |
| `row_count` | 明细总行数 |
| `trade_count` | 支付行数 |
| `trade_amount` | 支付金额合计（分） |
| `refund_count` | 退款行数 |
| `refund_amount` | 退款金额合计（分） |
| `error_code` | 渠道错误码 |
| `error_msg` | 渠道错误描述 |
| `retry_count` | 已执行次数 |
| `next_retry_at` | 下次可重试时间 |
| `started_at` | 首次开始时间 |
| `finished_at` | 结束时间 |
| `batch_id` | 所属批次 ID |
| `row_no` | 文件内行号 |
| `txn_type` | 交易类型：1 交易 2 退款 0 未知 |
| `biz_type` | 产品类型：1 电卡 2 预付费 0 未知 |
| `biz_type_source` | 产品类型来源 |
| `channel_txn_no` | 支付宝交易号 |
| `platform_txn_no` | 平台支付单号 |
| `channel_refund_no` | 平台退款单号 |
| `origin_channel_txn_no` | 原支付宝交易号 |
| `amount` | 订单金额（分） |
| `receipt_amount` | 商家实收（分） |
| `fee_amount` | 渠道服务费（分） |
| `amount_raw` | 原始金额字符串 |
| `status_code` | 标准状态码 |
| `status_raw` | 原始状态文本 |
| `trade_time` | 创建时间 |
| `finish_time` | 完成时间 |
| `row_hash` | 行哈希（去重） |
| `match_state` | 匹配结论 |
| `matched_order_id` | 匹配到的单号 |
| `raw_json` | 原始行 JSON |
| `order_id` | 支付单号/退款单号 |
| `order_type` | 单类型：1 支付 2 退款 |
| `match_result` | 匹配结果：1 已匹配 2 有差异 3 平台单边 |
| `first_batch_id` | 首次覆盖批次 |
| `last_batch_id` | 最近覆盖批次 |
| `diff_key` | 差异唯一键 |
| `settle_date` | 账期 |
| `diff_type` | 差异类型 |
| `severity` | 严重级别 |
| `origin_platform_txn_no` | 原支付单号 |
| `platform_amount` | 平台金额（分） |
| `channel_amount` | 渠道金额（分） |
| `diff_amount` | 差额（分） |
| `fund_impact` | 资金影响（分） |
| `platform_status` | 平台状态码 |
| `channel_status` | 渠道状态码 |
| `match_rule` | 匹配方式 |
| `occurrences` | 出现次数 |
| `first_seen_at` | 首次发现时间 |
| `last_seen_at` | 最近确认时间 |
| `next_check_at` | 下次复查时间 |
| `check_count` | 复查次数 |
| `owner_type` | 责任方：1 平台 2 业务线 3 双方 |
| `due_at` | 超期时间 |
| `notified_at` | 最近通知时间 |
| `notify_count` | 通知次数 |
| `overdue_notified_at` | 超期通知时间 |
| `biz_feedback` | 业务线反馈：0 未反馈 1 确认 2 异议 |
| `biz_feedback_at` | 反馈时间 |
| `biz_feedback_remark` | 反馈说明 |
| `owner` | 处理人 |
| `remark` | 处理说明 |
| `resolved_at` | 关闭时间 |
| `version` | 乐观锁版本 |
| `diff_id` | 关联差异 ID |
| `action` | 处理动作 |
| `action_source` | 动作来源：1 系统 2 人工 |
| `result` | 执行结果：0 执行中 1 成功 2 失败 |
| `before_state` | 操作前状态 |
| `after_state` | 操作后状态 |
| `operator` | 操作人 |

| 阶段 | 表 | 字段 | 写入值 |
|---|---|---|---|
| 0 建批次 | batch | `mch_no`、`pid`、`bill_type`、`bill_date` | 账号配置 + T-1 |
| 0 建批次 | batch | `run_no` | 1 |
| 0 建批次 | batch | `state` | 0 |
| 0 建批次 | batch | `retry_count` | 0 |
| 0 建批次 | batch | `row_count`、`trade_count`、`trade_amount`、`refund_count`、`refund_amount` | 0 |
| 1 抢占 | batch | `state` | `0→1`；1/2/3 保持原状态 |
| 1 抢占 | batch | `started_at` | 仅首次（为空时写 `NOW(3)`） |
| 1 抢占 | batch | `retry_count` | +1 |
| 1 抢占 | batch | `next_retry_at` | NULL |
| 1 下载成功 | batch | `state` | 2（解析中） |
| 1 下载成功 | batch | `file_name`、`file_path`、`file_md5`、`file_size` | 文件信息 |
| 1 下载成功 | batch | `url_expire_at` | `NOW(3)+25 秒` |
| 1 下载成功 | batch | `error_code`、`error_msg` | 空串 |
| 1 空账单 | batch | `state`、`error_code`、`finished_at` | 5 / `NO_BILL_DATA` / `NOW(3)` |
| 1 可重试失败 | batch | `state`、`error_code`、`error_msg`、`next_retry_at` | 保持 1 / 渠道错误 / 退避时间 |
| 1 终态失败 | batch | `state`、`error_code`、`error_msg`、`finished_at` | 6 / 渠道错误 / `NOW(3)` |
| 2 解析 | detail | `batch_id`、`mch_no`、`pid`、`bill_date`、`row_no`、`channel_txn_no`、`platform_txn_no`、`channel_refund_no`、`origin_channel_txn_no`、`amount`、`receipt_amount`、`fee_amount`、`amount_raw`、`status_code`、`status_raw`、`trade_time`、`finish_time`、`row_hash`、`raw_json` | insert |
| 2 解析 | detail | `txn_type` | 1 交易 / 2 退款 / 0 未知（来自账单业务类型列） |
| 2 解析 | detail | `biz_type`、`biz_type_source` | 0 / 3（未知，等匹配回填） |
| 2 解析 | detail | `match_state`、`matched_order_id` | 0 / NULL |
| 2 解析成功 | batch | `row_count`、`trade_count`、`trade_amount`、`refund_count`、`refund_amount` | 统计值 |
| 2 解析成功 | batch | `state` | 3（匹配中） |
| 2 失败 | detail | — | 不操作；重解析时按 `(batch_id, row_hash)` 幂等插入 |
| 2 失败 | batch | `state`、`error_msg`、`next_retry_at` | 保持 2 / 6（超限） |
| 2 可疑 | batch | `state`、`error_msg`、`finished_at` | 7 / 汇总不一致 / `NOW(3)` |
| 2 空 | batch | `state`、`finished_at` | 5 / `NOW(3)` |
| 3 匹配 | detail | `biz_type`、`biz_type_source` | 前缀推断结果 / 1 |
| 3 匹配 | detail | `match_state`、`matched_order_id` | 判定结果 / 匹配到的单号 |
| 3 匹配 | mark | `order_id`、`order_type`、`mch_no`、`pid`、`bill_date` | insert |
| 3 匹配 | mark | `match_result` | 1 已匹配 / 2 有差异 |
| 3 匹配 | mark | `first_batch_id` | 仅 insert 时写 |
| 3 匹配 | mark | `last_batch_id` | 每次 upsert 都写 |
| 3 完成 | batch | `state`、`finished_at` | 4 / `NOW(3)` |
| 3 失败 | batch | `state`、`error_msg`、`next_retry_at` | 保持 3 / 原因 / 退避时间 |
| 5.5 平台单边 | mark | `order_id`、`order_type`、`mch_no`、`pid` | insert |
| 5.5 平台单边 | mark | `match_result`、`first_batch_id`、`last_batch_id` | 3 / 0 / 0（0 表示非账单批次） |
| 5.5 平台单边 | mark | `bill_date` | 平台单成功日 |
| 6 差异（首次） | diff | `diff_key`、`settle_date`、`mch_no`、`pid`、`txn_type`、`biz_type`、`match_result`、`diff_type`、`channel_txn_no`、`platform_txn_no`、`channel_refund_no`、`origin_platform_txn_no`、`platform_amount`、`channel_amount`、`diff_amount`、`fund_impact`、`platform_status`、`channel_status`、`match_rule`、`first_batch_id` | insert |
| 6 差异（首次） | diff | `state`、`severity`、`owner_type`、`due_at` | 0 / 级别 / 归属 / 超期时间 |
| 6 差异（首次） | diff | `occurrences`、`first_seen_at`、`last_seen_at` | 1 / `NOW(3)` / `NOW(3)` |
| 6 差异（再次） | diff | `last_seen_at`、`last_batch_id` | `NOW(3)` / 当前批次 |
| 6 差异（再次） | diff | `occurrences` | 仅 `last_batch_id ≠ 当前批次` 时 +1 |
| 6 差异（重开） | diff | `state` | 6 → 0 |
| 6 通知 | diff | `notified_at`、`notify_count` | `NOW(3)` / +1 |
| 6 通知 | error | `diff_id`、`action`、`action_source`、`result` | insert（10 / 1 系统 / 1 成功） |
| 7 复核（已解决） | diff | `state`、`resolved_at`、`last_seen_at` | 6 / `NOW(3)` / `NOW(3)` |
| 7 复核（已解决） | error | `diff_id`、`action` | insert（11 自动关闭） |
| 7 复核（未解决） | diff | `occurrences`、`check_count`、`next_check_at`、`last_seen_at` | +1 / +1 / +1 天 / `NOW(3)` |
| 7 复核（超期） | diff | `overdue_notified_at` | 超过 `due_at` 时写 `NOW(3)` |
| 7 复核（重开） | diff | `state`、`resolved_at` | 0 / NULL |
| 7 复核（重开） | error | `diff_id`、`action` | insert（6 重开） |

---

## 5. 匹配与差异的补充规则

> 匹配主流程在 4.6，差异主流程在 4.7，复核在 4.8。本章只放主流程没展开的规则。

### 5.1 三层校验（多次部分退款）

以充值 100 元、分三次退 20/30/50 为例：

| 层 | 做什么 | 能发现 |
|---|---|---|
| 第一层 逐笔 | 3 行退款 ↔ 3 张退款单，按退款批次号 | 单笔金额错、平台有单账单无、账单有行平台无 |
| 第二层 汇总 | 3 行相加 = 100，与支付单累计退款比 | 单笔都对但累计字段写错 |
| 第三层 上限 | 累计退款 ≤ 原充值金额 | 超退 |

**为什么必须有第二层**：逐笔只校验“每一笔对不对”，不校验“加起来对不对”。“累计退款金额”是支付单上的派生字段，可能因并发、重试、事务回滚写错，逐笔匹配永远发现不了。

### 5.2 平台单边检测

不按天扫，按“从未被账单覆盖”的池子扫：

- 本地 `t_pay_order.state ∈ {2 成功, 5 已全额退款}`、`t_refund_order.state = 2 成功`
- 未被 `recon_order_mark`（本地单覆盖标记表）覆盖
- `success_time`（成功时间）早于今天 3 天
- 且不早于对账起始日

**四个条件缺一不可**：

1. 不限定状态 → 关单/失败会被误报
2. 不设 3 天窗口 → 账单迟到会误报
3. 不设起始日 → 上线第一天会把历史单全判成单边
4. 不查标记 → 已对平的单会被重复扫

命中后先查一次渠道状态，再决定是否转正式差异。

---

## 6. 差异分类与处置

> 差异的生成、去重、复核流程在 4.7 和 4.8。本章只放分类和处置边界。

### 6.1 差异是什么

对账发现“渠道记录和平台记录对不上”的地方，一条一张工单。

| 情况 | 类型 | owner |
|---|---|---|
| 平台有充值成功，账单没有 | 平台单边 | 平台 |
| 账单有退款，平台没有退款单 | 渠道单边 | 业务线 |
| 平台 100，账单 99 | 金额不符 | 平台 |
| 平台还是支付中，账单成功 | 状态不符 | 平台 |
| 同一笔在账单里出现两次 | 重复 | 平台 |
| 三笔退款 100，支付单累计 90 | 汇总不平 | 平台 |

### 6.2 owner 划分

| owner | 差异 |
|---|---|
| 平台 | 本地 ING、状态不符、金额不符、重复、汇总不平、单号不一致 |
| 业务线 | 渠道单边（后台操作、漏单）、业务规则争议 |
| 双方 | 需要联合排查 |

**为什么分 owner**：动机里有“自查”。不分，就算不出“平台自己出了多少错”，差异率里混着业务线问题。

### 6.3 处置边界

- 平台只做：发现、修自己的记录、告知。
- 不做：垫付、自动退款、改金额、替业务线做资金决策。
- 修复只走现有状态机，不允许直接 `UPDATE` 订单状态。

---

## 7. 一致性与幂等

### 7.1 三层幂等

| 层 | 手段 | 防的是 |
|---|---|---|
| 批次 | 唯一键 | 重复下载、重复解析 |
| 明细 | `(batch_id, row_hash)` | 文件内重复行、重跑重复插入 |
| 差异 | `diff_key` | 重跑重复建单、跨日重复建单 |

**为什么用哈希键而不是复合唯一键**：渠道单边时平台单号为空，MySQL 唯一索引里 NULL 互不相等，复合唯一键形同虚设。哈希键把空串也纳入，才真正防重。

**`diff_key` 的组成**：`settle_date`（账期）+ `mch_no`（商户号）+ `pid`（收款账号）+ `txn_type`（交易类型）+ 业务键（渠道单号或平台单号），空侧用空串参与。同一个 `diff_key` 只有一张工单，`recon_diff.occurrences` 累加；超期只升级 + 留痕，不自动关闭。

### 7.2 重跑

- 人工重跑：新建 `run_no + 1`（同一天第几次跑 +1），不改已完成批次。
- 意外退出：复用同一批次和 `run_no`，Redisson 锁过期后下一轮重新执行，状态不回退。
- 已下载不重下、已解析不重解，靠批次状态判断。
- 差异跨批次复用，只更新 `last_batch_id`；同批次重试不累加 `occurrences`。
- 解析逻辑、列名映射、文件版本变化时，必须新建 `run_no`。不能在原批次上重跑——旧行的 `row_hash` 可能和新行不同，会残留成重复数据。这也是“不删明细”方案的安全前提。

### 7.3 多实例

每个批次用 Redisson 锁互斥：`redisson.getLock("recon:batch:" + batchId)`，`tryLock()` 成功的实例执行，失败的跳过。锁不写数据库，表里没有锁字段。

状态推进带 `WHERE id=? AND state=?`；明细唯一键、覆盖标记和差异的 upsert 保证重跑幂等。

并发很低，不做数据库版本号，不需要 fencing token。

### 7.4 退款并发（对账之外，但会影响对账结果）

系统自动退 + 无次数限制，同一支付单可能被连续发起多次退款。需要：

- 同一支付单的退款串行化
- 退款额度原子校验（条件更新，不是先查后改）
- 遵守支付宝“同一交易两次退款间隔至少 3 秒”

**为什么这对账要管**：超退产生的差异，对账只能发现，救不回来。

---

## 8. 异常与兜底

### 8.1 错误码分类

| 类别 | 例子 | 处理 |
|---|---|---|
| 正常空结果 | `NO_BILL_DATA` | 记空账单，不重试、不告警 |
| 暂不可用 | `BILL_NOT_EXIST`、系统繁忙 | 退避重试到中午，之后告警 |
| 限流 | `SYSTEM_RATE_LIMIT`、`USER_RATE_LIMIT` | 间隔 1 分钟重试 |
| 配置错误 | `TYPE_NOT_SUPPORTED`、日期早于注册 | 不重试，直接告警 |
| 未知 | 其他 | 有限重试后转人工 |

**“空账单”和“失败”必须分开**，否则每天凌晨都会被“昨天没交易”吵醒。反之，连续多天空账单但本地有成功单，才是异常。

### 8.2 格式变化

三道防线：

1. 动态表头 + 必需列校验，缺列直接失败。
2. 汇总与明细交叉校验，不一致标可疑。
3. 原始文件 + MD5 留存，可复现。

### 8.3 部分失败

按批次隔离。一个商户密钥配错、一个账号被限流，不影响其他批次。

### 8.4 通知失败

通知与主流程解耦。失败只记录、重试，不阻塞匹配。同一差异 24 小时内只通知一次。

---

## 9. 性能与容量

### 9.1 基线假设

| 项 | 假设 |
|---|---|
| 单商户日均 | 1,000 笔 |
| 峰值 | 3 倍 |
| 单文件上限 | 50 MB |
| 单批入库 | 1,000 行 |
| 跑批窗口 | 09:30–12:00 |

**结论**：单机、串行、流式解析 + 批量写就够。不分区、不并行。

代码按“流式 + 批量 + 按批次提交”写，是为了以后：真到百万级，只加“按账号并行”和“明细按月分区”，不重写。

### 9.2 扩展路径（量到了再做）

1. 调度分片：多实例各领一片账号。
2. 文件外置：对象存储，DB 只存路径。
3. 明细按月分区：注意分区表唯一键必须含分区列，防重逻辑要跟着改。
4. 查询读写分离：报表预聚合。

---

## 10. 可观测性

| 指标 | 含义 | 告警 |
|---|---|---|
| 批次成功率 | 完成 / 应完成 | < 95% |
| 对账时延 | 建批次到完成 | > 2 小时 |
| 差异率 | 差异笔数 / 账单笔数 | > 0.5% |
| 未闭环数 | 超期未处理 | > 阈值 |
| 覆盖率 | 本地成功单被账单覆盖比例 | < 100% |

**覆盖率比对账率更值得看**：覆盖率不到 100%，说明有单没进账单。

日志带 `batchId` / `diffId`；解析失败记录行号 + 原始行；账单文件路径、MD5、大小入库。

---

## 11. 安全

| 风险 | 措施 |
|---|---|
| 密钥泄露 | 接口配置加密存储；日志脱敏；密钥不落普通日志 |
| 业务线越权 | `mch_no` 只从登录态取，所有查询强制带租户条件；按 ID 查也校验归属 |
| 账单文件被下载 | 路径不暴露给前端；下载走鉴权接口 |
| 人工操作无痕 | 每次动作写 `recon_error` + 操作人 |
| 数据篡改 | 原始文件 + MD5；差异不物理删除，只改状态 |

**内部场景下最大的风险不是外部攻击，是“支付中心被攻破 = 所有业务线的钱都能动”。** 所以密钥要加密 + 可轮换，支付中心是唯一持有方，业务线只能通过 API 发起。

---

## 12. 已知不足与待验证

1. **没有真实账单验证。** 退款行归属哪一天、退款金额取哪一列、CSV 字符集，官方文档是图片，取不到文字，必须实测。
2. **只覆盖交易层。** 没有资金账单（`signcustomer`），手续费对账没做。
3. **单渠道。** 只接支付宝，抽象没做——只有一个渠道时做抽象，一定是错的。
4. **历史数据不回补。** 对账从启用日开始。
5. **充值余额的内部账务核对没做。** “充值成功但余额没加”不在本系统范围。

---

## 附录 A：与 `docs/sql/recon.sql` 的差异

按本文调整：

1. `t_mch_info` 加 `pid`。
2. 新增 `recon_account`（`mch_no`、`pid`、`bill_app_id`、`enabled`、`bill_types`、`last_success_at`）。
3. `recon_diff` 增加 `pid`、`biz_type`（电卡/预付费）。
4. `recon_diff.merchant_feedback` 语义改为“业务线反馈”，字段名可保留。
5. 去掉 `channel_account` 的 appId 语义，改为 `pid`。
6. `recon_bill_batch` / `recon_bill_detail` 增加 `pid`。

## 附录 B：待验证清单（拿到真实账单后做）

1. 退款行出现在退款发生日还是原支付日。
2. 退款行“订单金额”是原订单金额还是退款金额。
3. 部分退款是否一行一笔；全额退款是否额外一行。
4. 关单后支付成功（晚到）出现在哪天的账单。
5. 账单 CSV 实际字符集。
6. 沙箱是否支持账单下载。
7. 支付宝是否有退款笔数上限（文档只写了 3 秒间隔和 12 个月期限）。

---

## 附录 C：字段字典（全文出现的字段）

| 字段 | 中文 |
|---|---|
| `mch_no` | 平台商户号 |
| `pid` | 支付宝收款账号 |
| `app_id` | 应用 ID |
| `bill_type` | 账单类型（trade） |
| `bill_date` | 账期（账单所属日） |
| `settle_date` | 账期（差异所属日） |
| `run_no` | 同一天第几次跑 |
| `state` | 状态（批次/差异，按上下文） |
| `file_name` | 渠道原始文件名 |
| `file_path` | 文件存储路径 |
| `file_md5` | 文件 MD5 |
| `file_size` | 文件字节数 |
| `url_expire_at` | 下载链接过期时间 |
| `row_count` | 明细总行数 |
| `trade_count` | 支付行数 |
| `trade_amount` | 支付金额合计（分） |
| `refund_count` | 退款行数 |
| `refund_amount` | 退款金额合计（分） |
| `error_code` | 渠道错误码 |
| `error_msg` | 渠道错误描述 |
| `retry_count` | 已执行次数 |
| `next_retry_at` | 下次可重试时间 |
| `started_at` | 首次开始时间 |
| `finished_at` | 结束时间 |
| `batch_id` | 所属批次 ID |
| `row_no` | 文件内行号 |
| `txn_type` | 交易类型：1 交易 2 退款 0 未知 |
| `biz_type` | 产品类型：1 电卡 2 预付费 0 未知 |
| `biz_type_source` | 产品类型来源 |
| `channel_txn_no` | 支付宝交易号 |
| `platform_txn_no` | 平台支付单号 |
| `channel_refund_no` | 平台退款单号（账单退款批次号） |
| `origin_channel_txn_no` | 原支付宝交易号 |
| `origin_platform_txn_no` | 原平台支付单号 |
| `amount` | 订单金额（分） |
| `receipt_amount` | 商家实收（分） |
| `fee_amount` | 渠道服务费（分） |
| `amount_raw` | 原始金额字符串 |
| `status_code` | 标准状态码 |
| `status_raw` | 原始状态文本 |
| `trade_time` | 交易创建时间 |
| `finish_time` | 交易完成时间 |
| `row_hash` | 行哈希（去重） |
| `match_state` | 匹配结论 |
| `matched_order_id` | 匹配到的单号 |
| `raw_json` | 原始行 JSON |
| `order_id` | 支付单号/退款单号 |
| `order_type` | 单类型：1 支付 2 退款 |
| `match_result` | 匹配结果：1 已匹配 2 有差异 3 平台单边 |
| `first_batch_id` | 首次覆盖批次 |
| `last_batch_id` | 最近覆盖批次 |
| `diff_key` | 差异唯一键 |
| `diff_type` | 差异类型 |
| `severity` | 严重级别 |
| `platform_amount` | 平台金额（分） |
| `channel_amount` | 渠道金额（分） |
| `diff_amount` | 差额（分） |
| `fund_impact` | 资金影响（分，正长款负短款） |
| `platform_status` | 平台状态码 |
| `channel_status` | 渠道状态码 |
| `match_rule` | 匹配方式 |
| `occurrences` | 出现次数 |
| `first_seen_at` | 首次发现时间 |
| `last_seen_at` | 最近确认时间 |
| `next_check_at` | 下次复查时间 |
| `check_count` | 复查次数 |
| `owner_type` | 责任方：1 平台 2 业务线 3 双方 |
| `due_at` | 超期时间 |
| `notified_at` | 最近通知时间 |
| `notify_count` | 通知次数 |
| `overdue_notified_at` | 超期通知时间 |
| `biz_feedback` | 业务线反馈：0 未反馈 1 确认 2 异议 |
| `biz_feedback_at` | 反馈时间 |
| `biz_feedback_remark` | 反馈说明 |
| `owner` | 处理人 |
| `remark` | 处理说明 |
| `resolved_at` | 关闭时间 |
| `version` | 乐观锁版本 |
| `diff_id` | 关联差异 ID |
| `action` | 处理动作 |
| `action_source` | 动作来源：1 系统 2 人工 |
| `result` | 执行结果：0 执行中 1 成功 2 失败 |
| `before_state` | 操作前状态 |
| `after_state` | 操作后状态 |
| `operator` | 操作人 |
| `pay_order_id` | 本地支付单号 |
| `refund_order_id` | 本地退款单号 |
| `mch_order_no` | 充电平台自己的订单号（DK/YY 前缀） |
| `mch_refund_no` | 充电平台自己的退款单号 |
| `channel_order_no` | 本地表里存的渠道交易号 |
| `refund_times` | 支付单累计退款次数 |
| `success_time` | 成功时间 |
