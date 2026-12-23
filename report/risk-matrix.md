# Risk Matrix & Remediation Roadmap

| ID | Risk / Gap | Severity | Target Window | Action |
|---|---|---|---|---|
| R-01 | Unencrypted cardholder & PII/SPII data | Critical | 0–30 days | Enforce TLS, DB/field encryption, tokenize payments |
| R-02 | No least privilege / CEO ops+payroll overlap | High | 0–30 days | Roll out RBAC, SSO/MFA, separate finance approvals |
| R-03 | No backups or DR plan | High | 0–30 days | Automate immutable off-site backups; run DR drill |
| R-04 | No IDS & weak password enforcement | Medium-High | 31–60 days | Deploy IDS/SIEM alerts; mandate password manager |
| R-05 | Missing asset classification & legacy SLA | Medium | 61–90 days | Tag data sensitivity; set patch/retirement calendar |
