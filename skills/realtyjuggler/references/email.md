# RealtyJuggler: Sending Email

## How mail works [V12, V61, V71, FAQ]
How it works: Main > Mail screen: View ALL Mail, Email Opt-Out, Bulk Email, Export Mailing List, Mail Forms, Postcards, Print Pending Mail, Mass Print Letters, Labels & Envelopes, Preferences, Letterhead, MailChimp Newsletter. The same templates serve email and printed letters (Media: Email or Print). Status "Pending" mail goes out automatically at its send date/time (earliest: 2 hours from now; "Get Sample Email" previews at once) [FAQ]; "Draft" waits. Then "Sent". Emails go from RealtyJuggler's servers with reply-to = the user's address, an unsubscribe link and the return address (required; can't be removed) [FAQ]. No SMTP settings; to send from the user's own mail program instead, the @ icon (mail-setup.md, Mail preferences). Icons in mail lists: @ = email, envelope = print.
Watch out: confirm with the user before anything that sends or queues mail. Use Status "Draft" until approved. Setup (signature, letterhead, templates): mail-setup.md. Printing: print-mail.md.

## Send one email or eCard [V12, V16, V59, LIVE, M:Mail p.39]
Steps:
1. Open the Contact or Prospect > Mail tab > "New Mail".
2. Media: Email. Status: a new mail starts as "Pending" [LIVE]: set "Draft" FIRST, and "Pending" only after the user approves.
3. Send date/time and "To:" (pick the address); "BCC To:" for a spouse or work address.
4. Bottom drop-downs: library (Standard, Spanish, Custom, the current "eCards - Occasions <year>" or "eCards - Holidays <year>") then "Library Template". Fills subject and body; edit if needed.
5. "Get Sample Email" sends a preview to the user; check it.
6. Done. Pending email sends at the send time.
- "To:" holds one person (the template greets them); more people → "BCC To:", commas between addresses [M:Manual p.23].
- Own email program (attachments, groups, own Sent folder): the "@" icon right of an email address on the record [LIVE] opens the computer's default email program, pre-addressed with the user's signature; a mail form's "send by hand" link does the same [M:Manual p.23, M:Mail p.39]. Wrong program opens → Guide: Chrome + Gmail: open Gmail, click the protocol-handler (double-diamond) icon in the address bar, allow Gmail for mailto links (or chrome://settings/handlers); Firefox: Settings > search "mailto"; Mac: Mail > Preferences > General > "Default Email Reader"; Windows: Default Apps > choose defaults by link type > MAILTO [M:Mail p.39–40]. Mail sent this way isn't tracked in RealtyJuggler.

## Birthday eCard [V59]
Steps: Main > All Tasks > Show Category "B-Day" > "7 Days" tab > click the task > Mail tab > "New Mail" > Status "Draft" FIRST (new mail starts as "Pending") > Media Email > send date = the birthday, 9 AM > To: > library "eCards - Occasions <year>" > pick a card > "Get Sample Email" > Done. Show the user the list; set "Pending" only with their OK. Then mark the birthday task done (followup.md).
Watch out: eCards don't include the letterhead. Libraries update yearly; holiday cards vary by country.

## Bulk email / holiday eCard [V42, V59, V43]
Steps:
1. Main > Mail > Bulk Email.
2. Start Date/time (e.g. Dec 23, 9 AM for a holiday card).
3. "Send Emails to:" (Select Mailing To) e.g. "All Contacts Matching Show Category"; pick the category in Show Category (upper-right). Several categories: Show Category > "Select Multiple".
4. "Emails to Include:": "First Email in Each Selected Record" (default) or "ALL Emails…".
5. "Use:" library (Standard, Custom, "eCards - Holidays <year>"…) + "-- Library Template --".
6. "Get Sample Email" to preview. Show the user the count + sample.
7. After approval: "Create Email Batch" > OK. Review with "View Mail Queue".
Watch out: Return Mailing Address must be set (mail-setup.md, Mail preferences). Opt-outs, bad emails and role addresses (sales@, info@…) are skipped automatically [FAQ]. Bulk email updates Last Contact. Only to people who know the user.

## Apply a drip sequence [V14, V17, V45, V67]
How it works: a drip = a timed series of emails or letters (plus optional tasks) from a library or custom Drip Group. Libraries: Standard Drip, Spanish Drip, Exotic Drip, Custom Drip.
Steps:
1. Record > Mail tab > "New Drip Mail".
2. Media: Email, Print or Interleave. Status: "Draft" until the user approves, then "Pending". Start date. "To:" (+ "BCC To:").
3. Library (e.g. Standard Drip) + "-- Drip Group --" (e.g. "Prospect - General").
4. "Create Drip Mails" → OK (confirm; it says how many mails/tasks it will create).
5. Email drips send themselves. Print drips: print-mail.md, Print pending mail.
Watch out: drip already applied to this record → a red warning appears; "Create Drip Mails" would send it again [M:Mail p.18]. Late sequence → bold red link on the record's Mail tab shifts unsent items forward. After email/signature changes: New Drip Mail again; follow the red message to rebuild only unsent letters. No list's "-- Do Multiple --" menu applies a drip [LIVE]; do it per record with "Next >".

## Cancel queued mail [V14, V42]
Steps: record Mail tab (or Bulk Email > "View Mail Queue") > "multiple rows" > check the Pending items (header checkbox = all) > Do Multiple > "Delete Selected Rows" (wording varies) > OK. Only Pending (unsent) mail can be stopped.

## Review sent mail & read tracking [V60, V15, V71, LIVE, FAQ]
Steps:
- Main > Mail > View ALL Mail [LIVE]: tabs "Pending", "Sent" (by month), "Other"; Show: All / Email / Print. Read-rate percentages show upper-right [FAQ].
- Read tracking on: Main > Settings > Preferences > Mail > "Track if Email was Read". Opened emails show Status "Sent plus Read" (FAQ writes "Sent+Read"; with when). Link clicks are NOT tracked [RPT].
- Gmail history: record > Mail tab > "Google Gmail Search" (bottom) searches the user's Gmail for mail with that person; needs Google Sync [LIVE, M:Sync p.13].
Watch out: several emails never opened → RealtyJuggler adds category "Unread" to the record (old address or junk folder) [FAQ]; call for a current address instead of sending more.

## Opt-outs, bounces & complaints [V42, V72]
How it works: RealtyJuggler tracks unsubscribes, bounce-backs and spam complaints and keeps an Opt-Out list. Problem addresses show red and crossed out in lists (hover for the reason) and are skipped by queued and bulk email.
Steps: Main > Mail > Email Opt-Out (tabs Opt-Out, Add, Summary; also the "Opt-Out Email" tab on Bulk Email). "Add" an address the person asked to remove; "Download" the list for another email vendor; "Reset" only when the user confirms it was a mistake.
- Hard bounce: get a new email by phone/text. Unreachable → Dead.
- Opt-out: stop emailing. Keep if reachable another way; else Dead.
- Complaint: ask the user: call to check, or Dead. If a mistake, the recipient marks "not spam", then "Reset" next to the address.
- Failed email: fix the address, or set Media to Print; set Status back to Pending.
- Bogus address (e.g. spam@NoSpam.com, profanity): never email (spam-trap risk); flag to the user. Cleaning services: Kickbox, BulkEmailChecker.
- Find them all: cleanup.md, Bad emails.
- Email Opt-Out list Show filter [LIVE]: All, HardBounce, Complaint, OptOut, OptIn.
- "OptOut" vs "OptOutAll" [RPT, USER] (the FAQ calls the first level "OptOutDrip"): OptOut stops only bulk and drip (automated) email; the person still gets individual emails. OptOutAll stops those plus individual emails. Individual emails carry an OptOutAll link; bulk and drip emails carry two links (opt out of automated emails like these / opt out of all emails). Many people want normal emails but no drips, so honor OptOut by skipping bulk/drips only.
- How people opt out/in [USER]: usually the recipient clicks the opt-out link in an email; clicking the same link a second time opts them back in. The user can opt someone out or back in by hand at Main > Mail > Email Opt-Out (e.g. after an accidental opt-out; confirm with the user first).

## Deliverability & email reputation [V71, V72, M:Mail p.22]
How it works: RealtyJuggler delivers ~98–99% to inboxes because it enforces email vendors' rules. Too many bounces, opt-outs or complaints push the user's mail to junk and can get the user (and RealtyJuggler) blacklisted.
Rules to follow and explain:
1. Email only people who know the user and expect it. Never strangers or old cold leads.
2. Best trick: on first meeting, the user sends a short non-promotional email from their normal inbox asking for a reply (confirms the address; filters then trust later mail).
3. Remove crossed-out addresses (cleanup.md, Bad emails); delete old cold leads.
4. Golden Rule: if you'd mark it spam, don't send it.
5. Avoid: ALL CAPS, lots of punctuation in the subject, odd characters (@ for O), "ransom-note" mixed fonts, image-only emails, attachments or unknown links.
6. Never send the same email repeatedly or many emails quickly to one person.
7. Free mailbox (aol.com, hotmail.com …) as the From address raises the spam score (~20%); a paid or own-domain address (e.g. Google Workspace) is better. Ask new contacts to add the user to their address book; if a first email went to junk, ask them to mark it "not junk" [M:Mail p.22–23].
Problem list: Main > Mail > Email Opt-Out (Summary tab: open rates and counts of bounces, complaints, opt-outs). RealtyJuggler automatically adjusts bulk email when deliverability problems appear [RPT], and staff help with deliverability by phone.

## Text messages (SMS) [V74, WEB: realtyjuggler.com/SMS, LIVE, USER]
How it works: one-on-one two-way texts (and MMS: images, flyers converted from PDF, video thumbnails) with clients, prospects, agents and vendors. Runs through Twilio, a separate service the user connects and pays directly (RealtyJuggler adds no markup; most agents spend under ~$100/year). Each person has their own thread, visible on an SMS screen, on their contact record and on deals they're part of. Delivery and read status are tracked.
- No bulk, scheduled or group texts (legal prior-written-permission rules).
- First text to each person includes opt-out instructions. Reply STOP → automatic opt-out list / DNC (never text them); START opts back in.
- Text alerts (new leads, appointments, showings) and Call Capture use the same Twilio setup (followup.md, Call Capture).
Steps: setup → Set up texting (Twilio) below, or RealtyJuggler configures it free by phone, (970) 672-3467. Settings live in Main > Settings > Phone > "Phone Settings" [LIVE]: "Your Mobile Phone:", "Twilio Account SID:", "Twilio Auth Token:", "Twilio Phone Number:" (Guide: secrets; the user types them), "Text Links Using:" MMS (Embed) / SMS (Link), "SMS Categories:", "Blocked Phone Numbers (1 per line):", "Twilio: Logs | Billing" links.
Send a text [USER, LIVE]: open the Contact > "SMS Texting" tab (list: Date, Name, Type, Categories; one row per phone, e.g. "Name - Main (phone)") > click the row → SMS Thread screen (Main:SMS Texting:SMS Thread; buttons "Return", "Delete Thread", "Mark Unread"; tabs SMS Thread, Backlinks, Transfer; "Phone:", "Name:", "Categories:") > type in the message box at the bottom > send button (round, right of the box); paperclip = attach a file/image. Prospect and deal records also have an "SMS Texting" tab listing threads with all parties. All threads, or start a new one: Main > SMS Texting; "Show Category:" All, Unfiled, Replied, NOT Replied, DNC. Sending a text = sending a message: show the text and get the user's OK first.
- Before Twilio setup the SMS screen says "You must activate your Twilio account first." Deleted threads: Settings > Undelete (Show "SMS Thread"). Whether a text counts as a touch: settings.md, Touch tab. Manual: Main > Settings > Phone > Tutorial 74 "SMS Manual".
Watch out: text only people who know the user; never try to work around the no-bulk rule.
- From the manual [M:Twilio p.13–14]: replies also alert the user by text; the Main > SMS Texting icon's bubble turns red with unread messages (blue dots mark them). "New Thread" starts a thread from a phone number and links it to a matching Contact or Prospect. The first text to a new person ends with "Txt 'STOP' to end msgs."; a STOP reply gives the number the "DNC" category.

## Set up texting (Twilio) [M:Twilio p.4–12, LIVE]
How it works: texting, text alerts and Call Capture need the user's own Twilio account and Twilio phone number. Twilio bills directly: numbers from ~$1/month plus under a cent per text; most users spend ~$20/year [M:Twilio p.4, p.12]. The free trial (~$15 credit) can text only the user's own phone, so alerts work on trial but chatting and Call Capture need an upgraded (paid) Twilio account.
Steps: ALWAYS Guide (phone setup, another site, payment and secret codes; the user types them). Or offer free setup by phone: (970) 672-3467.
1. In RealtyJuggler: "Account" (upper-right) > "Verify Phone" under the mobile number > type the 4-digit code texted to the phone > "Verify Code" → shows "Verified" [M:Twilio p.5].
2. Main > Settings > Phone > "Phone Settings": its link opens Twilio's sign-up with a $10 promo code [M:Twilio p.5].
3. On Twilio: sign up, confirm the email, verify the mobile number. Suggested answers to Twilio's questions: SMS; Alerts & Notifications; With no code at all; 3rd party integrations [M:Twilio p.6–7].
4. Copy "Account SID" from the Twilio dashboard → RealtyJuggler "Twilio Account SID:" > "Edit…" > paste. Same for "Auth Token" (copy icon; no need to show it) → "Twilio Auth Token:" [M:Twilio p.8–9].
5. Get a Twilio number: pick a local one (search by area code with Voice, SMS and MMS all ticked) and buy it → paste it into "Twilio Phone Number:" [M:Twilio p.9–10].
6. "Activate Twilio" > type the code texted to the mobile > "OK" → a red message confirms activation [M:Twilio p.10–11].
7. To text clients: upgrade Twilio (dashboard "Upgrade Project"; add $20 or more). The manual suggests leaving "Automatic Recharge" disabled; Twilio then emails when funds drop below $10 [M:Twilio p.12]. Then register the number (A2P 10DLC registration below).
Watch out: Twilio's own screens change often (manual dated Feb 2025); if a Twilio label differs, follow the screen. Never handle the user's Twilio password, Auth Token or card details.

## A2P 10DLC registration (US texting rules) [M:Twilio p.19–33]
How it works: US carriers block texts from unregistered Twilio numbers (fully since Aug 31, 2023). The user registers a brand and a campaign in their Twilio account so texts aren't filtered, blocked or charged extra. Brand types: Standard (has an EIN, >6,000 texts/year), Low Volume Standard (EIN, <6,000/year), Sole Proprietor (no EIN; most RealtyJuggler users). Register as a direct brand, not a software vendor. Toll-free numbers use a different Twilio process.
Steps: Guide (on Twilio's site). Campaign form tips from the manual:
- Use case: Sole Proprietor. Messaging Service: select the existing one.
- Sample messages #1 and #2 are required (#3–5 optional): a real text the user sent from the SMS Texting page, and the wording of a RealtyJuggler alert (task, appointment, feed).
- Message contents: usually embedded links and phone numbers.
- "How do end-users consent" (most common rejection cause): describe each way people opt in: a website form with a privacy policy and consent text (they agree to be contacted by email, text and phone and can reply STOP to opt out); Call Capture codes on "For Sale" signs; existing clients with a prior relationship; or alerts to the user only.
- Opt-in keyword: START. Opt-in message: the user's usual first text introducing themselves (RealtyJuggler adds the STOP line).
- After submitting: Twilio says 2–3 weeks; usually 2–3 days (rejections can come within an hour). Check the number shows a green check as registered; if not, add it to the new messaging service.
Watch out: the manual (pages 29–30) has a full sample registration for a RealtyJuggler user; offer to draft the user's answers from how they really text, for them to paste. Never submit it for them.

## Newsletters [RPT, WEB: Integrations]
How it works: RealtyJuggler has no built-in newsletter. Options: eCards (Bulk email / holiday eCard), a bulk email that links or attaches the user's own PDF newsletter (mail-setup.md, Rich formatting), content partners (e.g. Keeping Current Matters), or a newsletter service (MailChimp below; others via print-mail.md, Export mailing list).

## MailChimp [V46]
How it works: sends a RealtyJuggler category to a MailChimp audience for newsletters. Free on MailChimp's small plan.
Steps:
1. (User, at MailChimp) create an account; "Audience" > "Create Audience" > Save; Profile > Extras > API Keys > "Create A Key"; copy it.
2. Main > Mail > MailChimp Newsletter > "Edit API Key…" > paste (no spaces) > OK > choose "MailChimp Audience Name".
3. Select Mailing To (e.g. "All Contacts Matching Show Category") + Show Category (e.g. Newsletter); first email or all emails per record.
4. "Send List to MailChimp" > OK (with the user's OK).
Watch out: bad, opted-out and complaining addresses are filtered out. The audience is additive (sending Prospects later adds to it) and duplicates across databases are removed. Constant Contact and other vendors: print-mail.md, Export mailing list.
