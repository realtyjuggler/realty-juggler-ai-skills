# RealtyJuggler: Leads & Staying in Touch

## Touch plan (strategy) [FAQ]
How it works: regular touches keep the user top of mind and bring referrals.
- Contacts: about every 90 days. Prospects: about every 8 days. Hot leads: every few days.
- Christmas card mailing (most important; print-mail.md).
- Top100 calls every 90 days.
- eCard 2–3×/year, only to people the user knows (10–20% of emails go bad yearly).
- Client appreciation events 2–3×/year.
- By lead type [FAQ]: live buyer/seller leads (Zillow, own site, lender) → via eMail Feed, respond within 15 minutes, then a drip matched to their situation (50+ library sequences). FSBO, expired and probate → weeks to months; door knock first, then mail, a written presentation, text and calls; email last. Printed drips: "ProspectSellerFSBO", "ProspectSellerExpiredListing" (Standard), "SellerFSBOHelpful" (Exotic). Geographic farm → printed mail, door knocking, USPS EDDM postcards; no cold email.

## Touch cycle [V44]
How it works: two fields above Notes on Contacts, Prospects and Closing Parties: "Last Contact" and "Contact every __ days". RealtyJuggler creates a Touch task due that many days after Last Contact. Updating Last Contact (call, card, email, completed touch) reschedules it; the new Touch replaces the old.
Steps:
1. Open the record. Set the label drop-down: "Contact every:" (repeating), "Contact again in:" (once, in N days), "Contact again on:" (a date), or "Stop Contacting" (ends all Touch tasks).
2. Enter days (Top100: 90; prospects: ~8; hot lead: 3–7) and the Last Contact date. Done.
3. The Touch task appears on the record's Tasks tab and in All Tasks (e.g. "Contact Smith Jane repeat forever", category Touch) [LIVE].
Watch out: a call at a specific time ("call me Friday 10 AM") → an Appointment with an Alarm, not a touch (tasks-calendar.md). Works for any Closing Party too (e.g. the lender), and for a referring agent (e.g. every 14 days).

## Daily call list [V44]
How it works: All Tasks filtered to Touch and Today = who to call today, with phone numbers shown.
Steps:
1. Main > All Tasks > Show Category "Touch" > "Today" tab.
2. Per row: user calls (phone icon = dialer, if set up). Click the row to open the record (contact info, family, notes).
3. Add a date-stamped note, then update Last Contact (or check the task). The next touch is scheduled automatically.
- Without "Contact every": Main > Contacts > Show Category (e.g. Top100) > sort "Last Contact" oldest first; after each call set Last Contact to today > Done. ~5 calls/day.
Watch out: suggest a fixed daily call block on the calendar (e.g. 9–10 AM weekdays, Alarm 15 min before). Dialer: Voice dialer below.

