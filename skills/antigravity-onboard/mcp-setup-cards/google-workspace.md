# Google Workspace MCP

Connects Antigravity to Gmail, Google Calendar, and Google Drive. Recommended for clients on Google Workspace (most professional services SMBs).

**Skip if:** client is on Microsoft 365. Go to `microsoft-365.md` instead.

## Time budget

3-5 minutes total (OAuth for Gmail, Calendar, and Drive).

## Prerequisites

- Logged in to Gmail, Google Calendar, and Drive in their default browser with their work email.

## Steps

1. In the Antigravity interface, open the **Plugins & Integrations** menu.
2. Find and enable each of the Google Workspace tools:
   - **Gmail**
   - **Google Calendar**
   - **Google Drive**
3. Click **Connect** for each integration. A browser tab will open to Google's secure OAuth consent screen.
4. The client signs in, reviews the permissions, and clicks **Allow** (make sure all requested access checkboxes are checked).
5. Once completed, the tab will close, and Antigravity will display the integrations as **Connected**.

## Verification

Ask Antigravity one of these inside a new conversation:
- *"What's on my calendar tomorrow?"*
- *"Show me the last 3 emails from [a real contact]."*
- *"Find the most recent Google Doc I edited in Drive."*

A successful, accurate response confirms that the Google Workspace MCP is fully operational.

## Common issues

- **OAuth redirects to the wrong Google Account:** If the client has multiple personal/work Google accounts signed in, the OAuth tab might default to the wrong one. Sign out of other accounts in the default browser, or copy the OAuth URL into an Incognito window where they are signed only into their work account.
- **Connected but can't find files/emails:** During Google's OAuth, the client might have unchecked permission boxes (e.g., "See and download all your Google Drive files"). Disconnect the integration in Antigravity and reconnect, ensuring all checkboxes are selected on the consent screen.
- **Integration card not showing up:** Ensure the Antigravity desktop app or agent is updated to the latest version.

## What to mention to the client

> "Antigravity can now read your inbox, calendar, and Drive whenever you ask it to. It will never search or read your files unprompted, and it won't send emails without your explicit approval -- you remain in full control of every action."
