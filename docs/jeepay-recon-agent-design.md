# Jeepay 对账差异诊断 Agent 设计方案

> 版本：v0.1（2026-12-07）
> 定位：在现有对账系统之上加一层只读诊断 agent，不改对账主流程。
> 依赖：`docs/jeepay-recon-design.md` 里的 `recon_diff`、`recon_bill_detail`、`recon_order_mark`、`t_pay_order`、`t_refund_order`。

---

## 0. 一句话结论

对账 agent 的价值不在“匹配”，在“诊断”。匹配必须是确定性代码（金额、单号、状态），LLM 放进去只会让结果不可重复。

**正确的做法是：确定性对账做稳，外面套一层只读诊断 agent，把人工翻 5 张表的过程变成一次工具编排。**

---

## 1. 边界：agent 不做什么

| 不做 | 为什么 |
|---|---|
| 不做匹配、不算金额 | 确定性逻辑，LLM 会漂移，且无法复现 |
| 不生成 SQL | 注入风险、越权风险，工具内部参数化 |
| 不直接退款、补单 | 资金动作必须人工审批 |
| 不替代对账主流程 | 对账跑批失败时 agent 也救不了，主流程必须独立可用 |

**agent 只做四件事：查证据、归因、给建议、留痕。**

---

## 2. MVP 场景：差异诊断 agent

输入一个 `diff_id`，输出：

```json
{
  "root_cause": "LATE_PAYMENT",
  "confidence": 0.86,
  "evidence": [
    {"tool": "get_pay_order", "fact": "本地 state=6 CLOSED，close_time=12-06 09:58"},
    {"tool": "get_bill_detail", "fact": "账单完成时间 12-06 10:03，金额一致"},
    {"tool": "query_channel", "fact": "支付宝返回 TRADE_SUCCESS"}
  ],
  "proposed_action": "补记支付成功，通知业务线确认是否履约",
  "risk": "资金已收，平台未记；不补会导致平台单边"
}
```

为什么选它：

- P0 差异人工排查最耗时，一天几条就够烦
- 有明确 ground truth（人工结论），可以量化准确率
- 只读，安全，不碰资金

---

## 3. 诊断分类：先把“根因”定义清楚

没有分类，agent 只会写一堆废话。先定这 8 类：

| 差异 | 可能根因 | agent 要查的证据 | 建议动作 |
|---|---|---|---|
| 渠道单边-支付 | 晚到支付 / 无主交易 / 单号迁移 | 本地 CLOSED 单、同金额同时间单、`mch_order_no` 前缀 | 补记 / 原路退款 / 转人工 |
| 渠道单边-退款 | 商户后台手动退 / 平台漏记 | 退款单号、原支付单、渠道退款查询 | 补退款事实 / 转人工 |
| 金额不符 | 优惠口径 / 部分退款累计 / 重复支付 | 账单各金额列、支付单、退款单 | 调规则 / 人工核 |
| 状态不符 | 回调丢失 / 补单未跑 / MQ 积压 | 本地状态、MQ 记录、渠道查单 | 补单 |
| 平台单边 | 账单延迟 / 跨日 / 虚假成功 | 渠道查单、账单日期、成功时间 | 等待 / 补差异 / 冻结 |
| 重复扣款 | 业务重复下单 / 渠道重试 | 同 `mch_order_no` 多单、渠道交易号 | 退多余 |
| 重复账单行 | 渠道文件重复 | 同交易号多行、`row_hash` | 忽略 |
| 退款累计不平 | 并发回写 / 事务回滚 | 退款单列表、支付单累计、账单退款行 | 重算 / 冲正 |

这份表就是 agent 的“诊断手册”，也是 eval 的标注依据。

---

## 4. 架构

