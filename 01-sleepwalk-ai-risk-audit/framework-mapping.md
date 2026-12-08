# Governance Framework Mapping: NIST AI RMF 1.0 & ISO/IEC 42001:2023

| Framework | Function / Clause | Requirement Summary | How `Sleep walk` Implements It |
| :--- | :--- | :--- | :--- |
| **NIST AI RMF 1.0** | **GOVERN 1.1 / 1.5** | Establish policies, accountability, and risk tolerances for AI use. | Defined acceptable-use boundary: AI is restricted to drafting/assistance; human retains 100% submission accountability. |
| **NIST AI RMF 1.0** | **MAP 1.1 / 2.3** | Document intended purpose, context of use, data sources, and potential impacts. | System Architecture & Data Flow Map (`README.md`) documenting PII boundaries, external API dependencies, and stakeholder impact. |
| **NIST AI RMF 1.0** | **MEASURE 2.5 / 2.6** | Evaluate AI outputs for validity, reliability, accuracy, and hallucination risks. | Side-by-side factual verification of tailored resume bullets against master profile prior to export (`CTL-03`). |
| **NIST AI RMF 1.0** | **MANAGE 2.2 / 4.1** | Apply risk treatments, human oversight mechanisms, and kill-switch/override controls. | Hard-coded HITL pause before form submission (`CTL-04`) and `.gitignore` isolation (`CTL-01`). |
| **ISO/IEC 42001** | **Clause 6.1.2 & 6.1.4** | AI Risk Assessment and AI System Impact Assessment. | Documented 8-risk register (`risk-register.csv`) scoring likelihood, impact, and residual risk. |
| **ISO/IEC 42001** | **Annex A.5** | Assessing impacts of AI systems on individuals and external parties. | Evaluated misrepresentation risk to employers and career/privacy harm to the applicant. |
| **ISO/IEC 42001** | **Annex A.7** | Data quality, provenance, and privacy governance for AI systems. | Verified single-source-of-truth profile data (`answers.json`) and PII stripping prior to third-party API calls (`CTL-02`). |
| **ISO/IEC 42001** | **Annex A.8 & A.9** | Transparency, system limitations documentation, and responsible human-in-the-loop operation. | Explicit documentation of LLM hallucination/DOM drift limitations and mandatory human review workflow (`CTL-04`, `CTL-06`). |
