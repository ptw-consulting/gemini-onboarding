# Slack MCP + Slack Connect setup

Connects Antigravity to the client's Slack workspace and establishes the Slack Connect DM that the `/ask-pete` shortcut command and the scheduled background crons will route through.

**Skip if:** client does not use Slack. The conversion levers will automatically fall back to email.

## Time budget

5-7 minutes (3 minutes for MCP integration, 2-4 minutes for Slack Connect DM configuration).

## Prerequisites

- Logged in to their Slack workspace in their default browser.
- Administrative privileges to install integrations in their Slack workspace (most SMB owners are admins; if not, skip to email fallback).

## Part 1: Connect Slack as an MCP

1. In the Antigravity interface, go to **Plugins & Integrations**.
2. Find **Slack** and click **Connect**.
3. Complete the OAuth verification, select the correct workspace, and grant the requested permission scopes.
4. Verify the integration by opening a new conversation with Antigravity and asking:
   
   > *"What's the most recent message in #general?"*

## Part 2: Set up the Slack Connect DM with the operator

This establishes the direct, secure line that the `/ask-pete` command and automatic check-ins will use to message the PTW operator.

1. From the **operator's** own Slack workspace, create a Slack Connect DM invite using the client's professional email address (Slack: **Tools → Slack Connect → Create connection**). Send the invite.
2. The client accepts the invite within their Slack. A new direct message with the operator will appear, marked with an "External" badge.
3. Open the DM details in the client's Slack:
   - Click the DM header name → **About** (or **View details**) → scroll to the very bottom to copy the **Channel ID** (starts with `D0XXXXXXXXX` or `C0XXXXXXXXX`).
4. Open the operator configuration file at `~/Antigravity/ptw-onboard-config.json` and paste the copied ID into the `operator_slack_channel_id` field.

## Verification

After saving the configuration, ask Antigravity:

> *"Test the /ask-pete command by sending a 'setup test, please ignore' message."*

Alternatively, type the command directly: `/ask-pete say setup worked, you can ignore this`. The operator should receive the message in their Slack within a few seconds.

## Common issues

- **Slack Connect fails to connect:** Slack Connect requires that both workspaces allow external DMs. If the client's corporate workspace has disabled external DMs, the administrator must temporarily allow it, or the setup must fall back to the email route.
- **Incorrect Channel ID format:** Double-check the ID copied from the bottom of the details window. It must start with `D` (Direct Message) or `C` (Channel), not `T` (Team/Workspace) or `U` (User).
- **Message is not received by the operator:** Verify that the operator has accepted their side of the Slack Connect DM invitation.

## What to mention to the client

> "This creates a secure channel that notifies me directly whenever you use `/ask-pete` for help. It also lets Antigravity send a 2-week and 30-day check-in summary of your local usage patterns directly to me, ensuring we can fine-tune your setup. It only analyzes local usage summaries—never your private messages."
