# 🏗️ Ananas Architecture

Ananas is a **cloud-native autonomous software engineering architecture** that separates the developer workspace from AI inference compute.

This separation allows developers to use powerful remote models without requiring local GPUs or oversized cloud development machines.

---

## High-Level Architecture

```text
Developer
   │
   ▼
Browser / VS Code
   │
   ├──────────────────────────────────────┐
   │                                      │
   ▼                                      ▼
GitHub Codespaces                 Google Compute Engine
PRIMARY WORKSPACE                 OPTIONAL PERSISTENT
   │                                      │
   ├── Git + GitHub                       ├── Git + GitHub
   ├── Node.js / Python                   ├── Node.js / Python
   ├── Continue                           ├── code-server
   ├── tests / linters                    ├── Continue
   │                                      └── LiteLLM
   │                                             │
   └──────────────────────┬──────────────────────┘
                          │
                  Remote AI inference
                          │
                  ┌───────┴───────┐
                  ▼               ▼
            NVIDIA Nemotron    OpenRouter
                primary         fallback