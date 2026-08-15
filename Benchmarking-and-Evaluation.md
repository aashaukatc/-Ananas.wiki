# 🧪 Ananas Benchmarking and Model Evaluation

Ananas does not choose AI coding models based on marketing claims.

Models must demonstrate useful engineering performance under controlled, reproducible conditions.

---

## Benchmark Objective

The benchmark asks:

> **Which model completes real software-engineering work correctly, autonomously, reliably, and economically?**

---

## Brownfield Engineering

Ananas favors brownfield tasks over isolated coding puzzles.

A brownfield benchmark requires the model to work inside an existing production-style repository.

This tests capabilities such as:

- repository inspection
- architecture understanding
- debugging
- concurrency
- regression prevention
- test design
- dependency awareness
- safe modification

---

## Example Benchmark Class

The initial benchmark centers on a FastAPI-style service containing deliberately seeded concurrency defects.

Tasks include:

- idempotent job creation
- protection against duplicate processing
- bounded retry behavior
- preservation of existing APIs
- concurrency tests
- full validation before success

---

## Scoring Categories

The benchmark evaluates areas such as:

| Category | Purpose |
|---|---|
| Functional correctness | Did the solution actually work? |
| Test quality | Did the model prove the fix? |
| Root-cause accuracy | Did it understand the problem? |
| Data integrity | Did it preserve safe behavior? |
| Autonomy | How much human intervention was required? |
| Efficiency | What latency and cost produced the result? |

---

## Metrics

Useful measurements include:

- time to first token
- time to first passing patch
- total wall-clock completion time
- input tokens
- output tokens
- API cost
- tool calls
- human interventions
- tests passed
- regressions introduced
- lines changed
- seeded defects discovered

---

## Fair-Run Protocol

Every model should receive equivalent conditions.

That means:

- same repository commit
- same prompt
- same tools
- same permissions
- same tests
- same runtime environment
- same network assumptions
- no cross-model context

Repeat runs and compare typical performance rather than selecting only the best result.

---

## Successful Tasks per Dollar

Cheap tokens are not useful when they repeatedly produce failed engineering work.

Ananas therefore values:

```text
successful engineering tasks
-----------------------------
 total inference cost