# 撮合引擎测试 Case 仓库设计

## 目标

建立一个用于沉淀撮合引擎测试 case 的仓库，范围限定为单个现货交易对。
仓库的组织方式应当先定义大的情景类型，再在每个情景类型下细分详细
case。每个详细 case 只描述一次订单动作，并同时提供结构化输入和预期
输出。

除了 case 文档与 fixture 之外，仓库还应支持后续放入多个撮合引擎实现，
并在 `README.md` 中清楚说明“测试 case 资产”和“引擎实现代码”这两类
内容在仓库中的定位与关系。

本次交付只覆盖 case 资产、说明文档和目录约定，不新增任何具体撮合引擎
实现代码。

## 范围

### 包含范围

- 只考虑单个现货品种
- 只关注订单簿推演
- 仓库后续可同时承载多个撮合引擎实现
- 本次只建设 case 文档、fixture 和说明文档，不新增具体引擎实现
- 支持的订单动作：
  - 限价单提交
  - 市价单提交
  - 撤单
- 一个详细 case 只对应一次订单动作
- 每个 case 的预期输出至少包含：
  - 最终订单簿状态
  - 本次动作产生的成交明细

### 不包含范围

- 多品种撮合行为
- 账户余额校验
- 风控校验
- 成交回报、外部通知等外围输出
- 本次新增任何具体撮合引擎实现代码
- 撮合引擎部署与自动化执行框架
- 以长序列回放为主要表达单元的 case

## 仓库策略

仓库采用“按分类优先组织文档”的方式。

- 顶层索引文档负责描述整体情景分类。
- 每个详细 case 都有一份 Markdown 文档，用于人读和评审。
- 每个详细 case 同时配套一份 YAML 文件，用于结构化保存输入与预期
  输出。
- 仓库预留独立目录用于放置多个撮合引擎实现，避免与 case 资产混放。

这样设计是为了同时满足两个目标：

- 评审者可以快速阅读和讨论 case 文档。
- 后续如果要把 case 接到自动化校验流程中，不需要重写输入输出数据。
- 多个撮合引擎实现可以共用同一套 case 资产，方便横向对比和回归验证。

## 仓库目录

下面的目录结构示意中，尖括号包裹的路径片段表示命名模板，不表示尚未
完成的占位内容。

```text
.
├── README.md
├── docs/
│   ├── scenarios.md
│   └── superpowers/
│       └── specs/
│           └── 2026-07-11-orderbook-case-design.md
├── cases/
│   └── <category>/
│       └── <case-id>.md
└── fixtures/
    └── <category>/
        └── <case-id>.yaml
```

后续如果需要在同一仓库中加入撮合引擎实现，推荐预留并使用如下扩展路径：

```text
engines/
└── <engine-name>/
```

### 文件职责

- `README.md`
  - 优先说明仓库的双重目标：沉淀测试 case，以及存放多个撮合引擎实现。
  - 说明主要目录分工，以及 case 资产和引擎实现之间的关系。
  - 说明范围边界、编写规范和后续扩展方式。
- `engines/<engine-name>/`
  - 作为后续扩展目录使用，本次不创建实际实现。
  - 未来存放某一个具体撮合引擎实现。
  - 各实现应尽量保持自包含，避免和 case 文档目录耦合。
- `docs/scenarios.md`
  - 作为情景总索引。
  - 先列出大的情景类型。
  - 再在每个类型下列出详细 case。
- `cases/<category>/<case-id>.md`
  - 描述单个 case 的业务意图。
  - 说明该 case 主要验证哪条规则。
  - 引用对应的 YAML fixture 文件。
- `fixtures/<category>/<case-id>.yaml`
  - 保存结构化的初始订单簿、订单动作、预期成交明细和预期最终订单簿。

## 情景分类

第一层情景类型建议固定为以下 6 类：

1. `limit_order_book_entry`
   - 限价单进入订单簿，但不会立即成交。
   - 例如：空盘口挂单、买单被动挂入、卖单被动挂入、同价位队尾追加。

2. `limit_order_immediate_match`
   - 限价单进入后立即与对手盘撮合。
   - 例如：完全成交、部分成交后剩余挂单、只吃掉单档、触达到价格边界后
     停止。

3. `market_order_immediate_match`
   - 市价单立即吃掉对手盘流动性。
   - 例如：单档完全成交、多档连续扫单、深度不足时只成交可成交部分、空
     盘口下无成交。

4. `price_time_priority`
   - 专门用于验证价格优先、时间优先规则。
   - 例如：更优价格先成交、同价先挂先成交、同价后挂排队在后。

5. `multi_level_sweep_and_remainder`
   - 专门用于验证跨档扫单和剩余处理。
   - 例如：限价单扫过多档后剩余挂单、市价单扫完可用深度即停止、部分成
     交后的订单簿剩余状态。

