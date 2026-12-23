# sdd-toolkit

Moova's **Spec-Driven Development** toolkit. It bundles the agents, skills and slash
commands for the OpenSpec workflow so any repo can share the exact same setup, and
pull updates centrally when the toolkit changes.

## Prerequisites

- **Node >= 18** (to run the installer via `npx`).
- **OpenSpec CLI** — the OpenSpec commands this toolkit ships need it installed. See the docs at
  <https://openspec.dev/>, or install it directly:

  ```bash
  npm install -g @fission-ai/openspec@latest
  ```

## What it ships

| Category | Assets |
|----------|--------|
| **Agents** | `spec-reviewer` — independent reviewer of an OpenSpec change (the plan), run by default; `code-reviewer` — independent reviewer of the implementation diff (the code), also run by default, and the criteria `/review-pr` applies to an existing PR |
| **Skills** | `openspec-propose`, `openspec-apply-change`, `openspec-archive-change`, `openspec-explore`, `sdd-usage-report` (measured time/token/dollar cost of a session or cycle), `sonar-check` (predicts the SonarQube Cloud quality gate before you push) |
| **Commands** | `/ticket` (idea → grounded draft → create ticket), `/implement` (ticket → branch → OpenSpec → spec review → code → code review → PR), `/usage-report` (what a cycle cost), `/daily` (what you did on a day, for the daily), `/review-pr` (independent review of an existing GitHub PR, by Claude or another AI CLI), `/opsx:*` |
| **Tickets** | Per-system profile + template. Natively supported: `jira`, `trello` (default: `jira`). Any other value installs a generic fallback you wire up by hand. |
| **Scaffold** | `openspec/config.yaml` starter (copied once, you fill it in) |

## The workflow

The assets encode one chain, from a plain-language idea to an open PR. Two **independent,
fresh-context reviews** frame the implementation — `spec-reviewer` validates the *plan* before
any code is written, and `code-reviewer` validates the *code* before it becomes a PR (both run
**by default**, skipped only when a change is both small and mechanical). The flow **stops for a
human** (🛑) only where a person adds something: once in `/ticket` (the draft) and twice in
`/implement` (the plan, then the result). Everything else — the branch name, whether a review
runs, fixing a reviewer's findings — it decides, reports, and keeps going.

```mermaid
flowchart TD
    A([Idea in plain language]) --> T1["/ticket &lt;idea&gt;"]

    subgraph TICKET["/ticket — draft &amp; create the ticket"]
        T1 --> T2["Clarify the idea<br/>(ask if ambiguous)"]
        T2 --> T3["Ground it in the codebase<br/>read CLAUDE.md/AGENTS.md + explore real modules"]
        T3 --> T4["Draft using ai-specs/ticket-template.md<br/>+ resolve metadata (project, type, sprint, labels)"]
        T4 --> T5{{"🛑 Human approves the draft<br/>and its metadata, together"}}
        T5 -->|requests changes| T4
        T5 -->|approves| T6["Create via ai-specs/ticket-system.md"]
    end

    T6 --> K([Ticket created: key + URL])
    K --> I1["/implement &lt;key&gt;"]

    subgraph IMPL["/implement — implement the ticket"]
        I1 --> I2["Read the ticket<br/>(ai-specs/ticket-system.md)"]
        I2 --> I3["Pre-flight git<br/>clean tree, fetch default branch"]
        I3 --> I5["git checkout -b &lt;branch&gt;<br/>from origin/default — includes the key<br/>(name derived, not confirmed)"]
        I5 --> I6["/opsx:propose<br/>proposal.md · design.md · tasks.md"]
        I6 --> I7["spec-reviewer<br/>independent review of the PLAN<br/>(fresh context, runs by default)"]
        I6 -.->|"small + mechanical change"| I8
        I7 --> I8{{"🛑 Human approves the artifacts<br/>(opened for reading, review in hand)"}}
        I8 -->|requests changes| I6
        I8 -->|approves| I9["/opsx:apply<br/>implement tasks, [ ]→[x]"]
        I9 --> I10b["code-reviewer<br/>independent review of the CODE/diff<br/>(runs by default) + /security-review<br/>on sensitive surface · findings fixed"]
        I9 -.->|"small + mechanical change"| I10
        I10b --> I10{{"🛑 Human approves the result<br/>(reviews and open decisions in hand)"}}
        I10 -->|requests changes| I9
    end

    I10 -->|approves| P2["lint · commit · push · open PR<br/>in one pass, per the repo's conventions"]
    P2 --> PR([PR opened])
    P2 -.-> AR["/opsx:archive<br/>(once the change is done)"]

    style TICKET fill:#eef6ff,stroke:#4285f4
    style IMPL fill:#f0fdf4,stroke:#34a853
    style T5 fill:#fff4e5,stroke:#f5a623
    style I8 fill:#fff4e5,stroke:#f5a623
    style I10 fill:#fff4e5,stroke:#f5a623
```

