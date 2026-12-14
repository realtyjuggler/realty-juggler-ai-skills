# Installing the RealtyJuggler skill in Claude

*A short guide for RealtyJuggler users. Covers every Claude plan, from Free to Enterprise. Checked against Claude's help pages, December 2026.*

Do this once, on a computer, in Google Chrome. It takes about five minutes. After that the skill is there in every chat.

## Which way is right for you?

| Way | Plans | New versions |
|---|---|---|
| A. Claude directory (soon) | All plans, Free included | Arrive by themselves |
| B. Upload it yourself | All plans, Free included | You upload each new version |
| C. Company-wide | Team and Enterprise (an Owner does it) | The Owner uploads each new version |

Use way A once RealtyJuggler shows up in the directory. Until then, use way B. If your office has a Claude Team or Enterprise account, ask the person who runs it about way C.

## 1. Create a Claude account
1. Go to [claude.ai](https://claude.ai).
2. Sign up with your email address or your Google account. The free plan is enough.

## 2. Turn on the setting skills need
1. In Claude, click your name at the bottom left, then "Settings", then "Capabilities".
2. Turn on "Code execution and file creation". (On some accounts it's called "Create and edit files".)

On a Team or Enterprise account, the Owner controls this setting. If you can't turn it on, ask them.

## 3, way A: Add it from the Claude directory (coming soon)
RealtyJuggler has asked to be listed in Claude's plugin directory. Once it's there:

1. In Claude's left menu, click "Customize", then "Plugins", then "Discover".
2. Search for RealtyJuggler, click it, then click "Add".

That's all. When we publish a new version, Claude gets it for you: nothing to download.

## 3, way B: Upload the file yourself
1. Click this link: [realtyjuggler-skill.zip](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-skill.zip). The file goes to your Downloads folder. Leave it as it is: don't double-click or unzip it.
2. In Claude's left menu, click "Plugins", then "Add", then "Upload plugin".
3. Choose `realtyjuggler-skill.zip` from your Downloads folder.
4. Go to "Customize", then "Skills", and check that the switch next to realtyjuggler is on.

If you don't see "Plugins" in the left menu: go to "Customize", then "Skills", click "+", then "+ Create skill", then "Upload a skill", and choose the same file.

## 3, way C: Your company adds it for everyone (Team and Enterprise)
This is for the Owner of a Claude Team or Enterprise account. Everyone else: ask your Owner, then skip to step 4.

1. Download `realtyjuggler-skill.zip` as in way B, step 1.
2. Go to "Organization settings", then "Plugins & skills", and upload the file there.
3. Choose who gets it. "Installed by default" puts it in everyone's Claude; members can still switch it off. "Required" means they can't.

The skill then shows up in each member's "Customize", then "Skills" list. Make sure "Cloud code execution and file creation" and "Skills" are allowed on the "Policy" tab of the same page.

## 4. Try it
Start a new chat and ask a RealtyJuggler question, for example: "How do I import my contacts from a spreadsheet into RealtyJuggler?" Claude opens the skill by itself when you mention RealtyJuggler. If an answer sounds general, add "use the realtyjuggler skill" to your question.

On its own, Claude explains RealtyJuggler and gives you steps to follow. It can't click in RealtyJuggler for you; for that, see the optional part below.

## Optional (paid plan): let Claude work in RealtyJuggler for you
The Claude in Chrome extension lets Claude click and type in RealtyJuggler while you watch. It needs a paid Claude plan (Pro or higher) and works in Google Chrome only, not on a phone.

1. Upgrade your Claude account to Pro: click your name at the bottom left and choose the upgrade option.
2. In Chrome, open the [Claude page in the Chrome Web Store](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) and click "Add to Chrome".
3. Sign in with the same Claude account when asked.
4. Click the puzzle piece icon at the top right of Chrome, then the pin next to Claude, so its icon stays in view.
5. Allow the permissions it asks for. They let Claude click and type in your browser.
6. Sign in to RealtyJuggler in Chrome, open Claude from its icon, and ask it to do a task, for example: "Add a contact named Jane Test in RealtyJuggler."

With the skill, Claude asks you first before it deletes, imports, sends email or changes many records. Paying and passwords stay with you: Claude gives you the steps instead.

## Updating later
Does the skill update itself? Only if you added it from the directory (way A). A file you uploaded (way B or C) stays the version you uploaded: it can't fetch new versions from the internet by itself. New versions are listed on the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest).

- **Way A:** nothing to do.
- **Way B:** go to "Customize", then "Skills". Click realtyjuggler, click "...", then "Delete". Then download the file again (the link always gives the newest version) and upload it as in way B.
- **Way C:** the Owner uploads the new file in "Organization settings", then "Plugins & skills". Members don't need to do anything.
