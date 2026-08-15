# 🗺️ Ananas Roadmap

The Ananas roadmap moves from a reproducible development foundation toward a secure autonomous engineering platform.

The roadmap is evidence-driven.

Architecture should evolve only when the previous layer is sufficiently reliable.

---

## Phase 0 — Repository Foundation

Foundation work includes:

- public GitHub repository
- README
- Dev Container
- safe configuration templates
- bootstrap scripts
- health checks
- CI
- architecture documentation
- security documentation

This phase establishes GitHub as the project anchor.

---

## Phase 1 — AI Coding Workspace

Objectives include:

- provider credential configuration
- NVIDIA route validation
- OpenRouter route validation
- Continue integration
- model selection policy
- latency measurement
- token measurement
- task-success measurement

The goal is a reliable AI-assisted engineering environment before deeper autonomy.

---

## Phase 2 — Reproducible Agent Benchmark

Objectives include:

- controlled brownfield benchmark
- seeded defects
- hidden tests
- model comparisons
- time-to-passing-patch
- intervention tracking
- total cost tracking
- default-model adoption thresholds

---

## Phase 3 — Google Cloud Deployment Layer

Objectives include:

- dedicated cloud project
- least-privilege IAM
- deployment targets
- persistent services
- cost controls
- CI deployment gates

Infrastructure-as-code should be introduced once requirements are sufficiently stable.

---

## Phase 4 — Autonomous Engineering Loop

Target workflow:

```text
Issue / task
     ↓
Repository inspection
     ↓
Plan
     ↓
Modify
     ↓
Test
     ↓
Review
     ↓
Success?
  ↙       ↘
yes        no
 ↓          ↓
finish   rollback / retry / escalate