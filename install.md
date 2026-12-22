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

## Privacy

The full [Privacy Policy](privacy.md) and [Terms of Service](terms.md) apply. In short:

**Stays on the developer's machine**

- The repository itself: whole files, unchanged code, history, and any file that isn't source code.
- What you type to Claude Code (your prompts) and Claude Code's replies.
- Code Watch's own map and logs, in the `codewatch-data` Docker volume.

**Sent to the Code Watch backend, for each commit**

- The commit: its hash, branch, time, first line of the message, and the ticket keys (not the author's name or email).
- The names and file paths of the changed functions, and their changed lines, at most 80 lines
  each, with values that look like secrets (`password=`, `api_key:`, `token=` …) replaced by `***`.
- What the change reaches: the names of the functions and modules that depend on it.
- The tests that reach it, and the results of the test runs Claude Code made (counts, the names of tests
  that failed, and the test command, with secrets masked).
- What Claude Code did, without the conversation: the ticket, the files it read and edited, the
  commands it ran (secrets masked), and the tests that reach its change.

**Sent only when the AI review asks for it**

- One function's code at a time, at most 150 lines, secrets masked. Never from `.env`, `secret`,
  `credential` or private-key files. Every request is listed on the ticket. To turn this off, add
  `-e CODEWATCH_SHARE_CODE=0` to the `docker run` command.

**Read from Jira**

- The ticket's title and description, and those of earlier tickets the change conflicts with, read as
  the person viewing the panel, so Jira's permissions apply.
- That a suggested test was ticked, and when (not who ticked it). @mentions of people are sent as "@someone".

**Where it goes**

- Everything is stored in AWS (us-east-2, Ohio), separately for each Jira site. One site can never read
  another site's data.
- The AI review runs on Amazon Bedrock in the same region, using the open Qwen3 32B model, with Bedrock's
  zero data retention turned on. The data isn't used to train models.
- Masking catches common secret patterns, not every possible secret. Don't commit secrets to code.

**Limits**: each Jira site gets up to 10 AI reviews a day (UTC), and Code Watch runs at most 20 a day across all sites. After that, the panel still shows the
impact, the tests and the checks, and the AI review runs again the next day.

## Troubleshooting

| What you see | What to do |
|---|---|
| The panel says the backend can't be reached | Reload the page. If it continues, the service may be down; try again later. |
| The panel says there are no commits for the ticket | Check that the container runs (`docker ps`), and that the commit message or branch contains the ticket key. Then run `docker exec codewatch codewatch outbox /repo` to see what was sent. |
| `docker exec codewatch codewatch outbox /repo` shows `HTTP Error 401: Unauthorized` | The key is wrong or was revoked. Make a new key (step 2), then `docker rm -f codewatch` and start the container again with it. Waiting snapshots are sent once the key works. |
| `init` fails with `Permission denied: '/repo/.mcp.json'`, or the container sees an empty repository | Your Docker can't see that folder. Colima and some Docker setups share only your home folder: keep the repository under your home folder, or add the folder to Docker's file sharing settings. |
| `curl http://localhost:7337/health` gives no answer | Look at `docker logs codewatch`. Port in use: start it with another port (see step 3). On Apple chips with an old Docker, add `--platform linux/arm64`. |
| Claude Code doesn't call Code Watch | Run `/mcp` in Claude Code and check that `codewatch` is connected. If not, run the `init` command again and restart Claude Code. |
| Tests show as "not run" | Code Watch only knows about tests Claude Code ran, or that run with the pytest settings `init` added. Ask Claude Code to run the tests that reach the change. |
| The panel says the AI review limit was reached | The rest of the report is still current. The review runs again after midnight UTC. |
| Permission denied on `.mcp.json` or `AGENTS.md` during `init` | Run `init` with `--user "$(id -u):$(id -g)"` as shown, from the repository folder. |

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
