# Internal Security Audit: Botium Toys

> Simulated GRC audit based on a fictional lab scenario from the Google Cybersecurity Certificate, expanded with a risk matrix and prioritized remediation roadmap.

## Scenario
Botium Toys is a small U.S. toy business operating one combined office, storefront, and warehouse while expanding online sales in the U.S. and the EU. Its IT manager requested an internal NIST CSF-aligned audit to evaluate risks, controls, and compliance exposure around online payments and EU data handling.

## Overview
- **Scope:** Full security program (equipment, internal network, systems, physical site)
- **Risk Rating:** 8/10 (High compliance/fine risk; Medium asset-loss impact)
- **Frameworks:** NIST CSF (Identify), PCI DSS, GDPR, SOC 1 / SOC 2

## Top Gaps
- Unrestricted staff access to cardholder data and PII/SPII (no RBAC, least privilege, or separation of duties)
- Unencrypted credit card data in transit, processing, and storage
- No disaster recovery plan, backups, IDS, or centralized password manager
- Ad-hoc legacy system maintenance schedules

## Deliverables
- Audit report: [`report/audit-report.md`](report/audit-report.md)
- Risk & 30/60/90-day roadmap: [`report/risk-matrix.md`](report/risk-matrix.md)
- Controls & compliance checklist: [`evidence/controls-and-compliance.csv`](evidence/controls-and-compliance.csv)

## Limitations
Derived solely from provided lab artifacts; no live vulnerability scanning, penetration testing, or stakeholder interviews were performed.
