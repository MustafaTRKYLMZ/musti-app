# API data (local)

Runtime files `transactions.json` and `settings.json` are gitignored because they can contain real financial data.

On first boot, the API creates them if they are missing:

- `transactions.json` starts as `[]` (`api/src/storage.ts`)
- `settings.json` starts with `initialBalance.amount = 0` and today's date (`api/src/settingsService.ts`)

To start from the dummy examples instead, copy:

```sh
cp api/data/transactions.example.json api/data/transactions.json
cp api/data/settings.example.json api/data/settings.json
```
