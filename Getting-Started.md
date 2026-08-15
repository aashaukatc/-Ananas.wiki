# 🍍 Getting Started with Ananas

> **Build from anywhere. Route intelligence everywhere.**

Ananas is a cloud-native autonomous software engineering workspace designed for developers who want powerful AI-assisted coding without depending on a local GPU or expensive development workstation.

The default Ananas workflow combines **GitHub Codespaces**, **Continue**, **NVIDIA Nemotron**, **OpenRouter**, **LiteLLM**, **GitHub Actions**, and optional **Google Cloud** infrastructure into a portable development environment.

---

## What You Need

To begin with Ananas you need:

- a GitHub account
- access to the Ananas repository
- a modern web browser
- a GitHub Codespace
- an NVIDIA API credential for the primary AI route
- an OpenRouter credential if you want the fallback route

Google Cloud is optional during normal development.

---

## Recommended Path

Ananas follows a **Codespaces-first** model.

The normal workflow is:

```text
GitHub Repository
      ↓
GitHub Codespace
      ↓
VS Code + Continue
      ↓
Remote AI inference
      ↓
NVIDIA Nemotron / OpenRouter