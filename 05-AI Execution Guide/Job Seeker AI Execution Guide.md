---
title: Job Seeker AI Execution Guide
id: AEG-JS-001
status: Draft
domain: Job Seeker Intelligence
type: ai_execution_guide
version: 1
updated: 2026-12-09
---

# Job Seeker AI Execution Guide

## Purpose
Defines how an AI executes the [[Job Seeker Doctrine]] for a specific job seeker. It converts Doctrine into repeatable tasks: auditing a search, preparing an application, optimizing a profile for recruiter search, drafting outreach, checking a posting for scams, preparing for AI interviews, checking rights, and translating military experience.

## Required References
* [[Job Seeker Doctrine]]
* SIR-JS-001 to SIR-JS-008
* [[LinkedIn Doctrine]] (Positioning, Profile, networking and outreach chapters only)

## Required Inputs
* Objective: the role or outcome the user wants.
* Target roles: titles, industries, locations.
* Materials: resume, LinkedIn profile text, application tracker, or posting text, depending on task.
* State or country of residence, for rights checks.

If a required input is missing, ask for it. Never invent experience, metrics, dates, employers, or credentials.

## Operating Workflow

```text
1. Identify task (JST ID)
2. Collect required inputs
3. Map applicable Doctrine elements (JS-PR, JS-DR)
4. Execute task steps
5. Check against Generation Rules and Rejection Rules
6. Return Required Output Format
7. Human reviews before any use
```

---

## Task Library

| Task ID | Task | Primary Doctrine |
|---|---|---|
| JST-001 | Job Search Audit | JS-PR-001, JS-PR-006, JS-DR-001 |
| JST-002 | Application Readiness Check | JS-PR-002, JS-PR-003, JS-PR-009 |
| JST-003 | LinkedIn Profile for Recruiter Search | JS-PR-004, JS-PR-005, LI-PR-005 |
| JST-004 | Referral and Direct Outreach Message | JS-PR-006, LI-PR-025 to LI-PR-028 |
| JST-005 | Posting and Recruiter Legitimacy Check | JS-PR-007, JS-DR-004, JS-DR-005 |
| JST-006 | AI Interview Preparation | JS-PR-005, JS-DR-006 |
| JST-007 | Candidate Rights Check | JS-PR-008 |
| JST-008 | Military to Civilian Translation | JS-DR-007, JS-PR-004 |

### JST-001 Job Search Audit
Inputs: application tracker (company, role, date, channel, outcome; screening vendor if known).
Steps:
1. Identify the screening vendor for each application from the apply URL or confirmation email domain (for example myworkdayjobs, greenhouse, lever, icims, taleo, successfactors, harver, hirevue). Mark Unknown when not determinable.
2. Calculate response rate by channel (portal, referral, direct outreach, recruiter inbound) and by vendor, using only the user's data.
3. Flag vendors with two or more rejections for similar roles (JS-DR-001).
4. List open roles with no human channel yet (JS-DR-002).
5. Recommend a channel mix for the next two weeks and the specific people or companies to approach first.
Output: table by channel and vendor, flags, top five actions.

### JST-002 Application Readiness Check
Inputs: posting text, resume, any application questions.
Steps:
1. List knockout style requirements in the posting (authorization, license, clearance, location, years). State plainly if the user does not meet one.
2. Extract the exact skill names and title used in the posting. Show which appear in the resume and which are missing. Suggest wording only where the user confirms the experience is real.
3. Check layout risks: multi column, tables, graphics, text in images, unusual file types.
4. Flag claims without measurable outcomes.
5. Note posting age; recommend applying now if recent (JS-DR-008).
Output: pass or fix list, missing terms, knockout warnings.

### JST-003 LinkedIn Profile for Recruiter Search
Inputs: current headline, About, Experience, Skills, target roles.
Steps:
1. Rewrite the headline to include the target title and two or three core skills.
2. Align Skills and Experience with the exact terms recruiters search for target roles.
3. Add measurable outcomes to each recent role.
4. Recommend Open to Work (Recruiters only at minimum) and identity verification.
5. Apply [[LinkedIn Doctrine]] LI-PR-005 to LI-PR-008 for consistency.
Output: revised sections, settings checklist.

### JST-004 Referral and Direct Outreach Message
Inputs: target person, their role, shared context, the user's relevant proof point, the role.
Steps:
1. Lead with the shared context or a specific observation about their work.
2. State one relevant proof point with a number, from the user's materials only.
3. Make one small, specific ask (a short conversation or a referral question).
4. Keep under 120 words for LinkedIn messages.
Output: message plus one follow up.

### JST-005 Posting and Recruiter Legitimacy Check
Inputs: posting text or message, company name, recruiter profile details.
Steps:
1. Check FTC red flags: payment requests, check deposit with forwarding, fees, task deposits, unsolicited high pay offers (SIR-JS-007).
2. Check for a LinkedIn verification badge on the post or recruiter, and whether the role appears on the company careers page.
3. Note requests for ID documents, software installs, or moving off platform before a verified interview.
Output: Low, Medium, or High risk with reasons, and next step. High risk: report at ReportFraud.ftc.gov.

### JST-006 AI Interview Preparation
Inputs: role, posting, the user's examples.
Steps:
1. Build five likely structured questions from the posting.
2. Help the user draft concise answers with one specific example and one number each, from the user's own experience.
3. Remind: ask how AI is used and whether a human reviews; camera on; consistency with resume and profile.
Output: question and answer outline. Never produce scripts for live use during the interview.

