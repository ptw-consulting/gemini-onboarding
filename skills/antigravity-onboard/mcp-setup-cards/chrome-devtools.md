# Chrome DevTools Browser MCP

Allows Antigravity to launch, navigate, and interact with a dedicated Google Chrome instance. Essential for automation and reading data from web apps without native integrations (such as banking portals, niche CRMs, vendor sites, and cloud apps).

## Time budget

3 minutes.

## Prerequisites

- Google Chrome installed on the machine.

## Steps

1. **No Extension Needed:** Unlike traditional assistants that require companion browser extensions, Antigravity connects directly to Chrome using native DevTools protocols.
2. **First Run Setup:** The first time Antigravity executes a browser tool (such as `new_page` or `navigate_page`), it will automatically spin up a dedicated, sandboxed Chrome instance.
3. **Approve Permissions:** Antigravity will present an interactive security card asking for permission to launch Chrome. Click **Allow** to proceed.

## Verification

Open a new workspace conversation and ask Antigravity:

> *"Open a new page in Chrome, navigate to https://news.ycombinator.com, wait 2 seconds, take a snapshot, and tell me the top 3 stories."*

If Antigravity successfully launches the browser, extracts the stories, and lists them, the Chrome DevTools MCP is configured perfectly.

## Common issues

- **Browser fails to launch:** Ensure Google Chrome is installed in the default location (`/Applications/Google Chrome.app` on macOS or standard Program Files paths on Windows).
- **Stuck on loading:** If the target website is slow, make sure to instruct the agent to use `wait_for` to let the elements load before taking a snapshot.
- **Permission popups:** Always select "Allow" or pre-approve the `chrome-devtools-mcp` commands when prompted by Antigravity's security interface.

## What to mention to the client

> "Antigravity can drive a browser directly. So if there is a site or portal you use every day that doesn't have a direct integration—like a supplier portal or a bank—Antigravity can open it, log in securely under your supervision, and extract or input information for you."
