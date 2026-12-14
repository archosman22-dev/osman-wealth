Osman Wealth v0.5.1 — Investment, Expenses and Backup update

Implemented:
- Investment summary with P/L, percentage performance ranking and summary layout.
- Add more investment units with weighted-average purchase price.
- Partial and full investment sales with sale date, quantity, price and realized P/L.
- Partial sales remain attached to active investment records; closed investments move to History only after the full remaining quantity is sold.
- Expenses module with categories, date, notes, edit/delete, monthly and total summaries. No income module.
- Export All Data JSON includes records, expenses and closed investments.
- Import All Data validates the file, previews counts, merges with current data and skips duplicates. Existing data is not replaced.
- Export Investments Only creates a separate JSON for ChatGPT review, including active and closed investments and sale operations. This review file is not importable as a full backup.
- Existing localStorage key remains osman_wealth_records_v1. Additional app data is stored under osman_wealth_meta_v1.
- Service worker cache updated to v9.

Important:
- Export a full backup before installing or testing.
- The app keeps local data on this browser/device; the backup file should be stored separately.
- Test with sample records before entering live financial data.

v0.5.1 updates:
- First-launch password setup; password is stored as a PBKDF2-SHA256 hash with a random salt (not plain text).
- Re-authentication when reopening after more than 30 seconds away from the app.
- Three consecutive Back presses within 3 seconds are required to exit.
- Existing financial records and storage keys are preserved.
