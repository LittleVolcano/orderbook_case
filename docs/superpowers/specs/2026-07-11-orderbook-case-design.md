# Orderbook Case Repository Design

## Goal

Create a repository for documenting matching-engine test cases for a single
spot trading pair. The repository should first organize large scenario
categories, then break each category into detailed cases. Each detailed case
should capture one order action, along with its structured input and expected
output.

## Scope

### In Scope

- Single spot symbol only
- Orderbook evolution only
- Order actions:
  - Limit order submission
  - Market order submission
  - Cancel order
- One detailed case equals one order action
- Expected output includes:
  - Final orderbook state
  - Trade details produced by that action

### Out of Scope

- Multi-symbol behavior
- Account balance checks
- Risk checks
- Execution reports and external notifications
- Matching-engine deployment or automation framework
- Long multi-step replay cases as the primary unit

## Repository Strategy

The repository should use a category-first documentation structure.

- A top-level index describes the scenario taxonomy.
- Each detailed case has a Markdown document for human-readable explanation.
- Each detailed case also has a structured YAML file for machine-readable
  inputs and expected outputs.

This structure optimizes for two goals at the same time:

- Reviewers can read and discuss cases quickly in Markdown.
- The data can later be reused for automation without rewriting the cases.

## Repository Layout

In the layout example below, angle-bracket path segments are naming templates,
not unresolved placeholders.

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

### File Responsibilities

- `README.md`
  - Explain repository purpose, scope boundaries, and authoring conventions.
- `docs/scenarios.md`
  - Act as the scenario index.
  - List large scenario categories first.
  - List detailed cases under each category.
- `cases/<category>/<case-id>.md`
  - Explain the business intent of one case.
  - Describe the rule being validated.
  - Reference the matching YAML fixture.
- `fixtures/<category>/<case-id>.yaml`
  - Store the structured initial orderbook, action, expected trades, and
    expected final orderbook.

## Scenario Taxonomy

The first-level scenario categories should be:

1. `limit_order_book_entry`
   - Limit order enters the book without immediate execution.
   - Examples: empty book insert, passive buy insert, passive sell insert,
     same-price queue append.

2. `limit_order_immediate_match`
   - Limit order immediately matches against the opposite side.
   - Examples: full fill, partial fill with remainder resting, single-level
     match, stop at price boundary.

3. `market_order_immediate_match`
   - Market order consumes resting liquidity immediately.
   - Examples: single-level fill, multi-level sweep, partial fill when depth
     is insufficient, no fill on empty book.

4. `price_time_priority`
   - Cases focused on matching priority rules.
   - Examples: better price executes first, earlier same-price order executes
     first, later same-price order queues behind.

5. `multi_level_sweep_and_remainder`
   - Cases focused on cross-level sweeping and remainder handling.
   - Examples: limit order sweeps multiple levels then rests, market order
     sweeps available depth and stops, final book state after partial sweep.

6. `cancel_order`
   - Cases focused on removing resting liquidity from the book.
   - Examples: cancel untouched order, cancel partially filled remainder,
     cancel non-best quote order, best quote changes after cancel.

These categories are intended to stay stable while detailed cases expand over
time.

## Detailed Case Unit

Each detailed case represents exactly one action.

### Allowed Detailed Case Shape

- One initial orderbook snapshot
- One incoming action
- One resulting trade list
- One resulting orderbook snapshot

### Why This Unit Size

- It keeps each rule isolated.
- It makes failures easy to locate later.
- It prevents long replay cases from mixing several rules together.

## Detailed Case Template

Each case should use the following logical fields:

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

### Markdown Case Document

Each `cases/<category>/<case-id>.md` file should contain:

1. Basic metadata
2. Plain-language scenario summary
3. Rule focus
4. Precondition summary
5. Action summary
6. Expected result summary
7. Fixture reference
8. Notes

### YAML Fixture Structure

Each `fixtures/<category>/<case-id>.yaml` file should use a stable structure
similar to:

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

## Naming Conventions

### Category Directory Names

Use lowercase snake_case names identical to the taxonomy values:

- `limit_order_book_entry`
- `limit_order_immediate_match`
- `market_order_immediate_match`
- `price_time_priority`
- `multi_level_sweep_and_remainder`
- `cancel_order`

### Case IDs

Use a short stable prefix plus a zero-padded sequence number.

Recommended prefixes:

- `LMT-BOOK-###`
- `LMT-MATCH-###`
- `MKT-MATCH-###`
- `PRIO-###`
- `SWEEP-###`
- `CXL-###`

Markdown and YAML filenames should use a lowercase slug derived from the case
meaning, while `case_id` remains the canonical identifier inside the content.

## Authoring Principles

- Prefer explicit snapshots over implied state.
- Keep one rule focus per case.
- Use stable field names across all fixtures.
- Keep Markdown concise and discussion-friendly.
- Keep YAML strict enough for later programmatic validation.
- Add new detailed cases under existing top-level categories whenever possible.

## Success Criteria

The repository design is successful if it supports the following workflow:

1. A reviewer can open `docs/scenarios.md` and understand the overall scenario
   map.
2. A reviewer can open one Markdown case and understand what rule it validates.
3. A reviewer or tool can open one YAML fixture and reconstruct the exact
   input and expected output.
4. New cases can be added without changing the first-level taxonomy unless a
   genuinely new scenario family appears.
