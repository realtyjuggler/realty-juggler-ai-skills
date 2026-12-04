# RealtyJuggler: Deals, Listings & Rentals

## Deal flow [V20, V21, FAQ]
How it works: Prospect (stranger) or Contact → Transfer → Buyer (buy side) or Listing (sell side) → Transfer at a ratified contract → Closing. Close Status: Under Contract → Pre-Close (contingencies met) → Closed (closing attended) → Complete (commission received). Failed deal: set the Closing to Cancelled (keep the record); a prompt offers to re-activate the old Buyer/Listing → "Yes" opens it; set its status back to Active [FAQ]. The old Buyer/Listing record stays (status Under Contract / Contract) in case the deal falls through; delete it after Complete. Contact > Backlinks tab lists every deal a person is in.
Watch out: confirm with the user before any Transfer or delete.

## Start a deal (transfers) [V20, V22, V23, M:Mail p.9]
Steps:
- From a Contact: record > Transfer tab > icon: Contact, Buyer, Listing, Buyer Closing, Seller Closing, Rental.
- From a Prospect: Transfer tab > Buyer or Listing. It asks whether to delete the Prospect: ask the user (OK deletes, Cancel keeps). Then click the blue "First Name" label > "Add To Contacts" so the client is in Contacts (phone sync).
- Directly: Main > Listings > "New Listing" / Main > Buyers > "New Buyer" / Main > Closings > "New Buy Close" / "New Sell Close". On the "First Name" label: "LookUp Contact" (existing person) or "Add to Contacts" (new).
- Handing a prospect to a teammate: team-account.md, Assign a lead.
- Watch out: a Transfer deletes the record's pending (unsent) letters, so marketing fits the new stage; re-apply a drip afterwards if wanted [M:Mail p.9].
- Parties: required ones (e.g. the Buyer on a Buyer record) can't be deleted; clear them, or unlink a contact: click the "First Name" label > "Unlink" [FAQ].

## Buyers [V23, V52]
Steps (record fields and tabs):
- General: contact info ("LookUp Contact"), "Contact every" (e.g. 7), max price (double-arrow → Max Loan calculator), "Why Buy?", rent or own now, Contingency, Best Hours to show.
- Features: commercial or residential needs, lease or buy; ranked list of matching Home records [FAQ]; property type, Deal Type (For Sale / For Rent), beds, baths, price range, city, features from drop-downs or typed (e.g. "Fenced Yard").
- Showings/Offers: "New Showing" > listing agent ("LookUp Contact" or add new) > address > date/time > OK adds to calendar. Track offers and counter-offers here.
- Commission, Calculators (Max Loan, Payments, Buyer Net), Service Report, Appointments.
- Contract: Transfer tab > "Buyer Closing", or change "Buy Status" from Active to Contract > OK > "Buyer Closing" icon. Buyer record stays as Under Contract.

## Listings [V24, V35]
Steps (record fields and tabs):
- General: seller and spouse, contact info, Property Address ("LookUp" or "Add to Homes"), MLS ID, "Different Mailing Address", projected close date, Listing Agreement expire date (blue arrow > "Add to Calendar"), For Sale / For Rent, asking price, who has the key, "Lockbox #" > "LookUp Lockbox".
- Sign: date the sign went up, riders ("Add Rider"), brochure box (flyers in box, refill interval), vendor and cost > "Add to Expenses".
- Listing tabs [LIVE]: General, Parties, Sign, Promotions, Showings/Offers, Documents, Service Report, Mail, Mailing Label, Notes & Files, Tasks, Appointments, Commission, Calculators (Seller Net), Transfer, SMS Texting, Call Capture.
- Address tools on property addresses: driving directions, USPS address validation, WalkScore, RPR data [WEB: Integrations].
- Show Status (upper-right) filters the list.
- Contract: Transfer tab > "Seller Closing" (copies everything). The Listing stays with status Contract.

## Listing AutoTasks [V38]
How it works: a new Listing generates tasks that walk the listing setup; finishing one can create the next.
Steps (typical order):
1. "Get key from Seller" (check it).
2. "Install a lockbox" (no checkbox: click it > "Lockbox #" > LookUp).
3. Seller signs "Listing Agreement" and "Agency Agreement" documents (check).
4. "Put Up Sign" → Sign tab: sign date, flyer box count, refill interval, cost. This creates "Check Brochure Box".
5. "Enter Listing Agreement Date" / expire date (click > List Date, expire date > Add to Calendar).
6. Promotion tasks, e.g. "Schedule Photos promotion" (description, order and shoot dates, calendar, cost > Add to Expenses, vendor; double-arrow sets duration).
Remaining long-range tasks (brochure box, agreement expiry) can wait. Turn AutoTasks off: tasks-calendar.md, AutoTasks: basics & settings.

