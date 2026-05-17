# BOQ Finalizer

A browser-based tool for **interior fit-out estimators** that transfers priced rates from a Candy CCS export into a Client BOQ — preserving the client's original format, formulas, fonts, fills, merges, and column widths exactly as-is.

**Created by Riza** · Senior Estimator, Dubai · Interior Fit-out

🌐 **Live tool:** _[Your GitHub Pages URL once deployed]_

---

## What it does

You have two files:

1. A **Client BOQ** — the format your client requires you to deliver in, with descriptions, units, and quantities but no pricing
2. A **CCS Export** — your priced bill from Candy, with rates and amounts

The tool merges the pricing from #2 into the layout of #1 and gives you back a finalized Client BOQ with all rates filled in and the original formatting completely intact.

## Why use it

Manual rate transfer for a 400+ line BOQ takes hours and is error-prone. This tool does it in 30 seconds with zero formatting drift. You stay in the client's required layout, formulas in the Amount column auto-recalculate, and any items you priced in CCS that don't appear in the client's BOQ are collected into a separate "Additional Items" sheet.

## How it works (7 steps)

1. **Read Me & Upload** — upload both files
2. **Map Sheets** — pair each Client sheet with its CCS counterpart (skip summary/cover sheets)
3. **Map Columns** — auto-detect Item No. / Description / Unit / Qty / Rate / Amount columns
4. **Review Matches** — see how every Client item matched to CCS, with confidence indicators; manually override any row
5. **Additional Items** — choose where CCS-only items go (new separate sheet · per-bill end · skip)
6. **Verify Totals** — enter expected bill totals; tool flags mismatches with diagnosis
7. **Finalize & Export** — download `.xlsx` with rates filled in, formatting preserved, formulas updated

## Rules for best results

The tool relies on a few assumptions you need to honour:

- The Client BOQ has **no pricing** (rate column blank or text tokens like "Included" / "By Client" / "Excluded")
- The CCS export has **pricing** for every item
- **Both files have the same sheet structure** — same number of elemental sheets in the same order
- **Don't change bill item order** between Client BOQ and CCS export
- If you have CCS items that fit between existing items in a section → add them to the Client BOQ first (no pricing) and re-upload. Both BOQs will align perfectly.
- Both files should be `.xlsx` (Excel 2007+)

## What's preserved in the output

- ✅ Cell styles (fonts, fills, borders, alignment, number formats)
- ✅ Column widths and row heights
- ✅ Merged cells
- ✅ Formulas in the Amount column (`=D5*E5` etc.) — references are auto-shifted when additions are inserted
- ✅ Text tokens (Included, Excluded, By Client, By Others) — not overwritten
- ✅ Sheet order, sheet names, workbook structure

## How to deploy this for your team (GitHub Pages)

1. Create a new public GitHub repository — name it `boq-finalizer`
2. Click "uploading an existing file" → upload `index.html` (rename `boq_finalizer.html` to `index.html` if needed) and this `README.md`
3. Commit
4. Repository → **Settings** → **Pages** → Source: "Deploy from a branch" → Branch: `main` → Folder: `/ (root)` → Save
5. Wait ~1 minute, refresh the Pages settings page
6. You'll see: "Your site is live at https://YOUR-USERNAME.github.io/boq-finalizer/"
7. Share that URL with your team

The tool runs entirely in the browser. No server, no backend, no API keys. Uploaded files never leave the user's computer.

## Technical notes

- **Single self-contained HTML file** (~120KB)
- **Libraries loaded from CDN:**
  - [ExcelJS](https://github.com/exceljs/exceljs) — for format-preserving read/write of `.xlsx`
  - [SheetJS](https://sheetjs.com/) — for fast initial parsing and header/column detection
- **Matching engine:** Item No. exact → Description exact → Token-based fuzzy (Jaccard similarity with filler-word stripping, numeric-token weighting)
- **No analytics, no telemetry, no external requests** other than the two CDN script loads on startup

## Browser support

- ✅ Chrome / Edge (recommended)
- ✅ Firefox
- ✅ Safari
- Tested on Windows, macOS, and on iPads

## Troubleshooting

**"Continue" button is disabled** — hover over it to see what's missing (usually unmapped sheets or columns).

**Items not matching** — descriptions may differ too much. Use the manual match button on each unmatched row in Step 4 to link them.

**Reconciliation shows a delta** — usually means text-token rows (Included / By Client) are suppressing CCS pricing, which is the correct default behaviour. Turn off "Preserve text cells" in Step 7 if you want them included.

**Export fails with "Cannot read properties of undefined"** — this version has defensive guards for shared formulas and odd cells; if it still happens, send the BOQ file to Riza for inspection.

## License

Internal use. Provided as-is, no warranty. Created for the fit-out estimating community in the UAE.

---

_If you find this useful or have ideas for improvements, reach out to Riza._
