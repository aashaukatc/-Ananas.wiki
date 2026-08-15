# 🖥️ Ananas Command Center

The **Ananas Command Center** is the operational web interface for the cloud-native autonomous software engineering workspace.

It complements the development editor.

It is not intended to replace VS Code or Continue.

---

## Purpose

The Command Center provides visibility into:

- workspace health
- autonomous tasks
- model routing
- provider status
- agent configuration
- installed skills
- benchmarks
- deployments
- cost controls
- infrastructure state

---

## Product Philosophy

The interface should feel like **developer infrastructure**, not a consumer chatbot.

Core characteristics:

- dark-first
- minimal
- operational
- high contrast
- information dense without clutter
- explicit system state
- clear failure visibility
- fast navigation

---

## Primary Product Areas

### Overview

Workspace health, routing state, tasks, upstream integrations, and key operational indicators.

### Tasks

Autonomous engineering jobs including:

- state
- retries
- logs
- artifacts
- execution results

### Agents

Agent roles and control boundaries including:

- permissions
- tools
- memory boundaries
- execution policies

### Models

Provider and model status including:

- NVIDIA primary route
- OpenRouter fallback
- latency
- cost
- reliability

### Skills

Portable skills and upstream provenance.

### Benchmarks

Reproducible engineering evaluations and model comparisons.

### Deployments

Google Cloud deployment targets and production-like validation.

### Settings

Policies, budgets, secret references, routing configuration, and upstream controls.

---

## Typical User Journey

```text
Open Ananas
      ↓
Inspect workspace health
      ↓
Create autonomous task
      ↓
Choose agent / execution policy
      ↓
Execute engineering workflow
      ↓
Observe logs and state
      ↓
Review result
      ↓
Benchmark / merge / deploy
      ↓
Persist decisions in GitHub