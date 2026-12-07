Osman Wealth v0.4.0 — Integrated finance workflow update

Changes:
- Dashboard tiles open their corresponding filtered record lists.
- Records can be edited in place; edits preserve the original record ID and do not duplicate records.
- Installments support equal monthly installments and variable schedules.
- Installment records track paid installment count, paid value, remaining count, and remaining value.
- 'Debts owed to me' stores each addition/collection as an independent transaction and groups transactions by person.
- Credit entries require only institution name and amount; date is omitted.
- Dashboard credit label is now 'قيمة الكريديت'.
- Total liabilities on the dashboard now equal remaining installments only.
- Existing localStorage key remains: osman_wealth_records_v1.
- Existing records are loaded without clearing local storage.

Variable installment schedule format:
One installment per line: YYYY-MM-DD,amount
Example:
2027-01-01,2500
2027-02-01,3000

Deployment:
Replace the existing project files in the GitHub Pages repository with these files.
Do not clear browser/app storage. Export a JSON backup before testing or deployment.
This release has been syntax-checked; it still requires real-device functional testing before entering live financial data.
