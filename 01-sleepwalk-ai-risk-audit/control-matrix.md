# Control Matrix: Sleep walk Safeguards & HITL Controls

| Control ID | Control Type | Target Risks | Control Description | Audit Evidence / Implementation |
| :--- | :--- | :--- | :--- | :--- |
| **CTL-01** | Preventive (Privacy & Secrets) | RSK-02 | Local Data Isolation via `.gitignore` and environment variables (`answers.json` and `.env` never leave local disk). | `.gitignore` file + sanitized `answers.example.json` schema template |
| **CTL-02** | Preventive (Data Minimization) | RSK-01 | PII Strip-and-Rehydrate Pipeline: name, phone, email, and address are stripped before LLM API calls and merged locally into the final document. | Prompt builder preprocessing function stripping contact header fields |
| **CTL-03** | Preventive / Detective (Accuracy) | RSK-03 | Grounded System Prompting with explicit negative constraints prohibiting invention of employers, dates, degrees, or unverified tools. | System prompt template + side-by-side resume diff check prior to export |
| **CTL-04** | Preventive (Human Oversight) | RSK-04, RSK-07 | Mandatory Human-in-the-Loop (HITL) Approval Gate: agent drafts outputs and populates fields in preview mode, requiring explicit human confirmation before final submission. | Execution pause state requiring manual review and click on final ATS Submit button |
| **CTL-05** | Preventive (Security & Fairness) | RSK-05, RSK-06, RSK-08 | Delimiter-isolated JD parsing, weighted multi-criteria scoring rubric with manual override, and rate-limited user-initiated runs. | Structured scoring configuration + delimited prompt input wrappers |
| **CTL-06** | Detective (Auditability) | RSK-03, RSK-04 | Run Logging & Version Diffing: saving timestamped input/output artifacts locally so every tailored resume can be audited against the master profile. | Local run log recording job URL, timestamp, tailored artifact filename, and approval status |
