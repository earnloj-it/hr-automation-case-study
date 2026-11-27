# Case Study: Two HR Automations for a Construction Company

**Read it here:** https://earnloj-it.github.io/hr-automation-case-study/

> Company, people and vendor names are anonymized. Source code is private because it holds company configuration.

| | Daily attendance report to LINE | Document OCR and expiry alerts |
|---|---|---|
| What it does | Pulls fingerprint scan times, leave and shifts from the cloud HR system every morning, works out who is late, on leave or absent, and sends one summary to the HR LINE group | Reads worker and vehicle documents from the office NAS with AI OCR, tracks expiry dates, and sends LINE alerts 30 and 7 days ahead |
| Covers | About 70 employees, 4 data sources | About 190 workers, 17 vehicles, 950+ documents |
| Stack | Node.js · Playwright · LINE Messaging API | Python · Gemini vision · SQLite · Streamlit · LINE Messaging API |
| Role | System designer and owner, built with AI (Claude Code) | System designer and owner, built with AI (Claude Code) |

Related: [back-office case study](https://earnloj-it.github.io/adms-backoffice-case-study/) · [LINE-to-ERP automation case study](https://github.com/earnloj-it/line-erp-automation-case-study)
