<img src="../images/chatgpt-logo.svg" alt="ChatGPT" align="right" width="90" class="tool-logo square">

# Installing the RealtyJuggler skill in ChatGPT

*A short guide for RealtyJuggler users. Covers every ChatGPT plan, from Free to Enterprise. Checked against OpenAI's help pages, 16 December 2026.*

Do this once, on a computer. It takes about five minutes. There are two parts:

- **Plugin installation for Chrome** (optional, works best on a paid plan): lets ChatGPT see and click in RealtyJuggler.
- **Skills file installation**: teaches ChatGPT how RealtyJuggler works. This is the part everyone needs.

## Before you start: create a ChatGPT account
1. Go to [chatgpt.com](https://chatgpt.com) and click "Sign up for free".
2. Sign up with Google, Microsoft, Apple, a phone number or an email address. The free plan is enough for the skills file.

## Plugin installation for Chrome (optional, works best on a paid plan)
The ChatGPT extension adds ChatGPT to Google Chrome, so it can see the RealtyJuggler page you're on, and it can also click and type for you. Adding it is free. Having it do tasks for you is limited on the free plan, and a paid plan (such as Plus) is the realistic choice for that. OpenAI doesn't publish the exact free limits.

1. In Chrome, go to [chatgpt.com/download](https://chatgpt.com/download) and click "Download Chrome extension", then "Add to Chrome".
2. Sign in with the same ChatGPT account.
3. Click the puzzle piece icon at the top right of Chrome, then the pin next to ChatGPT, so its icon stays in view.
4. It asks your permission before using your browsing history or files. Allow only what you're comfortable with.

The extension hasn't been tested with the RealtyJuggler skill yet. If its answers sound general, ask your question on chatgpt.com instead.

## Skills file installation
There are three ways, from easiest to hardest. Pick the first one that fits your plan.

| Way | Plans | New versions |
|---|---|---|
| 1. Plugin directory (coming soon) | Will be listed on all plans; whether you can install it depends on your plan and country | Come through the directory |
| 2. Upload as a skill | Business, Enterprise, Healthcare and Edu | You (or your admin) upload each new version |
| 3. ChatGPT Project | All plans, Free included | You add each new version |

RealtyJuggler isn't in the plugin directory yet. Until it is (or if you can't install it from there), use way 2 on a work account (Business, Enterprise, Healthcare or Edu) and way 3 on Free, Go, Plus or Pro.

### Way 1 (easiest): install it from the plugin directory (coming soon)
RealtyJuggler isn't listed in the directory yet: use way 2 or 3 until it is. Once it's listed, to install it from ChatGPT's plugin directory:

1. In ChatGPT's left menu, click "Plugins".
2. Search for RealtyJuggler, click it, then click "Install plugin".

Then ask your RealtyJuggler questions in any chat. ChatGPT can use the plugin by itself when it fits, but to be sure it does, type @ and pick RealtyJuggler first. You don't download anything, and new versions come through the directory.

### Way 2: upload it as a skill (Business, Enterprise, Healthcare and Edu)
On these work plans, ChatGPT has its own Skills page. Your workspace admin decides whether members can upload skills (admin settings "Enable skills" and "Enable skill uploading"); if you don't see the option, ask them. We haven't tested this way with RealtyJuggler yet.

1. Download [realtyjuggler-plugin.zip](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-plugin.zip). It's the skill already packed the way ChatGPT wants it. Leave it as it is: don't double-click or unzip it.
2. In ChatGPT's left menu, click "Plugins", then the "Skills" tab.
3. Click "Add", then "Upload from your computer", and choose `realtyjuggler-plugin.zip`.
4. ChatGPT checks the file before the skill is ready. That can take a little while; if it says "Blocked", the skill can't be used: contact us.

Admins on Enterprise and Edu can also add the skill once for the whole workspace, so members don't each upload it. On the "Plugins" tab, "Add" > "Upload plugin archive" takes the same zip as a plugin, but only if your admin allows plugin uploads; otherwise it says "Workspace plugin upload permission required".

### Way 3 (hardest): put the file in a ChatGPT Project (all plans)
In this way the skill lives in a Project: a folder for chats that share the same instructions and files. You ask your RealtyJuggler questions in chats inside that project.

1. Download the skill: click [realtyjuggler-skill-combined.md](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-skill-combined.md). The file goes to your Downloads folder. It's the whole skill in one file, so it fits the free plan's limits.
2. In ChatGPT's left menu, point at "Projects" and click the "+" next to it. Name it RealtyJuggler and click "Create project".
3. In your project, click the three dots (•••) at the top right, then "Project settings".
4. In "Instructions", paste this text, then save:

   > You help a realtor use RealtyJuggler CRM. For every RealtyJuggler question, first read the file realtyjuggler-skill-combined.md in this project and follow the rules in its SKILL.md part. Use the exact button and menu names it gives. If the file doesn't cover something, say so instead of guessing.

5. Add `realtyjuggler-skill-combined.md` from your Downloads folder to the project's files.

The free plan allows 5 files per project and 3 file uploads a day, so this one file is all you need. Always ask inside this project: regular chats don't have the skill.

## Try it
Start a chat (with way 3, inside your RealtyJuggler project) and ask, for example: "How do I import my contacts from a spreadsheet into RealtyJuggler?"

Without the Chrome plugin, ChatGPT explains RealtyJuggler and gives you steps to follow, but can't click in RealtyJuggler for you.

## Updating later
Does the skill update itself? Only if you installed it from the plugin directory (way 1). A file you added yourself (way 2 or 3) stays the version you added: it can't fetch new versions from the internet by itself. New versions are listed on the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest). The Chrome plugin updates itself through Chrome.

- **Way 1:** nothing to download.
- **Way 2:** delete the old realtyjuggler skill on the "Skills" tab, then upload the new `realtyjuggler-plugin.zip` as in way 2.
- **Way 3:** in your RealtyJuggler project, remove the old `realtyjuggler-skill-combined.md` from the project's files. Download the file again (the link always gives the newest version) and add it to the project.

To see which version you have, ask ChatGPT: "Which version of the realtyjuggler skill do I have, and is there a newer one?"
