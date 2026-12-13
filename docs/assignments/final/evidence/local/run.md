# Local final-test rehearsal

**Status:** All five cases passed on the local app. This is rehearsal evidence, not independent peer acceptance or a test of the final deployed release.

| Item | Value |
| --- | --- |
| App | `http://localhost:3001` |
| Database | Local `/pockit` at `127.0.0.1:5432` |
| Branch and commit | `docs/lab-7`, `003916d` |
| Date | 2026-12-11 |
| Test operator | Assistant, local rehearsal |

## Results

| Case | Result | Observed result |
| --- | --- | --- |
| FINAL-01 | PASS | Recorded THB 2,000 salary and THB 300 card purchase. Bank THB 2,000, card debt THB 300, income THB 2,000, expenses THB 300. Dining THB 120 and Groceries THB 180. History showed both transactions. |
| FINAL-02 | PASS | A THB 10 draft with two Dining allocations showed "Use each expense category only once" and disabled Save. Changing one category to Groceries enabled Save. I canceled the unsaved draft. No third transaction appeared. |
| FINAL-03 | PASS | Transferred THB 100 from Main bank to Wallet. Balances became THB 1,900 and THB 100. Income stayed THB 2,000 and expenses stayed THB 300. |
| FINAL-04 | PASS | Favorited the purchase, opened Favorites, duplicated it into an editable draft, and selected Cancel duplicate. After reload, the favorite and original transaction remained; there were still three transactions, and category totals stayed THB 120 and THB 180. |
| FINAL-05 | PASS, UI only | User A saw three A-only transactions. User B saw only the B-only THB 50 salary entry. Administrator saw User access controls and no financial balances or history. This did not test direct API authorization. |

The final local database check confirmed three transactions for User A, one for User B, and no financial accounts or transactions for the Administrator. Nattawut Premhunanant of the Pocket Ledger team is named as the peer tester for the separate peer UAT, not this local rehearsal.

## Local test setup changes

I used only the synthetic local demo identities. Before testing, User A had five old transactions, a THB 10,000 opening bank balance, and was disabled. I removed User A's old transactions and correction records, set User A and User B opening balances to zero, and re-enabled User A. I added a zero-opening-balance Wallet for User A and recorded the cases above. I added one THB 50 salary transaction for User B to make the privacy comparison visible.

I temporarily set the local demo password for the three synthetic demo identities, then restored it from the configured local `POCKIT_DEMO_PASSWORD`. No TA account or deployed data was used or changed.

## Screenshots

### Starting state and salary/purchase

![Fresh User A dashboard](00-fresh-user-dashboard.png)

![Salary form ready](01-salary-ready.png)

![Salary saved](01-salary-saved.png)

![Purchase form ready](01-purchase-ready.png)

![Salary and split purchase saved](01-income-and-split-purchase.png)

### Duplicate-category validation

![Duplicate category blocks Save](02-duplicate-category-blocked.png)

![Distinct categories enable Save](02-distinct-categories-enabled.png)

### Cash transfer

![Transfer form ready](03-transfer-ready.png)

![Transfer saved with balances](03-transfer-complete.png)

### Favorite and duplicate

![Favorite transaction view](04-favorite-view.png)

![Editable duplicate draft and Cancel duplicate](04-duplicate-editable-draft.png)

![Favorite and category totals after reload](04-after-reload-favorite-and-report.png)

### User privacy views

![User B sign-in screen](05-user-b-login.png)

![User B empty ledger before its test entry](05-user-b-empty-ledger.png)

![User B sees only its own test entry](05-user-b-isolated-data.png)

![Administrator sign-in screen](05-admin-login.png)

![Administrator sees User access only](05-admin-user-access-only.png)

![User A sees only its own test records](05-user-a-isolated-data.png)
