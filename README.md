# Fictional Bank Statement CSV Samples

Small, clearly fictional bank statement datasets for testing CSV parsers, spreadsheet formulas, and running-balance reconciliation logic without touching real financial records.

> **Fictional data notice:** Every bank name, account holder, date, merchant description, and balance in this repository is 100% invented for illustration and software testing only.

## Try These Samples in Your Browser

You can paste either CSV below directly into **[Bank Statement Sample](https://bankstatementsample.com/)** (100% client-side JavaScript, zero file uploads) to:
- Normalize mixed dates to `YYYY-MM-DD` and negative values (`($84.20)`, `84.20 DR`) to signed two-decimal amounts via the **[Bank Statement to CSV Converter](https://bankstatementsample.com/bank-statement-to-csv)**.
- Reconcile `Opening + Credits − Debits = Closing` and pinpoint the exact first row where a running balance breaks.

## Dataset 1: Balanced Fictional Statement (`sample-balanced.csv`)

```csv
Date,Description,Amount,Balance
2026-10-01,Opening Balance,,2850.00
2026-10-03,NORTHSIDE GROCERY MARKET,-84.20,2765.80
2026-10-05,RIVERFRONT STUDIO PAYROLL,2450.00,5215.80
2026-10-08,CITY WATER & ELECTRIC,-142.65,5073.15
2026-10-12,OAK STREET RENT PAYMENT,-1450.00,3623.15
2026-10-16,METRO TRANSIT PASS,-45.00,3578.15
2026-10-21,FREELANCE INVOICE #104,420.00,3998.15
2026-10-27,CORNER PHARMACY,-31.40,3966.75
```

- Opening: `2,850.00` | Credits: `+2,870.00` | Debits: `-1,753.25` | Closing: `3,966.75` (0 breaks)

## Dataset 2: Intentional Mismatch (`sample-mismatch.csv`)

Row 5 (`METRO TRANSIT PASS`) intentionally drops an extra `10.00` from the running balance (`3568.15` instead of `3578.15`) to test break-detection logic:

```csv
Date,Description,Amount,Balance
2026-10-01,Opening Balance,,2850.00
2026-10-03,NORTHSIDE GROCERY MARKET,-84.20,2765.80
2026-10-05,RIVERFRONT STUDIO PAYROLL,2450.00,5215.80
2026-10-08,CITY WATER & ELECTRIC,-142.65,5073.15
2026-10-12,OAK STREET RENT PAYMENT,-1450.00,3623.15
2026-10-16,METRO TRANSIT PASS,-45.00,3568.15
2026-10-21,FREELANCE INVOICE #104,420.00,3988.15
2026-10-27,CORNER PHARMACY,-31.40,3956.75
```

## Notes
- For guidance on reading official PDF statements and exporting native CSVs safely without uploading PDFs, see the **[Bank Statement PDF Guide](https://bankstatementsample.com/bank-statement-pdf)**.
