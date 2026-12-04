# RealtyJuggler: Database Cleanup

## Database health report
How it works: a quick audit combining Goals data with the problem filters below. Report counts + recommended actions to the user before changing anything.
Steps:
1. Main > Goals > Touches: Last Contact by category. Flag records marked "Never" or older than 1 year.
2. Main > Goals > Categories: largest categories with counts.
3. Count: Problem contacts, Unfiled records, Dead prospects, Bad emails, blank referral sources (sections below).
4. Report to the user; act only on approved items.

## Problem contacts [V18]
Steps: Main > Contacts, filter drop-down left of Search:

| Filter | Meaning | Action |
|---|---|---|
| "NO Phone / Email" | mail only | Add category Unreachable |
| "BAD Name" | no first, last or company name | Add category Garbage |
| "BAD Home Address" | incomplete address | Fix addresses |
| "BAD Email" | invalid email | Bad emails |

The same drop-down also has: Search by Email / Phone / Address, NO Phone, NO EMail, NO Home Address, HAS Phone, HAS EMail, HAS Home Address, Search All. The same filters exist on Prospects.

## Fix addresses
Steps:
1. Main > Contacts > filter "BAD Home Address".
2. Open first row > Address tab.
3. Click the first "USPS" link; fill missing street, city, state, ZIP.
4. "Next >". Skip records with too little info; list them for the user (offer a category).

## Unfiled records
How it works: Show Category "Unfiled" = records with no category.
Steps:
1. Main > Contacts or Prospects > Show Category "Unfiled".
2. Open row, click Categories, pick from the yellow drop-down or type a new one. Comma-separate multiple.
3. "Next >". Categorized records drop off the list.
Watch out: infer categories from notes; ask the user when unsure. Every record needs ≥1 category. Categories should have ≥5 people and ≤500 (split large ones: Christmas1, Christmas2).

## Dead prospects
Steps:
1. Main > Prospects; sort Created, oldest first.
2. Check Last Contact; hover the yellow notes icon to read notes.
3. Created, Last Contact and notes all 2+ years old → propose Dead or a call. With the user's OK, Add Category "Dead" (records.md, Add a category to many records).
Watch out: old cold leads hurt email reputation if emailed (email.md, Deliverability).

## Merge duplicates [V03, V01a, M:Sync p.22]
How it works: a merge keeps the OLDER record and adds the newer record's phones, emails and quick note to it; the newer record is then deleted (recoverable in Undelete). The newer record's Mail, Tasks and Notes & Files tabs are NOT merged [M:Sync p.22]. Before merging, copy anything needed from the newer record's tabs.
Steps:
- Automatic: bottom link "Merge Duplicate Contacts" (Contacts) or "Merge Duplicate Prospects" (Prospects). It pairs records with exactly the same first and last name and asks per pair or as a batch. Confirm with the user before approving.
- Manual: Export (import-export.md), find duplicates in the CSV, show the user the pairs. For a small list, read the list from the screen instead. Look for similar names and shared phone numbers or emails. For each approved pair: search by name, Select Multiple Records, check both, Do Multiple > "Merge 2 Contact Records". A yellow box asks to confirm the merge → OK.
- 3+ copies: merge two, then merge the result with the next copy.
- Duplicate appointments can be merged too [RPT]. Link: Main > Calendar > "Merge Duplicate Appointments" (bottom of the list) [LIVE].
Watch out: different people with identical names need a suffix (e.g. "Jr.") before an automatic merge. The merged record may keep either name, including a typo or test name; check the name after each merge and offer to fix it. Prospects: "-- Do Multiple --" item 4 "Merge 2 Prospect Records" [LIVE].

## Bad emails [V02, V18, V72]
How it works: bad or opted-out emails show red and crossed out in lists; hover for the reason. Queued and bulk email skip them automatically.
Steps: Main > Contacts (or Prospects) > click the "Phone/Email" column title: bad and opted-out emails sort to the top. Or filter "BAD Email". Handle each per email.md, Opt-outs, bounces & complaints.

## Blank referral sources
How it works: every potential client needs Referred By (Contacts) / Referral Source (Prospects), e.g. "Zillow" or a friend's name. Optional for vendors and agents.
Steps: Export Contacts and Prospects (import-export.md); list records with a blank Referred By / Referral Source for the user to fill. Source list and analysis: money.md, Referral sources.

## Annual housecleaning (January)
Steps:
1. Export every database; save the files (import-export.md, Export data).
2. Download Service Reports for the year's closings (money.md).
3. Export the year's Income and Expenses (money.md, Taxes).
4. With the user's OK, delete records in Dead, Unreachable and Garbage (records.md, Delete records). Deleted records stay recoverable 60 days.
5. Refresh Top100 (followup.md) and the Christmas list (print-mail.md).
