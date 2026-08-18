# Module 1: Cross-Border Data Transfer & TIA Framework

This framework provides an audit-ready methodology for evaluating, documenting, and securing international data transfers from the EEA to third countries under **GDPR Chapter V** and **EDPB Recommendations 01/2020**.

---

## 📑 Core Documentation

1. [Transfer Inventory & Data Mapping](./transfer-mapping.md)
2. [6-Step TIA Risk Matrix](./tia-risk-matrix.md)
3. [Technical & Organizational Safeguards](./technical-safeguards.md)

---

## 📌 Executive Summary snippet: TIA Risk Assessment Matrix

Below is a preview of the 6-step EDPB-aligned risk assessment:

| TIA Step | Assessment Metric | Operational & Legal Analysis | Risk Status |
| :--- | :--- | :--- | :--- |
| **Step 1: Transfer Mapping** | Data Scope | Account, transactional, and support logs accessed via encrypted portal. | `LOW` |
| **Step 2: Transfer Tool** | Legal Basis | Standard Contractual Clauses (EU SCCs) — Module 2 (Controller-to-Processor). | `COMPLIANT` |
| **Step 3: Foreign Law** | Surveillance Laws | Evaluated destination country interception powers and public authority access rules. | `MEDIUM` |
| **Step 4: Equivalence** | Effectiveness | Identified risk: Foreign public authority data requests without judicial warrants. | `GAP IDENTIFIED` |
| **Step 5: Safeguards** | Risk Mitigation | Implemented mandatory AES-256 encryption (EU-held keys) & Warrant Canary. | `RISK MITIGATED` |
| **Step 6: Review** | Ongoing Audit | Mandatory annual review or immediate re-evaluation upon local law changes. | `SCHEDULED` |

> [!NOTE]
> All encryption keys are strictly held within the EU jurisdiction by the Data Exporter.
