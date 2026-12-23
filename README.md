# Internal Security Audit: Botium Toys

> Fictional lab scenario from the Google Cybersecurity Certificate, expanded with a risk matrix and prioritized remediation plan.

## Overview
- **Scope:** Full security program (equipment, internal network, systems, physical site)[cite: 1]
- **Risk Rating:** 8/10 (High compliance/fine risk; Medium asset-loss impact)[cite: 1]
- **Frameworks:** NIST CSF (Identify), PCI DSS, GDPR, SOC 1 / SOC 2[cite: 1, 2, 4, 5]

## Top Gaps
- Unrestricted staff access to cardholder data and PII/SPII (no RBAC, least privilege, or separation of duties)[cite: 1, 2, 4, 5]
- Missing encryption for payment card data in transit and at rest[cite: 1, 2, 4]
- No disaster recovery plan, backups, IDS, or centralized password manager[cite: 1, 2, 4]
- Ad-hoc legacy system maintenance schedules[cite: 1, 2, 3]

## Deliverables
- Audit report: [`report/audit-report.md`](report/audit-report.md)
- Risk & 30/60/90-day roadmap: [`report/risk-matrix.md`](report/risk-matrix.md)
- Checklist CSV: [`evidence/controls-and-compliance.csv`](evidence/controls-and-compliance.csv)

## Limitations
Based on provided lab artifacts without live scanning, penetration testing, or stakeholder interviews[cite: 1, 2].
