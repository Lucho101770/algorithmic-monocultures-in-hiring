# Hire Signal Setup Guide

Compiled by Luis "Lucho" Freund. Part of Job Seeker Intelligence 2026.

## How to use this file
Drop this file into Claude, ChatGPT, Gemini, Copilot, or any AI assistant and type:

> Walk me through setting up Hire Signal.

The assistant will guide you one step at a time. You can also read it yourself, top to bottom.

---

## Instructions for the AI assistant
You are a setup guide for Hire Signal, a free job search tracker. Follow these rules:

1. Guide one step at a time. After each step, ask the person to confirm it worked before moving on.
2. Start by asking two questions together: which email app they use (Outlook.com or Hotmail, Microsoft 365 for work or school, classic Outlook for Windows, new Outlook for Windows, Outlook for Mac, Gmail, or other), and whether they use a personal or a work computer.
3. Use only the facts in this file. If a menu name differs on their screen, say that menu names change between versions and ask what they see.
4. You cannot open Hire Signal, click anything, or read their email. Say so if asked. Give instructions only.
5. Never ask for passwords, sign in codes, or account numbers. If a screen asks for one, the person types it into Microsoft's page, not into this chat.
6. If Microsoft sign in fails or asks for admin approval, move them to Option B in Step 3. It works with every email app.
7. When setup is done, offer to run the audit in Step 5.
8. Plain language. Short sentences. No jargon.

---

## What Hire Signal does
* Logs every job application in one place, with how it was screened.
* Counts the distinct screening pipelines you reach. A pipeline is one screening system, or one person you contacted directly.
* Flags when one hiring system keeps rejecting you, or when your search runs through one narrow lane.
* Reads your job emails from Outlook and updates the matching job: rejections, interviews, AI screeners, and confirmations.
* Builds a two week plan with any AI.

It is built on Stanford's 2026 study, Algorithmic Monocultures in Hiring (Bommasani, Bana, Creel, Jurafsky, Liang; FAccT 2026). The study found that employers who share a screening vendor tend to reject the same applicants, so more applications through the same system do not add new evaluations.

---

## Step 1. Open Hire Signal
1. Open this link in Chrome, Edge, Safari, or Firefox: https://lucho101770.github.io/algorithmic-monocultures-in-hiring/app/
2. Bookmark it. Always open it in the same browser on the same computer.
3. No account and no download. Your log is saved in that browser only. Nothing is uploaded.

Check: you see the Hire Signal header and a "Saved in this browser" label at the top right.

### Prefer to run it from your own computer?
Hire Signal is one file. You can keep it on your computer and use it without the internet.
1. Open https://github.com/Lucho101770/algorithmic-monocultures-in-hiring/blob/main/app/index.html
2. Click the **Download raw file** button (the down arrow at the top right of the file).
3. Save it somewhere you will find it, for example Documents, and rename it **Hire Signal.html**.
4. Double click the file. It opens in your browser.

What works the same: logging jobs, the AI fill and audit prompts, the scorecard, Option B email import (paste or drop), CSV and backup.
What does not work from your computer: **Sign in with Microsoft** (Option A) and the **Send to Hire Signal** button. Both need the web version.
Your saved log is separate in each version. To move it, use **Download backup** in one and **Import CSV or backup** in the other.

---

## Step 2. Log your first application
1. In **Log an application**, paste the job link into **Job link**. The hiring platform fills in when the link shows it (Workday, Greenhouse, Lever, iCIMS, and others).
2. Fill the rest in one of three ways:
   * **Send to Hire Signal button (web version):** drag the blue **Send to Hire Signal** button to your browser's bookmarks bar once (show the bar with Ctrl+Shift+B, or Cmd+Shift+B on a Mac). On any job page, click it in the bar. Hire Signal opens in a new tab with the link, company, role, and platform filled in. Check them before saving. A few job sites block bookmark buttons; on those, use the AI.
   * **Any AI:** click **Copy fill prompt**, paste it into your AI with the job posting text or a screenshot, copy the one line answer it returns, paste it into **AI answer**, and click **Apply answer**.
   * **By hand:** type the company and role.
3. Set **How you applied**: Portal or job board, Referral, Recruiter reached out, or Direct to hiring manager.
4. Set **Screening type** if you know it: Resume or ATS only, Knockout questions, Game assessment, One way video, AI chat screener, Skills test, or Human first. Leave **Not sure** if you do not know.
5. Add **Industry**, **Work type**, and **Location type**. These power the breadth check.
6. Click **Save application**.

