# Microsoft 365 MCP

**Status: needs live validation.** No Microsoft 365 MCP exists yet in PTW's own setup. The first M365 client install is the validation pass.

Connects Antigravity to Outlook (mail + calendar) and OneDrive.

## Time budget

5-8 minutes (more if validating live for the first time).

## Prerequisites

- Logged in to Outlook (web at outlook.office.com or desktop) with their work M365 account.
- OneDrive sync active on their machine.

## Path A: Native Antigravity connector (check first)

In the Antigravity settings or plugins window, check if native integrations exist for:
- **Outlook** (or Microsoft Outlook)
- **OneDrive**

If they exist, connect them the same way as Google Workspace:
1. Click **Connect** for each.
2. Complete the secure Microsoft OAuth flow in the default browser.
3. Verify they are listed as **Connected**.

Verify with:
- *"What's on my Outlook calendar tomorrow?"*
- *"Show me the last 3 emails in my Outlook inbox."*
- *"Find the most recent file I edited in OneDrive."*

If these are operational, skip to "What to mention to the client" below.

## Path B: Microsoft Graph community MCP (fallback)

If no native connectors exist in the interface, install a community MCP that wraps the Microsoft Graph API (e.g., `@modelcontextprotocol/server-microsoft-graph` or similar npm package).

Have the operator run:
```sh
npm install -g @modelcontextprotocol/server-microsoft-graph
```
Then configure the MCP server in Antigravity's plugin configuration. This requires setting up a Microsoft Entra (Azure AD) app registration with delegated Graph permissions in the client's tenant. 

**This is a technical process—budget extra time for the first client.** Once a working app registration is established, document the `client_id` and `tenant_id` for quick setup on subsequent M365 clients.

## Path C: Browser DevTools MCP fallback (always works)

If Path A and Path B are running long or fail during the session, fall back to using the **Chrome DevTools MCP** against the web interfaces of Outlook and OneDrive (`outlook.office.com`). It is slower because it navigates the browser DOM, but it is highly reliable and handles all Outlook web features. See `chrome-devtools.md` for steps.

This is the recommended call if the onboarding session is running tight—get the client up and running using the Chrome DevTools browser control, and schedule the direct API integration for a follow-up session.

## What to mention to the client

> "Antigravity can now read your Outlook emails, your calendar, and your OneDrive files when you ask. It will never perform actions unprompted, and it won't draft or send emails without showing them to you first for review."

If you used the Path C browser fallback:
> "We configured Antigravity to interact with Outlook directly via your Chrome browser. It works beautifully, but it's a bit slower than a direct API. I'll get the direct API integration set up in our next check-in."

## Notes for the operator

**Update this card after the first real M365 install.** Replace the speculative paths with the exact, proven steps that worked.
