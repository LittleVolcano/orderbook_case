# Orderbook Case Repository Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 根据已批准的 spec，搭建一个只承载撮合测试 case 文档与 fixture 的仓库骨架，并在 `README.md` 中明确未来如何扩展到多个撮合引擎实现。

**Architecture:** 仓库采用文档优先的结构。根目录 `README.md` 负责解释仓库目标、边界和未来扩展约定，`docs/scenarios.md` 负责维护一级情景分类与详细 case 索引，`cases/` 与 `fixtures/` 负责承载按分类组织的 Markdown case 文档和 YAML fixture。本次不创建任何实际撮合引擎实现代码，只在说明文档中保留未来扩展到 `engines/` 的约定。

**Tech Stack:** Markdown、YAML、Git、shell 校验命令

## Global Constraints

- 只考虑单个现货品种。
- 只关注订单簿推演。
- 支持的订单动作只包括限价单提交、市价单提交、撤单。
- 一个详细 case 只对应一次订单动作。
- 每个 case 的预期输出至少包含最终订单簿状态和本次动作产生的成交明细。
- 本次只建设 case 文档、fixture 和说明文档，不新增具体引擎实现。
- `README.md` 需要说明未来如何扩展到 `engines/`，但本次不创建实际引擎实现目录。

---

## File Structure

- Modify: `README.md`
  - 用中文重写仓库说明，替换初始化占位内容。
- Create: `docs/scenarios.md`
  - 建立一级情景分类总览和详细 case 索引骨架。
- Create: `cases/limit_order_book_entry/.gitkeep`
- Create: `cases/limit_order_immediate_match/.gitkeep`
- Create: `cases/market_order_immediate_match/.gitkeep`
- Create: `cases/price_time_priority/.gitkeep`
- Create: `cases/multi_level_sweep_and_remainder/.gitkeep`
- Create: `cases/cancel_order/.gitkeep`
- Create: `fixtures/limit_order_book_entry/.gitkeep`
- Create: `fixtures/limit_order_immediate_match/.gitkeep`
- Create: `fixtures/market_order_immediate_match/.gitkeep`
- Create: `fixtures/price_time_priority/.gitkeep`
- Create: `fixtures/multi_level_sweep_and_remainder/.gitkeep`
- Create: `fixtures/cancel_order/.gitkeep`

### Task 1: 重写仓库根 README

**Files:**
- Modify: `README.md`

**Interfaces:**
- Consumes: `docs/superpowers/specs/2026-07-11-orderbook-case-design.md`
- Produces: `README.md` 中的 `仓库目标`、`本次范围`、`目录说明`、`新增 case`、`未来扩展` 五个核心部分

- [ ] **Step 1: 写出 README 验收清单**

```text
README 必须明确说明以下内容：
1. 当前仓库只承载撮合测试 case 文档、fixture 和说明文档。
2. 当前范围限定为单个现货品种、订单簿推演、限价单/市价单/撤单。
3. `cases/`、`fixtures/`、`docs/scenarios.md` 的用途。
4. 后续如何扩展到 `engines/`，但本次不创建实现代码。
5. 如何新增一个 case，并保持 Markdown 文档和 YAML fixture 一一对应。
```

- [ ] **Step 2: 运行校验，确认当前 README 还不满足要求**

Run: `rg -n "仓库目标|本次范围|目录说明|新增 case|未来扩展" README.md`

Expected: 退出码非 0，因为当前 `README.md` 只有初始化占位内容，还没有上述章节。

- [ ] **Step 3: 写入最小可用的 README 实现**

````markdown
# orderbook_case

## 仓库目标

这个仓库用于沉淀单个现货品种的撮合引擎测试 case。

当前仓库重点保存两类资产：

- 面向人工评审的 case 文档
- 面向后续程序化消费的 YAML fixture

本次不包含任何具体撮合引擎实现代码，但会在文档中说明未来如何把多个撮合引擎实现放入同一个仓库。

## 本次范围

- 只考虑单个现货品种
- 只关注订单簿推演
- 支持的订单动作：
  - 限价单提交
  - 市价单提交
  - 撤单
- 一个详细 case 只对应一次订单动作
- 每个 case 的预期输出至少包含：
  - 最终订单簿状态
  - 本次动作产生的成交明细

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `README.md` | 仓库总说明，解释目标、范围和扩展方式 |
| `docs/scenarios.md` | 情景分类总索引，先列一级分类，再挂详细 case |
| `cases/` | 按分类存放 Markdown case 文档 |
| `fixtures/` | 按分类存放 YAML 输入与预期输出 |
| `docs/superpowers/specs/` | 设计 spec 文档 |
| `docs/superpowers/plans/` | 实施计划文档 |
| `engines/` | 未来扩展目录，用于放多个撮合引擎实现；本次不创建 |

