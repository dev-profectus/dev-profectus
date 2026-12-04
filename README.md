<p align="center">
  <img src="https://raw.githubusercontent.com/dev-profectus/dev-profectus/main/assets/header.svg?v=4" alt="dev-profectus — Software Engineering, Self-Hosted Infrastructure &amp; Cybersecurity" width="100%" />
</p>

<p align="center">
  <img src="./assets/typing.svg" alt="Focus areas ticker" width="100%" />
</p>

<p align="center">
  <img src="./assets/pillars.svg" alt="Technical pillars" width="100%" />
</p>

---

### 📂 Featured Projects

| Project | Release | Focus | Highlights |
| :--- | :---: | :--- | :--- |
| **[bastion-os](https://github.com/dev-profectus/bastion-os)** | `v1.0.0` | Sovereign Personal Cloud + Local AI | Native **Tauri v2 + React 19** Windows client (`.exe`/`.msi`, `PT-PT`/`EN`), **mDNS**, **Ed25519 signed approvals**, `FastAPI` + SQLite WAL + HMAC queue, isolated host agent (`compose-guard` + rollback, AdGuard/Nextcloud, Restic AES-256), 3-tier AI guardrails &amp; Emergency Kit PDF |
| **[homelab](https://github.com/dev-profectus/homelab)** | `v1.0.0` | 24/7 Ubuntu Homelab &amp; IaC | `17` containers, zero-exposed-port **Caddy DNS-01 HTTPS**, AdGuard DNS, Tailscale Split DNS, 4-source Mini-SOC, Vaultwarden, Uptime Kuma + Beszel, Restic offsite backups, **5-role Ansible IaC**, Security CI (`6/6`) &amp; GPU WoL AI offloading |
| **[homelab-cockpit](https://github.com/dev-profectus/homelab-cockpit)** | `v1.0.0` | Observability Control Panel | `FastAPI` + `React 19 / TypeScript`, zero `/var/run/docker.sock`, live SVG sparklines, SMART/Restic/AdGuard/Mini-SOC telemetry, Prometheus `/api/metrics`, fail-closed GPU Wake-on-LAN &amp; non-root multi-stage GHCR image |
| **[compose-guard](https://github.com/dev-profectus/compose-guard)** | `v1.0.0` | Container Security Linter | Python CLI + reusable GitHub Action &amp; `pre-commit` hook (**17 CIS/CWE rules `CG001–CG017`**), `.compose-guard.yml`, `--list-rules`, 0–100 score, `SARIF 2.1.0` / `JSON` / `Markdown` &amp; non-root GHCR image |
| **[log-sentinel](https://github.com/dev-profectus/log-sentinel)** | `v1.0.0` | Deterministic Mini-SIEM | `FastAPI` + CLI parsing OpenSSH/PAM `sudo`, UFW, Caddy JSON &amp; AdGuard logs (**`LS001–LS006` mapped to MITRE ATT&amp;CK &amp; EU NIS2**), sliding windows, IP/CIDR allowlists, `/metrics/prometheus`, optional local Ollama triage &amp; GHCR image |
| **[btc-fee-light](https://github.com/dev-profectus/btc-fee-light)** | `v1.0.1` | Zero-Jargon Bitcoin Fee Monitor | 100% read-only / zero-custody **Bitcoin fee traffic light** (`EUR`/`USD`/`sats`, `PT-PT`/`EN`), 15-block `mempool.space` sparkline, Native SegWit UTXO consolidation calculator, `/api/metrics`, Telegram alerts &amp; `100/100` `compose-guard` GHCR image |
| **plataforma-nis2** | *Private* | EU NIS2 Compliance Platform | Cybersecurity maturity assessment &amp; risk management aligned with the EU NIS2 Directive (`FastAPI`, `React/TypeScript`, RAG Copilot) |

---

<p align="center">
  <sub>All public commits are cryptographically signed (<code>SSH Ed25519 Verified</code>) · Built with security-first defaults.</sub>
</p>
