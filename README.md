# ux-journey-audit

A skill for Claude Code that audits a running web app's usability. It walks the app's core user journeys as each real role, then publishes a report backed by evidence: a journey map, screenshots beside each finding, a severity count, a fix order, and decisions for the owner.

It suits prototypes built feature by feature, which tend to fail in the same ways: navigation built around modules, dead ends where the backend supports a step but no screen calls it, actions that give no feedback, buttons shown to people the server will refuse, and expert jargon shown to everyone. It also handles re-audits after a round of fixes, giving each earlier finding a status.

## Install

```sh
git clone https://github.com/nickclarinet/ux-journey-audit ~/.claude/skills/ux-journey-audit
```

Then ask Claude Code something like "what should I fix first for usability in this app?", or type `/ux-journey-audit`.

## What it needs

- A web app you can run locally, with a way to sign in as each role (dev login, seed users).
- Browser tools in Claude Code (for example a Chrome DevTools MCP server, or Claude in Chrome).

## Files

- `SKILL.md`: the workflow (ground, run, map UI against API, walk journeys, write up, publish, re-audit).
- `assets/report-template.html`: the report page. Fill in one `REPORT` object and everything else renders from it.
