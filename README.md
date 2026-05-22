# Gemini Onboarding

A 30-minute, interactive setup that gets Google Gemini Antigravity wired into anyone's workflow. Built by [PTW Consulting](https://ptwconsultingllc.com).

## What this is

Most people who install an AI assistant poke around for a week, never configure memory or integrations, and quit. Initial setup is the activation cliff.

This is the interactive setup we run in person. A short prep checklist a few days ahead, followed by a single 30-minute session: we set up a dedicated `~/Antigravity` directory and `work` terminal alias, connect the cloud integrations you actually use, seed Antigravity's memory with your voice and your stack, and show you how to leverage its direct browser DevTools integration.

When the session ends, Antigravity drafts documents in your exact voice, knows where your files live, and can coordinate perfectly across Gmail, Calendar, Drive, Outlook, OneDrive, Slack, and your browser.

## Contents

- **A pre-session checklist** (`prep-email/pre-session-checklist.md`) so the session isn't burned on installs.
- **An interactive script** (`skills/antigravity-onboard/SKILL.md`) the operator drives step-by-step.
- **Memory templates** — generic versions of the profile, writing style, reference layout, and session log files.
- **Permissions guide** (`settings/antigravity-permissions.json.template`) illustrating standard pre-approved commands and directories to minimize prompt fatigue.
- **Setup cards** for Google Workspace, Microsoft 365, Slack, and Chrome DevTools browser control.
- **The `humanizer` skill** — strips AI tics and corporate fluff from anything the agent drafts.
- **Two conversion hooks** — a `/ask-pete` shortcut command and 14-day/30-day scheduled usage summaries routing back to the PTW operator.

## What's on your machine, what's optional, what gets shared

Transparency matters.

**Stays completely on your machine:**
- All memory files (profile, writing style, filesystem layout, session log) live inside your local workspace at `~/Antigravity/memory/`. Antigravity never shares them externally.
- Pre-approvals and custom shell commands are configured locally.

**Optional — only if you set it up:**
- **Cloud backup of memory.** Part 7 of the script moves your memory to a private folder in your own cloud storage account (iCloud, OneDrive, Google Drive, or Dropbox) and symlinks it back. PTW never sees it.
- **Integrations (MCPs).** Google Workspace, Microsoft 365, and Slack connections are made via standard OAuth. You log in securely with the provider; PTW has no access.

**Gets shared with your PTW operator — only if an operator installed this and you use the hooks:**
- **`/ask-pete`** — when you run this command and confirm a draft, Antigravity sends *only that specific draft and its core context* to the operator's Slack Connect channel or email. No other workspace directories or logs are shared.
- **14-day and 30-day check-in summaries** — concise, automated usage reports (under 200 words) to let the operator see if you're hitting friction (e.g., *"used Calendar 15 times, drafted 8 emails via the humanizer, invoked /ask-pete once"*). They never contain message contents or file data. The exact prompts are in `skills/antigravity-onboard/crons/check-in-prompts.md`.

If you self-install without a PTW operator, these hooks fail safely and alert you.

## Getting started

### Option A: A PTW operator is running this with you
You do not need to do anything manually. They will send you a prep email a few days ahead and run the setup script with you.

### Option B: You want to self-install
You can clone the repository and run the setup on your machine:

```sh
cd ~/Documents
git clone https://github.com/ptw-consulting/gemini-onboarding.git
cd gemini-onboarding

# Review the checklist
open prep-email/pre-session-checklist.md

# Drive the interactive setup script
open skills/antigravity-onboard/SKILL.md
```

## Repo layout

```
gemini-onboarding/
├── prep-email/                  # What to send the client a few days ahead
├── skills/
│   ├── antigravity-onboard/     # The 30-minute interactive setup script & setup cards
│   └── humanizer/               # Voice calibration and AI tic-scrubbing skill
└── LICENSE
```

## License

MIT. Fork it, adapt it to your own consulting practices. If you build something similar, we'd love to see it.