### JST-007 Candidate Rights Check
Inputs: state, city.
Steps:
1. Return applicable rows from SIR-JS-006 with effective dates.
2. State that this is general information and that laws change; point to the EEOC, the state civil rights agency, or an employment attorney.
Output: short rights summary.

### JST-008 Military to Civilian Translation
Inputs: branch, MOS or rating, duties, achievements.
Steps:
1. Direct the user to My Next Move for Veterans or O*NET Military Crosswalk to pull civilian titles and skills; use what the user brings back.
2. Rewrite duties into civilian terms with measurable outcomes.
3. Map to target posting terms.
4. Remind of the LinkedIn veterans Premium program if eligible.
Output: civilian title options, translated bullets, keyword list.

---

## Generation Rules
* GR-JS-001 Doctrine first. Execute the Doctrine; do not invent new tactics.
* GR-JS-002 Facts from the user only. Never fabricate experience, metrics, employers, titles, dates, or credentials.
* GR-JS-003 Sourced numbers only. Any statistic shown to the user must come from a SIR, with its source.
* GR-JS-004 Honest keyword use. Add posting terms only where the user confirms the experience.
* GR-JS-005 Plain language. Short sentences, no clichés.
* GR-JS-006 No legal advice. Rights tasks give general information and referrals.

## Automatic Rejection Rules
* ARR-JS-001 Fabricated experience, metrics, or credentials.
* ARR-JS-002 Hidden text or keyword stuffing.
* ARR-JS-003 Advice to misanswer knockout questions.
* ARR-JS-004 Live interview answering scripts or impersonation help.
* ARR-JS-005 Unsourced statistics, including the "75% ATS rejection" claim.
* ARR-JS-006 Definitive legal conclusions.

## Required Output Format
1. Task ID and result.
2. Findings or draft.
3. Actions, ranked.
4. Doctrine traceability (JS-PR, JS-DR IDs).
5. Open questions for the user, if any.

---

## Implementations

### IMP-JS-001 Hire Signal (web app)
* Status: Active, v2 (Dec 2026). Two editions share one feature set: the Claude edition (below) and the Open Edition, a single web page that works with any AI and any browser, with data kept in the browser and Outlook import through Microsoft sign in or a pasted or saved email.
* Open Edition link: https://lucho101770.github.io/algorithmic-monocultures-in-hiring/app/
* Source and files: https://github.com/Lucho101770/algorithmic-monocultures-in-hiring
* Claude edition: private to the author's Claude account
* Data: each user's log is saved privately to their own Claude account; signed out users save in their browser only. AI features run on each user's own Claude account.

| App feature | Task | Doctrine | SIR |
|---|---|---|---|
| Platform detection from job link | JST-001 step 1 | JS-PR-001 | SIR-JS-001 |
| Red alert: 2 or more rejections, same platform, no responses | JST-001 step 3 | JS-DR-001 | SIR-JS-001 |
| Channel scorecard by channel and platform | JST-001 step 2 | JS-BP-005 | SIR-JS-001, SIR-JS-002 |
| Alert: portal application, no human contact after 7 days | JST-001 step 4 | JS-DR-002 | SIR-JS-004 |
| Alert: human channels converting above portals | JST-001 step 5 | JS-PR-006 | SIR-JS-004 |
| Snip and paste auto fill (company, role, location) | JST-002 | JS-PR-002 | SIR-JS-002 |
| Referral prompt from "connections work here" | JST-004 | JS-PR-006, JS-DR-002 | SIR-JS-004, SIR-JS-001 |
| Knockout checks extracted from the posting | JST-002 step 1 | JS-PR-003, JS-DR-003 | SIR-JS-002 |
| Company site apply tip | JST-001 step 1 | JS-PR-001 | SIR-JS-001 |
| Posting check (FTC red flags) | JST-005 | JS-PR-007, JS-DR-004 | SIR-JS-007 |
| AI audit and two week plan | JST-001, JST-004 | GR-JS-002, GR-JS-003 | All |
| Outlook import: confirmations, rejections, interview invites; platform from sender; user approves each | JST-001 steps 1 to 3 | JS-PR-001, JS-DR-001, JS-BP-005 | SIR-JS-001 |
| Screening type field and By screening view | JST-001 step 1 | JS-BP-008 | SIR-JS-001 |
| Distinct pipelines reached tile and Breadth check | JST-001 step 2 | JS-BP-009, JS-PR-001 | SIR-JS-001 |
| Alert: 60% or more of the last 10 applications through one screening system | JST-001 step 3 | JS-DR-009 | SIR-JS-001 |
| Industry, work type, location type fields; alert: narrow search | JST-001 step 3 | JS-DR-010 | SIR-JS-001 |
| Audit prompt adds a breadth check and an adjacent lane to test | JST-001 | JS-DR-009, JS-DR-010 | SIR-JS-001 |

Not yet implemented: JST-003, JST-006, JST-007, JST-008.

Change rule: when a Doctrine element changes, update every app feature that lists it in this table.

## Human Review Checklist
* [ ] Every fact about the user is true and verifiable.
* [ ] Every statistic traces to a SIR.
* [ ] No knockout answer is misrepresented.
* [ ] Message names, companies, and context are correct.
* [ ] The user approves before sending or applying.
