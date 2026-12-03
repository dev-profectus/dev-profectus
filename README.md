# Hi, I'm dev-profectus 👋

**Computer Engineering** enthusiast focused on **Software Engineering, Self-Hosted Infrastructure, DevSecOps, and Cybersecurity**.

### 🚀 Focus Areas
- 🛡️ Practical defensive security, container hardening, and minimal attack surface design.
- ⚙️ Reproducible Linux infrastructure (`Ansible`, `Docker`, `Caddy`, `Tailscale`, `Restic`).
- 💻 Full-stack & native desktop security tooling (`Python`, `FastAPI`, `React`, `TypeScript`, `Rust`, `Tauri`, `GitHub Actions`).
- 🤖 Privacy-preserving local AI workflows (`Ollama` structured outputs, guardrailed action engines, RAG).

### 🛠️ Tech Stack
- **Languages:** Python, TypeScript, JavaScript, Rust, Java, SQL, Bash, PowerShell, C, C#
- **Backend, Web & Desktop:** FastAPI, Tauri v2, React 19, Vite, Tailwind CSS, Spring Boot (JWT), MariaDB / SQLite
- **Infrastructure & DevOps:** Linux (Ubuntu Server), Docker, Docker Compose, Ansible (IaC), Caddy (HTTPS DNS-01), GitHub Actions (DevSecOps), Uptime Kuma, Beszel, Portainer, systemd, Samba
- **Networking & Security:** Tailscale (WireGuard), Nebula Mesh, AdGuard Home (DoH), UFW, OpenSSH Hardening, Vaultwarden, Restic + Rclone
- **AI & Quality:** Ollama, Open WebUI, ChromaDB (RAG), pytest, Vitest, Ruff, Bandit, Trivy, Gitleaks

### 📂 Featured Projects
- **[bastion-os](https://github.com/dev-profectus/bastion-os)** (`v1.0.0`): Sovereign Personal Cloud Appliance managed by Local AI — zero-browser native **Tauri v2 + React 19** Windows client (`.exe`/`.msi` releases, `PT-PT`/`EN`) with real **mDNS auto-discovery** & **Ed25519 signed approvals**, unprivileged `FastAPI` core (`SQLite WAL`, HMAC-SHA256 queue, zero `docker.sock`), isolated host agent (`compose-guard` + rollback, live AdGuard/Nextcloud telemetry & Restic AES-256 backup/restore), **3-tier AI guardrails** (Ollama JSON Schema), SHA-256 audit chain, and printable Emergency Kit PDF.
- **[homelab](https://github.com/dev-profectus/homelab)** (`v1.0.0`): Self-hosted 24/7 Ubuntu homelab (`16` containers) featuring zero-exposed-port Caddy DNS-01 HTTPS (rotated JSON access logs), AdGuard DNS, Tailscale Split DNS, 4-source Mini-SOC alerting, Vaultwarden, Uptime Kuma v2 + Beszel observability, encrypted offsite Restic backups, **5-role Ansible IaC**, DevSecOps Security CI (`6/6`), and on-demand GPU Wake-on-LAN AI offloading.
- **[homelab-cockpit](https://github.com/dev-profectus/homelab-cockpit)** (`v1.0.0`): Full-stack Homelab Control Panel (`FastAPI` + `React 19 / TypeScript / Tailwind`) with zero `/var/run/docker.sock` exposure, real-time SVG sparklines, SMART/Restic/AdGuard/Mini-SOC telemetry, stale-collector alerts, Prometheus `/api/metrics`, fail-closed authenticated GPU Wake-on-LAN, Vitest suite, interactive demo mode, and non-root multi-stage GHCR image.
- **[compose-guard](https://github.com/dev-profectus/compose-guard)** (`v1.0.0`): Python CLI static security analyzer & reusable GitHub Action / `pre-commit` linter for `docker-compose.yml` files (**15 CIS Docker Benchmark & CWE rules `CG001–CG015`**), declarative `.compose-guard.yml`, 0–100 score, `text`/`json`/`SARIF 2.1.0`/`markdown` outputs, and non-root GHCR image.
- **[log-sentinel](https://github.com/dev-profectus/log-sentinel)** (`v1.0.0`): Deterministic Python Mini-SIEM & FastAPI service ingesting OpenSSH/PAM `sudo`, UFW, Caddy JSON, and AdGuard Home query logs (**`LS001–LS006` mapped to MITRE ATT&CK & EU NIS2** with sliding correlation windows, IP/CIDR allowlists, `/rules`, `/metrics`, optional local Ollama AI triage, and non-root GHCR image).
- **[btc-fee-light](https://github.com/dev-profectus/btc-fee-light)** (`v1.0.0`): Zero-jargon **Bitcoin network fee traffic light** in EUR/USD/sats (`FastAPI`, bilingual `PT-PT`/`EN`, strict CSP) — seeds live trend charts from the last 15 mined blocks (`mempool.space`), includes a Native SegWit UTXO consolidation calculator, Prometheus `/api/metrics`, optional Telegram green-light alerts, and a `100/100` `compose-guard` non-root GHCR image.
- **plataforma-nis2** *(Private)*: Cybersecurity compliance, maturity assessment, and risk management platform aligned with the EU NIS2 Directive (`FastAPI`, `React/TypeScript`, RAG Copilot).