The reviews feed back: an `APPROVE-WITH-CHANGES` / `REJECT` verdict loops back to fix the
artifacts (spec) or the code before asking for approval. Creating the ticket and opening the PR
are outward-facing — the flow never does them without your say-so: approving the draft creates
the ticket, and approving the result commits, pushes and opens the PR in one pass.

**Want a gate back?** The automatic steps are defaults, and the commands defer to the repo. Write
the confirmation you want into that repo's `CLAUDE.md` / `AGENTS.md` and the flow honors it:

```markdown
## SDD workflow
- Confirm the branch name before creating it.
- Ask before running the code review.
```

**Reading the plan.** At the artifact gate `/implement` opens `proposal.md`, `design.md` and
`tasks.md` instead of printing their paths (with `open` / `xdg-open` / `start`, or the command
the repo's `CLAUDE.md` names). When the session has an artifacts connector it also publishes one
private review page with the three documents and the reviewer's verdict.

**Context cost.** Every turn re-reads the whole conversation before it, so implementing in the
session that fetched the ticket and explored the codebase pays for all of that on every turn.
At the artifact gate, `openspec/changes/<name>/` is already the complete handoff, so `/implement`
mentions there — once, without waiting on it — that you can continue in a new session with
`/opsx:apply <change-name>`. Approve in place and it keeps going in the same session.

## What you did yesterday

`/daily` rebuilds a day from git history and the ticket system, as a short summary to read out at
the daily: what you worked on, what reached dev, what reached production, and tickets you created.

```bash
/daily              # the previous working day (on Monday, the Friday before)
/daily 2026-09-25   # a specific day
```

It is read-only. It covers the current repo plus any listed in a "Daily repos" note — in the
repo's `CLAUDE.md` / `AGENTS.md`, or in a personal `CLAUDE.local.md` / `~/.claude/CLAUDE.md`, since
which repos you touch is often personal. Paths are relative to the repo root; a listed repo that
isn't cloned on this machine is skipped and mentioned, not an error:

```markdown
## Daily repos
- `../api_go`
- `../web-app`
```

Each repo's dev and production branches are configurable in that repo's `CLAUDE.md` / `AGENTS.md`:

```markdown
## Environment branches
- dev: `dev`
- production: `master`
```

Without that note it defaults to the first existing of `dev`/`develop`/`development`/`staging` and
`master`/`main`/`production`, and offers to record what it found (in the current repo only). The ticket query comes from the "Listing recent activity" section of `ai-specs/ticket-system.md` —
without one, the summary is from git alone.

## Reviewing an existing PR

`/review-pr` reviews a pull request that is already on GitHub — yours or a teammate's, from
`/implement` or not — with the same criteria as `code-reviewer`. It checks the PR's head out in a
throwaway worktree (your branch and working tree are untouched), reviews the diff against the
approved OpenSpec change if the PR has one, or against the PR description if not, and shows the
report. Posting it to the PR (summary, or summary + inline comments) is offered, never automatic,
and always as a plain comment — it never approves or requests changes.

```bash
/review-pr 123                    # a PR by number (or URL)
/review-pr                        # the PR of the current branch
/review-pr 123 --reviewer=codex   # a different reviewer, this run only
```

Requires the `gh` CLI, authenticated. **Claude reviews by default.** For a second opinion from a
different model, set the reviewer in the repo's `CLAUDE.md` / `AGENTS.md`:

```markdown
## PR review
- reviewer: `codex`
```

Known values are `claude`, `codex`, `gemini` and `cursor` (that CLI must be installed); any other
value is run as a shell command that reads the prompt on stdin. External CLIs run read-only in the
throwaway worktree, and if the configured one isn't available, `/review-pr` asks before falling back
to Claude.

## Predicting the Sonar gate

`sonar-check` predicts the SonarQube Cloud quality-gate verdict for the current diff (or a PR)
before you push. Ask for it in plain words ("will Sonar pass?") or run `/sonar-check [<PR>]`.

```bash
/sonar-check          # the current branch against the branch its PR targets
/sonar-check 123      # an existing PR
```

Duplication — the condition that fails most gates — is **measured**, not guessed:
`duplication.py` tokenizes the whole project like Sonar's copy-paste index and counts the
diff's added lines that fall in a duplicated block. Bugs, vulnerabilities, hotspots and smells
come from reading the diff against a rule catalog. After the push, `sonar.py gate <PR>` reads
the real verdict to compare.

Requires `python3` (and `php` for PHP repos). Reading SonarCloud needs a token in `$SONAR_TOKEN`
or `~/.config/sonar/token`; an organization token is enough. The organization and project key
come from `sonar-project.properties` or, failing that, from the `origin` remote
(`<owner>` / `<owner>_<repo>`, SonarCloud's default for GitHub projects). Override them, or pin
the duplication parameters a repo calibrated, with a note in `CLAUDE.md` / `AGENTS.md`:

```markdown
## Sonar
- project: `myorg_my-repo`
- organization: `myorg`
- duplication: `--min-tokens 95 --min-lines 10 --langs php,groovy`
```

What makes it accurate for a specific repo is that repo's own evidence, kept in
`ai-specs/sonar/rules.md` (the rules that really fire there, and what's deliberate) and
`ai-specs/sonar/calibration.md` (real vs. estimated duplication per PR). Those files are the
repo's, never written by `update`; `sonar.py history` produces the data for both, and the skill
offers to build them the first time it runs without them.

## What a cycle costs

`/usage-report` measures it from the Claude Code transcripts on disk — wall-clock time, model
time (wall-clock minus the time it spent waiting on you), tokens and dollars, per phase, with
each subagent itemized.

```bash
/usage-report              # the current session
/usage-report MOOV-5147    # the whole cycle, even if it ran across several sessions
```

It selects a cycle by matching the ticket key against the git branch recorded in every
transcript row, so splitting the cycle into sessions doesn't hide anything from the report.
Read the `cache read` column first — it is normally the largest line, it is context re-read on
every turn, and it grows with session length. When it dominates, the lever is shorter sessions
rather than fewer tokens per turn.

The skill runs a bundled script (`report.py`, stdlib only) rather than deriving the numbers in
prose, because three details of the transcript format make hand-counting wrong by 2–8×: one API
request writes one row per content block and **every row repeats the full `usage`** (group by
`message.id`), `output_tokens` grows across those rows so only the last is final (take the max),
and `toolUseResult.totalTokens` on a Task result is a subagent's **last turn**, not its total
(the real figures are in `<session>/subagents/agent-*.jsonl`). The script prints the pricing
date it used — confirm current rates before quoting dollars.

## Install into a repo (once)

From the root of the target repo:

```bash
npx github:moovaio/sdd-toolkit init
```

Defaults to `--agents=claude --tickets=jira`. Override either:

```bash
npx github:moovaio/sdd-toolkit init --agents=claude --tickets=trello
```

`--tickets` accepts a natively-supported system (`jira`, `trello`) or **any other name**. If it's
not supported (e.g. `--tickets=osticket`), the installer still proceeds: it prints a warning with
the manual steps and installs a generic fallback profile at `ai-specs/ticket-system.md` for you to
fill in. Those fallback files are yours — `update` never overwrites them.

Then commit `ai-specs/`, `.claude/` and `.sdd-toolkit.json`. The whole team gets the
setup by cloning — nobody else needs to run the command.

## Update to the latest toolkit version

```bash
npx github:moovaio/sdd-toolkit update            # apply
npx github:moovaio/sdd-toolkit update --dry-run  # preview what would change
```

`update` reads `.sdd-toolkit.json`, refreshes the **managed** assets, and reports
`old -> new` version. Managed assets the toolkit no longer ships (renamed or dropped, e.g. `/tasks`
→ `/daily`) are removed along with their `.claude/` symlinks. Anything you added to `ai-specs/`
yourself, your scaffold files and OpenSpec content are never touched.

## How it works

- **Managed assets** (agents / skills / commands) are the real files, kept in `ai-specs/`
  inside the repo. `update` overwrites them — treat them like a dependency, don't edit in place.
- **Tool dirs** (`.claude/`) are **symlinks** into `ai-specs/`, so updating the real file
  updates what every agent tool reads. No duplication.
- **Scaffold files** (`openspec/config.yaml`) are copied once and never overwritten.
- **Config** lives in `.sdd-toolkit.json`: `{ version, agents, ticketSystem, ticketSupported, managedFiles }`.
  `ticketSupported` records whether the chosen ticket system shipped with the toolkit; it is what
  makes `update` overwrite a supported system's profile but leave a hand-filled fallback alone.
  `managedFiles` lists the toolkit-owned files installed, so `update` knows which ones to remove
  when a later version stops shipping them.

```
your-repo/
  ai-specs/                    # managed source of truth (committed)
    agents/{spec-reviewer.md,code-reviewer.md}
    skills/openspec-*/
    skills/sdd-usage-report/    # SKILL.md + report.py
    skills/sonar-check/         # SKILL.md + rules.md + scripts/
    sonar/                      # optional, yours: rules.md + calibration.md
    commands/{ticket.md,implement.md,usage-report.md,daily.md,review-pr.md,opsx/*}
    ticket-template.md         # resolved from the chosen ticket system
  .claude/                     # symlinks -> ai-specs/
    agents/…  skills/…  commands/…
  openspec/config.yaml         # scaffold (yours to fill)
  .sdd-toolkit.json
```

## Extending

- **New agent tool** (e.g. Cursor): add an entry to `AGENT_TOOLS` in `bin/init.js`
  mapping the tool's dir and the categories it consumes, then consumers set
  `--agents=claude,cursor`.
- **New ticket system** (e.g. Linear): add a `template/ai-specs/tickets/<system>/` folder with
  `ticket-template.md` and `ticket-system.md` (how `/implement` reads a ticket), and consumers set
  `--tickets=<system>`. Dirs starting with `_` are internal (the `_unsupported` fallback), not
  selectable systems. Consumers who need a one-off system don't have to wait for this — they can pass
  any `--tickets=<name>` and edit the generic fallback profile in their repo.
