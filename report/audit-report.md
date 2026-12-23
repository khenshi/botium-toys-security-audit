# Botium Toys Audit Report

## Scope & Goals
Assess existing assets, controls, and regulatory alignment across Botium Toys' single physical site (office, storefront, warehouse) and growing online operations[cite: 1].

## Assets in Scope
- On-premises and end-user equipment (desktops, laptops, phones, peripherals, cameras)[cite: 1]
- Storefront and warehouse inventory[cite: 1]
- Core systems (accounting, telecom, database, security, e-commerce, inventory)[cite: 1]
- Network, storage/retention, and legacy systems requiring manual monitoring[cite: 1]

## Controls Summary
- **Present:** Firewall rules, antivirus monitoring, data integrity/availability checks, physical locks, CCTV, fire detection/suppression[cite: 1, 2, 3, 4]
- **Missing / Weak:** Least privilege, separation of duties (CEO handles daily ops and payroll), encryption, IDS, backups, DR plan, strong password policy/manager, legacy maintenance SLA[cite: 1, 2, 3, 4]

## Compliance Highlights
- **PCI DSS:** Non-compliant on access restriction, cardholder encryption, and credential management[cite: 1, 4]
- **GDPR:** 72-hour breach notification and privacy policies exist; asset classification and data encryption are gaps[cite: 1, 5]
- **SOC 1 / SOC 2:** Integrity/validation active; RBAC, separation of duties, and PII/SPII confidentiality need work[cite: 1, 5, 6]

## Recommendations
Prioritize least privilege, separation of duties, encryption, formal asset classification, DR/backups, IDS, and scheduled legacy maintenance[cite: 1, 2, 3, 4, 6].
