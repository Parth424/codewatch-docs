# Install Code Watch

Code Watch shows, on each Jira ticket, what the ticket's code change reaches, which tests reach it,
whether they passed, and an AI review of the behaviours the ticket needs and the tests still missing.

It has two parts:

- **The Jira app** (installed once per Jira site by a site admin).
- **A small container** that runs next to each repository on a developer's machine. It maps the code
  and tests, connects Claude Code to Code Watch, and sends a snapshot of each commit to Jira.

About 10 minutes in total.

## What you need

| | |
|---|---|
| Jira | Jira Cloud, and admin rights on the site (to install the app and make a key) |
| Docker | Docker Desktop, Colima or OrbStack, on macOS (Apple or Intel chip), Linux or Windows (WSL 2) |
| Repository | A git repository with code in a supported language (see below) |
| Claude Code | Claude Code, signed in, run from the repository folder |
| Tools | `curl` (Claude Code's hooks use it to talk to the container) |
| Port | 7337 free on `localhost` |

### Supported languages

| Language | Files | Test runs recognised |
|---|---|---|
| Python | `.py` | pytest, unittest, tox, nox |
| TypeScript | `.ts`, `.tsx` (React), `.mts`, `.cts` (Node.js) | Jest, Vitest, Mocha, `node --test`, Playwright, `npm test` (and yarn, pnpm, bun) |
| JavaScript | `.js`, `.jsx` (React), `.mjs`, `.cjs` (Node.js) | the same as TypeScript |

Code Watch reads how many tests passed and failed from pytest, Jest and Vitest output. For the other
runners it goes by whether the run succeeded. Code in other languages is skipped: it isn't mapped, and
changes to it don't show on the Jira ticket.

The image is `ghcr.io/parth424/codewatch-agent:0.1.1` (for both Apple and Intel chips).
The container sends to the Code Watch backend at `https://ztzalg53gl.execute-api.us-east-2.amazonaws.com`.
That address is already set in the image, so you don't need to type it.

## 1. Install the Jira app (site admin, once per site)

<p><a href="https://developer.atlassian.com/console/install/a8a16eea-7fd2-42ac-af43-2957abade18e?signature=AYABeE%2FTpSrwrQlEgnNhGaKaBrwAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBgb9Gk5aGrNTNIsLpHU5ixQAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDLDJgUBYaugLBUbuAAIBEIA77wi4DJVTGK%2FU2FdShtMR%2Bvqxni4S8OuttHfUfxJ7AdlQotVp56UhqrDZetcyViFYZfqzyJ3KCZa%2BjGQAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgE777NFbzbbYYzFlZlF9xDRAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMVgkY1VzL1O1mbhU4AgEQgDs%2BOO7jGURifDkh7NjFG001csh%2BxT05B8gzYAl18jBqJOYor9YfPYTtA2s%2BXG0VyYM5z4UC1hdrikySEQAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAd5S6ocdzQ940yw9f0zXxSUAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAzEYH82RQKaIW%2BzKXcCARCAO3%2BqQkt639CwGj0b1JoSxyZyLdAVyZmZQeTTcGkSaIRwAg9Xv8sLuGfV%2F3CI3pnp14v2GxejNX70prWeAgAAAAAMAAAQAAAAAAAAAAAAAAAAANSmYZELwOyk5SQgl58INF%2F%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADIU0O7nh%2FHqsdvf4WUEY8PRL75QrOtXHFx7CYifDqbsBGQlPtVkE%2FmY2AQxktWjBwAfAs2P4x9X1ghl3lRZOucKtL0%3D&amp;product=jira" style="display:inline-block;padding:12px 22px;background:#0052cc;color:#fff;border-radius:6px;font-weight:bold;text-decoration:none;">Install Code Watch for Jira</a></p>

1. Choose **Install Code Watch for Jira** above. Atlassian opens its install screen for Code Watch.
2. Pick your Jira site and choose **Install**. Jira shows what the app may do: read Jira work items, and
   send data to the Code Watch backend (see [Privacy](#privacy)).

## 2. Make a key for the repository (site admin, once per repository)

1. In Jira, go to **Settings (⚙) → Apps → Code Watch keys**.
2. Type a name (for example the repository's name) and choose **Make a key**.
3. Copy the key now. It starts with `cw_` and is shown only once. Treat it like a password.

## 3. Connect the repository (each developer, once per repository)

Open a terminal in your repository's folder (the one with your code and its `.git` folder). Run the
commands below there.

First, set up the repository. This runs once and stops; it doesn't start Code Watch yet. It adds three
small files to your repository:

- `.mcp.json`: tells Claude Code where Code Watch is running.
- `.claude/settings.json`: hooks that let Code Watch see what Claude Code does (prompts, edits, test runs).
- A short Code Watch section in `AGENTS.md` (or in `CLAUDE.md` if you have no `AGENTS.md`): asks Claude Code
  to tell Code Watch which Jira ticket it's working on.

Your existing settings are kept. The `--user` part makes the new files belong to you, not to Docker.

```bash
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/repo ghcr.io/parth424/codewatch-agent:0.1.1 init /repo
```

Then start Code Watch itself. This container keeps running in the background (replace `cw_...` with
your key). It sees the repository read-only.

```bash
docker run -d --name codewatch --restart unless-stopped -v "$PWD":/repo:ro -v codewatch-data:/data -p 127.0.0.1:7337:7337 -e CODEWATCH_KEY=cw_... ghcr.io/parth424/codewatch-agent:0.1.1
```

Check that it's ready (the first map of a large repository takes a minute or two):

```bash
curl -s http://localhost:7337/health
```

You should see `"ok": true`.

For a second repository, use another name, data volume and port, for example
`--name codewatch-api -v codewatch-api-data:/data -p 127.0.0.1:7338:7337`, and pass `--port 7338` to `init`
(`... init /repo --port 7338`).

### Start Claude Code and approve Code Watch

1. Start Claude Code from the repository's folder, the one you ran `init` in. Code Watch's settings live in
   that folder, so Claude Code started anywhere else won't see them.

   ```bash
   cd /path/to/your/repository
   claude
   ```

2. If Claude Code asks whether you trust this folder, say yes. The hooks in `.claude/settings.json` only run
   in folders you trust.
3. Claude Code finds the `codewatch` server in `.mcp.json` and asks whether to use it. Approve it. If you
   chose not to by mistake, run `claude mcp reset-project-choices` in the folder and start Claude Code again.

### Check the connection with `/mcp`

In Claude Code, type `/mcp` and press Enter.

- `codewatch` should be listed as **connected**. Open it to see its four tools: `codewatch_start`,
  `codewatch_tests`, `codewatch_impact` and `codewatch_check_decisions`.
- If it shows as failed, the container isn't answering: check `docker ps` and
  `curl -s http://localhost:7337/health`, then reconnect from the `/mcp` menu.
- If `codewatch` isn't listed, Claude Code was started in another folder, or `init` didn't run there.

## 4. Your first ticket

1. Open Claude Code in the repository and give it a ticket, for example:
   `Work on SHOP-12: cap product discounts at 50%. Run the tests that reach your change.`
   Claude Code tells Code Watch the ticket, checks what the change reaches, and runs the relevant tests.
2. Commit with the ticket key in the message or the branch name (for example `SHOP-12: cap discounts`).
3. Open the ticket in Jira. The **Code Watch** panel shows the impact graph and the tests at once. The AI
   review follows within a few minutes, and the panel updates by itself.

### Link work to the right ticket

Code Watch files each commit under the Jira ticket keys it finds. Use the same key in all three places:

| Where | Example |
|-------|---------|
| Your prompt to Claude Code | `Implement the discount cap described in CW-2.` |
| The branch name | `feature/CW-2-discount-cap` |
| The commit message | `CW-2: Implement maximum discount cap of 50%` |

- A key in your prompt sets the ticket for the work that follows, even if Claude Code doesn't call
  `codewatch_start` itself.
- The ticket stays set until another key replaces it. Name the ticket whenever you start a new task, or work
  can be filed under the previous ticket.
- A commit with no key anywhere is still analysed, but it doesn't appear on any Jira ticket, and no AI review
  runs for it.

To have Claude Code write tests the review suggests, tick them in the panel, then ask Claude Code:
`Write and run the tests chosen in Jira for SHOP-12.`

## What to expect in Jira

**Find the panel.** Open the ticket. Under its title, choose the **Apps** button (or the Code Watch icon)
and pick **Code Watch**. The panel stays on the ticket after that.

**While the review runs.** The impact graph and test results appear at once. A spinner and "Review in
progress" show that the AI review is still running, usually 3 to 5 minutes; the risk is marked
"(preliminary)" until then. The panel updates by itself.

**At the top.** The ticket's risk, the business impact and testing confidence, and a one-line summary.

**Impact graph.** Each box is a piece of code. Square boxes are new or changed code; round boxes are code it
affects, arranged by how many steps away they are. The colour shows the tests: green, tests reach it and
passed; yellow, tests reach it but weren't run or didn't finish; red, no test reaches it, or a test failed.
Click a box to see its code, how the change reaches it, and the tests that reach it with their results.

**Behaviour.** What the ticket needs the code to do, from its acceptance criteria, the change and edge
cases. Each is marked verified (a passing test checks it) or as needing a test.

**What to act on.** The problems that matter, most important first. Each says when it fails, what it costs
the business, what the tests already prove, and the tests to add. Tick the tests you want: ask Claude Code
to "write and run the tests chosen in Jira for" the ticket, and it fetches them from Code Watch.

**Test runs and commits.** At the bottom: the test runs Claude Code made, and the commits for the ticket.

**All tickets.** In the Jira project's sidebar, **Code Watch** lists every ticket with changes: its risk,
commits, coding agents, what isn't covered by tests, and when it last changed.

## Troubleshooting

| What you see | What to do |
|---|---|
| The panel says "No commits for this ticket yet" | Check the container runs (`docker ps`), and that the ticket key is in your prompt, branch or commit message (see above). |
| `/mcp` in Claude Code shows `codewatch` as failed | The container isn't answering: check `docker ps` and `curl -s http://localhost:7337/health`, then reconnect from `/mcp`. |
| Nothing reaches Jira, and `docker exec codewatch codewatch outbox /repo` shows `401 Unauthorized` | The key is wrong or was revoked. Make a new key (step 2) and start the container again with it. |
| The panel says the daily AI review limit was reached | The graph and tests are still current. The review runs again after midnight UTC (10 reviews per site per day). |

Your data: see the [Privacy Policy](privacy.md) for what Code Watch sends, where it's kept, and how to delete it.

## Remove Code Watch

```bash
docker rm -f codewatch
```

```bash
docker volume rm codewatch-data
```

Then remove the `codewatch` entry from `.mcp.json`, Code Watch's hooks from `.claude/settings.json`, and the
Code Watch section of `AGENTS.md`. A Jira admin can uninstall the app in **Settings → Apps → Manage apps**.
To have Code Watch's stored data for your site deleted, email [parthagarwal@fiatpallet.com](mailto:parthagarwal@fiatpallet.com) (see the [Privacy Policy](privacy.md)).
