# Student Finance Manager

[Open the live demo](https://avinash7981.github.io/ai-project/)

Track income, expenses and savings goals in Indian rupees. The dashboard shows the current calendar month. Analytics compares six months of activity and breaks spending down by category.

## Try it

1. Register a fictional profile with a disposable password.
2. Add an income and an expense dated this month. Check the savings balance and spending breakdown.
3. Set a monthly limit in Settings. Open Budgets to see the amount remaining.
4. Add a target and a starting balance under Goals. Export Data downloads your transactions as CSV.

## Run locally

Run `python3 -m http.server 8000` from this folder and open [localhost](http://localhost:8000/). The entry page opens `ai.html`. The app uses HTML, CSS, JavaScript and Chart.js. Charts and icons load from external CDNs.

## Data and privacy

This is a browser-only demo. Profiles, passwords and entries are stored unencrypted in local storage. Use fictional data only. Clearing site storage deletes the profiles. CSV export covers transactions only. There is no bank connection, cloud sync or account recovery.
