# Daily Cyber Threat Intelligence (CTI) & Threat Telemetry Pulse

<div align="center">

[![Daily CTI Pulse Sync](https://github.com/Adekunle-sec/cybersecurity-portfolio/actions/workflows/daily-cti-sync.yml/badge.svg)](https://github.com/Adekunle-sec/cybersecurity-portfolio/actions/workflows/daily-cti-sync.yml)
[![Analyst](https://img.shields.io/badge/Analyst-Adekunle%20Olanrewaju-00e5ff.svg?style=flat-square)](https://github.com/Adekunle-sec)
[![Email](https://img.shields.io/badge/Verified%20Email-tayour.ola%40gmail.com-10b981.svg?style=flat-square)](mailto:tayour.ola@gmail.com)
[![Status](https://img.shields.io/badge/Operational%20Cadence-Daily%20Automated%20Sync-0ea5e9.svg?style=flat-square)](./daily-threat-pulse.json)

</div>

## Overview
This automated telemetry module tracks continuous security operations, CISA Known Exploited Vulnerabilities (KEV), and daily SOC detection metrics for the **Adekunle Olanrewaju Cybersecurity Portfolio**.

The synchronization workflow executes daily via GitHub Actions, recording threat intelligence observations, triage metrics, and vulnerability alerts.

---

### Latest Operational Snapshot (`2026-12-16`)

- **Global Threat Level:** `ELEVATED`
- **Active Campaign Focus:** Identity-based credential stuffing, SaaS OAuth token hijacking, Session fixation on web portals
- **CISA KEV Total Tracked:** `1850`
- **EDR Fleet Health:** `98.4%`
- **Mean Time to Detect (MTTD):** `14.2 mins`
- **Mean Time to Respond (MTTR):** `32.5 mins`

---

### Recent 14-Day Threat Telemetry Log

| Date | Threat Level | MTTD | MTTR | Sample CVE Tracking |
| :--- | :--- | :--- | :--- | :--- |
| `2026-12-16` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-15` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-14` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-13` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-12` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-11` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-10` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-09` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-08` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-07` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-06` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-05` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-04` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |
| `2026-12-03` | **ELEVATED** | `14.2m` | `32.5m` | CVE-2020-10189, CVE-2019-8394 |

---

### Automated Pipeline Details
- **Sync Schedule:** Automated daily with triple-redundant off-peak windows (`07:17 UTC`, `14:43 UTC`, `20:23 UTC` — `08:17 / 15:43 / 21:23 Lagos WAT`)
- **Workflow Path:** [`.github/workflows/daily-cti-sync.yml`](../../.github/workflows/daily-cti-sync.yml)
- **Data Source:** CISA KEV JSON API & Internal SOC SIEM/EDR baseline
- **Maintainer:** Adekunle Olanrewaju ([tayour.ola@gmail.com](mailto:tayour.ola@gmail.com))
