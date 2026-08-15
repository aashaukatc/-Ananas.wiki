# 🍍 Ananas

> **Cloud-native autonomous software engineering workspace.**

**Ananas** is an open, cloud-native workspace for autonomous software engineering using browser-based development, remote AI inference, provider-neutral model routing, reproducible benchmarks, and portable agent capabilities.

The project is designed around one simple idea:

> **Keep the developer workspace lightweight. Put intelligence where the best compute and models already live.**

---

## 🍍 What is Ananas?

Ananas combines:

- **GitHub** — permanent source of truth, version control, CI/CD, Issues, Discussions, Wiki, and project governance
- **GitHub Codespaces** — primary browser-based development environment
- **Continue** — open-source coding-agent interface
- **LiteLLM** — provider-neutral AI gateway, retry layer, routing, and failover
- **NVIDIA Nemotron** — primary remote reasoning and coding route
- **OpenRouter** — alternate provider and fallback route
- **Google Cloud** — optional persistent workspace, integration environment, deployment, and production-like workloads
- **Agent Skills + MCP** — portable capabilities and external-tool interoperability
- **Next.js + Tailwind CSS + Three.js** — Ananas Command Center and branded product interface

No local GPU is required.

A browser-capable laptop can be enough to work with the complete environment.

---

## 🧭 Architecture

```text
Browser / basic laptop
        │
        ├──────────────────────────────────────────────┐
        │                                              │
        ▼                                              ▼
GitHub Codespaces                             Google Compute Engine
PRIMARY WORKSPACE                             OPTIONAL / PERSISTENT
VS Code + Continue                            code-server + Continue
        │                                              │
        └───────────────────┬──────────────────────────┘
                            ▼
                      LiteLLM Gateway
                            │
                   ┌────────┴────────┐
                   ▼                 ▼
            NVIDIA Nemotron     OpenRouter
               primary           fallback

                  GitHub
          permanent source of truth
