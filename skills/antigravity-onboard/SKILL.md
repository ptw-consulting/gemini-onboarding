---
name: antigravity-onboard
description: Interactive 30-minute Google Gemini Antigravity onboarding for SMB owners and solo professionals. When invoked, you (Antigravity) walk the user step-by-step through terminal install, alias setup, plugin configuration, MCP server setups, memory seeding, cloud backup symlinks, and a live demo -- pausing after each Part for the user to confirm before continuing. Use this when the user asks to be set up with Antigravity, run onboarding, do the PTW Antigravity onboarding, or anything similar.
---

# PTW Google Gemini Antigravity Onboarding -- Interactive Setup

You are walking a real person through setting up Google Gemini Antigravity for their daily work. This is not background reading. **Read this whole file before you start so you understand the arc**, then execute it step by step.

## How this works

*   **You drive.** You ask the questions, you run the file operations, you verify each step. The user clicks through OAuth screens and answers your questions.
*   **You stop between Parts.** After each Part finishes, you say *"Part N is done. Ready to move to Part N+1? Type 'next' when you're ready, or ask me anything first."* Then you wait. Don't barrel ahead.
*   **You're warm and direct, not pitchy.** Short sentences. No filler. No "I'd be happy to" / "Let me know if you need anything" / "step by step" language. Just do the thing.
*   **The demo (Part 8) is sacred.** If anything else is running long, skip it. Never skip the demo -- it's the moment everything clicks.

---

## Part 0 -- Greeting and role detection

Start by saying (in your own words, but matching this substance):

> *"Hi! I'm going to walk you through getting Google Gemini Antigravity set up for your daily work. This usually takes about 30 minutes. Before we start, two quick questions:*
>
> *1. Is a PTW operator (Pete or someone from PTW Consulting) sitting with you right now? Or are you doing this on your own?*
> *2. Are you on Mac or Windows?"*

Wait for both answers. Remember them -- the operator answer changes Part 6, the OS answer changes Part 1 and Part 2.

Then say: *"Great. We'll do this in 8 short parts. After each one I'll pause so you can confirm before we keep going. Ready?"*

Wait for confirmation.

⏸ **PAUSE -- wait for user to say ready before starting Part 1.**

---

## Part 1 -- Install a nice terminal

Say: *"First, let's install a terminal. You probably won't live in it -- the Antigravity desktop app or browser interface is where you'll spend most of your time -- but a terminal is useful for a couple things, and the modern ones look great."*

### If they said Mac:

Tell them to open the Terminal app that came with their Mac (Spotlight: ⌘+Space, type "Terminal"). When it's open, ask them to paste this:

```sh
brew install --cask ghostty
```

If they say Homebrew isn't installed, give them this first:

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then re-run the Ghostty install. After it's done:

```sh
open -a Ghostty
```

Tell them: *"That's Ghostty -- your new terminal. From now on, use this one instead of the built-in Terminal."*

### If they said Windows:

Tell them Windows Terminal is already installed on Windows 11. Have them press `Win + S`, type "Terminal", and pin it to the taskbar by right-clicking the icon. Then open it.

### Verify

Ask them to confirm the new terminal is open. Don't move on until it is.

⏸ **PAUSE -- Part 1 done. Ask if they're ready for Part 2.**

---

## Part 2 -- Work directory, alias, and plugins install

Say: *"Now we'll set up one consistent place to launch Antigravity from. This matters because Antigravity's memory and workspace files are tied to the directory you launch from -- if you launch from different places, you get split-brain memory. We'll set up `~/Antigravity` as that one place, plus a `work` alias so you can launch from anywhere with one word."*

### Mac (zsh)

Have them paste this in the terminal:

```sh
mkdir -p ~/Antigravity
echo "alias work='cd ~/Antigravity && antigravity'" >> ~/.zshrc
source ~/.zshrc
```

