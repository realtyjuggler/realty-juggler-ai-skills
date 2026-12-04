# RealtyJuggler: Import & Export

## Import records [V01a, LIVE, WEB: Import, WEB: FileFormat]
How it works: copies a file from another CRM, phone or spreadsheet into one database; the old system is not changed [WEB: Import]. For Google contacts, use Google Sync instead (tasks-calendar.md). Lead sites (Zillow, Bold Leads, Listings-2-Leads, MyPlusLeads…): new leads come in live through eMail Feed (followup.md); import only old leads [WEB: Import].
Steps:
1. Main > Settings > Import. "Quick Transfer Instructions" link (opens realtyjuggler.com/Import) = how to export from each common source (Top Producer etc.).
2. "Import" drop-down [LIVE]: Contacts, Prospects, Calendar, Homes, Expenses, Mail Form, Task Plan, Lockboxes, SMS, Education.
3. "Format" (choices depend on the database; Contacts [LIVE]: "Microsoft Outlook Comma Separated Values (.csv)", "vCard (.vcf)", "Top Producer 6i (.csv)", "Top Producer 7i or 8i (.csv)", "Agent Office Comma Separated Values", "iXACT Contact Comma Separated Values (.csv)"; Prospects [LIVE]: "Comma Separated Values (.csv)", "vCard (.vcf)", the Outlook CSV, and vendor CSVs for LandVoice, ByOwnerDaily, Market Leader, Zillow, Foreclosure/Property Radar, RealtyTrac, Red-X, Trulia; Calendar: "iCalendar (.ics)"). realtyjuggler.com/Import also names Pipedrive, Freshsales and MondayCRM formats; they are NOT in the live list → Valet Import.
4. Duplicates (same name): "Not Imported" (keep existing), "Replace Existing Records" (file wins), "Allowed" (add duplicates; merge later).
5. "Add a New Category": always tag the batch (e.g. "TP", "MLS") so it can be found or undone.
6. Choose file > "Import". Result shows in bold red (imported / not imported counts).
7. After "Allowed": Merge duplicates (cleanup.md), with the user's OK.
Watch out: confirm with the user before importing. Anything unusual, or unsure → Valet Import (staff import any CSV/Excel file). Limit: 5,000 Contacts and 5,000 Prospects (per team member in an office) [WEB: Import].
- Generic spreadsheet: Spreadsheet (CSV) files (below).
- Getting the file [WEB: Import]: per-source steps: Import pages by source (below). Save downloads, don't Open them (opening can alter the file); Safari: turn off "Open Safe Files After Downloading" (Top Producer files exported through Safari on a Mac can be corrupt). Many CRMs email a download link instead (KW Command can take an hour).
- Another RealtyJuggler account (copy data across): Export here, sign in to the other account, Import there [WEB: Import].

## Spreadsheet (CSV) files [WEB: FileFormat, WEB: Import]
How it works: save as CSV (Excel: Save As > CSV (Comma delimited)); Outlook CSV format, Outlook-style headings (list: realtyjuggler.com/FileFormat). Column order doesn't matter and most columns can be left out; "Name" is split into first/last; "Categories" (and "Categories 1"–"4") tag records; "EmailOptOut" = Y skips the main email. Prospects: "Property Street/City…" vs "Mailing Street…", "ProspectIsBuyer"/"ProspectIsSeller"/"ProspectIsRenter", "Prospect Source". Exact headings: create one sample record, export it, copy its headings.

## Valet Import [V01b, FAQ, LIVE, WEB: Import]
How it works: RealtyJuggler staff import an unusual file (MLS export, Excel) for the user and email when done.
Steps: Main > Settings > Valet Import > "Where Did the Data Come From" [LIVE] (or "Other" + name) > database > duplicates option > "Import Frequency": "This is a ONE Time Import" or "I need to import data like this regularly" (staff then add a custom Format item to the Import screen for future self-service) > "Add a New Category" > choose file > note describing any problem > "Import".
Later: the custom format appears at the bottom of the Import screen's Format list. Re-importing the same file imports 0 (all already there).
- Keep another CRM's groups as categories [WEB: Import]: export one file per group, then tag each file with its group name ("Add a New Category", or name it in the Valet note). KVCore/BoldTrail and other unlisted sources: "Where Did the Data Come From" = "Other" + the name [LIVE].
- Good for [FAQ]: any CSV/Excel file, Google Sheets (download as .csv first), MLS or tax-record exports (or create listings from contacts via Transfer), other CRMs' exports, ZipForms/SkySlope contact exports. Both Import and Valet Import can tag the whole batch with a category.
- Probate leads [FAQ]: one Valet request builds a reusable importer with a fixed mapping: Prospect named for the executor (their mailing address); the deceased's property → Property Address; deceased's name, next of kin, date of death → Notes. Attorneys, banks and other heirs are added by hand as Parties if they will get letters; 4 custom fields carry extra merge data.
- Per-CRM export instructions: Import pages by source (below), or faq-index.md (Import from another CRM).

