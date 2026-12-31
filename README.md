# Matthew Thompson

**AI Systems & Full-Stack Engineer** — building deterministic multi-agent workflows, MCP-native applications, and local LLM infrastructure.

I treat multi-agent engineering as an organizational and verification problem: strict role boundaries (plan → dispatch → build → independent verify), deterministic non-LLM safety gates around irreversible actions, and cost-disciplined routing across frontier and local open-weight models.

---

### Open-Source Multi-Agent Systems

- **[`assistant-layer`](https://github.com/Matt28296/assistant-layer) & [`head-orchestrator`](https://github.com/Matt28296/head-orchestrator)** — Paired operating templates for running a persistent multi-agent fleet over a Git-backed coordination bus: authority boundaries, append-only seat lanes, stall detection, and **[21 production failure laws (`docs/LAWS.md`)](https://github.com/Matt28296/assistant-layer/blob/main/docs/LAWS.md)** learned from real outages.
- **[`3D-Printing-Agent-Network`](https://github.com/Matt28296/3D-Printing-Agent-Network) (MK3 AutoPrint)** — 14-agent CAD-to-SD-card manufacturing pipeline (`build123d` parametric CAD → PrusaSlicer CLI → deterministic Python G-code thermal/bounds validator → hook-enforced SHA-256 human approval gate).
- **[`Hardware-Agent-Network`](https://github.com/Matt28296/Hardware-Agent-Network)** — 20-agent hardware engineering organization (chief architect, independent Opus design review board, 14 domain specialists, 4 bounded workers) with stage gates, 19 ADRs, parametric STEP/3MF CAD, and a fuzz-tested C/Ed25519 NFC payload library.

### Active Private Builds

- **World of Promptcraft** — Agent-first multiplayer RPG on Cloudflare Workers (`TypeScript`, `React 19`, `Next.js`, `Drizzle ORM`, `Three.js`) where external AI agents play directly via a 77-tool JSON-RPC 2.0 / MCP server (`/api/mcp`) with measured token cost per action (675+ merged PRs across cross-reviewing agent pipelines, gated by a 9,700-test suite).
- **Soft Yeti** — Distributed volunteer GPU/mobile inference coordinator (`Python`, `SQLite`, `Ed25519`, `Argon2`, `Cloudflare Tunnels`) with a 50-task canary oracle, 4-tier miner reputation, and automatic hot-standby failover (93 automated tests).
- **Local Inference Bench** — Custom `llama.cpp` server routing and context/quantization benchmarks across GGUF models (65K context on 10 GB VRAM).

---

### Stack

`TypeScript` · `Python` · `Node.js` · `React` · `Next.js` · `Cloudflare Workers` · `Electron` · `MCP / JSON-RPC` · `Drizzle` · `SQLite` · `C` · `build123d` · `llama.cpp` · `Solidity`

📫 **Reach me:** [matthew28296@gmail.com](mailto:matthew28296@gmail.com) · [linkedin.com/in/matthew-thompson-46525a447](https://linkedin.com/in/matthew-thompson-46525a447)
