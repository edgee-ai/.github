[![Edgee — Reflex Models for AI agents](https://github.com/user-attachments/assets/27a39fed-167a-4d23-98f2-725ff1076804)](https://www.edgee.ai/)

## AI agents can reason. Now they need reflexes.

We build **Reflex Models** that supervise AI agents as they work. Our first model,
[**Reflex Code**](https://huggingface.co/edgee/reflex-code), is a 0.6B open-weight
classifier for coding agents.

**[Try the playground](https://huggingface.co/spaces/edgee/reflex-code)** · [Run locally](https://github.com/edgee-ai/edgee#quickstart) · [Read the research](https://www.edgee.ai/research)

### When should a coding agent switch models?

An agent says it fixed a checkout bug. Compare two replies from the developer.

- “That fixed it. Can you add a regression test?” → **Refinement**
- “I retried checkout after a timeout and still got charged twice.” → **Correction**

Reflex Code rates both requests `medium` in complexity. Developer feedback gives your
router a reason to try a stronger model on the second request. **You set the policy.**

### Build with Edgee

- **[Edgee CLI](https://github.com/edgee-ai/edgee)** — Run Reflex Code on your machine or launch Claude Code, Codex, Cursor and [other agents](https://github.com/edgee-ai/edgee#supported-agents) through Edgee Gateway.
- **[Reflex Code on Hugging Face](https://huggingface.co/edgee/reflex-code#use-in-python)** — Run the model in Python under Apache 2.0. Inspect task type, complexity, developer feedback and [data sensitivity](https://huggingface.co/edgee/reflex-code#data-sensitivity) before choosing a model.
- **[Edgee Gateway](https://www.edgee.ai/gateway)** — Set routing rules, manage provider access and track usage across your team. Integrate with [Python](https://github.com/edgee-ai/python-sdk), [TypeScript](https://github.com/edgee-ai/typescript-sdk), [Go](https://github.com/edgee-ai/go-sdk) or [Rust](https://github.com/edgee-ai/rust-sdk).

[Documentation](https://www.edgee.ai/docs/introduction) · [Hugging Face](https://huggingface.co/edgee) · [Discord](https://www.edgee.ai/discord)
