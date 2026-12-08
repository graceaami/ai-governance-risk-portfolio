# Responsible AI & Risk Assessment: Sleep walk (Human-in-the-Loop Career Agent)

## 1. Executive Summary
**Sleep walk** is a semi-automated job-application workflow that scans job postings, scores role-to-profile alignment, tailors ATS-compatible resumes, and assists with portal applications. Because agentic AI systems handling personal career records introduce privacy, accuracy, and unauthorized-action risks, this assessment evaluates the system's data flows, identifies 8 core operational and GenAI risks, and maps implemented safeguards to **NIST AI RMF 1.0** and **ISO/IEC 42001:2023**.

## 2. System Architecture & Data Flow Map
    [Local User Inputs]
      ├── Base Resume & Credentials (Local Storage)
      └── Screening Question Bank (answers.json — Excluded via .gitignore)
             │
             ▼
    [Stage 1: Ingestion & Match Scoring] ──► External Job Portals (Job Descriptions)
             │
             ▼
    [Stage 2: LLM Tailoring & Response Drafting] ──► External LLM API (Prompts + Profile Context)
             │
             ▼
    [Stage 3: Human-in-the-Loop (HITL) Review Gate] ◄── Mandatory User Inspection & Edit
             │
             ▼
    [Stage 4: Controlled Form Execution] ──► Browser Automation (Playwright) ──► Employer ATS

## 3. Scope & Key Governance Findings
* **System Classification:** Semi-autonomous LLM-assisted workflow (Limited/High operational sensitivity due to PII and external third-party submissions).
* **Primary Risk Areas:** Third-party LLM PII exposure, resume hallucination/embellishment, unintended form submission, and keyword scoring bias.
* **Primary Control Architecture:** Mandatory Human-in-the-Loop (HITL) approval gates prior to external submission, local credential/PII isolation (`.gitignore`), and deterministic schema constraints.
