# RealtyJuggler: Mail Setup & Templates

## Mail preferences [V15, V61, FAQ]
Steps: Main > Settings > Preferences > Mail:
- Signature: rich text (bold, italic, fonts, color) with icon links for Facebook/Twitter etc. Name, title, company, mobile.
- Alternate Signature: simpler version, usually for printed letters.
- Handwritten (scanned) signature or photo in a signature [RPT, USER, FAQ]: photo of a black-marker signature, emailed to the computer; Main > All Files > "New Attachment" > resize to max 300px width > "Upload" > description > Done. Then Preferences > Mail > click in the signature text where the image should go > Mona Lisa icon (image) > choose the file > resize by double-clicking it or dragging a corner. Support can also do it: (970) 672-3467.
- Signature editor toolbar [LIVE]: paste, undo/redo, select all, clear formatting; bold, italic, underline, strikethrough; align; list; Font, Size, color; image (Mona Lisa), file link (paperclip), web link (globe), YouTube video, special character; Facebook, LinkedIn, X, TikTok, Instagram, Pinterest icon links.
- Return Mailing Address: REQUIRED for bulk email (anti-spam law). Keep it accurate.
- "Market Area": merge variable used by library letters (e.g. "The Front Range"). Fill it in.
- "Track if Email was Read": marks opened emails "Sent plus Read".
- Other options on this tab [LIVE]: "DMARC Alignment:" (Automatic (Default); "Explain" link), "BCC Me All Emails I Send:", "Summarize Sent Mail:" (After 180 / 90 / 30 Days), "Engagement Optimization:" Auto / OFF / ON ("Explain" link; email.md, Deliverability), "When sending Email using @:" Body is Blank / Body Contains Boilerplate Letter (the @ icon beside an email address opens the user's own mail program, e.g. Gmail or Outlook; setup: Mail manual p.37) [FAQ], "%GlobalVariable1%" and "%GlobalVariable2%" (two more account-wide merge variables, like %MarketArea%), "Drip Mail Groups" list. Signature fields are labeled "Signature - %Signature%" and "Alternate Signature - %Signature2%", each with Font and Size.

## Letterhead [V11, V15, V61]
How it works: Main > Mail > Letterhead has 4 tabs. The graphical header/footer isn't shown in the editor; it's added when mail is sent. eCards never include it.
Steps:
- Email tab: email header defaults and preview.
- Printed tab: margins, default font, return address and date at the top, "Use Alternate Signature for Printed Letters", "Letters File Format" (RTF for Word, default; PDF if the user has no Word).
- Labels tab: label file format (.rtf/.pdf), label font and size, bold first line, "Envelope Top Margin" / "Envelope Left Margin" (raise them if the printer can't print to the edge).
- Install tab: graphical letterhead. The user emails a logo and/or portrait (or a sample name from the drop-downs) to Letterhead@RealtyJuggler.com; staff install it and email back. Guide this.
Watch out: a simple logo is fine; a portrait helps recipients recognise the user and not mark mail as spam.

## Mail forms (custom letters & emails) [V16, V43, LIVE, FAQ]
How it works: a Mail Form = a reusable template for both email and print. Editing a library letter saves a Custom copy; the original stays in the library. Use it in single mail, bulk email, mass print and drips (library "Custom").
Steps:
1. Main > Mail > Mail Forms > "New Mail Form" (Type: Letter).
2. Bottom drop-downs: start from a library + template (keeps merge variables laid out), or write from scratch.
3. Description = name shown in menus (recipients don't see it). Email Subject.
4. Body: only "Dear…" through "Sincerely" (+ optional P.S.). Date and recipient address are added automatically for print. Merge fields: "Variables" link (e.g. %Salutation%, %Signature%, %HomePhoto%).
5. "Get Sample Email" to preview. Done.
- Use it: record > Mail > New Mail > library "Custom" > the form.
- Custom eCard: new mail form starting from an eCard in the bottom drop-downs; send it with library "Custom" [FAQ].
- Salutation for everyone: edit it in a custom mail form; for one person: Address tab override (records.md, Add a Contact) [FAQ]. %Salutation% joins first name and spouse ("John and Sally"); prospects and deal parties have the same Salutation and label-name fields on their Party [M:Mail p.19–20]. Spanish letters open "Estimado %Salutation%:"; for gendered greetings put the full greeting in the Salutation field and drop the word from a custom letter [M:Mail p.20].
- More variables: full list at realtyjuggler.com/Variables; %Photo1%, %Photo2%, %Attachment1%, %Attachment2% insert files marked with that variable on the record's Notes & Files (photos: "Maximum 300px Wide" looks best) [M:Mail p.20].
- Letter library: read every letter at the bottom of Main > Mail: "Full Text of Standard Letters", "Full Text of Exotic Letters" [LIVE]. English and Spanish versions exist.

## Rich formatting: images, links, PDFs, video [V43, V60, FAQ]
Steps:
1. Upload files first: Main > All Files > "New Attachment". PDF to show inline: check "Convert to Image". To link it: check "Enable Web Link". Describe it.
2. In the Mail Form editor: select text for bold/size/fonts; Mona Lisa icon = insert image (double-click to resize); paperclip icon = link selected text to an uploaded file; globe icon = link to a web page; "Insert YouTube Video" icon > paste URL = clickable thumbnail. Right-click a red-underlined word for spelling. Page-break icon (right of the Horseshoe icon) for printed letters; drag an image's corner to resize [FAQ].
   Other video services work the same way [WEB: Integrations, USER]: BombBomb, Vidyard, Vimeo, Loom, dubb.com: paste the share link the service provides into the same video icon (thumbnail, optionally an animated GIF).
   Flyers designed elsewhere (Canva, Adobe): upload the PDF with "Convert to Image" (or a JPEG download) to email or text it; then Bulk email (email.md). Same for a PDF newsletter or Keeping Current Matters content [FAQ].
3. "Get Sample Email" and check it in the user's inbox.
Watch out: always include real text, not just an image or video (spam filters). Some phones hide images until the reader taps "Load Images".

## Build a drip sequence from scratch [V45]
How it works: a drip = Mail Forms (and drip tasks) sharing one Drip Group name; each has a Drip Day offset.
Steps:
1. Main > Mail > Mail Forms > "New Drip Mail Form".
2. Replace "LETTER GOES HERE" with the body; keep %Salutation% and %Signature%.
3. Subject, Description, Drip Group (e.g. "New Prospect"; identical on every piece), Drip Day (0 = start day; 5 = five days later). Default base is the start date; other bases exist (e.g. days before Closing).
4. "Get Sample Email" > Done. Repeat for each message.
5. Add tasks: see Drip tasks.
6. Check: Show Drip Group (upper-right) = the group; sort by "Send Day".
Apply it: email.md, Apply a drip sequence (library "Custom Drip").

## Customize a library drip [V17, FAQ]
Steps:
1. Main > Mail > Mail Forms > bottom "Override a Drip Sequence from the Standard Drip library" > pick the Drip Group.
2. Name the copy (e.g. "MY Prospect Seller General").
3. Show Drip Group = the copy. Delete unwanted letters ("multiple rows" > check > Do Multiple delete). Edit letters; change "Drip Day" to retime; sort by "Send Day" to see the order.
4. Add drip tasks if wanted.
- Rename a custom drip group: Show Drip Group = the group > "multiple rows" > Do Multiple "Change Drip Group Name" [FAQ] (appears only while one group is shown, as on other lists).

## Drip tasks [V17, V45]
Steps: Mail Forms > "New Drip Task" > Description (e.g. "Send Postcard #1", "Call prospect") > Drip Day > same Drip Group > extra-info drop-down ("Add Nothing" → "Add Mailing Address" or Phone Numbers) > optional "Alarm" (e.g. "1 Day Before Due Date") > Done. Applying the drip creates these tasks on the record.

## Drip completion reminder [V14]
Steps: Main > Settings > Preferences > Tasks > "Task completion reminder for library Drip sequences" → a task appears on the date of the last drip letter.

## Share mail forms & task plans between accounts [WEB: Sharing]
Steps:
1. Export Mail Forms or Task Plans from the source account (Main > Settings > Export; both are also under Main > Settings).
2. Sign in to the other account > Main > Settings > Import.
- If sharing is set up, switch accounts with "Accessing:" instead (team-account.md).
- Office set-up: a mail form or other record can be sent to a team member from its Transfer tab (drop-down at the bottom: move or send a copy) [WEB: Sharing]. There is no live shared library; each member gets a copy.