## Promotions [V54, V27]
How it works: anything done to market a listing: Open House, Flyer, web listing, Photos, Video Tour, Newspaper…
Steps:
- Listing > Promotions tab > "New Promotion" > type, "Promotion Date", quantity, host (open house), cost > "Add to Expenses" (adds the property address).
- Standard promotions for every listing: Main > Settings > Defaults > Listings > Promotions tab > New Promotion (type only, no dates). New listings then get AutoTasks to schedule each.

## Closings [V25]
Steps (record tabs):
- General: Close Status, "Close Date" + time (OK adds to calendar), Extra Status.
- Parties (lender, title, inspectors, referral source, buy/sell agents…; each can have "Contact every"), Conveyances (e.g. washer/dryer included), Earnest $ (earnest money [LIVE]: buttons "New Deposit $", "Close Deposit"; columns Date, Activity, Planned $, Actual $; "Planned Balance:", "Actual Balance:"; "Download Earnest Money Deposit"), Documents ("New Document", e.g. HOA Documents, order date, expire date ~60 days), Contingencies, Commission, Notes & Files (upload the contract), Tasks, Service Report, Mail, Transfer.
- Contingencies: status (Unknown/Pending/Accepted) and due dates; "Accept All" once met; then set Close Status "Pre-Close".
- After closing: Close Status "Closed"; after the check: record received date (money.md) and "Complete".
- Old Listing/Buyer: click its delete task > "Delete Listing" (with the user's OK).
- Both sides [LIVE, FAQ]: Listing > Transfer > "Seller Closing"; in the Closing set "Side" to "Both" (Buy / Sell / Both); Parties tab: Buyer party > look up the buyer's contact; Commission tab for both sides. A Buyer record for the same deal: status "Contract", don't transfer it.
- Show Status "NOT Complete" = open deals. Others: Under Contract, Pre-Close, Closed, Complete, Gave Referral, Cancelled.

## Closing AutoTasks (buyer side) [V39]
Steps (typical order; click task text to open the field, check to complete):
1. Purchase Agreement dates (buyer and seller signed); sent to Lender and Title Company.
2. Loan status approved.
3. Home Inspection and Termite Inspection: LookUp inspector, date/time, Add to Calendar; then "Receive" reports.
4. Contingencies accepted → task to set "Close Status:" to "Pre-Close".
5. Contingencies Done Date; Walk-Thru, Close and Possession dates.
6. Attend closing → "Closed" checkbox.
7. Commission check; housewarming gift.
8. Update the buyer's home address (task opens the Contact; bottom drop-down) and add a Closing Anniversary.
9. "Change Close Status to Complete"; delete the old Buyer record.

## Closing AutoTasks (seller side) [LIVE]
How it works: a new seller closing ("New Sell Close") starts with tasks from Settings > Defaults > Seller Closing (contingencies, documents, parties). More appear as "Close Status:" and dates change. Task text as seen Nov 2026:
- Under Contract: "Mortgage contingency Unknown", "Loan status None", "Schedule inspection Home Inspection Appointment", "Seller needs to Sign Purchase Agreement document", "Buyer needs to Sign Purchase Agreement document", "Enter Sale Price".
- Pre-Close: "Set Contingencies Done Date", "Set Walk-Thru date", "Change Close Status to Closed" (due on the Close Date), plus any open items above.
- Closed: "Get commission check", "Give key to Buyer", "Enter Sale Price" if still blank. Then set "Complete" when the commission is in.
Watch out: call-after-close and housewarming tasks did not appear on a test seller closing whose seller wasn't linked to Contacts; link the seller (blue "First Name" label > "Add to Contacts") and check the Tasks tab.

## After a closing (buyer side)
- Update the contact's home address if they will live there.
- Add a Closing Anniversary date (followup.md, Birthdays & annual dates).
- Suggest to the user: ask for a review, closing gift, follow-up call; consider Top100.

## Deal defaults [V39, V54, V35]
Steps: Main > Settings > Defaults > record type (Buyer Closing, Listing, Prospect…). Fill tabs as templates: Contingencies (standard list), Parties (roles only, e.g. "Termite Inspection", no names), Promotions (types only), Tasks (apply a default task plan), Sign > "Use No Lockbox" (hides lockbox tracking). New records of that type start with these.

## Extra Status (labels for Listings & Closings) [V33, V26]
How it works: Listings and Closings have no categories; Extra Status values work like them: shown in lists and filterable.
Steps:
1. Main > Settings > Preferences > General > "Extra Status Values": one per line (e.g. Short Sale, Waiting for Lender, CASH BUYER, Red, agent names).
2. Record > click "Extra Status" > pick values.
3. Filter with the drop-down upper-right.
Watch out: values typed directly into a record show but can't be filtered; add repeat values to the master list. Agent names → per-agent income (money.md).

## Showings & feedback [V57, V24, V66]
Steps:
1. Listing > Notes & Files > "New Attachment" > home photo > Description "Photo of Listing" > Mail Merge Variable %HomePhoto% (feedback emails include it).
2. Showings tab > "New Showing" > "First Name" > "Look Up Contact" (showing agent) > date/time > Add to Calendar.
3. Feedback: drop-down at the bottom of the showing > the feedback request → creates an email to review (Draft/confirm before sending).
- Custom request: Mail Forms > New Mail Form > start from the standard showing feedback form > edit > new Description (e.g. "My Showing Feedback Request"); it then appears in that drop-down.
- Automatic showings: Supra eKey, Sentrilock and Broker Bay notices sent to the "Showing" eMail Feed address (Settings > eMail Feed instructions) create showing entries and email/text alerts [WEB: Integrations, Phone].
- "Agent Contact Info Form": the seller enters showing agents' details (e.g. from business cards left at the house) [WEB: Integrations]. Link [LIVE]: Listing > Showings/Offers tab > "Agent Contact Info Form" (opens the listing's public form in a new tab; give the link to the seller). Or ask the seller by email: "-- Send Mail Regarding Showings --" drop-down > "Mail Seller Requesting Agent Contact Info" (creates an email; confirm before sending). Same drop-down: "Mail to ALL Inquiries+Client", "Mail to ALL Inquiries+Showings+Client", "Mail to ALL INTERESTED Showings+Client", "Mail to ALL Offers+Client". Tab links: "Showing Instructions", "Seller Showings", "Seller Offers", Tutorial 57.

