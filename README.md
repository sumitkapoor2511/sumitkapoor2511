# Hi, I'm Sumit Kapoor 👋
### Senior iOS Engineer & Mobile Solutions Architect | SwiftUI, Custom Swift SDKs & Full-Stack AI Systems

I design and ship **end-to-end mobile and AI architectures**—combining deep native iOS engineering (SwiftUI, Swift Concurrency, custom Swift SDKs, BLE hardware integrations, Core Data, audio/video playback, and payment gateways) with containerized backend APIs, vector search, and autonomous AI agent orchestration.

---

### 🏗️ Featured End-to-End AI Ecosystem

```text
+-----------------------+      OAuth2 JWT / REST / Multipart      +-----------------------+

|   Native iOS Client   | --------------------------------------> |  Nginx + FastAPI API  |
|  (SwiftUI + Keychain) |                                         |  (Python + SQLModel)  |
+-----------------------+                                         +-----------------------+

                                                                        |           |
                                                Cosine Vector (<=>)     |           |  Tool Calling
                                            +---------------------------+           +------------------+
                                            v                                                          v
                                  +-------------------+                                      +-------------------+

                                  |    PostgreSQL     |                                      |  n8n + Gemini AI  |
                                  |     pgvector      |                                      | Agent Orchestrator|
                                  +-------------------+                                      +-------------------+
```

* **[ai-agent-command-center-ios](https://github.com/sumitkapoor2511/ai-agent-command-center-ios)** — Native SwiftUI command center featuring iOS Keychain JWT persistence, live PostgreSQL task sync, `.fileImporter` PDF uploads, `450ms` debounced cosine-similarity search (`>= 62%`), and conversational agent control.
* **[ai-automation-platform](https://github.com/sumitkapoor2511/ai-automation-platform)** — Self-hosted FastAPI + `pgvector` + n8n + Google Gemini + Nginx stack featuring batch PDF embedding ingestion (`batchEmbedContents`), page-cited RAG Q&A, and an event-driven GitHub Issue-to-PR SDLC Autopilot with human-in-the-loop guardrails.
* **[ai-vibe-coding-blueprint](https://github.com/sumitkapoor2511/ai-vibe-coding-blueprint)** — Structured 6-file context engineering framework (`docs/` + `SKILL.md` playbooks) designed to enforce architectural rules, security boundaries, and zero code drift during AI-assisted development.

---

### 🛠️ Core Engineering Stack

* **Mobile & SDKs:** Swift, SwiftUI, UIKit, Swift Concurrency (`async/await`, `@MainActor`), Custom Swift SDKs, CoreBluetooth (BLE), AVFoundation (Audio/Video), Core Data, Keychain Security, StoreKit & Payment Gateways
* **Backend & AI Orchestration:** Python, FastAPI, SQLModel, PostgreSQL (`pgvector`), Google Gemini (`gemini-embedding-001` & Tool Calling), n8n Autonomous Workflows, Nginx, Docker Compose
* **Architecture & Delivery:** End-to-End System Design, REST & Webhook API Contracts, RAG Pipelines, Context-Driven AI SDLC (`docs/` + `skills/`), GitHub Actions & PR Automation

---

### 🤝 Let's Connect
* **LinkedIn:** (https://www.linkedin.com/in/sumit-kapoor-540a7421?utm_source=share_via&utm_content=profile&utm_medium=member_android)
* **Open to:** Senior iOS Engineer, Mobile Solutions Architect, and AI-Native Product Engineering roles & consulting
<!--
**sumitkapoor2511/sumitkapoor2511** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
