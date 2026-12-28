# CIN and LLPIN checker web app

## You

build a CIN checker
Every Indian company has a 21-character Corporate Identity Number (CIN), for example L17110MH1973PLC019786. Every LLP has an LLPIN, for example AAA-1234. Build a web page where someone pastes a list of CINs and LLPINs, one per line, and gets back what each one means:

Valid or not (and if not, exactly what is wrong)
Company or LLP
Listed or unlisted
State
Year of incorporation
Company type (public, private, one-person company, government company, …)
Research the CIN format yourself. Then put the page online on any free host (GitHub Pages, Vercel, Netlify, …).

Design counts as much as the code. Design it as if it were going live on filesure.in tomorrow, for CAs, lawyers and business owners. We will judge:

How clear and pleasant it is to use, the first time, with no instructions
Layout, typography, spacing and colour
How it looks and works on a phone as well as on a laptop
What it shows when the input is empty, wrong, or very long
What to send
Live link to the page. It must open for anyone, without signing in.
Code repository. A public GitHub link, with all your code pushed.
Your full AI chats. Every conversation you had with AI for this task, unedited. We read them to see how you prompt. For Claude.ai or ChatGPT, share links to the chats, and also save each chat as a Markdown file (.md) in a folder named ai-chats in your repository. Use a chat-export browser extension: it saves the whole chat as Markdown in one click. We need Markdown, not PDF or screenshots. Open the file and check it shows your own messages in full. Don’t ask the AI to write out the chat for you: that is a rewrite, not the chat. We can’t always open share links, and a chat we can’t read counts as not sent. For Claude Code, Cursor or another editor, export the chat history into that same folder.
A video where you show us your project, as you would in a live interview. About 5 minutes, 10 at most. How to make it is just below.

## Claude

I'll check the CIN and LLPIN formats against sources first, then build the page as a single file you can host.
I've built the checker as `index.html`, with a short `README.md`. A quick test of the checking logic gave the expected results, but I haven't viewed the page in a browser, so check it on your laptop and phone.

**To put it online with GitHub Pages**

1. Create a public repository and upload both files.
2. Go to Settings → Pages → Deploy from a branch → `main`, `/ (root)`, then save.
3. Open the link in a private window to confirm it works without signing in.
4. Export this chat as Markdown into an `ai-chats` folder in the repository.

**What to be ready to explain in your video**

- **"Valid" means correctly formed,** not that the company exists.
- **LLPINs show no state or year** because the number doesn't encode them.
- **New state codes:** DC, MR, ME, UW and WR appear on CINs issued since 16 February 2026, when new Registrar offices opened. An older list would wrongly reject them.
- **Sources:** the code lists come from third-party sites, so spot-check a few real CINs on the MCA portal.
- **Extras:** it suggests fixes for mix-ups such as the letter O for zero, flags repeated lines and exports CSV.

One of my searches also surfaced another public "cin-checker" repository with a summary of its README. I didn't open it, and I wrote this code myself, but you should know since reviewers will read this chat.

## You

What we look at
Does it work? We’ll paste in tricky numbers.
Is it well designed? Would a first-time visitor understand it and enjoy it?
How do you prompt? Clear asks, good context, steering the AI when it goes wrong, not just accepting its first answer.
Do you understand what you built? Can you explain it simply

## Claude

Those criteria point to testing next, so I'll paste some awkward inputs into the checker and fix what breaks.
I tested awkward inputs and fixed the problems I found or spotted in the code. Replace your `index.html` with this new version.

**Fixed**

- An LLPIN typed without its hyphen next to a company name is now picked out.
- A wrong CIN in a spreadsheet row is now judged by itself, not together with the name beside it.
- Several correctly formed numbers on one line are each checked, instead of only the first.
- Near-miss LLPINs and foreign company numbers get clearer messages.

**Explaining it simply**

"A CIN is six facts packed into 21 characters: listed or not, industry, state, year, company type and registration number. The page cuts the number at those positions and checks each piece. An LLPIN is only three letters and four digits, so it tells you it's an LLP and little else. Everything runs in your browser, and it checks the format, not whether the company exists."

**Design and prompting**

For design, hand your phone to someone who hasn't seen the page, say nothing, and watch where they hesitate. Then tell me what happened in your own words, along with anything you dislike. That gives you real feedback to steer with, which counts for more than asking me to "make it better".

## You

Make the web more professional and responsibe site

## Claude

I'll tighten the layout and visual hierarchy, improve the phone experience, then view it at both screen sizes.
I've updated `index.html` with a more polished, phone-friendly layout. I viewed the example at laptop (1280px) and phone (390px) widths, with no sideways scrolling or script errors.

- **More professional:** there's now a navy header with an MCA portal link, a clearer headline, a framed input panel, status badges and a footer.
- **Better on phones:** buttons are larger and fill the width, the input box is shorter, and a new "See results" button jumps to the answers.

Replace the file in your repository, then check it on a real phone and in dark mode, which I didn't view.

## You

Give this full chat as markdown and also give a readme file

## Claude

I'll write the new README now. For the chat, use an export extension, because your task instructions say an AI-written copy counts as a rewrite, not the chat.
Here's your `README.md`. Add your live link to it before you push.

**To save the full chat as Markdown**

1. Open this conversation in a desktop browser at claude.ai.
2. Use a chat-export browser extension to save it as `.md`.
3. Open the file and check that your own messages appear in full.
4. Put it in the `ai-chats` folder of your repository, unedited.
5. Create a share link for the chat and send that too.

If you used any other AI chats for this task, export those the same way.