## 新增 case 的步骤

1. 在 `docs/scenarios.md` 中找到对应一级分类。
2. 在对应分类下补一条详细 case 索引记录。
3. 在 `cases/<category>/` 下新增一个 Markdown case 文档。
4. 在 `fixtures/<category>/` 下新增一个同名 YAML fixture。
5. 保持 `case_id`、场景描述、输入输出结构一致。

Markdown case 文档建议包含以下字段：

- `case_id`
- `title`
- `category`
- `rule_focus`
- `precondition`
- `action`
- `expected_result_summary`
- `fixture`
- `notes`

YAML fixture 建议包含以下字段：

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

## 未来扩展

后续如果要在同一个仓库中加入多个撮合引擎实现，建议使用以下目录约定：

```text
engines/
└── <engine-name>/
```

新增引擎实现时不应改动 `cases/` 和 `fixtures/` 的目录结构，而应让多个实现共用同一套 case 资产。
````

- [ ] **Step 4: 运行校验，确认 README 已覆盖目标信息**

Run: `rg -n "仓库目标|本次范围|目录说明|新增 case|未来扩展|docs/scenarios.md|engines/" README.md`

Expected: 能找到上述标题和关键路径，命令退出码为 0。

- [ ] **Step 5: 提交 README 修改**

```bash
git add README.md
git commit -m "docs: rewrite repository README for orderbook cases"
```

### Task 2: 创建情景分类总索引

**Files:**
- Create: `docs/scenarios.md`

**Interfaces:**
- Consumes: `docs/superpowers/specs/2026-07-11-orderbook-case-design.md`
- Produces: `docs/scenarios.md` 中的 6 个一级情景分类区块，以及每个区块下的详细 case 索引表头

- [ ] **Step 1: 写出 `docs/scenarios.md` 验收清单**

```text
docs/scenarios.md 必须满足：
1. 明确说明这是一级情景分类与详细 case 索引。
2. 包含 6 个固定一级分类：
   - limit_order_book_entry
   - limit_order_immediate_match
   - market_order_immediate_match
   - price_time_priority
   - multi_level_sweep_and_remainder
   - cancel_order
3. 每个分类都要有中文说明和“建议覆盖”列表。
4. 每个分类下都要预留统一字段的 case 索引表：
   case_id / 标题 / rule_focus / fixture / status
```

- [ ] **Step 2: 运行校验，确认索引文件尚不存在**

Run: `ls docs/scenarios.md`

Expected: 输出 `No such file or directory` 并返回非 0，说明该索引文件尚未创建。

- [ ] **Step 3: 写入最小可用的情景索引文档**

```markdown
# 撮合情景索引

这个文档用于维护一级情景分类，以及每个分类下的详细 case 索引。

## 使用约定

- 先按一级情景分类归档，再补详细 case。
- 一个详细 case 只描述一次订单动作。
- `status` 建议使用：`backlog`、`draft`、`reviewed`。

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
| 待补充 | - | 不立即成交的限价单入簿 | - | backlog |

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
| 待补充 | - | 限价单立即撮合 | - | backlog |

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
| 待补充 | - | 市价单立即撮合 | - | backlog |

## 4. price_time_priority

说明：专门验证价格优先与时间优先规则。

建议覆盖：

- 更优价格优先成交
- 同价位先挂单先成交
- 同价位后挂单排队在后
- 同价多笔挂单连续撮合时保持时间顺序

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| 待补充 | - | 价格优先与时间优先 | - | backlog |

## 5. multi_level_sweep_and_remainder

说明：专门验证跨档扫单与剩余处理。

建议覆盖：

- 限价单跨多档扫单后剩余挂单
- 限价单扫到价格边界即停止
- 市价单扫完全部可成交深度后停止
- 多档成交后最终订单簿状态正确

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| 待补充 | - | 跨档扫单与剩余处理 | - | backlog |

## 6. cancel_order

说明：专门验证订单从订单簿中移除。

建议覆盖：

- 撤掉未成交挂单
- 撤掉部分成交后的剩余挂单
- 撤掉非最优价挂单
- 撤单后最优价变化正确

| case_id | 标题 | rule_focus | fixture | status |
| --- | --- | --- | --- | --- |
| 待补充 | - | 撤单与订单簿更新 | - | backlog |
```

- [ ] **Step 4: 运行校验，确认索引文档包含全部分类**