## Import from iCloud, Mac, business cards [V56, FAQ]
Steps (user does the iCloud part):
- Contacts: iCloud.com > Contacts > All Contacts > gear > Select All > gear > Export vCard. Then Import: Contacts, Format "vCard (.vcf)".
- Calendar: iCloud.com > Calendar > share the calendar publicly > copy the link > change "webcal" to "http" at the start > open it to download an .ics file. Then Import: "Calendar", Format "iCalendar (.ics)".
- Mac Contacts app, Yahoo and others: Import pages by source (below).
- Business cards [FAQ]: scan with a phone app (Covve tested) into the phone's contacts, then Google Sync brings them in (tasks-calendar.md). Scanned documents: a phone scanner app to PDF, then attach to a deal (records.md, Attach files).

## Move records between Contacts and Prospects [V53]
Steps: Main > Settings > Export > Contacts (or Prospects) > Format "Comma Separated Values" > the category holding those records > Export. Then Settings > Import into the other database with Format "Comma Separated Values". Check the import, then delete the originals (with the user's OK).
Watch out: one person who becomes a client → use the Transfer tab instead (deals.md).

## Export data [V10, V53, V65, FAQ, WEB: FileFormat, M:Manual p.77]
Steps:
1. Main > Settings > Export.
2. "Data to Export": Contacts, Prospects, Calendar, Income, Expenses, Listings, Buyers, Closings, Rentals, Homes, Lockboxes, Mail Forms, Task Plans, SMS Threads, Education.
3. Format (e.g. "Comma Separated Values" opens in Excel and re-imports into RealtyJuggler); optional category.
4. Income/Expenses: pick Year and quarter (Full Year or Q1–Q4); optional "Category to Export".
5. "Export"; wait for the download.
- Mailing lists for a mail house or email vendor: print-mail.md, Export mailing list.
- Opt-out list: Main > Mail > Email Opt-Out > "Download Opt-Out List".
- To another CRM [WEB: FileFormat]: best Google Sync (if that CRM syncs with Google), else Outlook CSV (Contacts and Prospects), else vCard (Contacts and Prospects). Calendar: iCalendar keeps repeating appointments; Outlook CSV turns each into a single appointment [M:Manual p.77].
- Contacts also export as vCard (and import as vCard via Import); Income/Expenses also in a QuickBooks-compatible format [RPT] (pick it in Format). One contact: "Download vCard" at the bottom of the record.
- Spouse names: in the Outlook CSV format (column CJ) [FAQ]; Google Sync carries them too.
- Exports of Listings, Closings and Buyers include a "ServiceReportURL" column: live read-only links to enabled Service Reports (deals.md, Deal web link); an AI can be given that file for read-only deal access [FAQ].

## Import pages by source [WEB: Import]
How it works: realtyjuggler.com/Import has export steps for ~80 sources. Don't store them: when the user names a source, fetch https://www.realtyjuggler.com/Import and read only the section whose div id is <Id>, then answer from it (Guide; the export happens in the other system). Link for the user: https://www.realtyjuggler.com/Import#<Id>. Column names: https://www.realtyjuggler.com/FileFormat. Source not listed → "OtherFormats" (Valet Import). The FAQ answer for the same source: faq-index.md, Import from another CRM.
Ids (name in brackets when unclear): GMail, TP8i, TP7i, TP6 (Top Producer 6/6i), Moxiworks, PCOutlook2013, PCOutlook2010, PCOutlook (2007 and earlier), MacOutlook, OutlookWebAccess, OutlookExpress, HotMail (Outlook.com, Live, MSN), Booj, Boomtown, iCloudContacts, iCloudCalendar, Maximizer, FileMaker, Yahoo, AppleAddressBook, MoreSolds, LandVoice, ByOwnerDaily, RealtyTrac, TheRedX, Trulia, ForeclosureRadar, WindowsContacts, WiseAgent, Solve360, SharperAgent, iXACTContact, BombBomb, QuickBooks, xi (Advantage XI), MarketLeader, TimeWarnerWebMail, PlanPlus (Franklin Covey), ZipForm (into RealtyJuggler), ZipForm2 (RealtyJuggler to ZipForm), eEdge (myKW), KWCommand, KVCore (BoldTrail), GoDaddy, GoldMine, MRT (My Red Tools), LeadStreet (RE/MAX), ReferralMaker (Buffini), Matrix (MRIS), Cole, Comcast (Xfinity), Vulcan7, Zillow, BoldLeads, Brivity, Lofty (Chime), Listings2Leads, HomeValueLeads, AOL, realvolve, PipeDrive, Nutshell, LionDesk, Insightly, FollowUpBoss, HubSpot, SalesForce, Freshsales, Zoho, MondayCRM, PropertyBaseCRM (Lone Wolf), RethinkCRM, CINC, GoogleSheets, MyPlusLeads, ACT, ACTPremium, AgentOffice, OtherFormats.
Watch out: where a page's Format differs from the live Import screen, trust the screen (e.g. no Pipedrive/Freshsales/MondayCRM format; use Valet Import). Valet's button is "Import" (pages say "Upload") [LIVE].