6. `cancel_order`
   - 专门用于验证订单从订单簿中移除的情景。
   - 例如：撤掉未成交挂单、撤掉部分成交后的剩余挂单、撤掉非最优价挂单、
     撤单后最优价变化。

这些一级分类应尽量保持稳定，后续新增 case 时优先挂到现有分类下，而不
是频繁新增顶层类型。

## 详细 Case 粒度

每个详细 case 只表示一次订单动作。

### 允许的详细 Case 结构

- 一个初始订单簿快照
- 一个订单动作
- 一组成交明细结果
- 一个最终订单簿快照

### 采用该粒度的原因

- 便于把规则隔离开来，减少 case 之间相互干扰。
- 后续如果发现异常，更容易定位是哪个动作、哪条规则出问题。
- 避免长序列回放把多条规则混在同一个 case 里，导致难以分类和复用。

## 详细 Case 模板

每个 case 应固定包含以下逻辑字段：

- `case_id`
- `title`
- `category`
- `rule_focus`
- `precondition`
- `initial_book`
- `action`
- `expected_trades`
- `expected_book`
- `notes`

### Markdown Case 文档

每个 `cases/<category>/<case-id>.md` 文件应包含：

1. 基本元信息
2. 场景摘要
3. 规则关注点
4. 前置条件摘要
5. 动作摘要
6. 预期结果摘要
7. 对应 fixture 路径
8. 备注

### YAML Fixture 结构

每个 `fixtures/<category>/<case-id>.yaml` 文件都应使用稳定的数据结构，
参考如下：

```yaml
case_id: LMT-MATCH-001
title: Buy limit order fully matches best ask
category: limit_order_immediate_match
rule_focus: Limit buy order crosses best ask and completes in one trade

precondition:
  symbol: BTC-USDT
  matching_rule: price-time-priority

initial_book:
  asks:
    - order_id: S1
      price: 101
      qty: 3
      ts: 1001
  bids:
    - order_id: B1
      price: 99
      qty: 2
      ts: 1000

action:
  type: submit_order
  order:
    order_id: B2
    side: buy
    order_type: limit
    price: 101
    qty: 3
    ts: 1002

expected_trades:
  - bid_order_id: B2
    ask_order_id: S1
    price: 101
    qty: 3

expected_book:
  asks: []
  bids:
    - order_id: B1
      price: 99
      qty: 2
      ts: 1000

notes:
  - Incoming order is fully filled immediately
  - Existing resting bid remains unchanged
```

## 命名约定

### 分类目录名

分类目录统一使用小写 snake_case，并与一级分类值保持一致：

- `limit_order_book_entry`
- `limit_order_immediate_match`
- `market_order_immediate_match`
- `price_time_priority`
- `multi_level_sweep_and_remainder`
- `cancel_order`

### Case ID

`case_id` 使用“固定前缀 + 三位递增编号”的方式。

推荐前缀如下：

- `LMT-BOOK-###`
- `LMT-MATCH-###`
- `MKT-MATCH-###`
- `PRIO-###`
- `SWEEP-###`
- `CXL-###`

Markdown 文件名和 YAML 文件名建议使用小写 slug，表达该 case 的语义；
而 `case_id` 作为内容中的主标识，保持稳定不变。

## 编写原则

- 尽量使用显式快照，不依赖隐含状态。
- 一个 case 只聚焦一条核心规则。
- 所有 fixture 使用稳定一致的字段名。
- Markdown 保持简洁，方便人工评审和讨论。
- YAML 结构保持严格，方便后续程序化消费与校验。
- case 资产目录与引擎实现目录明确分层，避免职责混杂。
- 新增 case 时，优先挂入已有一级分类，除非确实出现了新的情景家族。

## README 设计要求

`README.md` 应明确回答以下问题：

1. 这个仓库是做什么的。
2. 为什么后续可能在同一个仓库里同时存在 case 资产和多个撮合引擎实现。
3. `cases/`、`fixtures/`、`docs/` 分别存放什么，以及未来 `engines/` 用来放什
   么。
4. 如何新增一个 case。
5. 本次为什么不新增具体引擎实现。
6. 后续如何新增一个新的撮合引擎实现。
7. case 资产与引擎实现之间如何配合使用。

## 成功标准

如果这个仓库设计能够支持以下工作流，就说明设计是成功的：

1. 评审者打开 `docs/scenarios.md` 后，能够快速理解整体情景地图。
2. 评审者打开任意一个 Markdown case 后，能够理解该 case 想验证的规
   则。
3. 人或程序打开任意一个 YAML fixture 后，都能够重建准确的输入和预期
   输出。
4. 开发者打开 `README.md` 后，能够理解当前仓库本次只承载 case 资产，
   以及未来如何扩展到多个撮合引擎实现。
5. 后续新增详细 case 时，不需要频繁调整一级分类结构，除非真的出现新
   的规则域。
6. 后续新增一个撮合引擎实现时，不需要改动 case 目录结构，只需要在独
   立实现目录下补充代码和说明。