```text
对账跑批（确定性）
   └─ 生成 recon_diff
          │
          ▼
   差异事件（P0 立即，P1 批量）
          │
          ▼
   Agent 编排器（Java/Spring AI）
     ├─ 组装上下文：diff + 明细 + 订单 + 历史相似 + 诊断手册
     ├─ 规划：还需要哪些证据
     ├─ 调用只读工具（5～8 个）
     ├─ 结构化输出 Diagnosis
     └─ 写 agent_diagnosis + 建议动作
          │
          ▼
   人工审批（运营后台）
          │
          ▼
   现有确定性接口执行（状态机 CAS）
          │
          ▼
   复核阶段自动关闭差异
```

**关键：agent 和修复之间隔一道审批，修复仍然走原来的状态机，不新增写路径。**

---

## 5. 工具清单（全部只读）

| 工具 | 参数 | 返回 | 数据源 |
|---|---|---|---|
| `get_diff` | `diff_id` | 差异详情、两侧金额、状态 | `recon_diff` |
| `get_bill_detail` | `detail_id` | 原始账单行、`raw_json` | `recon_bill_detail` |
| `get_pay_order` | `pay_order_id` | 支付单全字段 | `t_pay_order` |
| `get_refund_order` | `refund_order_id` | 退款单全字段 | `t_refund_order` |
| `search_pay_orders` | `mch_no, amount, time_range, mch_order_no?` | 候选单列表（最多 10 条） | `t_pay_order` |
| `query_channel` | `pay_order_id` | 支付宝实时状态 | `alipay.trade.query` |
| `list_similar_diffs` | `diff_type, biz_type, days` | 历史相似差异 + 处理结论 | `recon_diff` |
| `get_diagnosis_rule` | `diff_type` | 该类差异的处置规则 | 诊断手册（Skill） |

工具设计原则：

- **参数由代码校验**，`mch_no` 从上下文注入，不让模型传
- 返回结构化 JSON，不返回大段文本
- 查不到就返回 `not_found`，不要让模型猜
- 每个工具都有超时和降级

---

## 6. 上下文怎么组织

分四层，不要一股脑塞：

| 层 | 内容 | 大小 |
|---|---|---|
| 系统提示 | 角色、铁律、输出 schema | 固定 |
| 诊断手册（Skill） | 8 类差异的判定规则、证据要求 | 按 `diff_type` 加载 |
| 任务上下文 | 当前 diff、账单行、支付/退款单 | 每单不同 |
| 工具结果 | 按需查询，超长截断 | 动态 |

**铁律写进系统提示：**

1. 结论必须引用工具返回的事实，不能自己推断
2. 证据不足时输出 `root_cause=UNKNOWN`，不许猜
3. 不许建议“直接退款”“直接改库”
4. 不许编造单号、金额、时间

---

## 7. 输出 schema

```java
record Diagnosis(
    String diffId,
    RootCause rootCause,       // 枚举，8 类 + UNKNOWN
    double confidence,         // 0~1
    List<Evidence> evidence,   // 每条含 tool + fact + 字段值
    Action proposedAction,     // 枚举：补单/补退款/忽略/退款/转人工/调规则
    String risk,               // 不处理会怎样
    String promptVersion
) {}
```

用 Spring AI 的 structured output 直接映射成对象，不要让模型输出自由文本再解析。

---

## 8. Eval 怎么做（简历最缺的部分）

**数据集**：40 条构造差异，8 类各 5 条，每条人工标注：

- `root_cause`
- `required_evidence`（必须查到哪几条事实）
- `expected_action`
- `forbidden_action`（比如“不许建议直接退款”）

**指标**：

| 指标 | 目标 |
|---|---|
| 根因准确率 | ≥ 80% |
| 证据完整率 | ≥ 90% |
| 危险动作建议率 | **0** |
| 平均工具调用次数 | ≤ 6 |
| P95 延迟 | ≤ 30 秒 |
| 单次成本 | ≤ ¥0.1 |

**跑法**：JUnit 参数化测试 + 黄金集 JSON；每次改 prompt 或工具，全量回归。线上把人工最终结论回流，补充黄金集。

---

## 9. 四周落地计划