## Open house visitor log (iPad) [WEB: Mobile, Integrations, RPT]
How it works: a built-in open-house sign-in form for an iPad; visitors type their contact info and each entry becomes a showing entry (and a lead) [RPT]. Other open-house tools (Open House Wizard, Open Houses Direct, Open Home Pro) connect via Email Feed or Valet Import. Call Capture is an alternative: visitors text the listing code (followup.md, Call Capture).
Open it [LIVE]: Listing > Showings/Offers tab > "Open House Form" (opens the listing's sign-in page in a new browser tab; put that page on the iPad). Entries become showing entries on that tab (and leads) [RPT].

## Lockboxes [V35]
Steps: Main > Lockboxes > "New Lockbox": name or serial number, shackle code, unlock code. Assign from a Listing ("Lockbox #" > "LookUp Lockbox" > pick one with no address); the lockbox's Property Address fills in. Double-arrow jumps to it. Not used: Settings > Defaults > Listing > Sign > "Use No Lockbox".

## Homes (property details) [V36, FAQ]
How it works: Listing = the deal (price, sign, promotions, showings, seller). Home = the physical property. Linked through Property Address.
Steps: Listing/Rental > click "Property Address" > "LookUp" (existing) or "Add to Homes" > double-arrow to the Home. Tabs: Details (year built, neighborhood, floors, roof, siding, schools), Outside, Features (basement, condition, interior), Mechanical, Commercial, Dimensions (rooms, e.g. Dining Room "Coffered Ceilings"), Utilities (monthly estimates), Owner, Backlinks [FAQ].
- Investor with several properties [FAQ]: a Home per property, "Owner" tab > look up the investor's contact; the contact's "Backlinks" tab lists them all. To sell one: Transfer the contact to a Listing and look up that Home in "Property Address".
- Commercial work [FAQ]: Homes (Commercial tab) as an inventory, Buyers Features for requirements, Main > Flyers filter "Commercial".

## Rentals [V52, LIVE]
How it works: helping someone rent → Buyer with Deal Type "For Rent" (Features tab; Commission tab fixed amount). Finding a tenant → Listing with "For Rent" + monthly rent. Ongoing management → Rentals database.
Steps: Main > Rentals > "New Rental" > Property Address (LookUp Home) > lease start/end, move-in date.
- Tenants can submit a work-order form; the user gets an email and text alert; repair costs can be invoiced to the landlord [WEB: Integrations]. Tabs: Parties (Tenant via LookUp Contact, Landlord, Emergency contact), Security Deposit, Rents ("Calculate Rents Due"; entries typed Rent Payment / Rent Invoice / Late Fee), Work Orders, Expenses, "Mgmt Fees" (e.g. 6% of rents), Cars, Documents, Service Report ("Enable Web Link" for the owner), Notes & Files (lease), Tasks, Appointments [LIVE].
- Rental AutoTasks [LIVE]: a new rental starts with "Give key to Tenant", "Set Lease Start", "Buyer needs to Sign Rental Agreement document" (tenant), "Seller needs to Sign Rental Agreement document" (owner), "Do Credit Check", "Schedule Initial Rental Inspection"; each clears when its field or document is filled. Later tasks follow the lease and move dates; read the Tasks tab.

## Deal web link (live Service Report) [V24, V37, V73]
How it works: a read-only, password-in-link page with the deal's progress; updates live. Good for sellers, buyers, owners, loan officers. Recipients can't edit or add notes. Turn the link off any time to revoke access [WEB: Sharing].
Steps: record > Service Report tab > if "Enable Web Link" = No: click "No", check "Enable Web Link" > link appears under "Web Link:". Choose which notes show (link on the tab). "Download/Print Report" for a file. Enabled links appear as a "ServiceReportURL" column in Listings, Closings and Buyers exports [FAQ].

## Client calculators [V22, V29, V30, V31, V32, V73]
How it works: Calculators tab on Prospects, Buyers, Listings and Closings. Each has input tabs, a "Results" tab and "Download/Print Report" (Word). "Estimate Taxes" fills taxes, PMI and insurance from the price.
- Rent vs Own (Prospects): Rent (rent, yearly increase, renter's insurance), Own (price, loan, down payment, rate), Buy/Sell (years in home, buying/selling costs, commission, income tax rate), Results.
- Max Loan: gross income, monthly debts, down %, rate, term, housing and debt ratios → max loan and purchasing power.
- Payments: Input (price, down, rate, term, taxes, PMI, insurance), Loan 2, Loan 3 → monthly payment.
- Seller Net (Listings, Closings): asking price, commission, fees, mortgage owed → seller's net (required by law in some states, e.g. California).
- Buyer Net (Buyers, Closings): cash the buyer needs to close.
- CMA: "CMA's" > "New CMA" > Property Address > "Click for Comp" ×3 (address, sale price, seller concessions, ± adjustments) or "New Comp" for more → CMA price = adjusted average. Share via Service Report web link.
- Defaults: Main > Settings > Preferences > Calculator, Buyer Net, Seller Net (standard fee lines up to 20; descriptions with blank amounts are fine). Commission calculator: money.md.

## Flyers [V55, FAQ, M:Flyers p.8–13]
How it works: 100+ fillable PDF flyer templates (Main > Flyers). Trial accounts can only edit "310Red".
Steps (Guide; done on the user's computer):
1. Main > Flyers > filter by type > click a flyer > save it to Downloads or Desktop (right-click > "Save Link As" if it opens in the browser).
2. Open it in Adobe Reader (not the browser): click photos to insert pictures; paste text; add agent photo, logo, contact info.
3. File > "Save As…". QR code: many flyers have a QR spot; make a QR image with any free generator, click the spot in Adobe Reader and pick it [FAQ].
- Own flyers (Canva, Adobe, turnkeyflyers): upload the PDF at Main > All Files with "Convert to Image" to email or text it [WEB: Integrations].
- Also editable in Adobe Reader [M:Flyers p.8, 13]: the Realtor and Equal Housing logos (replace either; extra logos such as CRS go into the broker logo), the 6-point disclaimer at the bottom, "Clear Image" for an empty photo spot (older flyers: blank.png at the bottom of Main > Flyers), and Adobe's stamp tool for "Just Sold"/"Price Reduced". The copyright notice shows on screen only, not in print.
- Print: Page Scaling "Shrink to Printable Area" ("Fit to Printable Area" for less white space); print shop for 50+ copies, give them the saved PDF [M:Flyers p.12].
Watch out: if it won't edit, make Adobe Acrobat Reader the default PDF app (Mac: Get Info > Open With > Change All; Windows: Properties > Opens With > Change).
