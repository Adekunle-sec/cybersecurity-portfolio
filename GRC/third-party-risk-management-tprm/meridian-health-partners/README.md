<p align="center">
  <img src="../../../cybersecurity-banner.svg" width="100%" alt="Cybersecurity Defense & Operations Portfolio" />
</p>

<p align="center">
  <a href="https://github.com/Adekunle-sec"><img src="https://img.shields.io/badge/Author%20Profile-Adekunle--sec-24292e?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/adekunle-olanrewaju-20261844b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/Adekunle-sec/cybersecurity-portfolio"><img src="https://img.shields.io/badge/Parent%20Portfolio-Cybersecurity%20Portfolio-38BDF8?style=for-the-badge&logo=shield&logoColor=white" /></a>
  <a href="mailto:tayour.ola@gmail.com"><img src="https://img.shields.io/badge/Email-Direct%20Inquiry-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

# Third-Party Risk Management (TPRM) Security Assessment | Meridian Health Partners

**Governance, Risk & Compliance (GRC) | Healthcare Vendor Due Diligence | ISO/IEC 27001:2022 | NIST CSF 2.0 | HIPAA / GDPR / NDPA**

📍 Lagos, Nigeria · [LinkedIn](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b) · [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com) · [GitHub Profile](https://github.com/Adekunle-sec)

---

## 🎯 Executive Summary

This assessment documents a full pre-onboarding **Third-Party Risk Management (TPRM) Security Evidence Review and Risk Assessment** conducted at **Halisans Technologies** (Assessment Date: **03 December 2026**; training scenario based on TPRM assignment materials).

Halisans Technologies intends to engage **Meridian Health Partners** as an external **employee healthcare service provider** processing employees' personal, confidential, medical/clinical, and billing information. Because of regulated PHI/PII exposure and systemic security control breakdowns, the engagement was classified as **Tier 1 – High / Critical Inherent Risk**.

Following strict evidence-integrity principles—documenting missing assurance artifacts as explicit evidence gaps and giving zero risk-reduction credit to unverified remediation plans—the review audited Meridian's sole submitted artifact, an **outdated Threat Sentry Security (TSS) Vulnerability Assessment Report (dated 18 April 2025 — >19 months old)**. The assessment identified **8 ineffective control domains (`C-01`–`C-08`)** translating into **12 distinct risks (`R-01`–`R-12`)**, including **5 Critical** and **7 High** current residual risks in the Third-Party Risk Register.

- **Onboarding Decision:** **Deferred / Onboarding Blocked (Strict Hold on Contract Execution and Employee Data Transfer)**
- **Gate 1 & Gate 2 Deadline (Critical Infrastructure, VLAN 90 & DPA/BAA):** **18 December 2026**
- **Gate 3 & Final Reassessment Deadline (SOC 2/ISO 27001, Pen Test, BCDR):** **08 January 2027**
- **Escalation Trigger:** If Gates 1–3 are not verified closed by **08 January 2027**, Procurement should terminate onboarding and select an alternative compliant healthcare provider.

---

## 🏢 1. Business Context & Organizational Scope

- **Assessing Entity:** Halisans Technologies (GRC & Cybersecurity Team)
- **Prepared By:** Adekunle Olanrewaju — GRC Analyst
- **Vendor Name:** Meridian Health Partners *(fictional training entity)*
- **Service Scope:** Employee healthcare services, clinical care coordination, patient/employee billing application (`V-03`), internal corporate/clinical network (`10.20.0.0/22` — 38 Windows servers, 87 workstations, 11 network devices), external perimeter (`203.0.113.0/28` — 6 external services), and medical devices on `VLAN 90` *(excluded from scan)*
- **Data Classifications:** Employees' personal and confidential information, Protected Health Information (PHI / ePHI), clinical records, and healthcare billing data
- **Business Owner / Contract Value / Go-Live Date:** *Unspecified (Evidence Gaps — require internal HR / Enterprise Operations confirmation before contracting)*
- **Data Hosting Locations:** *Unspecified (Evidence Gap — IP ranges `10.20.0.0/22` and `203.0.113.0/28` provided, physical data center jurisdictions undisclosed)*
- **Subprocessors:** Expected fourth-party cloud/data center hosting, medical billing software vendor, diagnostic/lab partners, and clinical device support vendors *(Specific names undisclosed — formal subprocessor register required)*
- **Applicable Regulations:** HIPAA Privacy, Security & Breach Notification Rules, EU/UK GDPR, and Nigeria Data Protection Act (NDPA)

---

## ⚖️ 2. Inherent Risk Screening (5-Factor Assessment)

| Inherent Risk Dimension | Assessment Question | Response | Risk Rationale |
| :--- | :--- | :---: | :--- |
| **Data Sensitivity** | Will regulated data be processed? | **Yes** | Processes employee personal, confidential, medical/PHI, and billing information; exposed by 6 Critical & 29 High unpatched vulnerabilities. |
| **System Access** | Will vendor have access to internal systems? | **No / Unspecified** | External healthcare provider receiving employee data rather than connecting internally, though HRIS feeds, APIs, and portal auth flows require confirmation. |
| **Operational Availability** | Would an outage disrupt critical operations? | **Yes (Moderate)** | Outage disrupts employee healthcare access, clinical appointments, and billing workflows; 4 EOL servers (`V-01`) & 7 SMB-vulnerable servers (`V-02`) elevate ransomware risk. |
| **Regulatory & Legal** | Are there legal or contractual obligations? | **Yes** | Triggers HIPAA / HITECH, GDPR / UK GDPR, and NDPA mandates requiring a binding DPA, HIPAA BAA, encryption, and breach SLAs (none submitted). |
| **Concentration Risk** | Is the vendor difficult to replace? | **Moderate** | Alternative providers exist, though migrating active employee medical records, ongoing care plans, and HR integrations introduces operational friction once live. |

---

## 🔍 3. Security Evidence Review (`MHP01`–`MHP06`)

Meridian Health Partners submitted **only 1 of 6** required assurance artifacts—and the sole submitted report is stale and reveals severe unpatched exposure:

| Evidence ID | Expected Artifact | Submission Status & Scope | Review Disposition | Key Exceptions & Evidence Gaps |
| :---: | :--- | :--- | :---: | :--- |
| **MHP01** | **SOC 2 Type II Report** | Not Submitted | **Missing / Incomplete** | Zero independent verification of access, change, or patch controls; TSS scan indicates systemic control failures (`V-01`–`V-04`, `V-06`). |
| **MHP02** | **ISO/IEC 27001:2022 Certificate & SoA** | Not Submitted | **Missing / Incomplete** | No ISMS certification or SoA covering employee healthcare operations, asset lifecycle, or `VLAN 90` segregation. |
| **MHP03** | **Penetration Test / Vulnerability Scan** | Submitted instead: *TSS Sample Vulnerability Assessment Report* (`CV-TSS-2025`, scan `10–12 Apr 2025`, issued `18 Apr 2025`, 142 hosts) | **Insufficient / Action Required** | • Not a manual pen test; automated scan is **>19 months old**.<br>• **187 total findings**: **6 Critical**, **29 High**, 74 Medium, 58 Low, 20 Info.<br>• Critical flaws include EOL **Windows Server 2012 R2** (`V-01`, CVSS 10.0, 4 hosts), wormable **SMB RCE** (`V-02`, CVSS 9.8, 7 hosts), **Apache Log4j** on billing app (`V-03`, CVSS 9.8), and **default printer credentials** (`V-04`, CVSS 9.1, 3 hosts).<br>• Zero validation rescan proof for Sec. 6's proposed 30/60/90-day plan.<br>• Medical devices on **`VLAN 90` excluded** at client request; 2 Critical & 26 High findings lack individual detail in Sec. 3. |
| **MHP04** | **Vendor Security Questionnaire (VSQ)** | Not Submitted | **Missing / Incomplete** | No attested control baseline; scan reveals expired/self-signed TLS (`V-08`, 14 hosts), unsigned SMB (`V-06`, 31 hosts), SNMP `'public'` (`V-09`, 8 devices), and unquoted service paths (`V-07`, 12 hosts). |
| **MHP05** | **DPA & Healthcare Privacy Addendum (BAA)** | Not Submitted | **Missing / Incomplete** | Missing statutory HIPAA BAA / GDPR / NDPA terms, hosting locations, cross-border safeguards, subprocessor approval rights, retention/deletion timelines, and breach SLA. |
| **MHP06** | **BCP / DR Plan & Backup Restore Evidence** | Not Submitted | **Missing / Incomplete** | Zero RTO/RPO, DR test, or immutable backup proof despite TSS Sec. 4 warning that `V-02` enables *"unauthenticated remote code execution and rapid ransomware spread."* |

---

## 📊 4. 8-Domain Security Control Assessment (`C-01`–`C-08`)

All 8 security control domains were rated **Ineffective** due to missing governance assurance and documented technical failures in the TSS report:

| Control ID | Domain | Control Objective | Rating | Key Technical & Governance Failures | Standards Mapping |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **C-01** | **Identity** | MFA for privileged access | **Ineffective** | No MFA proof (`MHP01`/`MHP04`); default credentials on 3 printer web UIs (`V-04`, CVSS 9.1) & SNMP `'public'` on 8 devices (`V-09`). | ISO 27001 A.5.17, A.8.5 / NIST PR.AA-01, PR.AA-03 |
| **C-02** | **Access** | Least privilege & periodic review | **Ineffective** | No RBAC, JML, or access review evidence; unquoted service paths on 12 Windows hosts (`V-07`, High, CVSS 7.8) & intranet directory listing (`V-10`, 2 hosts). | ISO 27001 A.5.15, A.5.18, A.8.2 / NIST PR.AA-02, PR.AA-05 |
| **C-03** | **Data** | Encryption at rest & in transit | **Ineffective** | No AES-256 / KMS proof (`MHP04`/`MHP05`); expired/self-signed TLS certs on 14 hosts (`V-08`, CVSS 5.9) & SMB signing disabled on 31 hosts (`V-06`, CVSS 7.4). | ISO 27001 A.8.24, A.8.20 / NIST PR.DS-01, PR.DS-02 |
| **C-04** | **Operations** | Vulnerability remediation | **Ineffective** | 187 unpatched flaws (`V-01` EOL Server 2012 R2, `V-02` SMB RCE, `V-03` Log4j, `V-05` OpenSSH); >19-month stale report; `VLAN 90` excluded; no validation rescan. | ISO 27001 A.8.8, A.8.9, A.8.22 / NIST ID.RA-01, PR.PS-02 |
| **C-05** | **Monitoring** | Logging & alerting | **Ineffective** | Zero evidence of centralized SIEM logging, alerting, or 24/7 SOC monitoring, despite TSS Sec. 4 warning `V-01` requires enhanced monitoring until retired. | ISO 27001 A.8.15, A.8.16, A.5.24 / NIST DE.CM-01, DE.CM-06 |
| **C-06** | **Resilience** | Backup & recovery testing | **Ineffective** | Zero BCP/DR plan, RTO/RPO, or immutable backup proof (`MHP06`) while `V-02` (7 servers) exposes environment to rapid ransomware spread. | ISO 27001 A.8.13, A.5.29, A.5.30 / NIST PR.DS-11, RC.RP-01 |
| **C-07** | **Privacy** | Data retention & deletion | **Ineffective** | No DPA or Healthcare Privacy Addendum/BAA (`MHP05`); missing data residency, retention/purge SLA, and breach notification terms. | ISO 27001 A.5.34, A.8.10, A.5.31 / NIST GV.OC-03 |
| **C-08** | **Third Parties** | Subprocessor oversight | **Ineffective** | Complete opacity across underlying cloud hosts, billing software vendor (`V-03`), and medical device support vendors (`VLAN 90`). | ISO 27001 A.5.19, A.5.20, A.5.21 / NIST GV.SC-05–07 |

---

## 📈 5. Quantitative 5×5 Third-Party Risk Register (`R-01`–`R-12`)

With zero independently verified compensating controls, all 12 identified risks remain in **Critical** (**5 risks**) or **High** (**7 risks**) current residual tiers:

| Risk ID | Risk Statement | Domain & Evidence | Inherent | Residual | Target Residual *(Post-Plan)* | Risk Owner & Status |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **R-01** | Unverified MFA & Default Credentials (`V-04`, `V-09`) | C-01 (`MHP01`, `MHP03`, `MHP04`) | **25 (Crit)** | **20 (Crit)** | Low (`4`) | Head of IAM / Vendor Sec Lead — *Blocker (18 Dec 2026)* |
| **R-02** | Unverified Least Privilege & Unquoted Service Paths (`V-07`, `V-10`) | C-02 (`MHP01`, `MHP03`, `MHP04`) | **20 (Crit)** | **16 (High)** | Medium (`8`) | IAM Manager / Endpoint Sec Lead — *Gate 3 (08 Jan 2027)* |
| **R-03** | Weak Transport Encryption (`V-06` SMB, `V-08` TLS) & No Rest Proof | C-03 (`MHP03`, `MHP04`, `MHP05`) | **20 (Crit)** | **16 (High)** | Low (`4`) | Cloud & Network Sec Architect — *Gate 3 (08 Jan 2027)* |
| **R-04** | Critical Unpatched Flaws & EOL Windows Server 2012 R2 (`V-01`, `V-02`, `V-03`) | C-04 (`MHP03` Sec. 1–6) | **25 (Crit)** | **25 (Crit)** | Low (`5`) | Vulnerability Mgmt Lead — *Blocker (18 Dec 2026)* |
| **R-05** | Stale (>19 Mo) Scan & Missing Penetration Test (`V-05`, unlisted Critical/High) | C-04 (`MHP03` Sec. 1–3, 7) | **20 (Crit)** | **20 (Crit)** | Low (`5`) | Application Security Lead — *Blocker (08 Jan 2027)* |
| **R-06** | Unassessed Medical Devices Excluded from Scan (`VLAN 90`) | C-04 (`MHP03` Exclusions) | **16 (High)** | **16 (High)** | Medium (`8`) | Network Sec / Infra Lead — *Blocker (18 Dec 2026)* |
| **R-07** | Absence of SIEM Monitoring, Logging & Incident Detection | C-05 (`MHP01`, `MHP03`, `MHP04`) | **16 (High)** | **16 (High)** | Medium (`8`) | SOC / Security Ops Lead — *Gate 3 (08 Jan 2027)* |
| **R-08** | High Ransomware Spread (`V-02`) & Untested Disaster Recovery (`MHP06`) | C-06 (`MHP03` Sec. 4, `MHP06`) | **20 (Crit)** | **20 (Crit)** | Medium (`8`) | Business Continuity / IT Ops — *Blocker (08 Jan 2027)* |
| **R-09** | Unverified Backup Integrity & Medical Record Loss Exposure | C-06 (`MHP03`, `MHP06`) | **16 (High)** | **16 (High)** | Low (`6`) | Infrastructure & Backup Lead — *Gate 3 (08 Jan 2027)* |
| **R-10** | Missing Data Processing Agreement (DPA) & Healthcare BAA | C-07 (`MHP05`, Brief Sec. 1) | **25 (Crit)** | **25 (Crit)** | Low (`5`) | Legal Counsel / DPO — *Blocker (18 Dec 2026)* |
| **R-11** | Undisclosed Hosting Jurisdictions & Post-Termination Deletion Rules | C-07 (`MHP03` Sec. 2, `MHP04`, `MHP05`) | **16 (High)** | **16 (High)** | Low (`4`) | DPO / Legal — *Blocker (18 Dec 2026)* |
| **R-12** | Unmonitored Fourth-Party Subprocessors & Supply Chain Opacity | C-08 (`MHP01`, `MHP03`–`MHP05`) | **16 (High)** | **16 (High)** | Medium (`8`) | TPRM Lead / Procurement — *Blocker (18 Dec 2026)* |

---

## 🚦 6. Onboarding Gate Conditions & Executive Decision

**Decision:** **Deferred / Onboarding Blocked (Pending Verified Closure of Gates 1–3 by 08 January 2027)**  
**Decision Maker:** Chief Information Security Officer (CISO) / Head of HR & Enterprise Operations (03 December 2026)

1. **Gate 1 — Critical Infrastructure & Segmentation Blockers *(Due 18 December 2026)*:**
   - Independent validation rescan confirming OS migration off Windows Server 2012 R2 (`V-01`) and closure of all 6 Critical and 29 High findings (`R-04`).
   - Phishing-resistant MFA enforced on all privileged/remote portals; removal of default printer credentials (`V-04`) and SNMP `'public'` strings (`V-09`) (`R-01`).
   - Network diagram and firewall ACL export proving strict `VLAN 90` isolation (`R-06`).
2. **Gate 2 — Mandatory Contractual & Privacy Controls *(Due 18 December 2026)*:**
   - Executed DPA & HIPAA BAA locking hosting jurisdictions, enforcing $\le 48\text{–}72$h breach notice, granting audit rights, and requiring $\le 180$-day backup purge with Certificate of Destruction (`R-10`, `R-11`).
   - Full fourth-party subprocessor register + cloud host SOC 2 Type II report (`R-12`).
3. **Gate 3 — Independent Assurance, Pen Test & Resilience Verification *(Due 08 January 2027)*:**
   - Current SOC 2 Type II (`MHP01`) or ISO/IEC 27001:2022 certificate & SoA (`MHP02`), plus signed VSQ (`MHP04`) verifying encryption (`V-06`, `V-08`), privilege escalation fixes (`V-07`), and SIEM logging (`R-02`, `R-03`, `R-07`).
   - Current vulnerability scan (<90 days) and signed independent penetration test report (`R-05`).
   - BCP/DR plan (`MHP06`), immutable backup proof, and signed full backup restoration test report (`R-08`, `R-09`).

---

## 📂 Assessment Workpapers Repository

| Workpaper / Artifact | Description | File Link |
| :--- | :--- | :--- |
| **01. Vendor Onboarding Assessment** | Vendor profile, healthcare service scope, evidence gaps, and 5-factor inherent risk screening. | [View Workpaper (`01 Alistrong-MHP-Vendor Onboarding Assessment.xlsm`)](./01%20Alistrong-MHP-Vendor%20Onboarding%20Assessment.xlsm) |
| **02. Security Evidence Review** | Verification audit log analyzing `MHP01`–`MHP06`, TSS report (`18 Apr 2025`), and missing artifacts. | [View Workpaper (`02 Alistrong-MHP-Security Evidence Review.xlsx`)](./02%20Alistrong-MHP-Security%20Evidence%20Review.xlsx) |
| **03. Security Control Assessment** | 8-domain control effectiveness matrix (`C-01`–`C-08`) mapped to ISO/IEC 27001:2022 Annex A & NIST CSF 2.0. | [View Workpaper (`03 Alistrong-MHP-Security Control Assessment.xlsx`)](./03%20Alistrong-MHP-Security%20Control%20Assessment.xlsx) |
| **04. Third-Party Risk Register** | 12-risk quantitative 5×5 inherent vs. residual risk register (`R-01`–`R-12`) with assigned owners. | [View Workpaper (`04 Alistrong-MHP-Third Party Risk Register.xlsm`)](./04%20Alistrong-MHP-Third%20Party%20Risk%20Register.xlsm) |
| **05. Risk Treatment Plan** | Prioritized remediation roadmap (`P1`–`P2`), Gates 1–3 blockers, and target residual scores. | [View Workpaper (`05 Alistrong-MHP-Risk Treatment Plan.xlsx`)](./05%20Alistrong-MHP-Risk%20Treatment%20Plan.xlsx) |
| **06. Vendor Security Assessment Report** | Complete formal pre-onboarding security assessment report (v1.0, 03 Dec 2026). | [View Report (`06 Alistrong-MHP-Vendor Security Assessment Report.docx`)](./06%20Alistrong-MHP-Vendor%20Security%20Assessment%20Report.docx) |
| **07. Management Approval Memo** | Executive decision memo deferring/blocking onboarding pending Gates 1–3 closure and exit triggers. | [View Memo (`07 Alistrong-MHP-Management Approval Memo.docx`)](./07%20Alistrong-MHP-Management%20Approval%20Memo.docx) |

---

## 🔗 Cross-Functional Navigation

- **TPRM Program Hub:** [← Return to TPRM Vendor Assessment Registry](../README.md) | [View Vendor Assessment #1: CloudVault Solutions Ltd. →](../cloudvault-solutions/)
- **Identity & Access Management (IAM):** [Explore IAM TPRM Identity Governance](../../../IAM/README.md) (`R-01`, `R-02` — privileged MFA enforcement, default credential removal, RBAC, and unquoted service path privilege escalation).
- **Security Operations Center (SOC):** [Explore SOC TPRM Vulnerability & Telemetry Controls](../../../SOC/README.md) (`R-04`–`R-09` — EOL OS detection, SMB RCE / Log4j remediation, `VLAN 90` isolation, SIEM monitoring, and ransomware backup resilience).

---

## 📬 Contact & Information

- **Analyst:** Adekunle Olanrewaju
- **Role:** Lead GRC Analyst — Third-Party Risk & Information Security Governance
- **Email:** [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com)
- **LinkedIn:** [linkedin.com/in/adekunle-olanrewaju-20261844b](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b)
- **Monorepo:** [github.com/Adekunle-sec/cybersecurity-portfolio](https://github.com/Adekunle-sec/cybersecurity-portfolio)
