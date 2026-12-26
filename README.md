# Student Finance Manager

[Open the live demo](https://avinash7981.github.io/ai-project/)

Track income, spending and savings goals in rupees. Compare monthly totals and see where your money goes.

![Student Finance Manager — Six example transactions show how a ₹15,000 allowance becomes ₹7,500 in savings.](docs/screenshots/student-finance-manager.png)

*Six example transactions show how a ₹15,000 allowance becomes ₹7,500 in savings.*

## Technology stack

| Layer | Technology | Role |
| --- | --- | --- |
| Interface | HTML5 and CSS | Dashboard, transaction forms, goal cards and settings |
| Logic | Vanilla JavaScript and DOM events | Validate amounts, group entries by month and refresh views |
| Charts | Chart.js and Font Awesome 6 | Plot spending trends and identify categories |
| Storage | Web Storage API | Save profiles, transactions and goals in the current browser |
| Delivery | GitHub Pages | Serve the static app without an application server |

## How it works

[The landing page](index.html) opens [the application](ai.html). The transaction form records a date, type, amount, category and description. The dashboard uses the current calendar month, while the transaction list and CSV cover all saved entries.

| Metric | Calculation |
| --- | --- |
| Savings | Income minus expenses |
| Savings rate | Savings divided by income, shown as a percentage when income is positive |
| Budget remaining | Monthly limit minus recorded expenses |
| Goal progress | Starting balance as a share of the target |

The finance logic is in `monthKey`, `total` and `calculateSavings`. The `initCharts` function rebuilds each chart when data changes. Goal balances are entered separately from transactions.

## Try it

1. Register a fictional profile with a disposable password.
2. Add an income and an expense dated this month. Check the savings balance and spending breakdown.
3. Set a monthly limit in Settings. Open Budgets to see the amount remaining.
4. Add a target and a starting balance under Goals. Export Data downloads your transactions as CSV.

## Run locally

Run `python3 -m http.server 8000` from this folder and open [localhost](http://localhost:8000/). The entry page opens `ai.html`. The app uses HTML, CSS, JavaScript and Chart.js. Charts and icons load from external CDNs.

## Data and privacy

This is a browser-only demo. Profiles, passwords and entries are stored unencrypted in local storage. Use fictional data only. Clearing site storage deletes the profiles. CSV export covers transactions only. There is no bank connection, cloud sync or account recovery.

## Checks and troubleshooting

Enter ₹1,000 of income and ₹250 of expenses this month. Expect ₹750 in savings and a 75% savings rate. Set a ₹600 budget and confirm ₹350 remains. Reload and open **Transactions** to check persistence, then open the exported CSV.

If a transaction appears in the list but not the balance, check its date. If charts are missing, check that the browser can reach the Chart.js CDN. Opening the app under a different origin or browser profile uses a different storage area.
