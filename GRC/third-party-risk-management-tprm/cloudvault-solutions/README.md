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

# Third-Party Risk Management (TPRM) & Vendor Security Due Diligence | CloudVault Workspace

**Governance, Risk & Compliance (GRC) | Vendor Due Diligence | ISO/IEC 27001:2022 | SOC 2 Type II | NIST CSF 2.0**

📍 Lagos, Nigeria · [LinkedIn](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b) · [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com) · [GitHub Profile](https://github.com/Adekunle-sec)

---

## 🎯 Executive Summary

This project documents a full pre-onboarding **Third-Party Risk Management (TPRM) Security Evidence Review and Risk Assessment** conducted at **Halisans Technologies** (Assessment Date: **29 November 2026**).

Halisans Technologies proposed onboarding **CloudVault Solutions Ltd.** to deploy **CloudVault Document Workspace**, a multi-tenant cloud document management, indexing, storage, and controlled sharing platform for approximately **35 staff and mentors** handling employee records, client agreements, internal procedures, and selected financial documents.

Following strict evidence-integrity standards—distinguishing independently tested controls from vendor self-attestations and documenting every missing artifact as an explicit evidence gap—this due diligence review evaluated **6 vendor assurance artifacts (`MHP01`–`MHP06`)** across **8 security control domains (`C-01`–`C-08`)**, identifying **19 distinct risks (`R-01`–`R-19`)**, including **5 Critical** and **11 High** current residual risks.

- **Proposed Onboarding Decision:** **Conditionally Approved (Hold on Production Go-Live)**
- **Pre-Onboarding Blocker Gate:** **15 December 2026** *(Zero sensitive data upload permitted prior to blocker closure)*
- **Final POA&M Closure Gate:** **31 January 2027**
- **Annual Reassessment Date:** **29 November 2027**

---

## 🏢 1. Business Context & Organizational Scope

- **Assessing Entity:** Halisans Technologies (GRC & Cybersecurity Team)
- **Prepared By:** Adekunle Olanrewaju — GRC Analyst
- **Vendor Legal Name:** CloudVault Solutions Ltd.
- **Target Service:** CloudVault Document Workspace (Web Customer Portal & Public API Gateway)
- **Business Owner:** Enterprise Operations / Procurement Lead *(Pending formal internal owner sign-off)*
- **Initial User Population:** ~35 staff and mentors
- **Data Classifications:** Employee records, client agreements, internal procedures, and selected financial documents (containing employee, customer, and contractor personal data)
- **Data Hosting & Replication:** Primary storage in the **EU**; backup/processing in another unspecified geographic region (*"other locations selected by processor"*)
- **Subprocessors:** Cloud infrastructure hosting (carved out of SOC 2), email delivery, and optional third-party document conversion (excluded from SOC 2 & pentest; specific vendor names withheld)
- **Relevant Regulations:** EU/UK GDPR and applicable data protection regulations (including NDPA)
- **Contract Value / Go-Live Date:** *Not specified — pending pre-contract security recommendation and blocker closure*

---

## ⚖️ 2. Inherent Risk Screening (5-Factor Assessment)

| Inherent Risk Dimension | Assessment Question | Response | Risk Rationale |
| :--- | :--- | :---: | :--- |
| **Data Sensitivity** | Will regulated data be processed? | **Yes** | Stores employee records, client agreements, and financial documents containing regulated PII/confidential commercial data. |
| **System Access** | Will vendor have access to internal systems? | **No (Indirect / User-level)** | External SaaS workspace; integrates via SAML 2.0 SSO (Premium plan) and audit log streaming rather than direct internal network access. |
| **Operational Availability** | Would an outage disrupt critical operations? | **Yes (Moderate–High)** | Disrupted access to active HR files, client agreements, procedures, and financial records impedes daily enterprise workflows. |
| **Regulatory & Legal** | Are there legal or contractual obligations? | **Yes** | Triggers EU/UK GDPR and NDPA cross-border transfer, breach notification, and retention mandates. |
| **Vendor Concentration** | Is the vendor difficult to replace? | **Moderate** | Standard document storage is replaceable, though structured record migration, re-indexing, and SSO cutover require planned transition effort. |

---

## 🔍 3. Security Evidence Review (`MHP01`–`MHP06`)

Six vendor-supplied assurance artifacts were audited for scope alignment, audit period currency, exceptions, and Complementary User Entity Controls (CUECs):

| Evidence ID | Document / Artifact | Coverage & Reference | Review Disposition | Key Exceptions & Evidence Gaps |
| :---: | :--- | :--- | :---: | :--- |
| **MHP01** | **SOC 2 Type II Excerpt** | `CV-SOC2-2025-04` (Issued 20 Feb 2026; Security & Availability; Period: 01 Jan–31 Dec 2025) | **Acceptable with Exceptions** | • `CC6.1`: 3 of 25 privileged accounts lacked quarterly review approval.<br>• `CC6.2`: 2 of 20 terminated users retained access past offboarding.<br>• `CC7.2`: One app component failed to forward logs.<br>• Cloud hosting carved out; Bridge Letter required for Jan 2026–present. |
| **MHP02** | **ISO/IEC 27001:2022 Certificate** | `CV-ISMS-2024-117` (Global Assurance Registry; Valid 10 Mar 2024 – 09 Mar 2027) | **Acceptable with Exceptions** | • Scope covers corporate IT operations & customer support at UK office only—does not explicitly cover SaaS engineering/production hosting.<br>• Statement of Applicability (SoA) and March 2026 surveillance audit proof pending. |
| **MHP03** | **Penetration Test Summary** | `CV-PT-2026-01` (Redwood Security Labs, Jan 2026; Web portal & Public API in staging) | **Requires Remediation / Conditional** | • **High (`PT-01`)**: Broken Object-Level Authorization (IDOR) allowing cross-tenant metadata access—vendor self-attested fix without independent retest.<br>• `PT-02` (weak API rate limiting) & `PT-03` (verbose error headers).<br>• Internal admin console, cloud plane & mobile integrations excluded. |
| **MHP04** | **Vendor Security Questionnaire (VSQ)** | Self-attestation across IAM, Encryption, Monitoring, and Privacy | **Conditional** | • App support admins not uniformly covered by MFA.<br>• SAML 2.0 SSO and extended audit logs paywalled to Premium tier.<br>• Encryption/KMS controls self-attested only; subprocessor names withheld. |
| **MHP05** | **Draft Data Processing Agreement** | `CV-DPA-3.2` (Draft — Unexecuted) | **Requires Redline (Blocker)** | • Clause 4 allows unilateral subprocessor onboarding.<br>• Clause 6 qualifies breach notice with *"where practicable"*.<br>• Clause 7 permits unapproved cross-region backup transfers.<br>• Clause 9 leaves post-termination backup purge open-ended.<br>• Clause 11 makes customer audit rights discretionary. |
| **MHP06** | **BCP & DR Summary** | `CV-BCDR-2026-02` (Target 99.9% uptime; 8h RTO target) | **Ineffective / Remediation Required** | • Aug 2025 full DR exercise took **11 hours** (missed 8-hour RTO); dependency optimization slated for 31 Dec 2026.<br>• May 2026 backup test validated metadata only—full customer document content restore unverified. |

---

## 📊 4. 8-Domain Security Control Assessment (`C-01`–`C-08`)

Controls were mapped against **ISO/IEC 27001:2022 Annex A** and **NIST CSF 2.0** (`Effective`, `Partial`, `Ineffective`, or `Unknown`):

| Control ID | Domain | Control Objective | Rating | Primary Gap / Observation | Standards Mapping |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **C-01** | **Identity** | MFA for privileged access | **Partial** | Cloud infra admins enforce MFA, but application support admins can authenticate with password-only; SAML SSO paywalled to Premium tier. | ISO 27001 A.8.2, A.8.5 |
| **C-02** | **Access** | Least privilege & periodic review | **Ineffective** | SOC 2 exceptions on CC6.1 (3/25 privileged accounts unreviewed) & CC6.2 (2/20 leavers retained access), plus High IDOR (`PT-01`). | ISO 27001 A.5.15, A.5.18 |
| **C-03** | **Data** | Encryption at rest & in transit | **Partial** | Vendor attests to AES-256 and TLS 1.2+ in VSQ, but provides no independent KMS architecture or cloud host verification. | ISO 27001 A.8.24 / NIST PR.DS-01 |
| **C-04** | **Operations** | Vulnerability remediation | **Partial** | Unverified High IDOR (`PT-01`), open API rate limiting (`PT-02`), and excluded internal admin console/cloud plane in pentest. | ISO 27001 A.8.8 / NIST ID.RA-01 |
| **C-05** | **Monitoring** | Logging & alerting | **Partial** | One component failed log forwarding (`CC7.2`); customer audit log streaming restricted to Premium tier. | ISO 27001 A.8.15, A.8.16 |
| **C-06** | **Resilience** | Backup & recovery testing | **Ineffective** | Aug 2025 DR test took 11h (missed 8h RTO); May 2026 restore validated metadata only without customer file verification. | ISO 27001 A.5.30, A.8.13 |
| **C-07** | **Privacy** | Data retention & deletion | **Ineffective** | Active data deleted within 90 days, but DPA Clause 9 leaves backup purge indefinite; Clause 7 allows unapproved cross-border replication. | ISO 27001 A.5.34 |
| **C-08** | **Third Parties** | Subprocessor oversight | **Ineffective** | Cloud host carved out of SOC 2; document conversion excluded from SOC 2 & pentest; subprocessor register undisclosed; DPA Clause 4 lacks 30-day objection right. | ISO 27001 A.5.19, A.5.21 |

---

## 📈 5. Quantitative 5×5 Third-Party Risk Register (`R-01`–`R-19`)

Scored using a standardized 5×5 Likelihood × Impact Matrix (**1–5 = Low**, **6–11 = Medium**, **12–19 = High**, **20–25 = Critical**):

| Risk ID | Risk Statement | Domain / Evidence | Inherent | Residual | Risk Owner | Status |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **R-01** | Privileged Support Admin MFA Bypass | C-01 (`MHP01`, `MHP04`) | **25** | **20 (Critical)** | Head of IAM / Vendor Security Lead | Pre-Onboarding Blocker |
| **R-02** | Cross-Tenant Data Exposure via IDOR (`PT-01`) | C-02, C-04 (`MHP03`) | **20** | **15 (High)** | Application Security Lead | Pre-Onboarding Blocker |
| **R-03** | Delayed Offboarding of Terminated Vendor Staff (`CC6.2`) | C-02 (`MHP01`) | **20** | **15 (High)** | IAM Manager | POA&M (20 Dec 2026) |
| **R-04** | Incomplete Privileged Access Reviews (`CC6.1`) | C-02 (`MHP01`, `MHP04`) | **16** | **12 (High)** | IAM Manager | POA&M (20 Dec 2026) |
| **R-05** | Infrequent Service Account Credential Rotation | C-01, C-02 (`MHP04`) | **12** | **12 (High)** | Cloud Infra / IAM Lead | POA&M (15 Jan 2027) |
| **R-06** | Paywalled Enterprise SSO & CUEC Enforcement | C-01 (`MHP01`, `MHP04`) | **12** | **8 (Medium)** | Head of IAM / Procurement | Pre-Onboarding Blocker |
| **R-07** | Unverified Encryption & KMS Controls | C-03 (`MHP01`, `MHP04`, `MHP05`) | **15** | **10 (Medium)** | Cloud Security Architect | POA&M (20 Dec 2026) |
| **R-08** | Unmitigated API Rate Limiting Weakness (`PT-02`) | C-04 (`MHP03`) | **16** | **12 (High)** | Application Security Lead | Retest Pending |
| **R-09** | Unverified Verbose API Errors (`PT-03`) & Missing CSP | C-04 (`MHP03`) | **9** | **6 (Medium)** | Application Security Lead | POA&M (15 Jan 2027) |
| **R-10** | Untested Internal Admin Console & Mobile Integrations | C-04 (`MHP03`) | **20** | **20 (Critical)** | Vulnerability Management Lead | Disable Mobile + Retest (31 Jan 2027) |
| **R-11** | Log Forwarding Outage (`CC7.2`) & Paywalled Audit Logs | C-05 (`MHP01`, `MHP04`) | **16** | **12 (High)** | SOC / Security Monitoring Lead | Pre-Onboarding Blocker |
| **R-12** | Stale SOC 2 Audit Period Without Bridge Letter | C-04, C-05 (`MHP01`) | **12** | **12 (High)** | GRC Analyst | Pre-Onboarding Blocker |
| **R-13** | Extended Service Outage Beyond 8h RTO (11h Actual) | C-06 (`MHP01`, `MHP06`) | **16** | **16 (High)** | Business Continuity / IT Ops | POA&M (31 Jan 2027) |
| **R-14** | Unvalidated Full Customer Document Backup Restore | C-06 (`MHP06`) | **15** | **15 (High)** | Infrastructure & Backup Lead | POA&M (15 Jan 2027) |
| **R-15** | Indefinite Post-Termination Backup Retention (DPA Cl. 9) | C-07 (`MHP04`, `MHP05`) | **16** | **16 (High)** | Data Privacy Officer / Legal | Pre-Onboarding Blocker |
| **R-16** | Unauthorized Cross-Border Data Transfers (DPA Cl. 7) | C-07 (`MHP04`, `MHP05`, `MHP06`) | **20** | **20 (Critical)** | Legal & Compliance Lead | Pre-Onboarding Blocker |
| **R-17** | Uncontrolled Subprocessor Onboarding (DPA Cl. 4) | C-08 (`MHP01`, `MHP03`–`MHP06`) | **20** | **20 (Critical)** | TPRM / Vendor Mgmt Lead | Pre-Onboarding Blocker |
| **R-18** | Weak Breach SLA ("Where Practicable") & Discretionary Audits | C-07, C-08 (`MHP04`, `MHP05`) | **20** | **20 (Critical)** | General Counsel / GRC Lead | Pre-Onboarding Blocker |
| **R-19** | ISO 27001 Scope Exclusion & Unconfirmed Surveillance Audit | C-04, C-08 (`MHP02`) | **12** | **8 (Medium)** | GRC Analyst | POA&M (20 Dec 2026) |

---

## 📝 6. Executive Decision, Approval Conditions & Oversight

**Decision:** **Conditionally Approved (Hold on Production Go-Live)**  
**Decision Maker:** Enterprise Operations / Procurement Lead, Halisans Technologies (29 November 2026)

### Must-Close Pre-Onboarding Blockers *(Due 15 December 2026 — Zero Sensitive Data Upload Prior to Closure)*
1. **100% Privileged Admin MFA & PAM (`R-01`):** Enforce phishing-resistant MFA across all support admin accounts and migrate emergency access to a vaulted PAM break-glass workflow.
2. **Independent `PT-01` IDOR Retest Letter (`R-02`):** Signed production retest attestation from Redwood Security Labs confirming cross-tenant IDOR remediation.
3. **SOC 2 Bridge Letter (`R-12`):** Signed bridge letter covering 01 January 2026 to present.
4. **Premium Plan SSO & SIEM Logging (`R-06`, `R-11`):** Enterprise Premium tier with SAML 2.0 SSO, IdP-enforced MFA, `CC7.2` log-forwarding closure, and SIEM audit log streaming configured.
5. **Scope Hardening (`R-10`, `R-17`):** Contractual disablement of the unverified third-party document conversion service and mobile integration.
6. **Redlined & Executed DPA (`R-15`–`R-18`):** Amended `CV-DPA-3.2` enforcing $\le 48$-hour breach SLA (removing *"where practicable"*), 30-day subprocessor objection rights, mandatory post-incident audit rights, approved EU/UK hosting lock with SCCs, $\le 180$-day backup purge with Destruction Certificate, full subprocessor register, and cloud host SOC 2 Type II report.

### Time-Bound Post-Onboarding POA&M Gates
- **20 December 2026:** Automated $\le 4$-hour leaver offboarding (`R-03`), Q4 privileged access review sign-off (`R-04`), KMS/encryption brief (`R-07`), and ISO 27001 SoA / March 2026 surveillance audit proof (`R-19`).
- **15 January 2027:** $\le 90$-day service account rotation (`R-05`), `PT-03`/CSP security header verification (`R-09`), and full customer file content restore test with $\le 24$-hour RPO (`R-14`).
- **31 January 2027:** Expanded penetration test covering the internal admin console (`R-10`) and full DR failover retest achieving $\le 8$-hour RTO (`R-13`).

### Ongoing Oversight & Exit Triggers
- **Reassessment Cadence:** Pre-go-live blocker gate review (`16 Dec 2026`), final POA&M closure audit (`01 Feb 2027`), and Annual Tier 1 Reassessment (`29 Nov 2027`).
- **Exit Triggers:** Penalty-free termination, mandatory 30-day data export, and certified $\le 180$-day destruction if CloudVault misses the `15 Dec 2026` blocker gate, fails the `31 Jan 2027` DR/pentest deadline, onboards an unapproved subprocessor, or suffers an unmitigated material breach.

---

## 📂 Assessment Workpapers & Evidence Repository

| Workpaper / Artifact | Description | File Link |
| :--- | :--- | :--- |
| **01. Vendor Onboarding Assessment** | Vendor profile, business intake context, and 5-factor inherent risk screening. | [View Workpaper (`01 Vendor Onboarding Assessment.xlsm`)](./01%20Vendor%20Onboarding%20Assessment.xlsm) |
| **02. Security Evidence Review** | Verification log auditing `MHP01`–`MHP06` exceptions, scope limitations, and follow-up clarifications. | [View Workpaper (`02 Security Evidence Review.xlsx`)](./02%20Security%20Evidence%20Review.xlsx) |
| **03. Security Control Assessment** | 8-domain control effectiveness matrix (`C-01`–`C-08`) mapped to ISO 27001:2022 Annex A & NIST CSF 2.0. | [View Workpaper (`03 Security Control Assessment.xlsx`)](./03%20Security%20Control%20Assessment.xlsx) |
| **04. Third-Party Risk Register** | 19-risk quantitative 5×5 inherent vs. residual risk register (`R-01`–`R-19`) with assigned owners. | [View Workpaper (`04 Third Party Risk Register.xlsm`)](./04%20Third%20Party%20Risk%20Register.xlsm) |
| **05. Risk Treatment Plan** | Prioritized remediation roadmap (`P1`–`P4`), pre-contract/pre-go-live blockers, and verification evidence criteria. | [View Workpaper (`05 Risk Treatment Plan.xlsx`)](./05%20Risk%20Treatment%20Plan.xlsx) |
| **06. Vendor Security Assessment Report** | Complete formal pre-onboarding security assessment report (v1.0, 29 Nov 2026). | [View Report (`06 Vendor Security Assessment Report.docx`)](./06%20Vendor%20Security%20Assessment%20Report.docx) |
| **07. Management Approval Memo** | Executive conditional approval memo defining pre-onboarding gates, POA&M milestones, and exit triggers. | [View Memo (`07 Management Approval Memo.docx`)](./07%20Management%20Approval%20Memo.docx) |
| **Vendor Raw Evidence Pack** | Complete simulated vendor evidence bundle (`MHP01`–`MHP06` + Halisans Assessment Brief). | [Browse Folder (`cloud vault/`)](./cloud%20vault/) |

---

## 🔗 Cross-Functional Pillar Architecture

While TPRM is governed under **GRC**, it interfaces directly with **IAM** and **SOC**:
- **TPRM Program Hub:** [← Return to TPRM Vendor Assessment Registry](../README.md) | [View Vendor Assessment #2: Meridian Health Partners →](../meridian-health-partners/)
- **Identity & Access Management (IAM):** [View IAM TPRM Identity Governance](../../../IAM/README.md) (`R-01`, `R-03`, `R-04`, `R-05`, `R-06` — privileged support admin MFA, leaver offboarding SLA, quarterly privileged reviews, SAML 2.0 SSO).
- **Security Operations Center (SOC):** [View SOC TPRM Supply Chain Telemetry](../../../SOC/README.md) (`R-02`, `R-08`, `R-10`, `R-11`, `R-13`, `R-14` — SIEM log-forwarding remediation, CloudVault audit log streaming, pentest verification, DR resilience).
- **Application Security Contrast:** [Explore OWASP Threat Modeling & STRIDE Audit](../../../SOC/appsec-threat-modeling-student-portal/) (Software architecture & Level-1 DFD threat modeling).

---

## 📬 Contact & Information

- **Analyst:** Adekunle Olanrewaju
- **Role:** Lead GRC Analyst — Third-Party Risk & Information Security Governance
- **Email:** [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com)
- **LinkedIn:** [linkedin.com/in/adekunle-olanrewaju-20261844b](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b)
- **Monorepo:** [github.com/Adekunle-sec/cybersecurity-portfolio](https://github.com/Adekunle-sec/cybersecurity-portfolio)
