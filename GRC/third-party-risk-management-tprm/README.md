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

## 🏢 1. Business Context & Organizational Scope

- **Assessing Entity:** Halisans Technologies (GRC & Cybersecurity Team)
- **Vendor Legal Name:** CloudVault Solutions Ltd. (Company registered in the United Kingdom)
- **Target Service:** CloudVault Document Workspace (Enterprise Multi-Tenant SaaS)
- **Internal Business Sponsor:** Director of Clinical & Enterprise Operations
- **Target Population:** Initial deployment supporting 35 staff, clinical coordinators, and mentors
- **Contract Commitment:** \$85,000 / year (Enterprise Premium Plan, 1-Year Master Services Agreement with executed DPA and HIPAA BAA)

### Asset & Data Exposure Profile
The proposed deployment involves uploading and processing high-sensitivity enterprise data:
- **Protected Health Information (PHI / ePHI):** Patient medical notes, care coordination handoffs, and healthcare claims documentation (triggers **HIPAA / HITECH** compliance and statutory Business Associate Agreement requirements).
- **Personally Identifiable Information (PII):** Employee HR records, national identification numbers, banking details, and contractor files (triggers **UK/EU GDPR** and **NDPA** obligations).
- **Corporate Intellectual Property:** Proprietary business procedures, client SLAs, and strategic partnership agreements.
- **Criticality Classification:** **Tier 1 – Critical Risk** (due to regulatory impact, non-public multi-tenant cloud storage, and operational reliance).

---

## ⚖️ 2. Inherent Risk Evaluation (5-Factor Assessment)

| Inherent Risk Dimension | Evaluated Criteria | Inherent Rating | Risk Rationale |
| :--- | :--- | :---: | :--- |
| **Data Sensitivity** | Will regulated data be stored or processed? | **Critical (5/5)** | Direct exposure of regulated PHI and PII in a multi-tenant cloud storage environment. |
| **Privileged Access** | Will the vendor have access to internal networks or credentials? | **High (4/5)** | Vendor integrates via SAML 2.0 Identity Federation (Entra ID); vendor support staff possess privileged infrastructure access. |
| **Operational Availability** | Would a vendor outage disrupt core business operations? | **High (4/5)** | Clinical care workflows, patient intake handoffs, and enterprise document retrieval depend directly on workspace uptime. |
| **Regulatory & Legal** | Are there statutory compliance or breach notification mandates? | **Critical (5/5)** | Triggers statutory HIPAA, UK GDPR, and NDPA obligations; unauthorized exposure creates catastrophic civil liability. |
| **Vendor Concentration** | How easily can the organization replace this vendor? | **Moderate (3/5)** | Document extraction and migration to an alternate provider is feasible within 30–60 days, avoiding complete vendor lock-in. |

---

## 🔍 3. Security Evidence Due Diligence & Audit Findings

The GRC team audited six primary evidence artifacts provided by the vendor, distinguishing verified testing, self-attestations, and critical evidence gaps:

1. **SOC 2 Type II Report (`CV-SOC2-2025-04`):**
   - *Scope:* Evaluated Security, Availability, and Confidentiality trust services criteria.
   - *Key Finding & Carve-Out:* Primary cloud infrastructure hosting is carved out under the carve-out method without an attached sub-service organization SOC 2 report.
   - *CUEC Requirements:* Customer Complementary User Entity Controls mandate customer-side SAML 2.0 SSO enforcement, periodic access reviews, and audit log monitoring.
2. **ISO/IEC 27001:2022 Certification (`CV-ISMS-2024-117`):**
   - *Verification:* Valid UKAS-accredited certification covering CloudVault core software development and platform operations.
   - *Condition:* Verified Statement of Applicability (SoA v3.1) includes controls for cloud services (A.5.23) and supplier relationships (A.5.19–A.5.21).
3. **Independent Penetration Testing Summary:**
   - *Testing Scope:* Web application and external API endpoints.
   - *Findings:* 1 High finding (session fixation on legacy endpoint) and 2 Medium findings (missing security response headers). Remediation was verified via clean re-scan letter.
4. **Business Continuity & Disaster Recovery (BCP/DR) Plan:**
   - *Recovery Metrics:* Recovery Point Objective (RPO) $\le 4$ hours; Recovery Time Objective (RTO) $\le 8$ hours.
   - *Annual Testing:* Last failover test executed successfully in Q3 2025.
5. **Data Protection Agreement (DPA) & Statutory Requirements:**
   - Evaluated cross-border data transfer mechanisms, subprocessor notification clauses (mandating 30 days prior written notice), and 72-hour security incident notification commitments.