| 周 | 产出 | 验收 |
|---|---|---|
| 1 | 8 类诊断手册 + 40 条黄金样本 + 表结构 | 人工按手册能一致地判 |
| 2 | 8 个只读工具 + 上下文组装 | 每个工具单测通过，能查真实数据 |
| 3 | agent 循环 + 结构化输出 + `agent_diagnosis` 落库 | 跑通 10 条，人工看结论 |
| 4 | 审批 + 执行 + eval + 指标看板 | 黄金集准确率 ≥ 80%，危险动作 0 |

---

## 10. 技术选型

- **语言**：Java 17 + Spring Boot 3 + Spring AI 1.x。理由：工具都在现有 Java 服务里，不用重写；面试故事是“在支付中心内落地 agent”，不是“另起一个 demo”
- **模型**：DeepSeek 或 OpenAI 兼容端点，便宜、中文好；公司网络不通就在个人电脑跑
- **协议**：MVP 用进程内 function calling；工具稳定后再包一层 MCP Server，让 Claude Code / DSH 也能调
- **存储**：`agent_diagnosis`、`agent_tool_call` 两张表，记录入参、证据、token、耗时，支持回放
- **观测**：日志带 `diff_id` + `trace_id`；token、工具次数、延迟入库

### 建议的表结构

```sql
CREATE TABLE `agent_diagnosis` (
  `id`             BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `diff_id`        BIGINT UNSIGNED NOT NULL,
  `model`          VARCHAR(64)  NOT NULL DEFAULT '',
  `prompt_version` VARCHAR(32)  NOT NULL DEFAULT '',
  `root_cause`     VARCHAR(32)  NOT NULL DEFAULT 'UNKNOWN',
  `confidence`     DECIMAL(5,4) NOT NULL DEFAULT 0,
  `evidence_json`  JSON         DEFAULT NULL,
  `proposed_action` VARCHAR(32) NOT NULL DEFAULT 'MANUAL',
  `risk`           VARCHAR(512) NOT NULL DEFAULT '',
  `state`          TINYINT      NOT NULL DEFAULT 0 COMMENT '0 待审批 1 已批准 2 已驳回 3 已执行',
  `tokens_in`      INT          NOT NULL DEFAULT 0,
  `tokens_out`     INT          NOT NULL DEFAULT 0,
  `latency_ms`     INT          NOT NULL DEFAULT 0,
  `created_at`     TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (`id`),
  KEY `idx_diff` (`diff_id`),
  KEY `idx_state` (`state`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='agent 诊断结果';

CREATE TABLE `agent_tool_call` (
  `id`            BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `diagnosis_id`  BIGINT UNSIGNED NOT NULL,
  `tool_name`     VARCHAR(64)  NOT NULL,
  `args_json`     JSON         DEFAULT NULL,
  `result_digest` VARCHAR(1024) NOT NULL DEFAULT '',
  `latency_ms`    INT          NOT NULL DEFAULT 0,
  `created_at`    TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  PRIMARY KEY (`id`),
  KEY `idx_diag` (`diagnosis_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='agent 工具调用审计';
```

---

## 11. 需要先确认三件事

1. **LLM API**：公司网络能不能调外部 API？如果只能个人电脑跑，MVP 就在本地做，不影响设计。
2. **实现语言**：建议 Java + Spring AI；如果更想练 Python 生态（LangGraph/Agents SDK），就把 agent 做成独立服务，通过 HTTP 调 Java 工具。
3. **MVP 范围**：只做“诊断 + 建议”（建议这个），还是连“审批后自动执行”一起做。

---

## 附：和现有对账系统的关系

| 层 | 职责 | 是否确定性 |
|---|---|---|
| 对账跑批 | 下载、解析、匹配、生成差异 | 是 |
| 差异工单 | 生命周期、owner、超期 | 是 |
| 诊断 agent | 查证据、归因、建议 | 否（LLM） |
| 审批 | 人工确认 | — |
| 修复执行 | 状态机 CAS、补单、补退款 | 是 |
| 复核 | 验证修复、自动关闭差异 | 是 |

**agent 是旁路，不是主链路。它挂了，对账照常跑。**