Run: `rg -n "^## 1\\. limit_order_book_entry|^## 2\\. limit_order_immediate_match|^## 3\\. market_order_immediate_match|^## 4\\. price_time_priority|^## 5\\. multi_level_sweep_and_remainder|^## 6\\. cancel_order|case_id \\| 标题 \\| rule_focus \\| fixture \\| status" docs/scenarios.md`

Expected: 六个一级分类标题和统一表头都被检出，命令退出码为 0。

- [ ] **Step 5: 提交情景索引文档**

```bash
git add docs/scenarios.md
git commit -m "docs: add orderbook scenario index"
```

### Task 3: 建立分类目录骨架

**Files:**
- Create: `cases/limit_order_book_entry/.gitkeep`
- Create: `cases/limit_order_immediate_match/.gitkeep`
- Create: `cases/market_order_immediate_match/.gitkeep`
- Create: `cases/price_time_priority/.gitkeep`
- Create: `cases/multi_level_sweep_and_remainder/.gitkeep`
- Create: `cases/cancel_order/.gitkeep`
- Create: `fixtures/limit_order_book_entry/.gitkeep`
- Create: `fixtures/limit_order_immediate_match/.gitkeep`
- Create: `fixtures/market_order_immediate_match/.gitkeep`
- Create: `fixtures/price_time_priority/.gitkeep`
- Create: `fixtures/multi_level_sweep_and_remainder/.gitkeep`
- Create: `fixtures/cancel_order/.gitkeep`

**Interfaces:**
- Consumes: `docs/scenarios.md` 中定义的 6 个一级分类名
- Produces: `cases/` 和 `fixtures/` 下按分类跟踪的空目录，为后续新增具体 case 做准备

- [ ] **Step 1: 写出目录骨架验收清单**

```text
必须存在以下目录并被 Git 跟踪：

cases/
  limit_order_book_entry/
  limit_order_immediate_match/
  market_order_immediate_match/
  price_time_priority/
  multi_level_sweep_and_remainder/
  cancel_order/

fixtures/
  limit_order_book_entry/
  limit_order_immediate_match/
  market_order_immediate_match/
  price_time_priority/
  multi_level_sweep_and_remainder/
  cancel_order/
```

- [ ] **Step 2: 运行校验，确认目录骨架尚未建立**

Run: `test -d cases && test -d fixtures`

Expected: 返回非 0，因为当前仓库里还没有 `cases/` 和 `fixtures/` 目录。

- [ ] **Step 3: 创建目录及 `.gitkeep` 占位文件**

```bash
mkdir -p \
  cases/limit_order_book_entry \
  cases/limit_order_immediate_match \
  cases/market_order_immediate_match \
  cases/price_time_priority \
  cases/multi_level_sweep_and_remainder \
  cases/cancel_order \
  fixtures/limit_order_book_entry \
  fixtures/limit_order_immediate_match \
  fixtures/market_order_immediate_match \
  fixtures/price_time_priority \
  fixtures/multi_level_sweep_and_remainder \
  fixtures/cancel_order

touch \
  cases/limit_order_book_entry/.gitkeep \
  cases/limit_order_immediate_match/.gitkeep \
  cases/market_order_immediate_match/.gitkeep \
  cases/price_time_priority/.gitkeep \
  cases/multi_level_sweep_and_remainder/.gitkeep \
  cases/cancel_order/.gitkeep \
  fixtures/limit_order_book_entry/.gitkeep \
  fixtures/limit_order_immediate_match/.gitkeep \
  fixtures/market_order_immediate_match/.gitkeep \
  fixtures/price_time_priority/.gitkeep \
  fixtures/multi_level_sweep_and_remainder/.gitkeep \
  fixtures/cancel_order/.gitkeep
```

- [ ] **Step 4: 运行校验，确认目录骨架完整可追踪**

Run: `find cases fixtures -maxdepth 2 -type f | sort`

Expected:

```text
cases/cancel_order/.gitkeep
cases/limit_order_book_entry/.gitkeep
cases/limit_order_immediate_match/.gitkeep
cases/market_order_immediate_match/.gitkeep
cases/multi_level_sweep_and_remainder/.gitkeep
cases/price_time_priority/.gitkeep
fixtures/cancel_order/.gitkeep
fixtures/limit_order_book_entry/.gitkeep
fixtures/limit_order_immediate_match/.gitkeep
fixtures/market_order_immediate_match/.gitkeep
fixtures/multi_level_sweep_and_remainder/.gitkeep
fixtures/price_time_priority/.gitkeep
```

- [ ] **Step 5: 提交目录骨架**

```bash
git add cases fixtures
git commit -m "chore: scaffold case and fixture category directories"
```
