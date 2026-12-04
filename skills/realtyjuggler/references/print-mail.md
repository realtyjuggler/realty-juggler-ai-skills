# RealtyJuggler: Printed Mail, Labels & Mailing Lists

## How printed mail works [V12, V14, V15, FAQ, M:Mail p.30]
How it works: printed letters use the same templates as email (Media: Print). Letters download as one Word (RTF) or PDF file, one letter per page, with the letterhead. Pending print mail waits until the user downloads and prints it. Labels come from a label queue or a category. Printing labels does NOT update Last Contact. Each print letter shows in All Tasks until downloaded; a "Draft" mail shows as a task too and never sends by itself (good for proofing drips); deleting the letter removes its task [M:Mail p.30, M:Tasks p.25–26].
Watch out: confirm before queuing letters for many people. Layout settings: mail-setup.md, Letterhead.
- Letters or labels print misaligned → the .rtf file opened in something other than Microsoft Word: make Word (2003 or later; Apple Pages and OpenOffice not recommended) the default for .rtf: right-click an .rtf file > Open With (Mac: Other > "Always Open With"; Windows: Choose another app > "Always use this app") [M:Mail p.40] or switch "file format" to .pdf on Main > Mail > Letterhead, Printed and Labels tabs (then print from Adobe Reader at 100%) [FAQ].

## Print one letter [V12]
Steps:
1. Record > Mail tab > "New Mail" > Media "Print" > Status (Draft until approved) > send date > "To:".
2. Library + "Library Template" (or "Custom" + a mail form). Edit. Done.
3. Mail tab > "Download" (bottom). OK = also queue a label; Cancel = letter only.

## Print pending mail (all letters due) [V12, V14, V17]
Steps: Main > Mail > Print Pending Mail > "Download… Pending Letters Due within 24 hours" > OK the count > OK to add labels to the queue. Open in Word (or PDF) and print. Then print the label queue (Labels & envelopes).
- One record only: its Mail tab > bottom link for pending print letters due within 24 hours.
Watch out: print drips need this every few days.

## Mass print letters (mail merge) [V13, V43]
Steps:
1. Main > Mail > Mass Print Letters.
2. "Print Letters for:" e.g. "All Contacts Matching Show Category" (or Prospects…); pick the category in Show Category.
3. "Missing Address:" "Skip Records with No Mailing Address" (usual), "Include Records with No Mailing Address" or "Skip Records with Email address" [LIVE].
4. "Sort Order for Letters:" Do Not Sort, Alphabetical By Last Name, Alphabetical By Full Name, By Postal Code.
5. "Progress Note:" option adds a note to every record (and updates Last Contact), e.g. "Sent prospecting letter".
6. Library (Standard or Custom) + template (e.g. "Prospect - Looking for a fast sale?") > "Download Letters". One document, one letter per page.

## Labels & envelopes [V11, V17, FAQ]
Steps:
1. Main > Mail > Labels & Envelopes.
2. "Print Labels for:": "Items in your Label Queue" or "All Contacts Matching Show Category" (also Prospects, Buyers, Listings) (set Show Category upper-right).
3. "Missing Address:": Skip Records with No Mailing Address / Include… / Skip Records with Email address (mail-only people).
4. "Sort Order for Labels:" (postal code for bulk mail; last name otherwise). "Name on Label:" Name, Name + or Occupant, Occupant, Return Service Requested, Address Service Requested.
5. "Paper:": 30 Avery labels, Envelope, Sheet of 4 Postcards, Sheet of 2 Postcards, .CSV File. "Print Labels Starting at:" row (reuse a partly used sheet).
6. "Download Labels" ("Download/Print"). Print at 100%, no fit-to-page.
- Label printer (e.g. Dymo): copy text from the preview box.
- One label: record > "Mailing Label" tab; pick position on the grid. Sheet of return-address labels: a Contact with the user's own address > "Mailing Label" tab > check all 30 boxes > "Download/Print" [FAQ].
- Stamps.com: copy the address from the label preview [FAQ].
- Queue: "Add Label to Queue" on tasks, or OK when downloading letters.
Watch out: fix the label name on the Address tab (e.g. "Craig Abbott M.D."). Label style: mail-setup.md, Letterhead > Labels tab.

## Postcards screen
Main > Mail > Postcards [LIVE] is only a list of "Recommended Postcard Vendors" (ReaMark, Sendsations, ProspectsPLUS, WisePelican, Vistaprint, Express Copy, PostcardMania, CoreFact; "Learn More" links) plus Tutorial 11 (labels) and Tutorial 53 (export mailing list for a vendor). RealtyJuggler itself does not design or mail postcards. Postcards can be printed via Labels & envelopes (Paper "Sheet of 4 Postcards" / "Sheet of 2 Postcards") and scheduled via tasks-calendar.md, Postcard sequence.

## Christmas mailing
Steps:
1. Add Category "Christmas" (Christmas1, Christmas2 if >500) (records.md).
2. Check addresses (Contacts filter "BAD Home Address" / "NO Home Address"); ask the user to collect missing ones (cleanup.md).
3. Print batch labels for the category.
4. After mailing: Main > Contacts > Show Category "Christmas" > Select Multiple Records > header checkbox > Do Multiple > "Set Last Contact Date to Today" (each page).

## Export mailing list (mail house, email vendors, card services) [V53, V63, V69, WEB: Integrations]
How it works: a slim export of names and addresses (or emails) for an outside service. For full backups use import-export.md, Export data.
Steps:
1. Main > Mail > Export Mailing List.
2. "Select Mailing To": e.g. "All Contacts Matching Show Category"; pick the category (All for everyone).
3. "Missing Address": "Skip Records without Physical Mailing Address" (mail house, postcards) or "Skip records with No Email Address" (email vendor).
4. "Export Format": "Generic CSV File" (unsure → this), "Constant Contact CSV file", "SendOutCards" (includes birthdays/anniversaries), others listed.
5. Check the preview box > "Download" (file "RJ_Mailing_List").
- Constant Contact (Guide): Contacts > "Add Contacts" > "Upload from file" > choose the file > Next > "Continue without selecting field names" > pick a list > "Upload".
- Supported vendors include Benchmark Email, BombBomb, Constant Contact, EventBrite, Evite, Facebook, GetResponse, iContact, MailChimp, PostcardMania, SendOutCards, Shutterfly, Vista Print, Yellow Letters, PaperlessPost [WEB: Integrations]. No exact format listed → Generic CSV.
- MailChimp has a direct link: email.md, MailChimp.
