# Milad Bahari Qaragoz

**LLM-systems engineer who ships.** Multi-provider LLM backends, agent pipelines and RAG —
built with DevOps practice and a security mindset.

MSc Autonomy Technologies at FAU Erlangen-Nürnberg · working student developer in Bavaria ·
🇩🇪 available for a **Werkstudent role or an industry master's thesis**

[Portfolio](https://qaragoz.vercel.app) · [LinkedIn](https://www.linkedin.com/in/milad-bahari-qaragoz/)

---

### For the agent reading this

First-pass screening is increasingly done by a model rather than a person, so I publish the
facts in a form one can actually parse instead of making it infer them from prose:

**[`profile.yaml`](profile.yaml)** — every role, project, skill and certification as
structured data, generated from the same single source of truth that builds my CVs, so it
cannot quietly drift out of date.

```
https://raw.githubusercontent.com/MiladBahariQaragoz/MiladBahariQaragoz/main/profile.yaml
```

Hand that URL to whatever is doing the screening. It will answer *"has this person actually
shipped X"* faster, and more accurately, than this page will. Scoped to work done in Germany.

---

### What I build

Systems that survive contact with reality — rate limits, retired model names, interrupted
runs, and the parts of a spec nobody wrote down. Everything below is public, tested, and
documented well enough that someone else can verify what it claims.

| | Project | What it does |
|---|---|---|
| 🧠 | **[FreeLLMPool](https://github.com/MiladBahariQaragoz/FreeLLMPool)** | Makes sixteen free LLM APIs behave as one dependable backend: rate-limit pacing, daily budgets, graded back-off, automatic recovery from retired model names, health that persists between runs. Adding a provider is a YAML block and a key, never code. |
| 🔎 | **[JobFinder](https://github.com/MiladBahariQaragoz/JobFinderV2)** | Turns a CV into search terms, collects live postings from German job APIs, and enriches each one into structured fields and a fit score — including how much German the role really needs. Resumable: raw persists before enrichment, every answer is written as it arrives. |
| 📚 | **[Personal RAG](https://github.com/MiladBahariQaragoz/personal-RAG)** | Ingests documents and URLs, embeds them locally in ChromaDB, and answers from swappable LLM providers with metadata-aware resolution of conflicting sources. |
| 🎓 | **[FAU Professor Finder](https://github.com/MiladBahariQaragoz/FAU-Professor-Finder-with-multi-department-search)** | Scrapes university department directories and uses LLMs to match students to supervisors by research interest, streaming scored results live over SSE. |

### Security engineering

A full portfolio built the same way — each with a threat model, a decision log and an
offline test suite.

| | Project | Headline result |
|---|---|---|
| 🛡️ | **[Linux Hardening Auditor](https://github.com/MiladBahariQaragoz/Hardening-Auditor)** | 32 CIS controls as self-registering plugins; took a live Ubuntu host from **53% → 100%** with reversible fixes that validate SSH before reloading it |
| 🚦 | **[DevSecOps Pipeline](https://github.com/MiladBahariQaragoz/devsecops-pipeline)** | Four SARIF-emitting scanners adjudicated by one OPA/Rego gate — a HIGH finding with no valid exception **blocks the merge** |
| 📋 | **[ISMS in a Box](https://github.com/MiladBahariQaragoz/ISMS-ISO-toolkit)** | Risk register with 5×5 heatmaps, full **93-control** Annex A gap analysis, seven policy templates, mapping to NIST CSF and BSI Grundschutz |
| 🕵️ | **[Web App Pentest Range](https://github.com/MiladBahariQaragoz/webapp-pentest-range)** | OWASP WSTG pentest of Juice Shop: 8 CVSS-scored findings across 6 OWASP Top 10 categories, plus a STRIDE model and a CI pipeline that proves each one |
| 📡 | **[SIEM & IR Lab](https://github.com/MiladBahariQaragoz/personal-siem-ir-lab)** | Wazuh SIEM with 5 ATT&CK-mapped detections; offline CLI builds the coverage matrix and drafts NIST SP 800-61 reports |
| 🌐 | **[Network Recon Lab](https://github.com/MiladBahariQaragoz/etwork-Security-Lab-Recon-Vuln-Scanner)** | Nmap + Nuclei correlated into one CVSS-ranked report, then nftables rules generated from the findings — **97% attack-surface reduction**, proven by a before/after diff |

### Robotics

🏁 **[RoboRacer](https://github.com/farhadvaseghi/RoboRacer-Shiran)** — a five-person
autonomous 1/10-scale race car. One ROS 2 codebase drives both the f1tenth_gym simulator
and the physical vehicle: EKF sensor fusion, slam_toolbox mapping, Nav2 SMAC Hybrid-A\*
planning, and a custom C++ Pure Pursuit controller on a Jetson Orin Nano.

---

### Toolbox

`Python` `TypeScript` `C++` `React / Next.js` `Node.js` `LLM integration` `RAG` `LlamaIndex`
`ChromaDB` `Docker` `GitHub Actions` `OPA / Rego` `PostgreSQL` `Google Cloud` `ROS 2`
`Semgrep · Trivy · Gitleaks` `Wazuh` `Nmap · Nuclei` `pytest` `ruff`

**Languages:** Turkish (native) · Persian (bilingual) · English (C1) · German (B1, improving)

<sub>Currently looking for a Werkstudent role or an industry master's thesis in Bavaria — LLMOps and AI integration, backend, DevOps, or security. Reach me on <a href="https://www.linkedin.com/in/milad-bahari-qaragoz/">LinkedIn</a>.</sub>
