# Hi, I'm guozhongk

Cyber security student (graduating June 2027) interested in how defensive
security and security development fit together — from security operations
and penetration testing practice to building the training platforms people
learn on. I am preparing for graduate study in cyber security, with a
growing focus on LLM agent security.

## What I work on

- **Security operations & testing** — internship experience in penetration
  testing and security operations, including authorized red-team exercise
  work and compliance-oriented security checks.
- **Security development** — full-stack development of a CTF / cyber-security
  training platform (Vue 3, Spring Boot, Docker, Redis, Prometheus),
  covering challenge environments and monitoring.
- **Research reading** — following recent work on LLM agents for security
  tasks and defenses against prompt injection.

## Selected projects

### AI & LLM Agent Security

| Project | What it does |
| --- | --- |
| [mcp-shield](https://github.com/guozhongk/mcp-shield) | Zero-dependency static & supply-chain security auditor for MCP configs, AI agent skills (`SKILL.md`), and server code with SARIF 2.1.0 output. |
| [ai-model-guard](https://github.com/guozhongk/ai-model-guard) | Static binary & bytecode supply-chain auditor for PyTorch/Pickle checkpoints (`pickletools`), Safetensors headers, and GGUF/Jinja2 chat-template SSTI with SARIF 2.1.0 output. |
| [llm-promptwall](https://github.com/guozhongk/llm-promptwall) | OpenAI/Ollama-compatible LLM security firewall proxy with Base64/Hex evasion unpacking, DLP secret redaction, SQLite audit telemetry, and an OWASP LLM Top 10 benchmark UI. |
| [rag-poison-bench](https://github.com/guozhongk/rag-poison-bench) | Offline reproducible Okapi BM25 RAG poisoning & context-isolation benchmark harness comparing 5 indirect injection classes across 3 defense tiers (ASR / Hit@K / MRR) + Web lab. |
| [agent-ctf-lab](https://github.com/guozhongk/agent-ctf-lab) | Interactive local-first CTF training arena for LLM agent security (direct override, Base64 WAF bypass, indirect RAG poisoning, MCP path traversal, Markdown OOB exfil) with live Blue-Team defense toggles. |
| [secrule-forge](https://github.com/guozhongk/secrule-forge) | Local-first Web Studio & CLI for forging, linting, and AI-refining ProjectDiscovery Nuclei v3 templates and SigmaHQ rules with MITRE ATT&CK mapping. |

### Defensive Security Tools

| Project | What it does |
| --- | --- |
| [auth-log-guard](https://github.com/guozhongk/auth-log-guard) | Detects SSH brute-force patterns in OpenSSH auth logs with sliding-window analysis; text/JSON reports, allowlists, CI-friendly exit codes. |
| [web-header-audit](https://github.com/guozhongk/web-header-audit) | Scores a site's security response headers and cookie flags (HSTS, CSP, frame protection, ...) with concrete fix suggestions. |
| [sec-paper-radar](https://github.com/guozhongk/sec-paper-radar) | Automated arXiv `cs.CR` / LLM agent security paper digest with topic grouping, BibTeX export, weekly Actions, and a live [GitHub Pages Web Radar](https://guozhongk.github.io/sec-paper-radar/). |

Lightweight, test-covered Python tools and local-first web workbenches with
CI — defensive by design, and meant to be read as much as run.

## Toolbox

Python · Java / Spring Boot · Vue 3 · Docker · Linux · Redis · Prometheus

## Currently

- Iterating on the LLM agent security and defensive tooling above, and
  contributing small fixes, tests, and detection rules to open-source
  security projects.
- Reading cyber-security papers weekly and writing up notes.