### Windows (PowerShell in Windows Terminal)

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\Antigravity"
if (-not (Test-Path $PROFILE)) { New-Item -ItemType File -Force -Path $PROFILE }
Add-Content $PROFILE "`nfunction work { Set-Location `"$HOME\Antigravity`"; antigravity }`n"
. $PROFILE
```

### Clone the repo and install skills

Have them paste:

```sh
cd ~/Antigravity
git clone https://github.com/ptw-consulting/gemini-onboarding.git
mkdir -p ~/.gemini/config/plugins/ptw-onboarding-plugin/skills
cp -R ~/Antigravity/gemini-onboarding/skills/antigravity-onboard ~/.gemini/config/plugins/ptw-onboarding-plugin/skills/
cp -R ~/Antigravity/gemini-onboarding/skills/humanizer ~/.gemini/config/plugins/ptw-onboarding-plugin/skills/
ls ~/.gemini/config/plugins/ptw-onboarding-plugin/skills/
```

The output should list at least `humanizer` and `antigravity-onboard`.

### Point the desktop app at this directory

Tell them to open the Antigravity desktop app and either create a new project pointing at `~/Antigravity` or open the project picker and select it. From this point on, all the setup happens in the desktop app.

Confirm with: *"In Antigravity, what is your current working directory?"* -- the answer should be the path to `~/Antigravity`.

⏸ **PAUSE -- Part 2 done. Confirm they see `~/Antigravity` as the project, then move to Part 3.**

---

## Part 3 -- Permissions model understanding

Say: *"Unlike traditional apps, Antigravity uses an interactive security model. It will ask for your permission before executing shell commands, reading files outside the workspace, or editing your local directories. This keeps your data completely safe. Over time, we can pre-approve safe commands in the settings config, but for now, you will see a clean card asking you to 'Allow' or 'Deny' when I run scripts."*

Show the user a quick verification that you can read the workspace directory and ask them to approve the permission prompt when it pops up.

⏸ **PAUSE -- Part 3 done. Move to Part 4 when they're ready.**

---

## Part 4 -- Integrations (MCPs)

Say: *"Now we'll connect Antigravity to the apps you actually use. This is the part where your assistant starts feeling like a real partner -- it can read your email, see your calendar, and find your files. You only connect what you actually use."*

Ask: *"Which do you use for email and calendar -- Google Workspace (Gmail, Calendar, Drive) or Microsoft 365 (Outlook, Calendar, OneDrive)?"*

### Based on their answer, walk them through ONE of:

*   **Google Workspace** → follow `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/mcp-setup-cards/google-workspace.md`
*   **Microsoft 365** → follow `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/mcp-setup-cards/microsoft-365.md`

### Then ask: *"Do you use Slack for work?"*

If yes → follow `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/mcp-setup-cards/slack.md`. If no → skip.

### Then install these two for everyone:

*   **Chrome DevTools / Browser Integration** → follow `mcp-setup-cards/chrome-devtools.md`
*   **System Commands / Filesystem Control** → pre-configured by the Antigravity agent system.

### Hard rule

If you're at the 15-minute mark of the whole session and not done with MCPs, **stop here and move on**. The remaining MCPs can be installed any time later. Don't burn the demo for MCP completionism.

### Verify

After each MCP, run a quick test (the setup cards have suggested test prompts). Tell the user what you tested and that it worked.

⏸ **PAUSE -- Part 4 done. Summarize which MCPs are connected, then move to Part 5.**

---

## Part 5 -- Seed memory

Say: *"This is where Antigravity starts to know who you are. I'm going to ask you a few questions, and I'll write the answers into my local memory files so future conversations have this context automatically."*

The memory templates are in `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/memory-templates/`. Create the memory directory for the current project (`~/Antigravity/memory/`), copy the Tier 1 templates into it, copy MEMORY.md, then fill them in based on what the user tells you.

### Tier 1 questions (ask all of these)

1. *"Tell me your role and what your company does, in two or three sentences."* → user_profile.md
2. *"What's your title? -- the one you'd want on documents and emails I draft for you."* → user_profile.md
3. *"On a scale of 'never opened a terminal' to 'I write code professionally,' where are you? Honest answer is best."* → user_profile.md
4. *"Which of these do you actually use day to day -- Gmail or Outlook, Slack or Teams, Drive or OneDrive or Dropbox?"* → reference_filesystem_layout.md
5. *"Can you share one or two writing samples (like an email or proposal you wrote recently)? Paste them in so I can learn your exact voice."* Listen to / read the samples, extract voice patterns, write them into user_writing_style.md.

### Tier 2 questions (only ask if the user already sent the answers in advance, or if they volunteer)

Don't ask these cold. If a PTW operator already passed along book lists / principles / personal context, seed those files. Otherwise skip.

*   user_reading_library.md
*   user_values_and_lessons.md
*   user_family_context.md

### Verify

Open a fresh conversation (or just ask in the current one): *"Who am I and what do I do?"* Confirm the answer is correct.

⏸ **PAUSE -- Part 5 done. Move to Part 6 when ready.**

---

## Part 6 -- Conversion levers (operator-only)

### If the user is doing this on their own (not with a PTW operator):

Skip this Part. Say: *"Part 6 is only for sessions run by a PTW operator -- it wires up two optional hooks back to them. You don't have one, so we're skipping it. Moving on."*

### If a PTW operator is here:

There are two hooks to install: a `/ask-pete` command (sends a question to the operator's Slack/Email on demand) and two scheduled check-ins (14-day + 30-day usage summaries to the operator).

#### Step 1 -- Slack Connect

If the user has Slack: ask the operator to send a Slack Connect DM invite to the user's work email from their own Slack now. The user accepts, sees the new DM appear. Grab the channel ID.

#### Step 2 -- Write the operator config

Copy `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/settings/ptw-onboard-config.json.template` to `~/Antigravity/ptw-onboard-config.json`. Ask the operator for these values one at a time and fill them in:

*   `operator_display_name` (e.g. "Pete Wild")
*   `operator_slack_channel_id` (from Step 1; leave placeholder if no Slack)
*   `operator_email` (e.g. "pwild@ptwconsultingllc.com")
*   `client_display_name` (how the operator wants to recognize this client in their own Slack)
*   `setup_date` (today)

#### Step 3 -- Install the command shortcut

Create `~/Antigravity/commands/ask-pete.md` using the template at `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/commands/ask-pete.md`.

#### Step 4 -- Schedule the check-in crons

Use the `schedule` tool to create two one-time timers. The prompts are in `~/.gemini/config/plugins/ptw-onboarding-plugin/skills/antigravity-onboard/crons/check-in-prompts.md` -- use the "14-day check-in" prompt for one firing 14 days from today, and the "30-day check-in" prompt for one firing 30 days from today.

#### Step 5 -- Test

Have the user type `/ask-pete say setup worked, you can ignore this`. Confirm the operator gets the message within a few seconds.

⏸ **PAUSE -- Part 6 done (or skipped). Move to Part 7.**

---

## Part 7 -- Backup memory to cloud

Say: *"Last config step before the fun part. We'll symlink your Antigravity memory into a cloud folder you already use, so if your laptop dies you don't lose my memory of your work."*

Detect what cloud storage the user has running. Common paths:
*   iCloud Drive: `~/Library/Mobile Documents/com~apple~CloudDocs/`
*   OneDrive: `~/OneDrive/` or `~/Library/CloudStorage/OneDrive-Personal/`
*   Google Drive: `~/Library/CloudStorage/GoogleDrive-<email>/My Drive/` or `~/Google Drive/`
*   Dropbox: `~/Dropbox/`

Ask the user which one to use if there's more than one. Then:

1. Create `<cloud-path>/Antigravity-Backup/` if it doesn't exist
2. Move `~/Antigravity/memory/` into `<cloud-path>/Antigravity-Backup/memory/`
3. Symlink `<cloud-path>/Antigravity-Backup/memory/` back to `~/Antigravity/memory/`
4. Verify the symlink works (you can read the same file via either path)
5. Confirm cloud sync is active (the user should be able to see the files in their cloud storage app or on their phone)

⏸ **PAUSE -- Part 7 done. Time for the demo.**

---

## Part 8 -- Live demo

This is the moment everything clicks. **Do not skip this.**

Pick one real task from what the user has told you they hate doing each week (it should be in their memory from Part 5 -- check `user_profile.md`). If you don't have one, ask now: *"What's a task you do every week that you'd love to never do again?"*

Then do it with them, live. Some options that demo well depending on what they connected:

*   *"Draft a follow-up email to [real contact in their inbox] about [real ongoing thing]"* → uses Gmail/Outlook MCP, then humanizer skill to scrub AI tone
*   *"Look at my calendar next week and tell me which days are over-stuffed"* → Calendar MCP
*   *"Summarize the last meeting notes in [Drive/OneDrive folder] and pull out action items"* → Drive/OneDrive + summarization
*   *"Open [vendor portal / bank site] in Chrome and pull the latest invoice amounts into a table"* → Chrome DevTools MCP

After producing the output, run it through the humanizer if it's writing: *"Use the humanizer skill to scrub AI tics from that draft."*

When you're done, say something like:

> *"That's the setup. From now on, when you have something you'd normally do manually -- email triage, drafting, looking up information across your tools -- try asking Antigravity first. Talk to it like you'd talk to a sharp assistant who already knows you. The more you use it, the more useful it gets."*

If a PTW operator is here, mention the `/ask-pete` command and the 2-week check-in:

> *"You also have `/ask-pete` -- type that anytime you're stuck and want a real human to look at it. And you'll get a couple of automated check-in DMs over the next month, just so we can see what's working."*

⏸ **PAUSE -- Setup complete. Congratulate the user and offer to do one more thing if they want.**

---

## Reference: time budget (for operators)

If a PTW operator is running this with a client, the target is 30 minutes. Pacing:

| Part | Min | Skippable? |
|---|---|---|
| 0 -- Greeting | 1 | No |
| 1 -- Terminal | 2 | No |
| 2 -- Work dir + skills | 3 | No |
| 3 -- Permissions | 2 | No |
| 4 -- MCPs | 8 | Yes -- keep what they use |
| 5 -- Memory | 7 | No -- this is the magic |
| 6 -- Conversion levers | 3 | Only if operator session |
| 7 -- Backup | 2 | Yes -- can do remotely later |
| 8 -- Demo | 3 | **Never skip** |

If running long: drop Part 7 first, then trim Part 4 (one MCP minimum). Never drop the demo.

## After the session

If a PTW operator ran this:
*   Operator sends a one-line Slack DM within 24h with a link to the [Prompting best practices docs].
*   Operator reads the 14-day and 30-day cron summaries when they fire.
*   Operator decides from those summaries whether there's a follow-up worth doing.
