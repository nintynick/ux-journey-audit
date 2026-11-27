---
name: ux-journey-audit
description: Audit the usability of a running web app by walking its core user journeys as each real role, then publish an evidence-backed report (journey map, screenshots beside findings, severity tally, fix order, decisions for the owner). Use this whenever someone wants to make an app or prototype more usable, asks for a UX audit, usability review or heuristic review, says their app is "vibe coded" or "a prototype" and wants to know what to fix first, asks what's confusing or broken in their core flows, or wants to plan UX improvements before writing code, even if they don't say "audit".
---

# UX journey audit

The goal is to answer one question for the app's owner: **can each kind of user get through the flow the product exists for, and where exactly do they get stuck?** You do that by walking the real app as each role, doing real actions (not just looking at pages), and tying every finding to a screenshot and to the code that causes it.

Prototypes built feature by feature (often straight from a PRD) tend to fail in the same ways. Look for these on purpose:
- **Module-shaped navigation**: one page per subsystem, the same for every role, so nobody is told what *they* should do next.
- **Dead ends**: the backend supports a step, but no screen calls it, so a journey stops. This is usually the most valuable finding.
- **Silent actions**: a button saves something and then nothing confirms it, links to it or says what happens next.
- **UI that ignores permissions**: buttons shown to people the server will refuse.
- **Expert vocabulary everywhere**: internal or statistical terms shown to occasional users.

## 1. Ground yourself (read before you click)

Find out what exists: the code, the running app, product docs (PRD, specs, original intent, chat exports), architecture diagrams, seed or demo data. Skim the docs for **roles** and for **the loop the product exists for**. Example: "members correct answers → the system improves → they get credited". The core journeys are the steps of that loop, one or two per role.

Propose the journeys to the user, with your recommendation of where to start (usually the core loop). Ask only what you can't work out yourself; who the first real users are is the most useful question. Don't block on it. Recommend and proceed if they've already said go.

If the audit will lead into fixes, set up a safety net first. If the folder isn't a git repo, propose `git init` plus a baseline commit, and run the test suite so you know the starting state. Do this once the user agrees to the plan; don't commit later work unless asked. A read-only audit (for example, a re-audit by a separate agent) skips this step.

If there's an earlier audit of the same app, read **Re-audits** below before you start.

## 2. Get the app running without disturbing the user's setup

- Check which ports are already in use (`lsof -iTCP -sTCP:LISTEN`). A server the user already has running may be a production build that won't hot-reload. Don't kill it. Start your own dev server on a free port.
- Find how to sign in as each role. Look for dev-login routes, seed scripts and demo users, and note which user has which role.
- Use whichever browser tools the session has (chrome-devtools, Claude in Chrome, etc.). Use an isolated context so you don't log the user out of anything. Set a laptop-sized viewport (about 1440×900).

## 3. Map the UI against the API (fast, and finds the dead ends)

If the frontend is small enough to read (check line counts), read every page in the journeys you're auditing. Then compare:
- the API routes the UI actually calls (grep the frontend for its fetch/api helper), and
- the API routes that exist, especially POST, PATCH and DELETE.

Write routes that exist but are never called are candidate dead ends. Confirm each one in the browser before reporting it. Also read the seed or demo script: API calls it makes that the UI never makes (accepting an agreement, verifying members, creating defaults) are steps a real new user can't do, and the demo hides them. Also note role checks in the API (`can.role(...)` or equivalent), so you can tell when the UI offers actions a role can't take.

## 4. Walk each journey as its role

For each step, act like the person: arrive, look for what to do, do it, and look for the result.
- **Do real actions**: submit, correct, propose, fail on purpose. Most problems show up *after* the click: no confirmation, no link, a status that changes somewhere else, a failure nobody is told about.
- **Take a screenshot at each step** that has something to show. Note what the user sees, not what the code intends.
- **Check data as the user experiences it.** Pull the list behind a queue or feed through the API and count: total items, distinct inputs, distinct input-and-output pairs, how many arrive already pre-judged, and the positions of the items that are actually wrong. These numbers make queue findings concrete and comparable between audits.
- **Shared demo data can't always be reset.** Do irreversible actions (taking a change live, closing a period) last, and list the demo data you created in the report.
- **When a journey needs a second person** (a reviewer, an approver), switch users in the same isolated browser context (swap the sign-in token) and act as them. Say in the report which steps you did as whom.
- **Probe permissions directly.** When the UI offers a button that looks wrong for this role, call the endpoint and record the status code. "The server refuses with 403 conflict_of_interest, but the UI offers the button" is a precise, fixable finding.
- **Try every branch of a form, not just one.** When a step offers several options (correct, suggest, ask for a test), submit each one. Branches often share a screen but send different values, and one can be broken while another works.
- **Take the handoff literally.** When a screen hands someone a key, a URL or instructions, try the next step using only what the screen shows.
- **Follow statuses to where they're used.** For each "approved", "final" or "closed" status, find the code that acts on it, and check what moves a waiting state on (a timer ending, a vote passing), who is told, and whether the UI offers the action too early or never.
- **Compare Home across roles.** If every role gets the same first page, nobody is told what's due for them.
- **Check that claimed outcomes are true, not just displayed.** When the app says "fixed", "live" or "credited", verify it at the source: ask the live system the reported question again, read the ledger. The screen can show the right status for something that didn't happen.
- **Follow the loop to its payoff.** Does the person ever learn what came of their action, and what they earned? A step with no screen at all is a blocker; draw it as one.