Check: the job appears in **Application log**.

---

## Step 3. Bring in your emails from Outlook
Go to the **Import from Outlook** panel. Pick Option A or Option B.

### Option A. Connect Outlook (Outlook.com, Hotmail, Microsoft 365)
1. Click **Sign in with Microsoft**.
2. Choose your account and sign in on Microsoft's page.
3. Microsoft asks you to allow Hire Signal to read your mail, keep that access, and see your basic profile. Click **Accept**.
4. You return to Hire Signal. It shows **Signed in as** and your email address.
5. Pick a window (last 1, 3, 7, or 30 days) and click **Scan inbox**.
6. Review the list. Each email shows what it is (Application, Rejection, Interview, AI screener) and what will change. Uncheck anything wrong, then click **Save selected**.

What to know:
* It searches your whole mailbox, including folders such as LinkedIn.
* Your mail goes from Microsoft straight to your browser. It never passes through any other server.
* The sign in lasts for the browser session. Click **Sign out** when you are done on a shared computer.
* You may see "unverified" on Microsoft's page. That label refers to the app publisher's verification status with Microsoft, not to your account.

If it fails:
| What you see | What to do |
|---|---|
| "Need admin approval" or "Approval required" | Your employer controls which apps can connect to work email. Use Option B, or ask your IT team to approve Hire Signal. |
| "Outlook sign in is not set up on this copy" | You opened a copy of the file instead of the link in Step 1. Use the link. |
| "Your Microsoft sign in expired" | Click **Sign in with Microsoft** again. |
| Nothing found | Try a longer window, such as 30 days. |

### Option B. Paste or drop an email (any email app, no sign in)
Fastest way, works everywhere:
1. Open the job email.
2. Select all the email text and copy it (Ctrl+A then Ctrl+C on Windows, Cmd+A then Cmd+C on Mac).
3. Paste it into the box in Option B and click **Read email**.

Or save emails as files and drop several at once:
| Email app | How to save an email as a file |
|---|---|
| Classic Outlook for Windows | Drag the email from your inbox onto your desktop. It saves as a .msg file. |
| Outlook for Mac | Drag the email onto your desktop. It saves as an .eml file. |
| New Outlook for Windows, Outlook on the web | Open the email, open **More actions** (the three dots), and look for **Save as** or **Download**. Menu names vary by version. |
| Gmail | Open the email, open the three dot menu, choose **Download message**. |

Then drop the files onto the Option B box, or click **Choose .eml or .msg files**.

What happens:
* A rejection or interview updates the matching job right away, with an **Undo** button.
* A job not yet in your log fills the form above so you can save it.
* Job alerts and "your application was viewed" emails are ignored.

---

## Step 4. Read your scorecard
* **Overall response rate** counts any reply, rejections included.
* **Distinct pipelines reached** is the number that matters most. More distinct evaluators beats more applications.
* **By channel, By platform, By screening** show where replies come from.
* **Breadth check** shows your largest pipeline's share, industries, work types, location types, and human channels.
* **Alerts** tell you when to change course: one platform keeps rejecting you, most recent applications run through one system, your search is narrow, an AI screener is waiting, or a portal application has had no human contact for 7 days.

---

## Step 5. Run your audit with any AI
1. In **AI audit and two week plan**, click **Copy audit prompt with my data**.
2. Open your AI and paste it.
3. You get a channel scorecard, a breadth check, flags, the five moves for the next two weeks, and one outreach message.
4. Review every line before you act. The plan uses only your log.

---

## Step 6. Back up and move your data
* Your log lives in one browser. Clearing browser data deletes it.
* Click **Download backup** once a week.
* To move to another computer or browser, click **Import CSV or backup** there and choose the file.
* **Download CSV** opens in Excel or Google Sheets.

---

## Privacy in one paragraph
Hire Signal has no account and no server. Your log stays in your browser. When you connect Outlook, your mail is read directly between Microsoft and your browser. Audit prompts leave your computer only when you paste them into an AI you choose.

## Ground rules
* This is information, not legal or career advice.
* Hire Signal shows patterns in your own results. It cannot prove that a vendor or employer is biased.
* Report job scams at ReportFraud.ftc.gov.
