# Installing the RealtyJuggler skill in Gemini

*A short guide for RealtyJuggler users. Covers Gemini's free plan and paid Google AI plans. Checked against Google's help pages, and the install tested on the free plan, 18 December 2026.*

Do this once, on a computer, at gemini.google.com. It takes about five minutes. There are two parts:

- **Plugin installation for Chrome**: there's nothing to install. Gemini in Chrome uses the skill you upload in the next part.
- **Skills file installation**: teaches Gemini how RealtyJuggler works. This is the part everyone needs.

## Before you start: sign in to Gemini
1. Go to [gemini.google.com](https://gemini.google.com).
2. Sign in with your Google account. It must be a personal Google account (not one from work or school), and you must be 18 or older. The free plan is enough.

## Plugin installation for Chrome (nothing to install)
There's no Gemini extension to install. Gemini is built into Google Chrome: click "Ask Gemini" at the top of the browser. It's still reaching people gradually, so you may not see it yet.

- Chatting with Gemini about the page you're on is free.
- Having Gemini click and type in websites for you needs a Google AI Pro or Ultra plan and is available in the US and India only.
- Gemini in Chrome can use the RealtyJuggler skill you upload below: in our test on a paid plan, with Chrome signed in to the Google account that has the skill, it knew the skill. To check yours, ask it "Do you have the realtyjuggler skill?"

## Skills file installation
In Gemini there's one way, and it's the same on every plan: upload the file yourself. Gemini has no public directory to install skills from, and a company can't add a skill for all its staff: each person uploads it (or is invited to it by email).

| Way | Plans | New versions |
|---|---|---|
| Upload it yourself | Free and paid Google AI plans, personal accounts | You upload each new version |

1. Click this link: [realtyjuggler.skill](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest/download/realtyjuggler.skill). The file goes to your Downloads folder. Leave it as it is: don't double-click or open it.
2. In Gemini's left menu, click "Customize". (If you don't see it, click "More" first.)
3. At the top, click "Skills", then "Create", then "Upload".
4. Choose `realtyjuggler.skill` and click "Open". (If Gemini asks, click "Continue".)
5. Check the details Gemini shows, then click "Create". realtyjuggler now shows under "Installed".

## Try it
Start a new chat and ask a RealtyJuggler question, for example: "How do I import my contacts from a spreadsheet into RealtyJuggler?" Gemini often uses the skill by itself when you mention RealtyJuggler: you'll see "Skills: realtyjuggler" above its answer. If you don't, type `/` (or `@` on newer versions of Gemini), pick realtyjuggler, then ask again.

If an answer sounds general or doesn't match your screen, ask Gemini to "check the realtyjuggler skill files" and answer again.

In Gemini, the skill explains RealtyJuggler and gives you steps to follow. It can't click in RealtyJuggler for you.

## Updating later
The skill doesn't update itself: the file you uploaded stays that version, and it can't fetch new versions from the internet. New versions are listed on the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest). When one comes out:

1. Download the file again from the link in step 1 (it always gives the newest version).
2. In Gemini, go to "Customize", then "Skills". Click the three dots next to realtyjuggler, then "Replace skill", and choose the new file.
3. Reload the page, then check that realtyjuggler is still under "Installed". (Right after the upload Gemini may briefly show the old text; reloading shows the new version.) If it isn't installed, open the three dots and click "Install".

To see which version you have, ask Gemini: "Which version of the realtyjuggler skill do I have?" Gemini can't check the internet for a newer one: compare it with the [download page](https://github.com/realtyjuggler/realty-juggler-ai-skills/releases/latest).
