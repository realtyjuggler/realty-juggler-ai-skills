# RealtyJuggler: Tasks, Calendar & Sync

## Tasks vs appointments [V47, V44, FAQ]
How it works: Tasks = flexible to-dos with a due date (stay red if missed). Appointments = fixed date and time (often a place) on the Calendar; they can't be marked done. Tasks have no time and stay until checked [FAQ]. A call promised for "Friday 10 AM" is an appointment; a regular check-in is a Touch task (followup.md).

## All Tasks [V19, V44, LIVE]
How it works: one list of every task on every record. The All Tasks icon turns red when items need attention.
Steps:
- Main > All Tasks. Tabs: Today, 7 Days, 30 Days, 90 Days, All.
- Show Category (upper-right): Touch, B-Day, Anniversary, "B-Day OR Anniversary", AutoTask, your own task categories (e.g. "Postcard #1", a team member's name), "GlobalTask", or ALL. One task plan's tasks: Show Category = the plan's name (applied plan tasks get it as their category) [LIVE]. Sort by clicking a column title.
- Toggles (top): Completed Tasks, Tasks with No Due Date, AutoTasks: Hide/Show.
- Checkbox = mark done. Click the row = open the record that owns the task. "Edit" link = edit the task itself.
- "New Global Task" = task not tied to a record.
- Print (left menu) for a paper list.

## New task / reminder [LIVE]
Steps:
1. Open the record > Tasks tab > "New Task" (or All Tasks > "New Global Task").
2. Description (e.g. "Call Sally") and due date.
3. Optional: Categories (e.g. a team member's first name to assign it; preset these names in Main > Settings > Preferences > Tasks [WEB: Sharing]), "Repeat:" + "every:" interval, "Stop Repeating:" (Never / On Date / Times), "Repeat New Due Date Calculated from:" (Old Due Date / Old Date Completed), "Email Alarm:" [LIVE]. On a record's task: the "Add Nothing" drop-down adds phone, email or mailing address (Task plans, step 2).
4. Leave "Done:"/"Date Completed:" blank. Done (or "Return" when opened from All Tasks).
Watch out [LIVE]: a global task gets category "GlobalTask". Type the description with real keystrokes; a value set by script may not save ("All tasks must have a description").

## Task plans [V19, LIVE, USER, FAQ]
How it works: a Task Plan Group = a named bundle of tasks with due-day offsets, applied to a record in one step. Works on Contacts, Prospects, Buyers, Listings, Closings.
Steps (build):
1. Main > Settings > Task Plans > "New Task".
2. "Task Plan Group:" = plan name (identical on every task in the plan), "Task Description:", due days, After/Before + date base ("Start Date" = day the plan is applied; or Acceptance Date, Close Date, Lease Start Date, Contact Special Date 1, Last Contact Date …), optional "Categories:".
   Contact info (usual for call, email and mail tasks [USER]): set the "Add Nothing" drop-down to "Add Phone Number(s) from", "Add Email Address(es) from" or "Add Mailing Address from", then pick whose (Client/Prospect, Buyer, Seller, Buyer Agent, Listing Agent, Tenant, lender/title/inspector roles …) "to Task Description" [LIVE]. Marking such a task done updates Last Contact unless turned off (settings.md, Touch tab).
3. Done. Next task: open it > "Duplicate Task" (works only after Done) > change description and days > Done. Number task names ("01 …") to order same-day tasks. Copy a whole plan: "Duplicate a Task Plan:" drop-down under the list [LIVE].
Steps (apply): record > Tasks tab > "Apply Task Plan" > "Start Date:" (today) > "Use:" plan > "Apply Task Plan" > "Do you want to generate N Tasks?" OK. Each task gets the plan name as its category [LIVE].
Watch out: due dates tied to anchor dates (e.g. Close Date, Acceptance Date) move when those dates change [RPT]. Editing a plan doesn't change records it was already applied to; delete old tasks and reapply. Late plan: red "behind schedule" link on the Tasks tab shifts open tasks forward. No list's "-- Do Multiple --" menu applies a task plan [LIVE]; apply per record with "Next >".
Steps (rename or delete a plan): Main > Settings > Task Plans > pick the plan in Show (upper-right) > "multiple rows" > Do Multiple > "Change Task Plan Group name <plan> to..." [LIVE]; to delete: header checkbox > "Delete Selected Records" (confirm) [FAQ], and remove it from any Settings > Defaults record's Tasks tab. Tasks already applied to records stay.

## Default task plan (auto-apply to new records) [V19, LIVE]
Steps: Main > Settings > Defaults > record type (Prospect, Buyer, Listing, Buyer Closing, Seller Closing, Rental, Home; no Contacts) > Tasks tab > "Apply Task Plan" > choose the plan. Every new record of that type (New button or Transfer tab) starts with those tasks [LIVE]. Leave with "Done" (the Defaults breadcrumb has no "Main"); NEVER click "Delete Default Record".
Watch out: Defaults also hold standard contingencies, parties and promotions (deals.md, Deal defaults).

## Postcard sequence [V19, V17]
How it works: a task plan (or drip tasks) with one task per postcard; each task shows the mailing address.
Steps:
1. Build a task plan: one task per postcard, same Task Plan Group, "Add Mailing Address from" Client/Prospect, Category per card (e.g. "Postcard #1"). Example weekly ×3: days 0, 7, 14 (or 7, 14, 21 — ask whether the first card goes immediately).
2. Apply it to each record (see Task plans).
3. Each week: All Tasks > Show Category "Postcard #1" (or 7 Days tab) > "Add Label to Queue" under each address.
4. Print the queue on postcard paper (print-mail.md, Labels & envelopes; Paper "Sheet of 4 Postcards" / "Sheet of 2 Postcards").
5. Check off the tasks once mailed.
Watch out: to mix postcards with emails/letters, use a custom drip with drip tasks instead (mail-setup.md).

## AutoTasks: basics & settings [V38, V39, LIVE]
How it works: tasks RealtyJuggler generates from record data (deal steps, touches, birthdays). They can't be deleted. Checking one fills its linked field (e.g. Sign Up date). No checkbox = click the text to open the tab that needs a value; the task updates when the field is filled. Deal walkthroughs: deals.md, Listing AutoTasks / Closing AutoTasks.
Steps:
- Turn AutoTask families on/off (Include / Skip), hide AutoTasks or completed tasks, and route each AutoTask type to a team member: Main > Settings > Preferences > Tasks (settings.md, Tasks tab).
- Reminder when a library drip ends: same screen > "Task completion reminder for library drip sequences:".
- Touch tasks stop when "Contact every" is cleared or set to "Stop Contacting".
- Prospects get no deal AutoTasks [LIVE]: only Touch tasks and, for Email Feed leads, the CallNow call task (followup.md, Work new leads). Seller-side closing and rental sequences: deals.md.

## Calendar [V47, LIVE, M:Sync p.7–8]
Steps:
- Main > Calendar: Today, Day, Week, Month, Year tabs. Dark-blue dot = all-day; gray dot = timed appointment.
- "New Appointment": Description, Location, Repeat (None / daily / weekly / monthly / yearly; can end on a date or after N times [RPT]), "Alarm" (email, or text if texting is set up, N minutes before), Categories (team member's first name; "Red" etc. color-codes), notes, private checkbox (hidden from people the database is shared with). Done.
- Team members as Google guests: tick "Categories to Guests:" on Settings > Google Sync [LIVE], then put the member's email address in the appointment's Categories; Google Sync adds them as attendees [M:Sync p.8].
- Google event colors arrive as categories of the same name (blue, green, purple, red, yellow, orange, turquoise, gray, boldblue, boldgreen, boldred), e.g. one color per team member or per appointment type [M:Sync p.7].
- Other calendar apps, read-only: Main > Settings > iCalendar > "Activate iCalendar:" gives a subscription feed; the screen itself recommends Google Sync instead [LIVE, M:Manual p.78].
- Show Category filters the calendar (e.g. one team member).

## Appointments on a record [V06, V47, V44]
Steps:
1. Record > Appointments tab > description, date, time.
2. Yellow box asks to add it to the Calendar → OK. A blue double-arrow links to it.
3. Double-arrow > set "Alarm" (e.g. 15 min) or details > "Return".
- A date field with a blue drop-down arrow (listing expiry, close date, birthday…) > "Add to Calendar".
Watch out: once on the calendar, the record's date is locked. To change it: double-arrow > edit the appointment > Return > blue arrow > "Refresh Appointment". An appointment's "Backlinks" tab shows the record that created it.

## Alarms & notifications [WEB: Phone, Mobile, RPT, FAQ, M:Twilio p.15]
How it works: RealtyJuggler sends email and text (SMS) notifications for appointments, tasks, deadlines, birthdays, new leads, showings and showing feedback. Text alerts need texting (Twilio) set up (email.md, Text messages). Assistants and partners can be notified too when the database is shared.
Steps: per appointment or task: the "Alarm" / "Email Alarm" fields. AutoTasks have no alarms; for a dated reminder use an appointment (e.g. a birthday: blue arrow > "Add to Calendar" > Alarm) [FAQ]. Drip tasks: "Alarm" (mail-setup.md, Drip tasks). Account-wide: Main > Settings > Phone > "SMS Alarms" [LIVE] (needs Twilio set up first): ON/OFF per row, columns "EMail to" and "SMS to"; rows "System Status Alarms:", "Appointment Alarms:", "Tasks Alarms:", "eMailFeed / Contact Me:", "Records Transferred to You:", "Incoming Voice:", "Incoming SMS:". "Incoming Voice:" texts a voicemail transcript and emails the audio as an .mp3; "eMailFeed / Contact Me:" = new Prospects from website forms or IDX [M:Twilio p.15]. Default appointment alarm: settings.md, Calendar tab.

## Google Sync (contacts & calendar) [V40, WEB: Mobile, FAQ, LIVE, M:Sync p.7]
How it works: keeps RealtyJuggler Contacts and Calendar in step with ONE Google account, and through it with phones (Android, iPhone, iPad, Apple Contacts/Calendar). Synced: categories, notes, phones, emails, addresses, birthdays, anniversaries, hobbies, custom fields. Prospects don't sync. Outlook sync was discontinued (the 2021 videos still mention it). iCloud contacts: import-export.md, Import from iCloud, or call support, (970) 672-3467. Synced contacts also work with Siri, CarPlay, Android Auto, Google/Apple Maps [WEB: Mobile].
Steps (Guide the Google sign-in part):
1. Main > Settings > Google Sync.
2. Gmail address (needn't match the RealtyJuggler login); G-Suite/Google Apps: pick it in the drop-down and enter the custom address.
3. Contacts and Calendar: "Two-Way Sync". NEVER one-way: it first deletes everything at the destination.
4. "Phone Notes": "Make Custom Label" (keeps notes like "(Jennifer)" as phone labels).
5. User signs in to the right Google account in the browser > "Start Sync" > "Log Into Google" > "Accept" > "Start Sync" > pick the calendar > "Start Sync".
6. More than 20 changes asks for approval; review them with the user.
- "Auto Save To Google:" [LIVE]: RealtyJuggler edits go out immediately (needs Two-Way and one normal "Start Sync" first) [M:Sync p.7].
- Categories become Google contact groups (labels), so Gmail can address a whole category by typing the group name in To/BCC [M:Mail p.26]; bulk email from RealtyJuggler is still better for deliverability (email.md, Bulk email).
- Phone-side changes wait: "Google Sync Requires your attention - Click Here" on Contacts/Calendar starts the sync.
- Device-specific phone instructions: "Synchronization Instructions" link at the bottom of the Google Sync screen.
- Other apps that sync with Google meet RealtyJuggler there: ShowingTime ("Calendar Sync" to Google), KW Command, ZipForms, SkySlope [FAQ].
Errors: Google Sync errors (below).

## Google Sync errors [FAQ, M:Sync p.9]
Steps (Guide; the Google part is done by the user on a computer):
- "Total Google Contacts (Including Deleted Contacts) is XX, which is too many" → empty the Google Contacts trash.
- "Token has been revoked" → sign out of Gmail, sign back in with the account to sync; Google Sync > "Start Sync" > "Log Out of Google" > "Start Sync" again and grant access to that account.
- "Storage quota exceeded" → one Google contact has too many notes (~20k characters); trim them.
- Error on one contact or appointment → look for odd characters in its Notes (pasted email/HTML) and replace with plain text [M:Sync p.9].
- Asked to log in to Google every time → user opens myaccount.google.com/connections > RealtyJuggler > "Remove all access", then sets up Google Sync again [M:Sync p.9].
- Appointments off by some hours → set the time zone in Google Calendar settings AND on the calendar itself (computer, not phone); test with a new appointment on each side; add a note to an old wrong appointment to rebuild it.

## Phone, tablet & computer setup [V56, V58, FAQ, M:Sync p.10–18]
Steps (Guide; done on the device):
- There is no app-store app; RealtyJuggler is a web app (fully featured on iPad).
- App icon: sign in from the phone browser. iPhone/iPad (Safari): share icon > "Add to Home Screen" > "Add". Android: three-dot menu > "Add to Homescreen". Best on screens ≥6 inches.
- Contacts and calendar on the phone: set up Google Sync first, then add that Google account to the device (iPhone: Settings > Mail > Accounts > Add Account > Google; turn on Contacts and Calendar). Android usually has it already.
- iPhone: make Google the default contacts account and default calendar; in Contacts > Groups and Calendar > Calendars, show only Google (iCloud doesn't sync; mixing looks like duplicates).
- Test: add a contact/appointment on the phone > RealtyJuggler Google Sync > "Start Sync".
- Computer: a desktop shortcut to the app (Sync manual p.16). Chromebook: use Google Sync and set file formats to .pdf (Letterhead Printed and Labels tabs, Preferences > Calculator) [FAQ].
- Moving iCloud data in: import-export.md, Import from iCloud.
- Offline: the phone's Google copy of contacts and calendar works without signal and syncs back later [WEB: Import]. Tasks do NOT sync to phones; use the phone or tablet browser [M:Sync p.18].
- iCloud: RealtyJuggler syncs with Google only; to see Google contacts in iCloud itself, a third-party app ("Contacts Sync: Google & More") can bridge them (Guide) [M:Sync p.10–11]. Some Android phones don't display the Spouse field even though it syncs [M:Sync p.10].
