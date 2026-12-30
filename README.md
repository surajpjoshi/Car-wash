# Car Wash Tracker

A responsive, standalone HTML application to record daily car washes and calculate the amount payable.

## Use
Open `index.html` in a modern browser. Tap an eligible date once to mark it washed (green), again to undo. Past unmarked non-Sundays count as not washed; future dates are pending. Sundays cannot be marked and are excluded.

Default billing cycle: 11th of each month to the 10th of the following month. Default monthly fee: ₹500. Both can be changed in Settings; the end date is calculated automatically. If a start day such as 31 does not exist in a month, the last day of that month is used. Previous and current cycles can be viewed with the navigation buttons.

Amount payable = monthly fee ÷ total non-Sunday days in the full billing cycle × washed days. The final amount is rounded to two decimal places, not the intermediate daily rate.

## Publish on GitHub Pages
1. Create a public GitHub repository named `car-wash-tracker`.
2. Upload `index.html` and `README.md` to the root of the repository, then commit to the main branch.
3. Open repository **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select the `main` branch and `/(root)`, then click Save.
6. After deployment, open the Pages URL shown in Settings.

No server, API keys, build process or dependencies are required. All tracking data is stored in your browser using localStorage, not published on GitHub. Export a JSON backup for device/browser changes; restore replaces existing records after confirmation.

Settings are global: changing the fee or cycle start changes calculations in previous cycle views as well but preserves dates marked washed. Historical paid invoices are not locked. 