Driving React forms from scripts: set values with the native setter (`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(el,v)`) plus an `input` event. When you dispatch several key events in a row, await between them, because handlers read state from the previous render.

### Before calling something a bug, check that it isn't intended

Prototypes contain deliberate mechanisms that look like bugs from the outside: hidden calibration or spot-check items, blind review, held-out tests, rate limits. Read the relevant API code before you report odd behavior. If it's intended but confusing, the finding is about how it's *presented* (for example, "practice items aren't labeled"), not that it exists.

When demo or seed data contributes to a finding (repeated questions, a tiny test suite, a perfect baseline score), still report it. Say it's partly the seed data, and say what would still be wrong with real data.

Verify every number you put in the report against the data. If you said something in chat that turns out to be wrong, correct it out loud.

## 5. Write up findings

Give each finding an ID by journey (R1, R2… for raters; C1… for contributors; pick a letter per journey) and a severity:
- **Blocker (B)**: the journey can't continue here. Judge by the step's main action: if a step's purpose is to send a correction and corrections fail, it's a blocker, even if a lesser option on the same screen works.
- **Friction (F)**: possible, but confusing, silent or misleading.
- **Polish (P)**: wording, small inconsistencies, cosmetic.

Every finding has: what the user experiences (plain words), the evidence (screenshot, count, status code, or `file:line`), and a one-line fix. Then pull out **3–5 patterns** that explain most findings (see the list at the top), and a short **"what already works"** section. Owners trust an audit more when it credits what's solid, and it often shows the fixes are cheaper than they look (for example, "the server enforces the rules; only the UI is missing").

Propose a **fix order** in three phases:
1. **Unbreak**: the blockers, so every journey can be completed.
2. **Close the loops**: confirmations, notifications, showing the result and the payoff where people need it.
3. **Clarify**: role-aware home and navigation, hiding actions people can't take, plain language, moving expert controls behind "advanced".

End with **decisions only the owner can make** (target users, policy, scope), each with your recommendation. Suggest sketching large layout changes (home page, navigation) in a design tool before coding them.

## Re-audits

When an earlier audit exists (often after a round of fixes):
- **Walk first, compare after.** Do your own walkthrough before you read the earlier report, so it doesn't anchor you. Fixed code may still hint at it: comments like `// C1, C2` or `(R9)` usually name earlier finding IDs.
- **Use new IDs.** Your R1 is not the earlier R1. Refer to the earlier findings with a prefix (for example `v1-R3`).
- **Give every earlier finding a status** with evidence: fixed, partly fixed, still open or regressed. Put this in the report's `earlier` table, using the template's keys `fixed`, `partly`, `open` and `regressed`, and count each status in the chat summary.
- **Walk the path the fixes' tests skip.** Read the tests' setup (clock jumps, seed state, which role acts first): the order or state they never exercise is where fixes break.
- **Work out group rules at small sizes.** For votes, councils and conflict-of-interest rules, check groups of 1, 2 and 3 members, as in a new community. Demo data with large groups hides deadlocks.
- **Test each promise the fixes make.** Read the fix commits' messages and try each claim on more than one path (a new change, a revision, a finished draft). Fixes often cover the path the author tried and miss the others.
- **Say what's newly visible.** Fixing blockers lets people get further, so new findings often sit *after* the old dead ends. Point that out; it's progress, not failure.
- **Show clean steps.** A step that now works with no findings is useful information. Keep it on the journey map with severity `n` and an empty findings list. The template prints "No problems found at this step."

## 6. Publish the report

The report is meant to be shared, so publish it as a page (an artifact, or whatever the environment offers for shareable pages) and give the user the link. Use `assets/report-template.html`:
1. Save screenshots as JPEGs in `docs/ux-audit/shots/` in the project (`docs/ux-audit-v2/` and so on for later audits). On high-resolution screens, captures come out at double size (2880px for a 1440px viewport), and some tools rewrite the extension (a requested `.jpg` saved as `.jpeg`). So plan a pass that resizes to about 1440px wide (`sips -Z 1440` on macOS, ImageMagick elsewhere) and makes the file names match the report. If the screenshot tool can't write to the project, take the screenshot inline and copy the PNG it saved (the tool result names the path). In zsh, arrays start at 1, so don't number files with a 0-based index.
2. Copy the template to `docs/ux-audit/index.html` and fill in the `REPORT` object at the top of its script. Everything else (journey map, tally, steps, tables, tab title) renders from it. Keep the title as the finding ("Both core loops break before the payoff"), not a label ("UX audit"). The template loads two Google Fonts and falls back to system fonts. Remove the font link if the page must work offline.
3. Open it once locally to check the layout, then publish it with its screenshot files. Publishing follows the user's instructions. If they asked you not to publish, or you're working as a sub-agent, leave the files in place and give the path.

In chat, keep it short: the link, the main finding in a few bullets, what already works, the recommended next step, and the decisions you need. If the user then wants fixes, work phase by phase. After each fix, walk every changed form again in the browser, every branch, and run the tests. Don't rely on API-level tests alone. They call the API with the values you chose, not the values the UI actually sends, so a form that sends the wrong value passes them. Don't say a fix works until you've seen it work on screen.
