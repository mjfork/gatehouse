# gatehouse

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Run many Claude Code agents at once, and see only the decisions that need you.**

Start with the plugins: one queue for every agent's questions, and a fleet that builds your
tickets in parallel. Add the tracker when you want "done" to mean proven.

```bash
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash
```

Linux and macOS · needs [herdr](https://herdr.dev), [Claude Code](https://claude.com/claude-code)
and `jq` · [two levels](#the-solution) · [prerequisites](#prerequisites) ·
[what gets installed where](#what-gets-installed-and-where)

</div>

<!-- screenshot: docs/images/overview.png
     A herdr window mid-run: an orchestrator pane, three worker panes, and one footer
     (highlight ⚑ and the cache timer). -->

## The problem

You run several Claude Code sessions side by side. Then:

- **You become the poller.** One session is waiting on a question in a pane you aren't
  watching. You find out twenty minutes later, by clicking through tabs.
- **Parallel work is hand work.** Splitting a spec across sessions, giving each a worktree,
  feeding tickets one at a time and merging the results is a job in itself.
- **"Done" is a claim.** An agent says it's finished. Whether the tests passed, at which commit,
  and whether anyone independent looked, is up to you to check.
- **Tokens leak.** Sessions run on the most expensive model, carry every earlier ticket in their
  context, and re-read a cold cache at full price.

## The solution

gatehouse is two levels. Take the first, and add the second when you want it.

| | **Level 1: the plugins** (the default) | **Level 2: full** (`--full`) |
|---|---|---|
| **Questions** | Every session that needs you shows as `⚑ N` in every footer. `/needs-me` jumps to the next one. You answer in its pane | Questions become tracked items, sorted by how much work each holds up, shown in herdr's sidebar, and routed back to the session that asked |
| **Building** | `/cockpit:implement-with-herdr <spec>` builds a spec's tickets in parallel workers, each in its own worktree, on the cheapest model that can do it, with the skill stack you already use | A driver takes a program from a JIRA link or a sentence to verified: it charts it, gets each project specced and accepted, and runs the workers |
| **"Done"** | Every ticket merged, tests green, one final review | Stage gates refuse to move a ticket until the PR, a passing test run and an independent review are on record. Risky changes wait for your approval, with a written brief |
| **Seeing it** | Footers show cache time left, what fills each context, and your heaviest sessions | Plus a page per program and the needs-you list in herdr's sidebar |
| **Adds** | the [workbench](https://github.com/mjfork/workbench) plugins | the [trk](https://github.com/mjfork/trk) tracker and the [hx](https://github.com/mjfork/hx) router, plus uv and Python 3.12 |

## Level 1: the plugins

### Quick example

```bash
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash
```

Restart Claude Code and open a session in herdr. Its footer shows `cache` and `⚑`. Then:

```
# 1. Work as you do now, in as many sessions as you like. When one needs you,
#    ⚑ 1 appears in every footer. Jump to it:
/needs-me

# 2. Have a feature to build? Break it down with your own skills, for example
/mattpocock-skills:to-spec
/mattpocock-skills:to-tickets

# 3. Then build it in parallel:
/cockpit:implement-with-herdr docs/specs/billing.md

# 4. Or with a different stack, for this run only:
/cockpit:implement-with-herdr docs/specs/billing.md using superpowers
```

`implement-with-herdr` makes this session the orchestrator. It reads the tickets and their
dependencies once, gives each ticket the cheapest model that can do it, and groups the tickets
into lanes that can run at the same time. Each lane gets a worker in its own herdr tab and
worktree. Workers get one ticket at a time and start each from a cleared context. A worker's
questions go to the orchestrator first and reach your `⚑` only when the spec and tickets can't
answer them. Each lane merges as soon as it's done. One review runs over the whole branch at the
end, and you get a table of every ticket with what it cost.

### Your skill stack

Workers build with the stack you already use. cockpit knows these, and reads the installed skill's
own instructions every run, so a new version doesn't break it:

| Stack | Workers build with |
|---|---|
| [Matt Pocock's skills](https://github.com/mattpocock/skills) | `/mattpocock-skills:implement` |
| [superpowers](https://github.com/obra/superpowers) | `/superpowers:subagent-driven-development` |
| [agent-skills](https://github.com/addyosmani/agent-skills) | `/agent-skills:build` |
| [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin) | `/compound-engineering:ce-work` |
| [GSD](https://github.com/open-gsd/gsd-core) | `/gsd-execute-phase` |
| [Spec Kit](https://github.com/github/spec-kit) | `/speckit-implement` |
| [BMAD](https://github.com/bmad-code-org/BMAD-METHOD) | `/bmad-build` |
| none | Claude Code's own steps: failing tests for each criterion, make them pass, run the suite |

Which stack cockpit uses, first match wins:
1. a stack named in the prompt (`using superpowers`);
2. the stack the tickets came from (a superpowers plan is built with superpowers);
3. the default in `/config` (cockpit's `stack`). The installer sets it to `auto`, which means the
   first installed of Matt Pocock's skills and superpowers;
4. Claude Code's own steps.

A stack named in the prompt that isn't installed is reported, not quietly replaced.

### What you'll see

<!-- screenshot: docs/images/footer.png
     One session's footer, cropped tight. Highlight and label each part:
     cache 42m (cache-timer) · ⚑ 2 (herdr-jump) · heaviest sessions with their cache left
     (ctx-heavy) · the context bar (ctx-bar) · async (turn-mode). -->

<!-- screenshot: docs/images/ask.png
     A session ending its turn with a "⚑ Needs you" block: the question, numbered options,
     "Reply with". Highlight the Reply with line. -->

| Where | What it shows | From |
|---|---|---|
| **Footer: `cache 42m`** | Time until this session's prompt cache expires | cache-timer |
| **Footer: `⚑ 2`** | How many sessions are waiting on you. Click to go there | herdr-jump |
| **Footer: the session list** | Your heaviest sessions anywhere in herdr, each with its cache time left. Click to go | ctx-heavy |
| **Footer: the bar** | What fills this session's context, colored by source (file reads, shell output, subagents…) | ctx-bar |
| **Footer: `async`** | How this session ends its turns: a summary and a clear ask (async), or just stopping (real-time). Click to switch | turn-mode |
| **The end of a turn** | When a session needs you, a `⚑ Needs you` block: one question, numbered options and the exact reply to type. Answers can be a word | turn-mode |

### Shortcuts

| Command | Does |
|---|---|
| `/needs-me` | Jump to the next session waiting on you |
| `/needs-me-list` | The whole needs-you list: pick one, or dismiss one |
| `/jump` | A picker of every herdr pane; type to filter |
| `/jump <pane-id \| workspace \| words>` | Straight to a pane (`w8N:p2`), a workspace, or the one whose title matches |
| `/jump-back` | Back to where you just were |
| `/ctxbar` | What's filling this context, with the biggest chunks |
| `/lets-compact <what's next>` | Writes the best `/compact` (or `/clear`) for what you'll do next |
| `/cockpit:implement-with-herdr <spec> [using <stack>]` | Build a spec's tickets in parallel workers, at the lowest cost |
| `/cockpit:orchestrate` | The rules for splitting any implementation into parallel lanes, one worktree and tab each |

The footer is clickable too: `⚑ N` opens the list, any pane id goes to that pane, and the
turn-mode label switches modes.

**Optional: review an agent's PR with `vet`.** `vet` maps a PR by the decisions it made, fixes
what it finds and confirms before merge. It's a separate plugin from the same marketplace:
`claude plugin install vet@mjfork`, then `/vet:map`, `/vet:address` and `/vet:verify`, or
`/cockpit:vet-with-herdr <pr> <pr>…` for several at once.

## Level 2: full

```bash
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash -s -- --full
```

This adds the tracker (trk) and the router (hx). Everything in level 1 stays.

### Quick example

**1. Open a workspace in herdr for the work.**

**2. Bring the work in.** In a Claude Code session in that workspace:

```
/trk-create-program https://jira.example.com/browse/PROJ-123
```

A link to a JIRA or Azure DevOps ticket, or a plain description:
`/trk-create-program Move billing to the new payments API`. The session reads what it can, asks
what it can't, and charts the program with you: the problem, a checkable destination, the
decisions still open, and the projects. It ends by naming the program's id.

**3. Drive it.**

```
/trk-drive-program tr-ab12c
```

This session becomes the program's **driver**. It resolves decisions, gets each project specced
and reviewed, starts a worker session for each ticket in its own worktree, watches them, and keeps
going until every line of the destination is checked off.

**4. Answer what reaches you.** Questions land in herdr's sidebar and as `⚑ N`, most urgent first.
Answer in the asking session, and the router wakes it with a one-line note once its pane is idle
and its input box is empty, so it never types over you.

That's the whole loop. You never call the tracker or the router yourself: the sessions do.

### How work moves

Everything the fleet does is an item in the tracker, and each kind of item has its own path to
"done". You can follow any of them on the program's page or by asking the driver.

| Item | What it is | How it gets to done |
|---|---|---|
| **Program** | The work you brought in: a destination written as checkable statements, plus notes and open questions | Closes only when every child is closed and each destination line has proof: a passing release run, or your own sign-off on lines that name you |
| **Project** | One slice of the program you could see working, with a spec: problem, solution, user stories, decisions, testing, out of scope | Its spec must be **accepted by a session that didn't write it**; then its tickets are cut, built and closed |
| **Ticket** | One agent session's worth of work, with acceptance criteria and dependencies. It sits under a project, or straight under the program when it is its own spec | Moves through five gates (below) |
| **Decision** | A question to settle: research, a prototype or a grilling | Closes with a written resolution, which later work cites |
| **Question for you** | An *ask*: one question, a recommendation and numbered options | Blocks the item it's under until you answer or it's withdrawn |
| **Findings ticket** | Work whose result is findings, not code: an audit, a review, a diagnosis | framed → specd → reviewed → verified, with the findings checked by someone else |

### A ticket's five gates

```
framed ──▶ specd ──▶ built ──▶ merged ──▶ verified
```

| Gate | Opens when |
|---|---|
| **specd** | The ticket is complete enough to build: its own spec, or the project's spec, has been accepted by an independent session |
| **built** | A PR (or "no repo change") and a passing test run are recorded at the same commit, and every real choice the builder made is logged |
| **merged** | The change is rated for risk and has the review its rating requires (below), and the merge is recorded |
| **verified** | Every acceptance criterion has its own passing check, at a commit that contains the merge |

A gate that isn't met refuses and names what's missing. "I'm done" never opens one.

### Independent review, built in

The tracker checks *who* recorded each piece of evidence, not just that it exists:

- A spec is accepted by a session that wrote none of it.
- A build is audited by a separate session. An auditor reads the builder's logged choices and rules
  on each one: sound, risky or wrong. Every risky or wrong ruling is fixed or settled before the
  merge.
- Findings are checked by a session that didn't write them.
- A subagent shares its parent's session, so it can never review its parent's work. Independence
  needs a separate session.
- Only a person can approve a RED change. An agent that records an approval is refused.

### Merging by risk

Each repo has a `.trk/blast-radius` file that maps paths to risk: for example,
`RED migrations/**` or `YELLOW src/billing/**`. Before a ticket merges, its diff is rated against
that file, and the rating decides how much review it needs:

| Rating | Merges after | Your attention |
|---|---|---|
| **GREEN** | Green CI | None |
| **YELLOW** | Green CI plus an independent audit, with every finding fixed or settled | None, unless the audit raises a question |
| **RED** | All of the above, plus **your** approval | One question in your queue, with a written brief |

A RED change reaches you with a nine-part brief instead of a diff: the decision, what changes and
why, why it's RED, the impact if it's wrong, the evidence, the rollback, the criteria to approve
or hold, where to look, and a recommendation. A change to the `.trk/blast-radius` file itself is
always RED.

**Keep RED small.** Every RED change waits for you, so a wide RED map fills your queue and slows
the whole fleet. Mark RED only what you would truly want to approve yourself: schema and
migrations, auth and secrets, money, and the map itself. Make the code that's merely important
YELLOW, so an independent audit covers it without you. Files the map doesn't name are GREEN.

### What level 2 adds to what you see

<!-- screenshot: docs/images/needs-you.png
     herdr's left sidebar with the needs-you list: three panes waiting, sorted by urgency.
     Highlight the list and the top row. -->

<!-- screenshot: docs/images/driver.png
     The driver pane mid-cycle: its status of workers and items, next to two worker panes.
     Highlight the worker names, which match the items they hold. -->

| Where | What it shows |
|---|---|
| **herdr's left sidebar** | The needs-you list: every pane waiting on you, most urgent first, ranked by how much work each question holds up |
| **The driver's pane** | Each worker, the item it holds, and what moved since the last cycle |

| Command | Does |
|---|---|
| `/trk-create-program <link or text>` | Bring work in and chart it |
| `/trk-drive-program <id>` | Drive a program to done |

## Token efficiency

Running a fleet is cheap only if every session is.

**Both levels:**
- **The cheapest model that will pass first time.** Haiku at low effort for config, renames and
  boilerplate; Sonnet at medium for a normal feature or fix; Opus at medium only for design
  judgment, concurrency, security, migrations and bugs of unknown cause. Higher effort costs more
  for no better result, so nothing starts above medium.
- **Fresh workers between tickets.** A worker is cleared before its next ticket, so no ticket
  carries another's context. Clearing is free; compacting re-reads everything.
- **Workers compact early.** Workers start with auto-compact far below the window limit, so each
  turn re-sends less context.
- **A guard on expired caches.** cache-timer shows a confirm card before a prompt re-sends an
  expired cache at full price, and can write a handoff note just before a big session's cache
  expires.
- **See where tokens go.** ctx-bar shows what fills a context; ctx-heavy shows which sessions are
  heaviest and how long each one's cache has left. implement-with-herdr reports what each ticket
  cost.

**Level 2 adds:**
- **Timers that respect the cache.** The prompt cache lives 60 minutes. The driver's cycles run at
  50 minutes or less, so they stay warm, or 4 hours or more. A cold cycle re-reads the whole
  context at full price: about $1.70 at 300k tokens.
- **Idle when only you block.** When every open path waits on a person, the driver stops cycling
  and sets one long fallback timer.
- **No model in the plumbing.** The router runs no model and never polls: it wakes when the
  tracker's change feed moves.

## Design philosophy

1. **Human attention is the scarcest resource. Spend it only on decisions only a human can
   make.** Whatever an agent can settle from the spec, the code or the evidence, it settles: a
   worker asks the orchestrator, the orchestrator reads the spec, and only what's left reaches
   you, ready to answer cold. An ask an agent could have answered is a bug. Interrupting someone
   is the worst way to spend their attention, so nothing types into a pane while you're using it.
2. **Give agents a way to verify their work.** "Done" is a check that can fail, run by someone
   other than the author, tied to exactly what shipped. The gates read the evidence, a subagent
   can't review its parent, and the tools are pinned to commits that passed together.
3. **Waste is a defect.** Tokens, waits and wake-ups all count, and each has a number: the
   cheapest model that passes first time, workers cleared between tickets, timers that respect
   the cache, and no model in the plumbing.
4. **Small parts, written contracts.** trk holds the state and calls no one, hx routes and holds
   nothing, and the plugins read only herdr and their own files. They meet through a change feed
   and schemas that are written down and checked.
5. **Fit under how people already work.** Your skill stack, your prompts and your habits stay.
   gatehouse adds the layer that's missing: how work runs in parallel and how questions reach you.
6. **Value at every step.** The plugins are useful on day one. The tracker comes when its rigor
   pays for itself, not before.
7. **Write for the reader who wasn't there.** Asks, handoffs and docs stand alone, because the
   person or agent who reads them later wasn't in the room.
8. **What running it teaches goes back into the product.** Lessons from running the fleet become
   defaults, like the trk permission question and "keep RED small", so nobody else has to learn
   them the hard way.

## How it compares

| | gatehouse level 1 | gatehouse level 2 | herdr alone | An issue tracker (GitHub Issues, Linear) |
|---|---|---|---|---|
| Runs many agent sessions side by side | ✅ via herdr | ✅ via herdr | ✅ | ❌ |
| Tells you which session is waiting on you | ✅ `⚑ N` | ✅ sorted by urgency | ⚠️ pane status only | ❌ |
| Builds a spec's tickets in parallel workers | ✅ | ✅ | ❌ | ❌ |
| Works with your skill stack | ✅ | ✅ | ✅ | n/a |
| Breaks outside work into a tree agents can work | ❌ your skills do it | ✅ | ❌ | ⚠️ by hand |
| Gates that need evidence before "done" | ❌ | ✅ | ❌ | ❌ |
| An answer wakes the asking session | ❌ you answer in its pane | ✅ | ❌ | ❌ |
| Needs | herdr, Claude Code, jq | plus uv and Python 3.12 | herdr | a hosted account |

**Use gatehouse when** you have more work than one session can carry, and you want to spend your
attention on decisions, not on supervision.

**It's not the best fit when** you run one session at a time, you don't use herdr, or your team
needs a shared hosted tracker (level 2's tracker is one SQLite file per machine).

## Install

### Prerequisites

| Needs | For | Check | Get it |
|---|---|---|---|
| git | both levels | `git --version` | preinstalled on most systems |
| python3 (any) | both levels: reads `versions.toml` | `python3 --version` | preinstalled on macOS and most Linux |
| herdr | both levels | `herdr --version` | [herdr.dev](https://herdr.dev) |
| Claude Code, logged in | both levels | `claude --version` | [claude.com/claude-code](https://claude.com/claude-code) |
| jq | both levels: the needs-you queue | `jq --version` | `brew install jq`, or your package manager |
| Python 3.12 or newer, on PATH | level 2 | `python3.12 --version` | macOS: `brew install python@3.12` (the system `python3` is 3.9) |
| uv | level 2 | `uv --version` | `brew install uv`, or [docs.astral.sh/uv](https://docs.astral.sh/uv/) |
| GitHub CLI, logged in | level 2, for repos on GitHub | `gh auth status` | `brew install gh`, then `gh auth login` |

On a Mac: `brew install jq` for level 1, or `brew install jq uv python@3.12 gh` and `gh auth login`
for level 2, plus herdr and Claude Code.

### Install

```bash
# Level 1: the plugins
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash

# Level 2: full
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash -s -- --full

# See every step first, changing nothing
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash -s -- --dry-run
```

The installer clones itself into `~/.local/share/gatehouse/gatehouse` and runs from there. To read
it before running it:

```bash
git clone https://github.com/mjfork/gatehouse ~/.local/share/gatehouse/gatehouse
~/.local/share/gatehouse/gatehouse/install.sh --dry-run
~/.local/share/gatehouse/gatehouse/install.sh            # add --full for level 2
```

Level 1 asks nothing. Level 2 asks one question: may sessions run `trk` without a permission
prompt? Say yes. Sessions run trk constantly, and without the rule Claude Code asks you about every
call. Yes adds `Bash(trk *)` to `~/.claude/settings.json`, which covers trk and nothing else.
`--allow-trk` answers yes up front; with no terminal to ask on, it leaves the rule out and says how
to add it.

It ends with a summary box: each part as installed, updated, current or skipped, then what to do
next, where the clones and the log are, and how to uninstall. Run it again at any time: it skips
anything already at its pin.

**Moving up:** run the installer again with `--full`. Updates keep the level you chose.

**Check it worked:**

```bash
~/.local/share/gatehouse/gatehouse/install.sh --verify
```

This checks what your level needs (herdr, jq and the plugins; at level 2 also Python, trk and hx
at their pins, the router's service, `gh` and your PATH) and changes nothing. If you need help,
paste its output. Then restart Claude Code, open a session in herdr, and look for the footer with
`cache` and `⚑`.

**On Windows**, use WSL2 (untested). herdr and the installers are bash and Unix.

### What gets installed, and where

Everything goes under your home folder. Nothing needs `sudo`. Level 1 installs the lines marked
**1**; level 2 adds the rest.

```
~/.local/share/gatehouse/                   the clones, checked out at the pins in versions.toml
├── gatehouse/                          1   this repo, and the installer
├── workbench/                          1   the plugins (Claude Code installs from here)
├── trk/                                    the tracker ┐ keep these: Claude Code's hooks
└── hx/                                     the router  ┘ run scripts from them

~/.claude/plugins/                      1   the mjfork marketplace (→ the workbench clone) and
                                            cockpit, ctx-bar, ctx-heavy, cache-timer, herdr-jump,
                                            turn-mode; cockpit's build stack set to auto
~/.local/state/gatehouse/               1   the level, the commit each part is at, install.lock,
                                            and install-<time>.log for every run
~/.herdr-queue/, ~/.claude/ctx/         1   the plugins' small state files

~/.local/bin/
├── trk, hx                                 commands, installed by uv (the sessions use them)
└── claude-worker                           how worker sessions start: Claude Code with early
                                            auto-compact (Linux also gets launch-guard.sh)
~/.local/share/uv/tools/{trk,hx}/           their Python environments, managed by uv
~/.claude/skills/trk, trk-create-program,
  trk-drive-program                         what teaches sessions the tracker and the program loop
~/.claude/settings.json                     trk's hooks, which keep claims alive; Bash(trk *) in
                                            permissions.allow, if you said yes
~/.claude/plugins/ (hx@hx)                  the hx plugin, read from the hx clone: the /hx:hx-work
                                            skill and hooks that tell a session about a hold when
                                            prompted, warn on a stale checkout and, on Linux, guard
                                            memory on Bash. Without `claude plugin`, these go in
                                            settings.json and the skill is /hx-work
~/.config/hx/config.toml                    the router's settings (a starter, only if none exists)
~/.config/herdr/config.toml                 three keys changed so herdr shows the needs-you list,
                                            with a config.toml.bak-hx-* backup beside it (skip
                                            with install.sh -- --no-sidebar)
~/Library/LaunchAgents/com.hx.watch.plist   the router's background service on macOS
~/.config/systemd/user/hx.service           …or on Linux
~/.local/share/trk/                         your data: the tracker's SQLite store
~/.local/state/hx/                          the router's inbox, logs and hold file
```

Level 1 runs no background process. Level 2 runs one, the router, which uses no model and doesn't
poll. Replaced skills and scripts are backed up to `~/.local/share/{trk,hx}-skill-backups/`.

### Optional: the status line

workbench also includes a status line for the bottom of every Claude Code session: where you are,
the model, how full the context is (measured against the auto-compact level), your session and
weekly usage with their reset times, the cost, and which login you're on.

```
/Users/…/myapp [myapp] Sonnet 5.5 ctx 19% (184k/967k)
session 37% (resets 4:02 PM CDT) · week 21% (resets Sat 1:22 AM CDT) · $3.42
alex@example.com · Example Co
```

It's a plain script, not a plugin, so the installer leaves it alone. To use it:

```bash
cp ~/.local/share/gatehouse/workbench/statusline/statusline.sh ~/.claude/statusline.sh
```

Then add this to `~/.claude/settings.json`:

```json
"statusLine": { "type": "command", "command": "bash \"${CLAUDE_CONFIG_DIR:-$HOME/.claude}/statusline.sh\"" }
```

Set `STATUSLINE_TZ` (for example `America/Chicago`) to pin the time zone. To remove it, delete the
`statusLine` entry.

### Installer options

| Option | Does |
|---|---|
| `--full` | Level 2: add the tracker and the router to the plugins. Later runs keep it; `--no-hx`, `--me`, `--allow-trk` and options after `--` imply it |
| `--dry-run` | Print every step and change nothing |
| `--verify` | Check an existing install and change nothing; paste its output when asking for help |
| `--plugins LIST` | Choose the plugins, e.g. `--plugins cache-timer,herdr-jump` |
| `--force` | Reinstall everything, and replace installed skills that differ from the pinned copy (old copies are backed up) |
| `--src DIR` | Where the clones go (default `~/.local/share/gatehouse`) |
| `--uninstall` | Remove what was installed; your clones, data and config stay |
| `--verbose` | Show each tool installer's own output (it always goes to the log) |
| `--quiet` | Print errors only |
| `--no-gum` | Plain output, even when [gum](https://github.com/charmbracelet/gum) is installed |
| **Level 2 only** | |
| `--allow-trk` / `--no-allow-trk` | Answer the permission question up front |
| `--me NAME` | Your name in the tracker and router, for a new store (default: your user name) |
| `--no-hx` | The tracker without the router |
| `--no-plugins` | Leave Claude Code's plugins alone |
| `--easy-mode` | Add `~/.local/bin` to PATH in `~/.zshrc` and `~/.bashrc` if it's missing |
| `-- <args>` | Pass options to the router's installer, e.g. `-- --no-sidebar` |

## Updating

Run the install one-liner again, without `--full` even at level 2: updates keep your level.

```bash
curl -fsSL "https://raw.githubusercontent.com/mjfork/gatehouse/main/install.sh?$(date +%s)" | bash
```

It fetches the newest gatehouse, updates whatever has a new pin, and skips the rest. The tools are
installed as copies, so they change only when you rerun the installer. That way, the set you run
is always one that was tested together.

If an update changes skills, the run may stop with "Nothing was changed", because your older
installed copy counts as different. If you didn't edit those skills yourself, rerun with
`-s -- --force` after `bash`. The old copies are backed up either way.

## Architecture

**Level 1** is plugins inside each Claude Code session, and herdr:

```
 ┌──────────────── herdr: workspaces, tabs, panes ────────────────┐
 │                                                                 │
 │  your session ──/cockpit:implement-with-herdr──▶ orchestrator   │
 │                                                   │  one tab +  │
 │                                                   ▼  worktree   │
 │                                      worker w1   worker w2  …   │
 │                                    (your stack's build skill)   │
 │                                                                 │
 │  every footer: cache · ⚑ N · heaviest sessions · context bar    │
 └───────────────────────────────▲─────────────────────────────────┘
       turn-mode: a turn that     │ herdr-jump counts them
       needs you ends in ⚑ ──────▶ ~/.herdr-queue
```

**Level 2** adds the tracker and the router underneath:

```
            ┌──────────── you ────────────┐
            │ needs-you list · footer ⚑ · │
            │ the session that's asking   │
            └──────▲───────────────┬──────┘
         questions │               │ answers
                   │               ▼
 ┌────────┐ change feed + JSON ┌────────┐  herdr CLI   ┌──────────────────────────┐
 │  trk   │◀──────────────────▶│   hx   │─────────────▶│ herdr: workspaces, panes │
 │ work,  │                    │ router │  wakes panes │ driver + worker sessions │
 │ gates, │◀───── trk CLI ─────┤        │              │ with the workbench       │
 │ asks   │  (sessions claim,  └───┬────┘              │ plugins in their footers │
 └────────┘   record evidence,     │ needs-you queue   └──────────────────────────┘
              ask questions)       ▼
                            workbench herdr-jump (⚑ N)
```

| Part | Level | What it does | You use it through |
|---|---|---|---|
| [workbench](https://github.com/mjfork/workbench) | 1 | Claude Code plugins: the footer, the needs-you queue, the shortcuts and cockpit's parallel builds | the footer and the `/` commands |
| [trk](https://github.com/mjfork/trk) | 2 | The tracker: programs, specs, tickets, claims, stage gates, questions and evidence, in one SQLite file per machine with an append-only journal | the `/trk-…` commands; sessions run the CLI |
| [hx](https://github.com/mjfork/hx) | 2 | The router: a background service that delivers questions and wakes the sessions that asked | nothing; it runs on its own |

[docs/how-it-fits.md](docs/how-it-fits.md) covers what each part reads and writes, and the written
contracts between them.

## Troubleshooting

### `herdr is required` / `claude is required` / `jq is required`
Install it and make sure it's on your PATH. On a Mac, `brew install jq`.

### No footer, or `/needs-me` doesn't appear
Restart Claude Code so it loads the plugins, and check that `claude plugin list` shows cockpit,
ctx-bar, ctx-heavy, cache-timer, herdr-jump and turn-mode. The footer needs a session inside herdr.

### `⚑` never counts a waiting session
The session has to end its turn with a `⚑ Needs you` block, which turn-mode asks for in async mode.
Check the footer says `async`, not `real-time`; click it to switch.

### `… Nothing was changed. Run again with --force …`
Your installed skills differ from the new pinned copies. After an update this is normal: the older
installed copy counts as different. If you didn't edit those skills, rerun the one-liner with
`-s -- --force` after `bash`. The old copies are backed up either way.

### `… has local changes; commit or stash them first`
The installer won't overwrite edits in one of its clones under `~/.local/share/gatehouse`. Commit
or stash them, or install to a fresh folder with `--src DIR`.

### `another gatehouse install is running`
Two installs can't run at once. Wait for the other one to finish. A lock left by a run that died is
taken over automatically.

### `this script needs bash`
Pipe the one-liner to `bash`, not `sh`.

### Something else failed
Every run writes a log to `~/.local/state/gatehouse/install-<time>.log`, and a failure prints its
last 25 lines and the path. Run `install.sh --verify` too, and send both when you ask for help.

### Level 2: `python 3.12 or newer is required`
macOS's `python3` is 3.9. Run `brew install python@3.12`, open a new shell, and run the installer
again. A Python that only uv manages doesn't count: the installers look on your PATH.

### Level 2: sessions report `trk: command not found`
uv's tool folder isn't on your PATH. Run `uv tool update-shell` (or rerun the installer with
`--easy-mode`), open a new shell, and restart the sessions.

### Level 2: questions don't reach the sidebar
Check the router's service is running:
- **macOS:** `launchctl print gui/$(id -u)/com.hx.watch`
- **Linux:** `systemctl --user status hx`

Its log is `~/.local/state/hx/watch.log`. Restart it with
`launchctl kickstart -k gui/$(id -u)/com.hx.watch` on macOS, or `systemctl --user restart hx` on
Linux.

### The plugins follow GitHub, not the pin
You already had an `mjfork` marketplace from another source, and the installer left it alone. To
pin it, run `claude plugin marketplace remove mjfork`, then the installer again.

## Limitations

- **herdr is required.** The queue, the footer and the parallel workers all live in herdr.
- **Claude Code only.** The sessions, skills, hooks and plugins are built for Claude Code.
- **Level 1 doesn't break work down.** cockpit builds from a spec and tickets you've already made
  with your own skills; it never writes them.
- **Level 1 answers happen in the pane.** You jump to the session and answer there. Answering from
  the queue and having the agent woken is level 2.
- **One machine.** Level 2's tracker keeps one store per machine. There's no shared server, and no
  team view of the same tickets.
- **It reads upstream tickets; it doesn't write back to them.** `/trk-create-program` takes a JIRA
  or Azure DevOps link as input, through whatever access your session has. Status doesn't sync
  back.
- **Windows is untested.** Use WSL2.
- **The router's `hx` command shares its name with the Helix editor's `hx`.** You never type it,
  but if you use Helix, check which one comes first on your PATH.

## FAQ

### Which level should I start with?
Level 1. It needs nothing beyond herdr, Claude Code and jq, changes nothing about how you work,
and stops you hunting for the session that's waiting. Add `--full` when you want programs, gates
and independent review.

### Do I have to change my skills or prompts?
No. cockpit builds with the stack you already have, and level 2's skills teach sessions the
program loop without replacing the others.

### Can I use a different skill stack for one build?
Yes: `/cockpit:implement-with-herdr <spec> using <stack>`. To change the default, set cockpit's
`stack` in `/config`.

### Does it cost tokens when nothing is happening?
No. The plugins and the router run no model. At level 2, when only you are blocking, the driver
idles on one long fallback timer instead of cycling.

### Where does my data live?
On your machine. Level 1 keeps small state files in `~/.herdr-queue` and `~/.claude/ctx`; level 2's
tracker is `~/.local/share/trk`. Nothing is sent anywhere.

### What happens to a worker that stalls mid-ticket?
At level 1, the orchestrator waits on every worker; when one's context stops advancing, it reads
that pane to see why. At level 2 a worker's claim is also a lease: when the session stops renewing
it, the lease lapses, and the driver gives the ticket to a new worker.

### How many workers run at once?
At level 1, at most six, or three when the machine is short of memory or busy. At level 2, as many
as the program's charter allows.

### How do I uninstall?
Run `~/.local/share/gatehouse/gatehouse/install.sh --uninstall`. Your clones, data and config stay.
It prints the commands that remove the plugins and the clones.

## About contributions

Issues are welcome. See each repo for how it takes changes.

## License

MIT. See [LICENSE](LICENSE). trk, hx and workbench each carry their own MIT license.
