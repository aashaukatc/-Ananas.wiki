# 🧠 AI Models and Routing in Ananas

Ananas treats AI models as **replaceable infrastructure components**, not permanent architectural dependencies.

The initial routing strategy uses NVIDIA Nemotron as the primary reasoning and coding route with OpenRouter as an alternate or fallback route.

LiteLLM provides the provider-neutral gateway on the persistent workspace architecture.

---

## Routing Philosophy

```text
Developer intent
      ↓
Agent / Continue
      ↓
Routing policy
      ↓
Primary model
      │
      ├── success → result
      │
      └── failure / policy trigger
                    ↓
                 fallback