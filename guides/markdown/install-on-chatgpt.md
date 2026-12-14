# Installing the RealtyJuggler skill in ChatGPT

*A short guide for RealtyJuggler users. Covers every ChatGPT plan, from Free to Enterprise. Checked against OpenAI's help pages, December 2026.*

Do this once, on a computer. It takes about five minutes.

## Which way is right for you?

| Way | Plans | New versions |
|---|---|---|
| A. Plugin directory (soon) | Listed on all plans; whether you can install it depends on your plan and country | Come through the directory |
| B. ChatGPT Project | All plans, Free included | You add each new version |
| C. Upload as a skill | Business, Enterprise and Edu | You (or your admin) upload each new version |

Use way A once RealtyJuggler shows up in the directory. Until then, use way B on Free, Go, Plus or Pro, and way C on a work account (Business, Enterprise or Edu).

## 1. Create a ChatGPT account
1. Go to [chatgpt.com](https://chatgpt.com) and click "Sign up for free".
2. Sign up with Google, Microsoft, Apple, a phone number or an email address. The free plan is enough.

## 2, way A: Install it from the plugin directory (coming soon)
RealtyJuggler has asked to be listed in ChatGPT's plugin directory. Once it's there:

1. In ChatGPT's left menu, click "Plugins".
2. Search for RealtyJuggler, click it, then click "Install plugin".

Then ask your RealtyJuggler questions in any chat. You don't download anything, and new versions come through the directory.

## 2, way B: Put the file in a ChatGPT Project
In this way the skill lives in a Project: a folder for chats that share the same instructions and files. You ask your RealtyJuggler questions in chats inside that project.

1. Download the skill: click [realtyjuggler-chatgpt.md](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-chatgpt.md). The file goes to your Downloads folder. It's the whole skill in one file, so it fits the free plan's limits.
2. In ChatGPT's left menu, point at "Projects" and click the "+" next to it. Name it RealtyJuggler and click "Create project".
3. In your project, click the three dots (•••) at the top right, then "Project settings".
4. In "Instructions", paste this text, then save:

   > You help a realtor use RealtyJuggler CRM. For every RealtyJuggler question, first read the file realtyjuggler-chatgpt.md in this project and follow the rules in its SKILL.md part. Use the exact button and menu names it gives. If the file doesn't cover something, say so instead of guessing.

5. Add `realtyjuggler-chatgpt.md` from your Downloads folder to the project's files.

The free plan allows 5 files per project and 3 file uploads a day, so this one file is all you need. Always ask inside this project: regular chats don't have the skill.

## 2, way C: Upload it as a skill (Business, Enterprise and Edu)
On these work plans, ChatGPT has its own Skills page. Your workspace admin decides whether members can upload skills; if you don't see the option, ask them. We haven't tested this way with RealtyJuggler yet.

1. Download [realtyjuggler-skill.zip](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-skill.zip). Leave it as it is: don't unzip it.
2. In ChatGPT's left menu, click "Plugins", then the "Skills" tab.
3. Click "Add", then "Upload from your computer", and choose `realtyjuggler-skill.zip`.
4. ChatGPT checks the file before the skill is ready. That can take a little while.

Admins on Enterprise and Edu can also add the skill once for the whole workspace, so members don't each upload it.

## 3. Try it
Start a chat (with way B, inside your RealtyJuggler project) and ask, for example: "How do I import my contacts from a spreadsheet into RealtyJuggler?"

On its own, ChatGPT explains RealtyJuggler and gives you steps to follow. It can't click in RealtyJuggler for you; see the optional part below.

## Optional (works best on a paid plan): the ChatGPT Chrome extension
The ChatGPT extension adds ChatGPT to Google Chrome, so it can see the RealtyJuggler page you're on, and it can also click and type for you. Adding it is free. Having it do tasks for you is limited on the free plan, and a paid plan (such as Plus) is the realistic choice for that. OpenAI doesn't publish the exact free limits.

1. In Chrome, go to [chatgpt.com/download](https://chatgpt.com/download) and click "Download Chrome extension", then "Add to Chrome".
2. Sign in with the same ChatGPT account.
3. Click the puzzle piece icon at the top right of Chrome, then the pin next to ChatGPT, so its icon stays in view.
4. It asks your permission before using your browsing history or files. Allow only what you're comfortable with.

The extension hasn't been tested with the RealtyJuggler skill yet. If its answers sound general, ask your question on chatgpt.com instead.

## Updating later
Does the skill update itself? Only if you installed it from the plugin directory (way A). A file you added yourself (way B or C) stays the version you added: it can't fetch new versions from the internet by itself. New versions are listed on the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest).

- **Way A:** nothing to download.
- **Way B:** in your RealtyJuggler project, remove the old `realtyjuggler-chatgpt.md` from the project's files. Download the file again (the link always gives the newest version) and add it to the project.
- **Way C:** delete the old realtyjuggler skill on the "Skills" tab, then upload the new `realtyjuggler-skill.zip` as in way C.
