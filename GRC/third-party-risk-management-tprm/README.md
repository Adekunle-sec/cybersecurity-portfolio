<p align="center">
  <img src="../../cybersecurity-banner.svg" width="100%" alt="Cybersecurity Defense & Operations Portfolio" />
</p>

<p align="center">
  <a href="https://github.com/Adekunle-sec"><img src="https://img.shields.io/badge/Author%20Profile-Adekunle--sec-24292e?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/adekunle-olanrewaju-20261844b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/Adekunle-sec/cybersecurity-portfolio"><img src="https://img.shields.io/badge/Parent%20Portfolio-Cybersecurity%20Portfolio-38BDF8?style=for-the-badge&logo=shield&logoColor=white" /></a>
  <a href="mailto:tayour.ola@gmail.com"><img src="https://img.shields.io/badge/Email-Direct%20Inquiry-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

# Third-Party Risk Management (TPRM) & Vendor Security Due Diligence Program

**Governance, Risk & Compliance (GRC) | Supply Chain Risk | ISO/IEC 27001:2022 (A.5.19–A.5.23) | NIST CSF 2.0 (GV.SC) | SOC 2 Type II**

📍 Lagos, Nigeria · [LinkedIn](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b) · [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com) · [GitHub Profile](https://github.com/Adekunle-sec)

---

## 🎯 Program Overview

This module houses **Halisans Technologies' Third-Party Risk Management (TPRM)** vendor security due diligence engagements led by **Adekunle Olanrewaju**. Each engagement applies a standardized **7-stage enterprise GRC workflow** grounded in strict evidence integrity—distinguishing independently verified controls from vendor self-attestations and never crediting proposed remediations as completed controls.

### Standardized 7-Stage Assessment Lifecycle
1. **Vendor Onboarding Assessment (`.xlsm`):** Vendor legal profiling, data classification, fourth-party scope, and 5-factor inherent risk screening.
2. **Security Evidence Review (`.xlsx`):** Audit of submitted assurance evidence (`MHP01`–`MHP06`: SOC 2 Type II, ISO 27001, Pen Test/Vulnerability Scan, VSQ, DPA/BAA, BCP/DR).
3. **Security Control Assessment (`.xlsx`):** 8-domain control effectiveness matrix (`C-01`–`C-08`) cross-mapped to ISO/IEC 27001:2022 Annex A & NIST CSF 2.0.
4. **Third-Party Risk Register (`.xlsm`):** Quantitative 5×5 Likelihood × Impact scoring separating inherent vs. residual risk with assigned owners.
5. **Risk Treatment Plan (`.xlsx`):** Prioritized remediation actions, pre-contract/pre-onboarding blockers, acceptance criteria, and completion verification.
6. **Vendor Security Assessment Report (`.docx`):** Formal technical due diligence report detailing evidence gaps, risk distribution, and shared responsibility schedules.
7. **Management Approval Memo (`.docx`):** Executive onboarding disposition (**Conditionally Approved** vs. **Deferred / Onboarding Blocked**), POA&M milestones, and contract exit triggers.

---

## 📊 Vendor Assessment Registry (Active Engagements)

| Vendor | Service & Data Scope | Criticality & Findings | Onboarding Decision | Directory |
| :--- | :--- | :--- | :---: | :--- |
| **[CloudVault Solutions Ltd.](./cloudvault-solutions/)** | **CloudVault Document Workspace** — Multi-tenant SaaS for ~35 staff/mentors storing employee records, client agreements, procedures & financial documents (`29 Nov 2026`). | **Moderate–High**<br>• `MHP01`–`MHP06` audited<br>• `8` domains (`C-01`–`C-08`)<br>• `19` risks (`R-01`–`R-19`: 5 Critical, 11 High residual) | 🟡 **Conditionally Approved**<br>*(Hold on Production Go-Live until `15 Dec 2026` Blockers Close)* | [Explore CloudVault TPRM →](./cloudvault-solutions/) |
| **[Meridian Health Partners](./meridian-health-partners/)** | **Employee Healthcare Service Provider** — Clinical care, employee medical/PHI records, billing app & `VLAN 90` medical devices (`03 Dec 2026`). | **Tier 1 – Critical**<br>• `5/6` evidence packs missing<br>• Stale (`18 Apr 2025`) TSS scan w/ `187` flaws (`V-01` EOL Server 2012 R2, `V-02` SMB RCE, `V-03` Log4j)<br>• `12` risks (`R-01`–`R-12`: 5 Critical, 7 High residual) | 🔴 **Deferred / Onboarding Blocked**<br>*(Strict Hold Pending Gates 1–3 by `08 Jan 2027`)* | [Explore Meridian TPRM →](./meridian-health-partners/) |

---

## 🔍 Engagement Summaries

### 1. [CloudVault Solutions Ltd. — CloudVault Document Workspace](./cloudvault-solutions/)
- **Context:** Multi-tenant SaaS workspace evaluated under EU/UK GDPR and NDPA requirements.
- **Key Findings:** SOC 2 Type II exceptions (`CC6.1` unreviewed privileged accounts, `CC6.2` delayed leaver revocations, `CC7.2` log-forwarding gap), cloud host carved out, ISO 27001 scoped to UK corporate IT only, unverified High IDOR (`PT-01`), missed 8-hour RTO (`11h` actual), and draft DPA clauses allowing unilateral subprocessors and qualified *"where practicable"* breach notice.
- **Outcome:** **Conditionally Approved** with mandatory `15 Dec 2026` pre-onboarding blockers (100% admin MFA/PAM, independent `PT-01` retest, SOC 2 Bridge Letter, Premium SAML SSO + SIEM logging, and executed DPA redlines).
- **Direct Link:** [Browse CloudVault Workpapers & Evidence Pack →](./cloudvault-solutions/)

### 2. [Meridian Health Partners — Employee Healthcare Service Provider](./meridian-health-partners/)
- **Context:** External healthcare provider proposed to process regulated employee personal, medical/PHI, and billing data under HIPAA / GDPR / NDPA.
- **Key Findings:** Submitted only a 19-month-old vulnerability assessment (`18 Apr 2025`) showing 4 unsupported Windows Server 2012 R2 hosts (`V-01`, CVSS 10.0), 7 wormable SMB RCE servers (`V-02`, CVSS 9.8), unpatched Apache Log4j on the billing app (`V-03`, CVSS 9.8), default printer passwords (`V-04`, CVSS 9.1), expired TLS certs (`V-08`), unsigned SMB (`V-06`), unquoted service paths (`V-07`), and medical devices on `VLAN 90` excluded from scanning—while providing zero SOC 2, ISO 27001, VSQ, BCDR, or DPA/BAA evidence.
- **Outcome:** **Deferred / Onboarding Blocked** until verified closure of Gates 1–3 (`18 Dec 2026` & `08 Jan 2027`); Procurement directed to transition to an alternative provider if gates are missed.
- **Direct Link:** [Browse Meridian Health Partners Workpapers →](./meridian-health-partners/)

---

## 🔗 Cross-Functional Pillar Architecture

While TPRM governance is led by **GRC**, both vendor assessments interface directly with **IAM** and **SOC**:
- **Identity & Access Management (IAM):** [View IAM TPRM Identity Governance](../../IAM/README.md) (Privileged MFA enforcement, default credential elimination, RBAC, leaver offboarding SLAs, and SAML 2.0 SSO federation).
- **Security Operations Center (SOC):** [View SOC TPRM Vulnerability & Telemetry Controls](../../SOC/README.md) (SIEM log ingestion, EOL OS & wormable SMB RCE / Log4j remediation tracking, `VLAN 90` segmentation, and ransomware BCDR resilience).
- **Application Security Contrast:** [Explore OWASP Threat Modeling & STRIDE Audit](../../SOC/appsec-threat-modeling-student-portal/) (Internal software architecture & Level-1 DFD threat modeling vs. external vendor due diligence).

---

## 📬 Contact & Information

- **Analyst:** Adekunle Olanrewaju
- **Role:** Lead GRC Analyst — Third-Party Risk & Information Security Governance
- **Email:** [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com)
- **LinkedIn:** [linkedin.com/in/adekunle-olanrewaju-20261844b](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b)
- **Monorepo:** [github.com/Adekunle-sec/cybersecurity-portfolio](https://github.com/Adekunle-sec/cybersecurity-portfolio)
