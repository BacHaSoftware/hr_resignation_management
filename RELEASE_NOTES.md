# Odoo 20 release notes

## 20.0.1.0.4

- Resignation request, checklist, approval, and handover work with OpenHRMS 20.
- Approval registers Odoo 20 employee departure; Reset to Draft restores employee, user, contract, and eligible refused leave states.
- HR and employee actions enforce role and request state checks.

### Verification — 2026-12-18

| Edition | Result |
| --- | --- |
| CE | 72 passed, 0 failed, 0 errors; fresh install and functional tests |
| EE | 72 passed, 0 failed, 0 errors; fresh install and functional tests |

Suites cover access rules, browser tours, approval, cron, departure, and time off restoration.