---

## 📊 4. 18-Domain Security Control Assessment & Cross-Mapping

The assessment audited 18 control domains against **ISO/IEC 27001:2022 Annex A** and **NIST Cybersecurity Framework (CSF 2.0 GV.SC)**:

| Control Domain | Evaluated Standard | Assessment Disposition | Required Remediation / Compensating Control |
| :--- | :--- | :---: | :--- |
| **Data Encryption at Rest** | ISO 27001 A.8.24 / NIST SC-28 | **Verified (Compliant)** | AES-256 encryption across all storage volumes; AWS KMS customer-managed keys (CMK). |
| **Data Encryption in Transit** | ISO 27001 A.8.24 / NIST SC-8 | **Verified (Compliant)** | TLS 1.3 enforced; TLS 1.0/1.1 disabled across public API gateway and customer portal. |
| **Identity & Authentication** | ISO 27001 A.8.5 / NIST IA-2 | **Conditional** | SAML 2.0 SSO mandated (Enterprise plan); local vendor credential login disabled. |
| **Privileged Access Control** | ISO 27001 A.8.2 / NIST AC-6 | **Conditional** | Vendor personnel access requires Just-In-Time (JIT) elevation and ticketed approval. |
| **Logging & Monitoring** | ISO 27001 A.8.15 / NIST AU-2 | **Conditional** | Real-time SIEM log streaming into Halisans Microsoft Sentinel via REST API. |
| **Subprocessor Governance** | ISO 27001 A.5.21 / NIST GV.SC | **Evidence Gap (Blocker)** | Vendor must provide full subprocessor register and hosting provider SOC 2 Type II report. |
| **Incident Response & Breach** | ISO 27001 A.5.24 / NIST RS.CO | **Verified (Compliant)** | 72-hour formal notification commitment for confirmed security incidents. |

---

## 📈 5. Quantitative 5×5 Third-Party Risk Register

Risks were quantitatively scored across Inherent Likelihood ($1\text{–}5$) and Impact ($1\text{–}5$) to calculate Inherent Risk ($L \times I$). Compensating controls and contractual riders reduced residual exposure:

| Risk ID | Identified Risk Scenario | Inherent Risk | Applied Compensating Controls | Residual Risk | Risk Owner |
| :---: | :--- | :---: | :--- | :---: | :---: |
| **R-01** | Multi-tenant cross-tenant data leakage | **High (20)** | Logical container isolation, tenant ID scoping, and independent pentest verification. | **Low (4)** | Security Architect |
| **R-02** | Unverified hosting provider infrastructure | **High (20)** | Contractual requirement to submit hosting provider SOC 2 Type II report prior to go-live. | **Medium (8)** | Lead GRC Analyst |
| **R-03** | Credential stuffing targeting vendor accounts | **High (16)** | Enterprise SAML 2.0 SSO integration; Halisans Entra ID Conditional Access with FIDO2 MFA. | **Low (4)** | Lead IAM Analyst |
| **R-04** | Vendor administrative account compromise | **High (16)** | Contractual JIT access controls, mandatory MFA for vendor admins, and tamper-proof audit trails. | **Low (4)** | Lead IAM Analyst |
| **R-05** | Bulk document exfiltration | **High (15)** | Microsoft Defender for Cloud Apps anomaly alerts; mass download rate-limiting policies. | **Low (5)** | SOC Lead |
| **R-06** | Subprocessor unauthorized data transfer | **High (15)** | DPA contractual rider restricting subprocessor additions and enforcing 30-day objection rights. | **Low (6)** | Legal / GRC Lead |

---

## 📝 6. Executive Recommendation & Management Approval

**Final Disposition:** **CONDITIONAL APPROVAL**

The GRC team recommended conditional onboarding approval to executive management. Contract signature and production data migration are held subject to satisfying four mandatory pre-onboarding blockers:
1. **Hosting Provider SOC 2 Type II Report:** CloudVault must provide the SOC 2 Type II report for its primary cloud hosting infrastructure provider.
2. **Executed HIPAA BAA & DPA Riders:** Both parties must execute the HIPAA Business Associate Agreement and Data Protection Agreement with 72-hour breach notification guarantees.
3. **Enterprise SAML 2.0 SSO Activation:** Halisans Entra ID SAML SSO must be configured and validated before user account provisioning.
4. **Third-Party Document Conversion Disablement:** The unverified third-party document conversion feature must be disabled across Halisans' tenant.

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
