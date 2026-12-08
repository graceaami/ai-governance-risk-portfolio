# Regulatory Classification & Gap Memo: EU AI Act Assessment

**To:** Chief Risk Officer (CRO) & Head of Compliance, NovaPay Europe Ltd.  
**From:** AI Governance & Risk Consulting Team  
**Subject:** EU AI Act Risk Classification & Mandatory Control Gap Assessment  

---

## 1. Regulatory Risk Classification

| AI System | EU AI Act Classification | Statutory Basis | Rationale |
| :--- | :--- | :--- | :--- |
| **`CreditScore-ML v2.4`** | **High-Risk AI System** | **Article 6(2) & Annex III, Section 5(b)** | AI systems intended to evaluate the creditworthiness of natural persons or establish their credit score directly affect access to essential financial services and carry high fundamental-rights impact. |
| **`AML-Triage-AI v1.8`** | **Limited / Elevated Operational Risk** *(Subject to Strict Human Oversight & Banking Governance)* | **Recital 58 & Sectoral AMLD / EBA Guidelines** | While narrow fraud/AML detection models are generally exempted from Annex III credit-scoring classification, automated account freezes or deactivations without meaningful human review trigger high regulatory scrutiny under EU AML directives and GDPR Article 22. |

---

## 2. Mandatory EU AI Act Control Gap Assessment (`CreditScore-ML v2.4`)

| EU AI Act Requirement | Statutory Reference | Current State at NovaPay | Audit Finding & Gap Severity |
| :--- | :--- | :--- | :--- |
| **Risk Management System** | **Article 9** | Static pre-launch model risk review only; no post-deployment drift triggers. | **High Gap** — Lacks continuous lifecycle risk monitoring across changing macroeconomic conditions. |
| **Data & Data Governance** | **Article 10** | Training dataset includes 3-digit postal codes and device-OS metadata without proxy-bias testing. | **Critical Gap** — Postal code correlates strongly with protected socio-economic/ethnic demographics (proxy discrimination risk). |
| **Technical Documentation** | **Article 11 & Annex IV** | Feature list exists in Jupyter notebooks, but no consolidated Annex IV system dossier or data-lineage map is maintained. | **Medium Gap** — Fails supervisory inspection readiness requirements. |
| **Record-Keeping & Logging** | **Article 12** | Prediction scores logged for 30 days; input feature snapshots and model version IDs are overwritten. | **High Gap** — Insufficient audit trail to reconstruct historical adverse credit decisions. |
| **Transparency & User Notice** | **Article 13 & Article 86** | Rejection emails state generic *"internal policy criteria"* without feature-level adverse action reasons. | **High Gap** — Fails right-to-explanation standards for automated individual decision-making. |
| **Human Oversight** | **Article 14** | Analysts can override rejections, but UI displays only a raw probability score without SHAP reason codes, leading to automation bias. | **Medium Gap** — Oversight lacks interpretability tools needed for effective challenge. |
