# Installing the RealtyJuggler skill in Gemini

*A short guide for RealtyJuggler users. Covers Gemini's free plan and paid Google AI plans. Checked December 2026.*

Do this once, on a computer, at gemini.google.com. It takes about five minutes. There are two parts:

- **Plugin installation for Chrome**: there's nothing to install, and it doesn't use the skill (see below).
- **Skills file installation**: teaches Gemini how RealtyJuggler works. This is the part everyone needs.

## Before you start: sign in to Gemini
1. Go to [gemini.google.com](https://gemini.google.com).
2. Sign in with your Google account. It must be a personal Google account (not one from work or school), and you must be 18 or older. The free plan is enough.

## Plugin installation for Chrome (nothing to install)
There's no Gemini extension to install. Gemini is built into Google Chrome: click "Ask Gemini" at the top of the browser. It's still reaching people gradually, so you may not see it yet.

- Chatting with Gemini about the page you're on is free.
- Having Gemini click and type in websites for you needs a paid Google AI plan and is available in the US only.
- Gemini in Chrome doesn't use the RealtyJuggler skill. For RealtyJuggler questions, use gemini.google.com with `@realtyjuggler`, as in "Try it" below.

## Skills file installation
In Gemini there's one way, and it's the same on every plan: upload the file yourself. Gemini has no public directory to install skills from, and a company can't add a skill for all its staff: each person uploads it (or is invited to it by email).

| Way | Plans | New versions |
|---|---|---|
| Upload it yourself | Free and paid Google AI plans, personal accounts | You upload each new version |

1. Click this link: [realtyjuggler-skill.zip](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler-skill.zip). The file goes to your Downloads folder. Leave it as it is: don't double-click or unzip it.
2. In Gemini's left menu, click "Customize". (If you don't see it, click "More" first.)
3. At the top, click "Skills", then "Create", then "Upload".
4. Choose `realtyjuggler-skill.zip` and click "Open", then "Continue" and "Upload".
5. Check the details Gemini shows, then click "Create".

## Try it
Start a new chat and begin your question with `@realtyjuggler`, for example: "@realtyjuggler How do I import my contacts from a spreadsheet?" Gemini doesn't always use the skill by itself, so start every RealtyJuggler question this way.

If an answer sounds general or doesn't match your screen, ask Gemini to "check the realtyjuggler skill files" and answer again.

In Gemini, the skill explains RealtyJuggler and gives you steps to follow. It can't click in RealtyJuggler for you.

## Updating later
The skill doesn't update itself: the file you uploaded stays that version, and it can't fetch new versions from the internet. New versions are listed on the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest). When one comes out:

1. Download the file again from the link in step 1 (it always gives the newest version).
2. In Gemini, go to "Customize", then "Skills". Click the three dots next to realtyjuggler, then "Replace skill", and choose the new file.
3. Open the three dots again: if you see "Install", click it to switch the skill back on.