## Voice dialer (click-to-dial) & Do Not Call [WEB: Phone, Mobile, RPT, M:Twilio p.16–17]
How it works: the phone button beside any phone number places the call through the user's phone service; the call can be logged with a note, time stamp and follow-up reminder.
Steps: Main > Settings > Phone > "Phone Settings" [LIVE] > "Desktop Phone Dialer URL:" (tel: (Default), Twilio Text Phone, Twilio Voice, Google Voice, callto:, JustCall, RingCentral, Facetime, Apple Messages, ZoomPhone, DialPad, SMS, sip:, WhatsApp …; "Explain" link) and "Mobile Phone Dialer URL:" (same list without the Twilio and Facetime choices). Also "Default Phone Area Code:" and "Phone Number Formatting:". Microsoft Teams, Vonage and others use tel:. Twilio choices: "Twilio Text Phone" (texts the number to the user's phone to tap-dial) or "Twilio Voice" (talk on the mobile using the Twilio number). With "Twilio Text Phone", the phone button texts the name and number to the user's mobile to tap-dial, and the "Driving Directions" links on a Contact's "Address" tab text the directions [M:Twilio p.16–17]. Free setup help: (970) 672-3467.
Watch out: RealtyJuggler doesn't check the national Do Not Call registry. Mark numbers "(DNC)" from the yellow drop-down beside the number, or import DNC data. Never dial or text DNC numbers.

## Call Capture (sign-rider hotline) [WEB: CallCapture, Mobile, RPT, M:Twilio p.18]
How it works: one Twilio phone number plus a 3-digit code per listing (up to 999) goes on the sign rider. A buyer calls or texts the code and gets the property description and a photo/flyer by text. Each caller becomes a Prospect (phone, caller-ID name, property address) even without a message; voicemails are transcribed into the prospect's Notes; the user is alerted by email and text; existing prospects aren't duplicated. Optional "Press 1 to connect to me immediately" rings the user's mobile. Codes can also run campaigns (e.g. mortgage info). Twilio bills usage directly (most agents < ~$100/year); toll-free numbers work.
Steps: Guide. Setup is done with RealtyJuggler staff by phone at no charge: (970) 672-3467 (demo: call or text (970) 235-9114, code 999). Per listing [M:Twilio p.18]: open the Listing > "Call Capture" tab > pick a code in "Code:" > "Load Default Message" (description with asking price; edit freely); print the code and the Twilio number on the sign rider. Needs an upgraded Twilio account (email.md, Set up texting (Twilio)). Then work the new prospects like any CallNow lead (Work new leads).
Watch out: the caller started the conversation, so replying by text is permitted; STOP/START rules still apply (email.md, Text messages). Configuration [LIVE]: Main > Settings > Phone > "CallCapture" (needs Twilio in "Phone Settings" first): "Welcome Message:", "Language/Dialect:" (English, Spanish, French voices), "Generate:" Prospect / ProspectShowing, a table of Code, Listing Address, Seller Name, Status (Disabled / Active), "Code Action" (Replay Welcome Message / Connect Voice Caller to Agent Mobile Phone / Take a Voicemail Message), "Test Home Code", "Home Codes". Alerts: tasks-calendar.md, Alarms & notifications.

## Top100 [V44]
How it works: category "Top100" = people who bring referrals or repeat business. Max 100; new agents start with 10–20.
Steps:
- Check size: Main > Contacts > Show Category; count is in parentheses.
- Build: Add Category "Top100" (records.md), a few people at a time.
- Roll out: Show Category Top100 > sort "Last Contact" oldest first > call a few a day > set "Contact every: 90 days" on each. After a few weeks all are on the daily call list.
- Appreciation touch each January (postcard or gift).
- Candidates: people who recommend the user; loan officers (aim 3); insurance agents; trades (electricians, plumbers, GCs, handymen, HVAC); investors, flippers, banks; other agents (out-of-area, listing-only, 1031); brokers, mentor/mentee; HOA, schools, church; neighbors, family. Use the Referral Map (money.md). Exclude one-time clients.

## Set up Email Feed (automatic web leads) [V66, WEB: EmailFeed, LIVE]
How it works: each account has a unique Email Feed address. Lead emails sent to it are parsed into Prospect records. Works with 200+ sources (Zillow, Trulia, Realtor.com, IDX sites, website forms, Facebook Leads, Zapier, Wix, Squarespace, WordPress, JotForm, Ylopo, HomeLight…). Each new lead triggers an immediate email and text alert, gets category "CallNow" and a CallNow AutoTask (a call reminder). Drips and task plans are started by hand [RPT].
Steps (user does the outside-site part):
1. Main > Settings > eMail Feed: five addresses [LIVE]: Prospect (new lead → Prospect + alert), Task (email → task in All Tasks), Appointment, Expense, Showing (lockbox showing notices). Copy the one needed; open the "eMail Feed Instructions" link for field labels and per-site setup. Keep them private (public addresses attract spam). Per-vendor setup: faq-index.md.
2. In each lead source's control panel, ADD the Email Feed address to the lead recipients; keep the user's own address there too (keeps a copy).
3. Parsing: a vCard attachment is used if present; otherwise "Label: value" lines in subject/body: First Name, Last Name, Name, Home Phone, Email, Address, Zip Code, Source, Category. Looking_To_Buy / Looking_To_Sell / Looking_To_Rent (one word) add Buyer / Seller / Renter.
4. Test: send a sample body (instructions page) from an address that is NOT the user's own > Main > Prospects > the new "CallNow" record.
Watch out: leads using the user's own email are filtered out. Hand-forwarding a lead is fine (delete the email signature first); never set up automatic forwarding (mail loop). Bad parse → forward the email to administrator@realtyjuggler.com. A specified Category is kept and CallNow is added. If the user's address was already in TO/CC, no second notification email. Supra eKey / Sentrilock / Broker Bay showing notices feed in the same way (deals.md, Showings & feedback).

## Zillow & Trulia leads (Tech Connect) [WEB: EmailFeed, RPT]
How it works: Zillow leads flow in live through Zillow Tech Connect (recommended over Email Feed). One-way: nothing is sent to Zillow.
Steps (Guide; done in Zillow Premier Agent):
1. Profile photo > "Settings" > General > "App Integrations".
2. Under "ONE-WAY INTEGRATIONS" > "Link app" > RealtyJuggler > Next.
3. "Provide a Partner ID": the email the user signs in to RealtyJuggler with > Save.
4. If asked about routing: option 1 = all leads to this account; option 2 = round-robin to other agents.
- Trulia: Zillow Group profile > Contacts tab > same steps.

## Other lead sources [WEB: Integrations, EmailFeed, RPT]
- Facebook Lead Ads, Zapier and form builders: send their notification emails to the Email Feed address (Zapier has no native RealtyJuggler app). Facebook: see realtyjuggler.com/Partners.
- Website forms: the site's own Contact Me form, WordPress plugins (WordPress Form Block, WP Forms, WP Fluent Form, Contact Form 7), or FormSmarts, JotForm, EmailMeForm, pointed at the Email Feed address.
- RealtyJuggler also has built-in Contact Me / Open House / Agent Contact Info / Showing Feedback forms in English and Spanish that create records. Contact Me form [LIVE]: Main > Settings > Contact Me > "Select Contact Me Form Type:" (Full Contact Me Form, Name+Email+Phone+Notes, Name+Email+Notes, Name+Email, Spanish Contact Me) > "Link to Contact me Form:" "Click Here" (the form) or "Copy" the HTML link to paste into a website. Each submission creates a new Prospect and emails the user. Own/custom forms → "Email Data Feed" (Email Feed above).
- Regular files (MLS, tax records, FSBO/expired lists): import-export.md, Valet Import.

## Website contact form → RealtyJuggler (WordPress example) [V70]
Steps (Guide; done in the website builder, e.g. WordPress):
1. Add a contact form; set "Email address to send to" = the Email Feed address; subject e.g. "New WordPress Prospect".
2. Label fields exactly as the eMail Feed Instructions list them (e.g. "Home Phone", "City", "State", "Postal Code"); rename the message field "Notes".
3. Publish; test with an email address that isn't the user's.
4. The form's subject and body land in the prospect's Notes.

## Work new leads (CallNow) [V67, V66]
How it works: "CallNow" marks leads not yet contacted. It only works if removed after the first contact.
Steps:
1. Main > Prospects > Show Category "CallNow" > open the first.
2. User calls; add a date-stamped note.
3. Set "Contact every" (e.g. 7) so they land on the call list.
4. Remove "CallNow" (or check the CallNow AutoTask done, which changes CallNow to "Active" [WEB: EmailFeed]); add categories that fit (e.g. Hot, Cash Buyer; "Looking to Buy" adds Buyer).
5. Optional: Appointments tab for a showing (tasks-calendar.md); Mail tab > New Drip Mail (email.md, Apply a drip) — confirm before queuing mail.
6. "Next >" to the next CallNow lead.

## Birthdays & annual dates [V63, V02, LIVE, FAQ]
How it works: up to 9 annual dates per contact. Each creates a yearly task; a date can also go on the calendar.
Steps:
- Enter: contact General tab: two date rows (B-Day, Anniversary) under Categories; "+" at the right adds more [LIVE]. Set the label to its left (B-Day, Anniversary, Baby B-Day, Spouse B-Day, Child B-Day, Pet B-Day, Closing Anniversary, Other Date). Click "No Date" > "Pick Date" box: month drop-down and day (no year). Use "For:" for a name or address plus a year, e.g. child's name (birth year) or property address (purchase year). A new blank appears.
- Calendar: blue arrow beside the date > "Add to Calendar"; set an Alarm on the appointment if wanted. (Google's own "Birthdays" calendar shows only one birthday per contact, not spouse, children or closing anniversaries [M:Sync p.14].)
- View: Main > All Tasks > Show Category "B-Day OR Anniversary" (or "B-Day" / "Anniversary") > "7 Days" tab (weekly card run).
- Handle: within 30 days → schedule an eCard (email.md, Birthday eCard) or print a label. Call/text on the day or 1–2 days before. Then mark done.
- Mark done: check the item; it rolls forward 1 year and updates Last Contact. Only works within 30 days of the date.
- These B-Day / Anniversary AutoTasks are among the most-used features [USER]. Turn them on/off or route them to a team member: settings.md, Tasks tab ("Contact B-Day AutoTasks:", "Assign 'B-Day' AutoTasks to:"). Whether marking them done updates Last Contact: settings.md, Touch tab.
- Card services (SendOutCards): print-mail.md, Export mailing list.
- Weddings [FAQ]: wedding-anniversary eCards in "eCards - Occasions"; Exotic drip "BuyerWedding" for the run-up; track the date as an Anniversary.

## Client appreciation event
Steps:
1. Update referral sources; review Top100 and the Referral Map (money.md).
2. Top100-only event → use Top100. Open event → add category "Party".
3. Fill missing phone, email, address (the invite is a reason to call).
4. Invite by phone, text, email, mail (postcard labels, or envelope + mail merge) and social media.
5. Log each step with Do Multiple > "Add a Note to Selected Records".
