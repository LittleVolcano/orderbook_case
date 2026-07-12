# 撮合情景索引

这个文档用于维护 `集合竞价` 和 `连续竞价` 两大部分的详细 case 索引。

## 使用约定

- 先按撮合阶段归档，再补详细 case。
- 一个详细 case 只描述一次订单动作。
- `status` 建议使用：`draft`、`reviewed`。

## 集合竞价

说明：集合竞价阶段关注的是累计委托进入、统一撮合价确定，以及无交叉时的挂单保留。

建议覆盖：

- 进入集合竞价簿但尚未触发撮合的订单
- 统一撮合价在最大成交量下的确定
- 交叉不足时全部保留、不发生成交

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| AUC-ENTRY-001 | 集合竞价买单进入簿中 | 订单进入集合竞价簿但不立即成交 | fixtures/collection_auction/auc-entry-001.yaml | draft |
| AUC-PRICE-001 | 集合竞价最大成交量定价 | 统一撮合价与成交量确定 | fixtures/collection_auction/auc-price-001.yaml | draft |
| AUC-NOCROSS-001 | 集合竞价无交叉不成交 | 买卖盘无交叉时的挂单保留 | fixtures/collection_auction/auc-nocross-001.yaml | draft |

## 连续竞价

说明：连续竞价阶段关注的是价格优先、时间优先、立即撮合、跨档扫单和撤单。

建议覆盖：

- 被动挂单进入订单簿
- 限价单立即成交或部分成交
- 市价单连续扫单
- 同价位按时间优先撮合
- 撤单后盘口变化

## 1. limit_order_book_entry

说明：限价单进入订单簿，但不会立即成交。

建议覆盖：

- 空盘口挂买单
- 空盘口挂卖单
- 买单低于最优卖价被动挂入
- 卖单高于最优买价被动挂入
- 同价位订单追加到时间队列尾部

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| LMT-BOOK-001 | 被动买单挂入 | 不立即成交的限价单入簿 | fixtures/limit_order_book_entry/lmt-book-001.yaml | draft |

## 2. limit_order_immediate_match

说明：限价单进入后立即与对手盘撮合。

建议覆盖：

- 买限价单完全成交最优卖盘
- 买限价单部分成交后剩余挂单
- 卖限价单完全成交最优买盘
- 卖限价单部分成交后剩余挂单
- 限价单在自身价格边界停止撮合

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| LMT-MATCH-001 | 限价买单全额成交 | 限价单立即撮合 | fixtures/limit_order_immediate_match/lmt-match-001.yaml | draft |

## 3. market_order_immediate_match

说明：市价单立即吃掉对手盘流动性。

建议覆盖：

- 市价买单吃掉单档卖盘
- 市价买单连续扫过多档卖盘
- 市价卖单吃掉单档买盘
- 深度不足时市价单只成交可成交部分
- 空盘口下市价单无成交

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| MKT-MATCH-001 | 市价买单连续扫单 | 市价单立即撮合 | fixtures/market_order_immediate_match/mkt-match-001.yaml | draft |

## 4. price_time_priority

说明：专门验证价格优先与时间优先规则。

建议覆盖：

- 更优价格优先成交
- 同价位先挂单先成交
- 同价位后挂单排队在后
- 同价多笔挂单连续撮合时保持时间顺序

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| PRIO-001 | 同价位时间优先 | 价格优先与时间优先 | fixtures/price_time_priority/prio-001.yaml | draft |

## 5. multi_level_sweep_and_remainder

说明：专门验证跨档扫单与剩余处理。

建议覆盖：

- 限价单跨多档扫单后剩余挂单
- 限价单扫到价格边界即停止
- 市价单扫完全部可成交深度后停止
- 多档成交后最终订单簿状态正确

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| SWEEP-001 | 跨档扫单后剩余挂单 | 跨档扫单与剩余处理 | fixtures/multi_level_sweep_and_remainder/sweep-001.yaml | draft |

## 6. cancel_order

说明：专门验证订单从订单簿中移除。

建议覆盖：

- 撤掉未成交挂单
- 撤掉部分成交后的剩余挂单
- 撤掉非最优价挂单
- 撤单后最优价变化正确

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| CXL-001 | 撤单后最优价变化 | 撤单与订单簿更新 | fixtures/cancel_order/cxl-001.yaml | draft |
