# ☁️ Google Cloud Workspace for Ananas

Google Cloud provides the **optional persistent infrastructure layer** for Ananas.

It is not the default editor environment.

Use Google Compute Engine when persistence, production-like Linux behavior, integration testing, networking, IAM, or deployment validation provides real value.

---

## When to Use Google Cloud

Good reasons include:

- persistent development services
- systemd testing
- production-like Linux behavior
- deployment targets
- network validation
- IAM validation
- long-running integration workloads
- persistent databases
- APIs that must survive Codespace shutdown

Do not create a VM merely because you need an editor.

---

## Recommended Architecture

```text
Browser
   │
 SSH / IAP tunnel
   │
   ▼
Google Compute Engine
   │
   ├── code-server : 127.0.0.1:8080
   │
   ├── Continue
   │
   └── LiteLLM : 127.0.0.1:4000
                 │
          ┌──────┴──────┐
          ▼             ▼
       NVIDIA       OpenRouter