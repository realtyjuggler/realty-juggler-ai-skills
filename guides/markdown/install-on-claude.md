<img src="../images/claude-logo.svg" alt="Claude" align="right" width="140" class="tool-logo">

# Installing the RealtyJuggler skill in Claude

*A short guide for RealtyJuggler users. Covers every Claude plan, from Free to Enterprise. Checked against Claude's help pages, 16 December 2026; installing by hand tested on the free plan, 18 December 2026.*

Do this once, on a computer, in Google Chrome. It takes about five minutes. There are two parts:

- **Plugin installation for Chrome** (optional, paid plan): lets Claude click and type in RealtyJuggler for you.
- **Skills file installation**: teaches Claude how RealtyJuggler works. This is the part everyone needs.

## Before you start: create a Claude account
1. Go to [claude.ai](https://claude.ai).
2. Sign up with your email address or your Google account. The free plan is enough for the skills file.

## Plugin installation for Chrome (optional, paid plan)
The Claude in Chrome extension lets Claude click and type in RealtyJuggler while you watch. It needs a paid Claude plan (Pro or higher): on the free plan it shows "Claude in Chrome requires a paid plan". It works in Google Chrome only, not on a phone. Install the skills file too (next section): the extension uses it to know RealtyJuggler's buttons and menus.

1. Upgrade your Claude account to Pro: click your name at the bottom left and choose the upgrade option.
2. In Chrome, open the [Claude page in the Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) and click "Add to Chrome".
3. Sign in with the same Claude account when asked.
4. Click the puzzle piece icon at the top right of Chrome, then the pin next to Claude, so its icon stays in view.
5. Allow the permissions it asks for. They let Claude click and type in your browser.
6. Sign in to RealtyJuggler in Chrome, open Claude from its icon, and ask it to do a task, for example: "Add a contact named Jane Test in RealtyJuggler."

With the skill, Claude asks you first before it deletes, imports, sends email or changes many records. Paying and passwords stay with you: Claude gives you the steps instead.

## Skills file installation
There are three ways, from easiest to hardest. Pick the first one that fits you. Dropping the file into a chat and asking Claude to install it does not work: use one of these ways.

| Way | Plans | New versions |
|---|---|---|
| 1. Claude directory (coming soon) | All plans, Free included | Arrive by themselves |
| 1b. Add our marketplace | All plans, Free included | Arrive by themselves |
| 2. Upload it yourself | All plans, Free included | You upload each new version |
| 3. Company-wide | Team and Enterprise (an Owner does it) | Arrive by themselves with "Sync from GitHub"; otherwise the Owner uploads each one |

RealtyJuggler isn't in the Claude directory yet, so for now start with way 1b. If your office has a Claude Team or Enterprise account, ask the person who runs it about way 3.

### First: turn on the setting skills need
1. In Claude, click your name at the bottom left, then "Settings", then "Capabilities".
2. Turn on "Code execution and file creation". (On some accounts it's called "Create and edit files".)

On a Team or Enterprise account, the Owner controls this setting. If you can't turn it on, ask them.

### Way 1 (easiest): add it from the Claude directory (coming soon)
RealtyJuggler isn't listed in the directory yet: use way 1b until it is. Once it's listed, to add it from Claude's plugin directory:

1. In Claude's left menu, click "Customize", then "Plugins", then "Discover".
2. Search for RealtyJuggler, click it, then click "Add".

That's all. When we publish a new version, Claude gets it for you: nothing to download.

### Way 1b: add the RealtyJuggler marketplace
A marketplace is a list of plugins that Claude keeps up to date from where it's published. Ours is on GitHub.

1. In Claude's left menu, click "Customize", then "Plugins".
2. Click "Add", then "Add marketplace", and type `realtyjuggler/realty-juggler-ai-skills`.
3. Pick RealtyJuggler from the list, then click "Add".
4. If you see "Sync automatically", turn it on.

New versions then arrive by themselves, as with way 1. We haven't tested this way in the claude.ai app yet.

### Way 2: upload the file yourself
1. Click this link: [realtyjuggler.skill](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler.skill). The file goes to your Downloads folder. Leave it as it is: don't double-click or open it.
2. In Claude's left menu, click "Customize", then "Skills".
3. Click "Add", then "Upload skill". (If you don't see "Upload skill", click "Upload plugin" instead.)
4. Choose `realtyjuggler.skill` from your Downloads folder.
5. Check that realtyjuggler is turned on: click "Turn on" or "Enable" if you see it.

### Way 3 (hardest): your company adds it for everyone (Team and Enterprise)
This is for the Owner of a Claude Team or Enterprise account. Everyone else: ask your Owner, then skip to "Try it".

1. Download `realtyjuggler.skill` as in way 2, step 1.
2. Go to "Organization settings", then "Plugins & skills", click "Add", then "Upload a skill", and choose the file. Or, so new versions arrive by themselves: click "Add", then "Sync from GitHub" (or "Add marketplace") and enter `realtyjuggler/realty-juggler-ai-skills`.
3. Choose who gets it under "Default access". "Installed by default" puts it in everyone's Claude; members can still switch it off. "Required" means they can't.

The skill then shows up in each member's "Customize", then "Skills" list. Make sure "Cloud code execution and file creation" and skills are allowed on the "Policy" tab of the same page. For members to upload their own skills (way 2), also allow "User-created skills" there.

## Try it
Start a new chat and ask a RealtyJuggler question, for example: "How do I import my contacts from a spreadsheet into RealtyJuggler?" Claude opens the skill by itself when you mention RealtyJuggler. You can also type `/` in the message box and pick realtyjuggler. If an answer sounds general, add "use the realtyjuggler skill" to your question.

Without the Chrome plugin, Claude explains RealtyJuggler and gives you steps to follow, but can't click in RealtyJuggler for you.

## Updating later
Does the skill update itself? Only if you added it from the directory or our marketplace (way 1 or 1b), or your Owner set up "Sync from GitHub". A file you uploaded (way 2 or 3) stays the version you uploaded: it can't fetch new versions from the internet by itself. New versions are listed on the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest). The Chrome plugin updates itself through Chrome.

- **Way 1 or 1b:** nothing to do. (Way 1b: if new versions don't show up, open the marketplace and click "Check for updates".)
- **Way 2:** go to "Customize", then "Skills". Click realtyjuggler, click "...", then "Delete". Then download the file again (the link always gives the newest version) and upload it as in way 2.
- **Way 3:** with "Sync from GitHub", nothing to do. Otherwise the Owner uploads the new file in "Organization settings", then "Plugins & skills". Members don't need to do anything.

To see which version you have, ask Claude: "Which version of the realtyjuggler skill do I have, and is there a newer one?"
