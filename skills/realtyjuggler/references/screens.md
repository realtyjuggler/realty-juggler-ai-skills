# RealtyJuggler: Screens, Lists & Browser Work

## Screen layout [LIVE]
- Main = icon grid: Search All, Contacts, Calendar, All Tasks, Prospects, Buyers, Listings, Closings, Rentals, All Files, Homes, Lockboxes, Income, Expenses, Flyers, Goals, Mail, SMS Texting, Settings, Refer RJ, Contact Us, Tutorials, Buy Now.
- Left menu is contextual: none on Main; on section screens it lists the sections (plus "CMAs" and "Print" at top); inside Settings, Preferences or Mail it lists that area's sub-items instead. Breadcrumb (upper-left, e.g. Main:Contacts:General) jumps back; use "Main" in it to reach other sections.
- "Main > X" = click X on Main or in the left menu. Wait ~1 second after the page loads before clicking; an early click is ignored.
- In a record: tabs on the left. "< Previous" / "Next >" under the breadcrumb move between records in the current filter. "Done" = save, back to list. Leaving a screen can save it (a saving message appears).
- Blue text is clickable. A blue drop-down arrow beside a date offers "Add to Calendar"; a blue double-arrow jumps to the linked record; "Return" comes back.
- Prompts are yellow in-page boxes with OK/Cancel, not browser dialogs. If the browser's "prevent this page from creating additional dialogs" box was ticked, RealtyJuggler says it is unable to display Alerts: close the browser completely and sign in again [FAQ].
- Import/Export/Merge links sit at the bottom of list screens.

## Lists: filter, sort, pages, print
- Show / Show Category / Show Status drop-down (upper-right) filters the list; counts are in parentheses. Records that seem missing almost always mean a filter is set; switch Show to "All" [FAQ].
- Filter drop-down + Search button (upper-left). "Search by Name:" finds a person (records.md, Find a person).
- Click a column title to sort; click again to reverse.
- 500 rows per page (Main > Settings > Preferences > General). More → "Page:" drop-down (upper-left; has "All"); repeat each step per page. "Remember Scroll Position for Lists:" keeps your place after "Done" (settings.md).
- List columns are fixed (not configurable); use Categories / Extra Status for extra labels (e.g. CashBuyer) [FAQ].
- Print = top of the left menu: prints what the screen shows (e.g. a contact list); print or save as PDF. Blocked pop-up → icon in the address bar.

## Select multiple records [V03, LIVE]
1. Click "multiple rows" (in "Select multiple rows", under the Search box). A yellow help box may appear → OK.
2. Check rows. Header checkbox = whole page (up to 500). Shift-click = range.
3. Pick an action from "-- Do Multiple --". The menu GROWS when one category (or plan/drip group) is picked in Show: extra items "Change Category name <name> to..." and "Remove Category <name> from ALL Records" (no rows need checking) appear, so item numbers shift [LIVE]. ALWAYS find the item by its text, then read the text at that index before setting selectedIndex.
   Contacts (Show = All): "Delete Selected Records" (confirm first), "Add Category to Selected Records >>" (keeps existing categories), "Remove Category from Selected Records >>", "Merge 2 Contact Records", "Add a Note to Selected Records", "Set Last Contact Date to Today", "Set Category for Selected Records >>" (replaces all categories; confirm first), then "Delete ALL Records in Contact Database": NEVER select; it sits right below Set Category.
   Other lists [LIVE] (item 0 is "-- Do Multiple --"; the last item is always "Delete ALL Records in … Database": NEVER select):
   - Prospects: as Contacts, with "Merge 2 Prospect Records".
   - Buyers, Listings: "Delete Selected Records", "Add a Note to Selected Records", "Set Last Contact Date to Today".
   - Closings, Rentals, Lockboxes: "Delete Selected Records" only.
   - Homes, Expenses, Calendar: Delete, "Add Category to Selected Records >>", "Remove Category …", "Set Category …".
   - All Tasks: "Delete Selected Tasks". Settings > Undelete: "Undelete Selected Records".
   - Settings > Task Plans: Delete, "Remove Task Plan Group from Selected Records >>", "Set Task Plan Group for Selected Records >>"; with a plan picked in Show also "Change Task Plan Group name <plan> to..." and "Remove Task Plan Group <plan> from ALL Records".
   - Mail > View ALL Mail: "Change Status of Selected Mails to Pending" (this SENDS email; confirm), "… to Printed", "Delete Selected Mails" (no Delete ALL).
   - Mail > Mail Forms: Delete, "Remove Drip Group from Selected Records >>", "Set Drip Group for Selected Records >>"; with a drip group picked in "Show Drip Group:" also a "Change Drip Group Name" item [FAQ].
   - Income has no "multiple rows". No list can apply a task plan or drip to many records; do it per record with "Next >".
4. Before running the action, confirm which rows are checked (read the text of each checked row with JavaScript).
5. After the action the list reloads with selection turned off. Click "multiple rows" again for the next action.

## Settings map (Main > Settings) [LIVE]
Icons: Preferences, Mail Forms, Account, Valet Import, Import, Export, Phone, Sharing, Google Sync, eMail Feed, Contact Me, Defaults, Task Plans, Undelete, Log, iCalendar.
- Preferences (one form; tabs General, Mail, Calendar, Contacts, Prospects, Listings, Tasks, Homes, Touch, Rentals, Commission, Expenses, Calculator, Buyer Net, Seller Net; "Done" saves) → settings.md
- Defaults → tasks-calendar.md, deals.md. Task Plans → tasks-calendar.md. Mail Forms → mail-setup.md
- Import, Valet Import, Export → import-export.md. Undelete, Log → records.md. iCalendar → tasks-calendar.md, Calendar
- eMail Feed, Contact Me → followup.md. Phone ("Phone Settings", "SMS Alarms", "CallCapture") → followup.md, email.md, tasks-calendar.md. Google Sync → tasks-calendar.md. Sharing → team-account.md
- Account link (upper-right): address, country, password, expiry date, purchase → team-account.md

## Working in the browser (Do mode) [LIVE]
- Pages use frames, so the page may read as empty. Read and act inside frames with JavaScript: window.frames[0] = header (select [0] "Accessing:", select [1] Show/Show Category, "Page:", breadcrumb links); frames[1] = button bar ("New …", "Done", "Delete …", "Apply Task Plan"); frames[2] = left menu or record tabs; frames[3] = content (Main icons, lists, record fields).
- Icons, menu items and tabs are elements with click handlers, not links: find the element in the right frame whose innerText equals the label and call .click(). find and read_page return nothing inside frames. Open drop-down menus do not appear in screenshots.
- To pick a menu item: list each select's option text (reading option values may be blocked), set selectedIndex, then dispatch a 'change' event. Select positions differ per screen (e.g. Contacts: [0] filter, [1] Do Multiple; Expenses: [3]); find a select by its option text, not by position.
- To read a list: in window.frames[3], take every tr with 4+ cells and join the cell text.
- Typing: setting .value by script saves name fields but not every field (task Description, Categories box); type with real keystrokes. Categories are picked from the blue "Categories:" menu. Dates are "No Date"/date links that open a "Pick Date" box. Keep each script under ~40 s (long loops time out).
- The Chrome tool may block output that looks like emails, URLs or cookies: strip text to letters, digits and simple punctuation and print short pieces.
- Settings > Defaults has no "Main" in its breadcrumb; leave with "Done" (no changes = nothing saved) or reload the app URL.
- Wait for each download to finish before continuing.
