# Executive Remediation Report: FinTech AI Governance Readiness

**Prepared for:** Chief Risk Officer (CRO), NovaPay Europe Ltd.  
**Audit Scope:** `CreditScore-ML v2.4` (EU AI Act High-Risk) & `AML-Triage-AI v1.8` (FinCrime Operations)  
**Overall Control Rating:** **Needs Improvement (3 Critical/High Gaps Identified)**

---

## 1. Executive Summary
NovaPay's machine learning models deliver strong operational throughput across retail underwriting and cross-border AML alert prioritization. However, our governance review identified **control gaps** against **EU AI Act High-Risk obligations (Articles 9–14)** and **ISO/IEC 42001** standards—most notably proxy discrimination risk from postal-code features, disabled production SHAP explainability, short audit-log retention (30 days), and AML analyst alert fatigue (86% false-positive rate on low-value corridors).

## 2. Priority Remediation Roadmap (90-Day Plan)

| Phase | Timeline | Priority Actions | Control Owner | Target Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1: Immediate Risk Containment** | **Days 1–30** | 1. Drop 3-digit postal-code features from `CreditScore-ML` and re-validate subgroup parity.<br>2. Purge unhashed email identifiers from ML feature store. | Head of Data Science & Data Privacy Officer | Mitigates direct proxy-bias and GDPR/Art. 10 data-hygiene exposure. |
| **Phase 2: Transparency & Audit Trail** | **Days 31–60** | 1. Enable production SHAP top-3 adverse-action reason codes in credit decline notices and analyst UI.<br>2. Configure immutable 5-year decision logging (model version + feature snapshot + decision ID). | ML Engineering & Platform Risk | Supports compliance with EU AI Act Articles 12, 13, and 14. |
| **Phase 3: Continuous Monitoring & AML Tuning** | **Days 61–90** | 1. Deploy automated PSI drift alerts (`PSI > 0.25`) and quarterly Model Risk Committee sign-offs.<br>2. Re-segment `AML-Triage-AI` corridor thresholds to reduce low-value false positives and analyst rubber-stamping. | Model Risk Management (MRM) & FinCrime Ops | Establishes ongoing Article 9 lifecycle governance and reduces EDD alert fatigue. |
