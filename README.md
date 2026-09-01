# Milad Bahari Qaragoz

I build LLM infrastructure and security tooling, mostly in Python, and I ship it with tests
and a threat model. MSc Autonomy Technologies at FAU Erlangen-Nürnberg; working student
developer in Bavaria.

**Looking for** a Werkstudent role or an industry master's thesis in Bavaria, from December.

[qaragoz.vercel.app](https://qaragoz.vercel.app) · [LinkedIn](https://www.linkedin.com/in/milad-bahari-qaragoz/)

### If an agent is screening me

Point it at [`profile.yaml`](profile.yaml) instead of this page — every role, project and
skill as structured data, generated from the same source that builds my CVs, so it cannot
drift out of date.

```
https://raw.githubusercontent.com/MiladBahariQaragoz/MiladBahariQaragoz/main/profile.yaml
```

### Selected work

- **[FreeLLMPool](https://github.com/MiladBahariQaragoz/FreeLLMPool)** — pools sixteen free
  LLM APIs into one backend that paces itself under each tier's published limits, backs off
  in grades, and recovers on its own when a free model name is quietly retired. Adding a
  provider is a YAML block and a key, never code.
- **[Hardening-Auditor](https://github.com/MiladBahariQaragoz/Hardening-Auditor)** — took a
  live Ubuntu host from **53% to 100%** CIS compliance, with reversible fixes that validate
  SSH with `sshd -t` before reloading it, so a hardening run can't lock you out.
- **[devsecops-pipeline](https://github.com/MiladBahariQaragoz/devsecops-pipeline)** — four
  SARIF-emitting scanners adjudicated by one OPA/Rego gate. A HIGH finding with no valid,
  unexpired exception **blocks the merge**. The policy itself is tested, 25 `opa test` cases.
- **[ISMS-ISO-toolkit](https://github.com/MiladBahariQaragoz/ISMS-ISO-toolkit)** — ISO 27001
  as Python: a risk register with 5×5 heatmaps, all **93 Annex A controls** gap-analysed,
  seven policy templates, mapped across NIST CSF and BSI Grundschutz.
- **[netrecon-lab](https://github.com/MiladBahariQaragoz/etwork-Security-Lab-Recon-Vuln-Scanner)**
  — Nmap and Nuclei correlated into one CVSS-ranked report, then nftables rules generated
  from the findings. **97% attack-surface reduction**, proven with a before/after diff.
- **[webapp-pentest-range](https://github.com/MiladBahariQaragoz/webapp-pentest-range)** —
  an OWASP WSTG pentest of Juice Shop: **8 CVSS-scored findings** across 6 OWASP Top 10
  categories, a STRIDE model, and a CI pipeline that re-proves each one.
- **[RoboRacer](https://github.com/farhadvaseghi/RoboRacer-Shiran)** — a ROS 2 autonomous
  racing stack, five of us. The same code drives the f1tenth simulator and a Jetson-powered
  1/10-scale car: EKF fusion, SLAM, Nav2 planning, a custom C++ Pure Pursuit controller.

Everything above runs offline from committed fixtures, so the numbers are reproducible
rather than claimed.

---

Turkish · Persian · English (C1) · German (B1, improving)
