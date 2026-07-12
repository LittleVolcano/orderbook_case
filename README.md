# orderbook_case

## 仓库目标

这个仓库用于沉淀单个现货品种的撮合引擎测试 case。

当前仓库只承载三类内容：

- 撮合测试 case 文档
- YAML fixture
- 说明文档

本次不会加入任何撮合引擎实现代码；仓库只先把 case 资产和组织方式定下来，方便后续统一扩展。

## 本次范围

- 只考虑单个现货品种
- 只关注订单簿推演
- 支持的订单动作只有：
  - 限价单提交
  - 市价单提交
  - 撤单
- 每个详细 case 只描述一次订单动作
- 每个 case 的预期输出至少包含：
  - 最终订单簿状态
  - 本次动作产生的成交明细

## 目录说明

| 路径 | 说明 |
| --- | --- |
| `README.md` | 仓库总说明，定义目标、范围、目录和扩展方式 |
| `docs/scenarios.md` | 情景总索引，先列一级分类，再列详细 case |
| `cases/` | 存放按撮合阶段组织的 Markdown case 文档，当前分为 `collection_auction/` 和 `continuous_auction/` |
| `fixtures/` | 存放按撮合阶段组织的 YAML fixture，和 case 文档一一对应 |
| `docs/superpowers/specs/` | 设计 spec 文档 |
| `docs/superpowers/plans/` | 实施计划文档 |
| `engines/` | 未来扩展目录，用于放多个撮合引擎实现；本次不创建 |

## 新增 case

新增一个 case 时，保持 Markdown 文档和 YAML fixture 一一对应：

1. 先在 `docs/scenarios.md` 中找到对应的撮合阶段和 case。
2. 在 `cases/collection_auction/` 或 `cases/continuous_auction/` 下新增对应的 Markdown case 文档。
3. 在 `fixtures/collection_auction/` 或 `fixtures/continuous_auction/` 下新增同名 YAML fixture。
4. 确保两份文件里的 `case_id`、场景描述、输入和预期输出保持一致。

建议 Markdown case 文档包含这些字段：

- `case_id`
- `title`
- `category`
- `rule_focus`
- `precondition`
- `action`
- `expected_result_summary`
- `fixture`
- `notes`

建议 YAML fixture 包含这些字段：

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

如果后续要在同一个仓库中加入多个撮合引擎实现，建议统一放到：

```text
engines/
└── <engine-name>/
```

新增一个新的撮合引擎实现时，按下面的方式协作即可：

1. 先创建 `engines/<engine-name>/`，并把该引擎的实现保持在目录内部自包含。
2. `fixtures/` 继续作为共享的结构化输入和预期输出来源，供不同引擎复用。
3. `cases/` 继续作为面向人的规则说明和意图解释层，用来描述 case 背后的业务语义。
4. 新增引擎时不要调整 `cases/` 和 `fixtures/` 的目录布局，只是在现有资产上接入新的引擎实现。

这样做的原则是让 case 资产继续放在 `cases/` 和 `fixtures/` 中共用，而不是把实现代码混进 case 文档目录。当前任务不创建任何 `engines/` 下的实现代码，只保留这个扩展约定。
