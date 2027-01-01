# Step 00: Readiness Check — Notes

## My machine and tool versions

| Tool | Version |
| --- | --- |
| Node.js | v24.22.3 (upgraded from v22.19.0 during this step) |
| npm | 11.19.1 |
| git | 2.50.1.windows.1 |
| Cloudflare CLI (`npx cf --version`) | 1.4.0 |
| Wrangler (`npx wrangler --version`, now replaced by `cf`) | 4.171.1 |
| OS / shell | Windows 11, PowerShell |

Note: Node.js was upgraded with `winget install OpenJS.NodeJS.24`. Any terminal opened
before the upgrade kept the old PATH and reported v22 until it was restarted.

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | In progress | Fork cloned, commit/tag/push still to do |
| 2. The terminal | Yes | `node`, `npm`, `git` and `npx wrangler` all print a version; set and read `STOCKROOM_ENV` in PowerShell. An environment variable lives in the running process, so a newly opened window does not have it |
| 3. Reading TypeScript | Yes | Predicted the Zod failure (`int()` rejects 2.5 before any request), that `await` waits on `fetch`'s promise, and that a 404 returns `ok: false` with the status in the message |
| 4. HTTP, JSON and APIs | Yes | Read status line, `content-type` and JSON body from `curl.exe -i https://api.github.com/repos/panaversity/learn-mcp` |
| 5. SQL basics | Yes (second try) | Read 19.2 and 19.3. Learned to read a query in execution order (`FROM` → `JOIN` → `WHERE` → `GROUP BY` → `SELECT`), and that `JOIN` adds columns, `WHERE` keeps matching rows, `GROUP BY` collapses into one row per group. Predicted the test query: `Karachi Foods | 500` |
| 6. Keeping secrets safe | Yes | `.dev.vars` locally (git-ignored, with `.dev.vars.example` committed as placeholders); `wrangler secret put NEON_URL` in production; on a leak, rotate — make a new key and revoke the old one — before any git cleanup, because deleting the commit cannot un-leak it |
| 7. Working with Claude in a Claude project | Yes (adapted) | I build with OpenCode instead of a Claude project: `AGENTS.md` gives the agent the bootcamp rules (including never commit or push), and the bootcamp skills `build-mcp-server`, `build-mcp-app` and `build-mcpb` are available. Checked what the agent can really reach: the folder, the network and `npx`, and — because GitHub credentials are cached on this machine — `git push` too, so the never-commit rule is a rule, not a wall. A Claude (and ChatGPT) account is still needed from Step 01 as the test client |

## Bootcamp skills

The `work-checker` and `practice-questions` skills are available to my OpenCode agent
(they live in `.claude/skills/`, sourced from `skills/`). Their self-tests were run:

- `work-checker`: 35 of 38 tests pass; the failing three (`--run reports a passing
  typecheck`, `a saved report carries a valid seal`, `a review below the seal doesn't
  count as an edit`) fail on this Windows machine.
- `practice-questions`: the self-test crashes on Windows while cleaning up a temporary
  file (`FileNotFoundError` on `mock-c/my-answers.md`).

Both look like Windows path issues in the bootcamp's own scripts, not a gap in my
setup; the skills themselves are installed and work. Reported to the bootcamp as a bug.

## Reflection

- **What I learned:** Overall it's a good starting point — I set up my fork and tools (Node 24, `cf`) and worked through the seven readiness checks.
- **What was hard and how I got past it:** SQL was the hard part, especially reading JOIN queries; I read the suggested 19.2 section of the Agent Factory book and traced the queries step by step.
- **What I will learn next on my own:** I will practise SQL queries more, side by side with the steps.
