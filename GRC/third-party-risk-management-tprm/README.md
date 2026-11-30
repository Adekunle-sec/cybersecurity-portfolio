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

# Third-Party Risk Management (TPRM) & Vendor Security Due Diligence | CloudVault Workspace

**Governance, Risk & Compliance (GRC) | Vendor Due Diligence | ISO/IEC 27001:2022 | SOC 2 Type II**

📍 Lagos, Nigeria · [LinkedIn](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b) · [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com) · [GitHub Profile](https://github.com/Adekunle-sec)

---

## 🎯 Executive Summary

This project documents an enterprise **Third-Party Risk Management (TPRM) Security Evidence Review and Risk Assessment** conducted at **Halisans Technologies**. 

Halisans proposed engaging **CloudVault Solutions Ltd.** (UK) to deploy the **CloudVault Document Workspace**, a multi-tenant cloud SaaS platform intended to store, index, and transmit sensitive enterprise records—including employee HR files, patient care records, client non-disclosure agreements, clinical care coordination handoffs, and confidential financial documentation across 35 initial staff and mentors.

As Lead GRC Analyst, I performed an end-to-end third-party vendor due diligence assessment:
1. **Intake & Scoping:** Classified vendor criticality (Tier 1 Critical) and established inherent risk across 5 risk dimensions.
2. **Evidence Due Diligence:** Audited the vendor's submitted security evidence pack (SOC 2 Type II, ISO/IEC 27001:2022 certificate, third-party network/web pentest summary, BCP/DR plan, and Vendor Security Questionnaire).
3. **Control Evaluation:** Evaluated 18 security domains, identified carve-outs, unverified assertions, and critical evidence gaps.
4. **Quantitative Risk Scoring:** Constructed a 5×5 Inherent vs. Residual Risk Register mapping threats against ISO 27001:2022 Annex A and NIST CSF supply chain standards.
5. **Contractual Governance & Approval Memo:** Formulated a formal Risk Treatment Plan, identified pre-onboarding blockers, and delivered an executive **Conditional Approval Memo** to leadership.

---

## 📅 7-Day Progressive Rollout Schedule

This project is actively delivered across a structured 7-day operational progression. Each milestone publishes auditable workpapers, risk registers, and contractual governance artifacts:

| Day | Milestone / Phase | Operational Focus & Evidence Artifacts | Status |
| :---: | :--- | :--- | :---: |
| **Day 1** | **Vendor Intake, Scoping & Inherent Risk** | Business intake context, vendor profile, 5-dimensional inherent risk classification, and data tiering. | 🟢 **Published** |
| **Day 2** | **Security Evidence Due Diligence** | Verification audit of SOC 2 Type II, ISO 27001:2022 certificate validity, independent pentest findings, and carve-outs. | 📅 *Day 2 Cadence* |
| **Day 3** | **Security Control Assessment & Mapping** | Assessment across 18 control domains cross-mapped to ISO/IEC 27001:2022 Annex A and NIST CSF Supply Chain (GV.SC). | 📅 *Day 3 Cadence* |
| **Day 4** | **Third-Party Risk Register (5×5 Matrix)** | Quantitative inherent vs. residual scoring calculating business impact, likelihood, and compensating controls. | 📅 *Day 4 Cadence* |
| **Day 5** | **Risk Treatment Plan & Contractual Riders** | Pre-onboarding blockers, Data Processing Agreement (DPA) amendments, BAA mandates, and SLA availability guarantees. | 📅 *Day 5 Cadence* |
| **Day 6** | **Cross-Pillar Technical Integration** | **IAM:** Vendor identity lifecycle, Entra ID B2B guests, and PAM.<br>**SOC:** Vendor API telemetry ingestion & supply chain alerts. | 📅 *Day 6 Cadence* |
| **Day 7** | **Executive Report & Management Memo** | Final Vendor Security Assessment Report and Management Conditional Approval Memo submitted to the executive board. | 📅 *Day 7 Cadence* |

---

## 🏢 Day 1 Deep-Dive: Vendor Intake & Inherent Risk Scoping

### 1. Business Context & Organizational Scope
- **Assessing Entity:** Halisans Technologies (GRC & Cybersecurity Team)
- **Vendor Legal Name:** CloudVault Solutions Ltd. (United Kingdom)
- **Target Service:** CloudVault Document Workspace (Enterprise Multi-Tenant SaaS)
- **Internal Business Sponsor:** Director of Clinical & Enterprise Operations
- **Target Population:** Initial deployment supporting 35 staff, clinical coordinators, and mentors
- **Contract Commitment:** \$85,000 / year (Enterprise Premium Plan, 1-Year MSA with DPA & HIPAA BAA)

### 2. Asset & Data Exposure Profile
The proposed deployment involves uploading and processing high-sensitivity enterprise data:
- **Protected Health Information (PHI / ePHI):** Patient medical notes, care coordination handoffs, and healthcare claims documentation (triggers **HIPAA / HITECH** compliance and statutory Business Associate Agreement requirements).
- **Personally Identifiable Information (PII):** Employee HR records, national identification numbers, banking details, and contractor files (triggers **UK/EU GDPR** and **NDPA** obligations).
- **Corporate Intellectual Property:** Proprietary business procedures, client SLAs, and strategic partnership agreements.
- **Criticality Classification:** **Tier 1 – Critical Risk** (due to regulatory impact, non-public multi-tenant cloud storage, and operational reliance).

### 3. Inherent Risk Evaluation (5-Factor Assessment)

| Inherent Risk Dimension | Evaluated Criteria | Inherent Rating | Risk Rationale |
| :--- | :--- | :---: | :--- |
| **Data Sensitivity** | Will regulated data be stored or processed? | **Critical (5/5)** | Direct exposure of regulated PHI and PII in a multi-tenant cloud storage environment. |
| **Privileged Access** | Will the vendor have access to internal networks or credentials? | **High (4/5)** | Vendor integrates via SAML 2.0 Identity Federation (Entra ID); vendor support staff possess privileged infrastructure access. |
| **Operational Availability** | Would a vendor outage disrupt core business operations? | **High (4/5)** | Clinical care workflows, patient intake handoffs, and enterprise document retrieval depend directly on workspace uptime. |
| **Regulatory & Legal** | Are there statutory compliance or breach notification mandates? | **Critical (5/5)** | Triggers statutory HIPAA, UK GDPR, and NDPA obligations; unauthorized exposure creates catastrophic civil liability. |
| **Vendor Concentration** | How easily can the organization replace this vendor? | **Moderate (3/5)** | Document extraction and migration to an alternate provider is feasible within 30–60 days, avoiding complete vendor lock-in. |

---

## 📂 Assessment Workpapers & Evidence Repository

The complete operational workpaper repository is maintained in this directory:

| Workpaper / Artifact | Description | File Link |
| :--- | :--- | :--- |
| **01. Vendor Onboarding Assessment** | Formal intake profile, data classification, and 5-factor inherent risk calculation. | [View Workpaper (`01 Vendor Onboarding Assessment.xlsm`)](./01%20Vendor%20Onboarding%20Assessment.xlsm) |
| **02. Security Evidence Review** | Rigorous verification notes across vendor-supplied compliance certificates and reports. | [View Workpaper (`02 Security Evidence Review.xlsx`)](./02%20Security%20Evidence%20Review.xlsx) |
| **03. Security Control Assessment** | 18-domain control audit cross-mapped to ISO 27001:2022 Annex A and NIST CSF. | [View Workpaper (`03 Security Control Assessment.xlsx`)](./03%20Security%20Control%20Assessment.xlsx) |
| **04. Third-Party Risk Register** | Quantitative risk register calculating CVSS v3.1, inherent likelihood, impact, and residual scores. | [View Workpaper (`04 Third Party Risk Register.xlsm`)](./04%20Third%20Party%20Risk%20Register.xlsm) |
| **05. Risk Treatment Plan** | Actionable remediation roadmaps, designated risk owners, SLAs, and pre-onboarding blockers. | [View Workpaper (`05 Risk Treatment Plan.xlsx`)](./05%20Risk%20Treatment%20Plan.xlsx) |
| **06. Vendor Security Assessment Report** | Comprehensive 22-page technical evaluation detailing testing gaps, findings, and analysis. | [View Report (`06 Vendor Security Assessment Report.docx`)](./06%20Vendor%20Security%20Assessment%20Report.docx) |
| **07. Management Approval Memo** | Executive decision briefing establishing conditional onboarding criteria and go-live gates. | [View Memo (`07 Management Approval Memo.docx`)](./07%20Management%20Approval%20Memo.docx) |
| **Vendor Raw Evidence Pack** | Complete bundle of vendor-supplied evidence (SOC 2, ISO 27001, Pen Test, BCP/DR, DPA). | [Browse Folder (`cloud vault/`)](./cloud%20vault/) |

---

## 🔗 Cross-Functional Pillar Architecture

While TPRM is governed under **GRC**, it interfaces directly with **IAM** and **SOC**:
- **Identity & Access Management (IAM):** [View IAM Third-Party Vendor Access Controls](../../IAM/README.md#third-party-vendor-access-governance) (SAML 2.0 SSO, Entra ID B2B guest accounts, mandatory FIDO2 MFA, and quarterly access certification).
- **Security Operations Center (SOC):** [View SOC Vendor Telemetry Monitoring](../../SOC/README.md#third-party-siem-telemetry--supply-chain-monitoring) (CloudVault API audit logging into Microsoft Sentinel, impossible travel alerts, and data exfiltration hunting).
- **Application Security Contrast:** [Explore OWASP Threat Modeling & STRIDE Audit](../../SOC/appsec-threat-modeling-student-portal/) (Software architecture & DFD data flow modeling).

---

## 📬 Contact & Information

- **Analyst:** Adekunle Olanrewaju
- **Role:** Lead GRC Analyst — Third-Party Risk & Information Security Governance
- **Email:** [tayour.ola@gmail.com](mailto:tayour.ola@gmail.com)
- **LinkedIn:** [linkedin.com/in/adekunle-olanrewaju-20261844b](https://www.linkedin.com/in/adekunle-olanrewaju-20261844b)
- **Monorepo:** [github.com/Adekunle-sec/cybersecurity-portfolio](https://github.com/Adekunle-sec/cybersecurity-portfolio)
