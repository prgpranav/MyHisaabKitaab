# My Hisaab Kitaab — Excel Transaction Summary, Analytics & Budget Tracker

A zero-backend, single-file web app that turns your Excel (`.xlsx`, `.xls`) or `.csv` transaction spreadsheet into interactive **monthwise, quarterwise, and yearwise** summaries, deep analytics, budget tracking, and downloadable **PDF analysis reports**. All data stays 100% private in your browser.

## Features

- **Direct Excel / CSV Import**: Drag-and-drop upload with automatic column mapping, sheet selector, `DD-MM-YYYY` & Excel serial date parsing, and whitespace/non-breaking space header cleanup.
- **Overview Dashboard**: KPI cards for Total Received, Total Paid, Net Cash Flow, Cash Holding, and Bank Holding, plus toggleable **Monthly / Quarterly / Yearly** trend charts (Bar & Line), Spending by Type doughnut chart, Cash & Bank Holding timeline, and Payment Mode split.
- **Deep Analytics**:
  - Avg Monthly Income, Avg Monthly Spend, Avg Daily Spend, Expense Ratio, Largest Expense, and Top Category
  - Automated financial insights summary
  - Cumulative Net Cash Flow line chart
  - Spending by Day of Week (Mon–Sun)
  - Stacked Category Mix over time (Monthly / Quarterly / Yearly)
  - Top 5 Largest Expenses list
  - Period-over-Period Growth table (**MoM**, **QoQ**, **YoY**)
- **Month / Quarter / Year Summaries**: Click any period row to drill down and filter the whole dashboard; includes a **Type × Month** spending matrix and CSV export.
- **Budget Planner**: Editable monthly category limits saved in `localStorage`, Auto-Suggest based on your average spend with configurable buffers (`-20%`, `-10%`, `0%`, `+10%`), and Budget vs Actual chart.
- **PDF Analysis Export**: Generate clean, printable A4 PDF reports for **Monthwise**, **Quarterwise**, **Yearwise**, or a **Full Executive Report** containing KPIs, insights, tables, budget variance, Top 5 expenses, and embedded chart snapshots.
- **Transactions Ledger**: Search, sort by date, add entries manually (with auto Cash/Bank holding updates), delete rows, and export filtered CSVs.

## Expected Spreadsheet Format

| Date | Mode | Received | Paid | Type Of Transaction | Description | Cash Holding | Bank Holding |
| :--- | :--- | ---: | ---: | :--- | :--- | ---: | ---: |
| 14-08-2025 | Cash | 0 | 70 | Food | veg thali- svc canteen | 5800 | 15299 |
| 14-08-2025 | Cash | 0 | 700 | Capital Expenditure | Pillow, Suspain, mug, umbrella | 5100 | 15299 |
| 14-08-2025 | UPI | 0 | 39 | Grocery | chinni, chai patti, bartan Sabun | 5090 | 15299 |
| 14-08-2025 | Cash | 0 | 10 | Grocery | Milk Packet | 5090 | 15299 |

A starter file is included as `sample_template.csv`. You can also click **Template** inside the app to download a formatted `.xlsx` file.

## Run Locally

Just double-click `index.html` (or open it in Chrome, Edge, Firefox, or Safari). No build tools, Node.js, or server required. *(Requires an internet connection to load Tailwind CSS, Chart.js, SheetJS, jsPDF, and Lucide icons from CDNs.)*

## Push to GitHub & Deploy on GitHub Pages

```bash
git init
git add .
git commit -m "Initial commit: My Hisaab Kitaab transaction tracker"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

To host it live for free:
1. Open your repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then click **Save**.
5. Your app will be live at `https://<your-username>.github.io/<your-repo>/`.

## Privacy

- Your `.xlsx` / `.csv` files are parsed entirely client-side inside your browser—nothing is uploaded to any server.
- `.gitignore` excludes `*.xlsx`, `*.xls`, and `*.csv` (except `sample_template.csv`) so personal financial sheets are not accidentally committed.
