# RealtyJuggler: Commissions, Income, Expenses, Referrals & Goals

## Commission calculator [V28]
How it works: Commission tab on Buyer, Listing and Closing records. Fields are applied top to bottom, so order matters; adjust to how the user's brokerage computes splits and fees.
Steps:
1. Record > Commission tab.
2. Sale price; commission rate (flat %, "Graduated Sales Commission", or fixed $). Each field accepts % or $.
3. Commission deduction / bonus.
4. Referral: gave or received, fee % (e.g. 25% paid to the referring agent).
5. Franchise fee; pre-split deduction; split (% or $); post-split deductions/bonuses (processing/transaction fees); "Agent Pays Broker Admin Fee".
6. "Calculate Commission" (top). Shows referral fee, franchise fee, split and net commission.
7. When paid: fill "Received Check:" date. Estimates show in red until then.
8. "Download/Print" for records.
- Defaults: Main > Settings > Preferences > Commissions (incl. graduated commission). Tax-withheld fields appear only for accounts outside the US (team-account.md, Account settings & international).

## Income [V26]
How it works: every commission (from deal Commission tabs) plus other income. Red = pending/estimated (not received or closing not yet happened).
Steps:
- Main > Income: tabs This Month, Month, Quarter, Year, All; Show (upper-right): All, Buyer, Listing, Closing (ratified contracts), Other Income, and Extra Status values (e.g. agent names).
- Click a row → its Commission calculator; enter the received date when the check arrives.
- Bottom: totals (pending/accrued gross and net, sides, sales volume, averages). Links explain each figure. Income rules: https://www.realtyjuggler.com/SalesVolume
- Print (upper-left), Export (bottom), "Income Chart" link.
- Other income (e.g. a BPO): "New Other Income".
- Per-agent totals: put agent names in Extra Status on Closings (deals.md, Extra Status) > Income > Show = agent name > subtotal.

## Expenses [V27, V34]
Steps:
- Main > Expenses > "New Expense": description, ONE category, amount (taxes paid field outside the US). Done.
- Mileage: Transaction Type "Mileage", category "Automobile", miles, reimbursement rate.
- Recurring (e.g. $800 dues): Repeat "Yearly" → reminder each year.
- From deals: Listing > Sign tab or Promotions > cost > "Add to Expenses" (adds the property address).
- Tabs: This Month, Month, Quarter, Year; Show Category filters; subtotal at the bottom; sort by amount or date.
- Several at once: "multiple rows" > Do Multiple (delete, add/remove/set category). Never "Delete ALL Records".
Watch out: one category per expense, or subtotals double-count.

## Taxes (quarterly & annual) [V65, V34]
Steps:
- Quarterly income: Main > Income > Show "Closing" (or All) > Quarter tab > year + quarter > Print. Export: Main > Settings > Export > Income > "Comma Separated Values" > year + quarter > Export.
- Quarterly expenses: Main > Expenses > Quarter tab > year + quarter. Show Category "All" > Print (total); then each category the accountant wants > Print (subtotal). Export Expenses with year + quarter.
- Annual: Export Income and Expenses for the year; archive all data (import-export.md, Export data).
- QuickBooks users: Export offers a QuickBooks-compatible format [RPT].
- P&L = income − expenses.
Watch out: most accountants want the CSV or the printout with subtotals. Outside the US: taxes paid are tracked on income and expenses.

## Download service reports (year's closings)
Steps:
1. Main > Income > Year tab > pick year. Show > "Closing".
2. Open first row > Service Report tab > "Download/Print Report".
3. "Next >"; repeat to the end.

## Referral sources [V48, M:C&R p.9–14]
How it works: Referred By (Contacts) / Referral Source (Prospects) records where each person came from: a person's name, a website, a yard sign, an open house. The Referral Map shows which sources produce the most.
Steps:
- Edit the common-source list: Main > Settings > Preferences > General > referral sources box (one per line). Unlisted sources can still be typed on a record.
- On a record: click "Referred By" / "Referral Source" > pick, or type. Buyers, Listings, Closings, Rentals: the source is on the Referral party (Parties tab) [M:C&R p.9].
- Own analysis: Export Contacts ("Referred By" column) or Prospects/deals ("Prospect Source", "Prospect Source Description") to a spreadsheet [M:C&R p.14].
- Analysis: Main > Goals > Map (or "Map" link beside the field): database drop-down, counts per source, pie chart of top sources, list of records by source.
- Blank sources audit: cleanup.md, Blank referral sources.

## Referrals received or given [V48, V28]
Steps:
- Received from a person: deal or prospect > Parties tab > "New Party" > "First Name" > "LookUp Contact" (or type + add to Contacts) > Role "Referral". Agent? check "Agent" and fill the fee fields (fee % paid). Set "Contact every" (e.g. 14 days) to keep the referrer updated. The fee flows into the Commission calculation.
- Gave a referral: Buyer or Listing with status "Gave Referral"; fill the Commission tab (referral fee received); add the other agent as a party; Transfer to Closing so the fee shows in Income.
- Contact > Backlinks tab: every deal that person was part of.

## Goals [V50, V48]
How it works: Main > Goals: 8 dashboards.
- Map: lead/referral sources (above).
- Touches: touches (calls, emails, letters) in the last 7 days (bar chart) and people touched in 7/30/… days; Last Contact by category.
- New Records: set monthly goals in the top fields; gauges use a rolling 30 days; charts for 30 days and 12 months. "New Prospects" = new strangers met. Imports and syncs cause a one-time spike.
- Income: monthly bar chart; buyer vs listing pie; year-over-year overlay of income and expenses [RPT].
- Projected income: buyer and listing deals with a projected close date are charted as projected income against actual income [RPT]. Screen [LIVE]: Main > Goals > Income: yearly and monthly charts of Income, "Pending Income" (projected) and "Accrued Income", Sales Volume (pending / accrued) and "Accrued Income by Side"; year drop-down. Keep projected close dates filled in on Buyers/Listings.
- Expenses: over time and by category.
- Categories: pie charts per database (top 9 + Other).
- Ratios: prospects → clients, clients → contract, contracts → closed, with phase durations (12-month figure most reliable).
- Education: below.
- Manuals: "Goals Tutorial" and the Commissions and Referrals manual, linked at the bottom.

## Continuing education [V51]
Steps: Main > Goals > Education > required hours per subject (e.g. Risk Management 15), total hours required, deadline > "New Class" (name, date/time > Add to Calendar, hours) > Done. Print (upper-left).
