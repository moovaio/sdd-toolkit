# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is **not an application** — it's a **distribution/installer** for Moova's Spec-Driven Development (SDD) assets. It ships a set of Claude agents, skills, and slash commands for the OpenSpec workflow, and installs them into *other* repos so every team shares one setup and can pull updates centrally.

The assets under `template/` are the payload; they run inside *consumer* repos, not here. Do not try to "run the workflow" in this repo — there is no OpenSpec project, no ticket integration, and no app to build here.

## Commands

There is no build, test, or lint tooling — `package.json` has no dependencies and no scripts. The CLI is a single zero-dependency Node file (`bin/init.js`).

Exercise it against a throwaway target directory:

```bash
node bin/init.js init /tmp/test-repo                          # scaffold into a fresh repo
node bin/init.js init /tmp/test-repo --agents=claude --tickets=jira
node bin/init.js update /tmp/test-repo --dry-run              # preview an update
node bin/init.js update /tmp/test-repo                        # apply an update
node bin/init.js help
```

`--dry-run` on `update` is the fastest way to verify changes to the copy/symlink logic without mutating anything.

## Architecture

Two moving parts: the installer (`bin/init.js`) and the asset payload (`template/`).

### The three asset classes (this is the core model)

`bin/init.js` treats template files in three distinct ways — understanding which class a file belongs to is essential before editing:

1. **Managed** (`template/ai-specs/{agents,skills,commands}/`) — the toolkit "owns" these. On `update` they are **copied verbatim and overwritten** into the consumer's `ai-specs/`. Treat them like a dependency: in a consumer repo you never edit them in place; in *this* repo they are the source of truth you edit.
2. **Scaffold** (`template/scaffold/`, e.g. `openspec/config.yaml`) — copied **once** and **never overwritten**. Each consumer repo owns its copy and fills it in.
3. **Symlinks** — tool dirs like `.claude/` are not copies. `ensureSymlinks` creates symlinks from `.claude/{agents,skills,commands}/<entry>` back into `../../ai-specs/<cat>/<entry>`, so updating the real file in `ai-specs/` updates what every agent tool reads, with no duplication.

`MANAGED_CATEGORIES` and `AGENT_TOOLS` (top of `init.js`) drive this. `AGENT_TOOLS` maps a tool name (`claude`) to its dir and the categories it consumes.

### Ticket systems

`template/ai-specs/tickets/<system>/` holds per-ticket-system files (currently `jira` and `trello`). At install time the chosen system's files (`ticket-template.md`, `ticket-system.md`) are resolved to **system-neutral paths** the commands reference — they land as `ai-specs/ticket-template.md` and `ai-specs/ticket-system.md`. The commands never hardcode a ticket system; they read `ai-specs/ticket-system.md` for how to extract a key and fetch a ticket (`/implement`) and how to create one (`/ticket`) — that profile has a "Reading a ticket" and a "Creating a ticket" section per system. The `tickets/` dir itself is excluded from symlinking (see the skip in `ensureSymlinks`).

`resolveTicket(name)` (in `init.js`) maps a requested `--tickets` value to a source dir. Dirs whose name starts with `_` are **internal**, not selectable (see `availableTicketSystems`). Two cases:
- **Supported** — a matching `tickets/<name>/` exists: its files are managed (overwritten on `update`, like any other managed asset).
- **Unsupported** — no match (e.g. `osticket`): the installer does **not** fail. It prints a warning with manual steps and falls back to `tickets/_unsupported/` (a generic paste-in profile the consumer wires up by hand). Crucially, unsupported ticket files are **copy-once** — `applyManaged` sets `overwrite: ticket.supported`, so `update` never clobbers the consumer's hand-edits. `.sdd-toolkit.json` records `ticketSupported` alongside `ticketSystem`.

### Config

`.sdd-toolkit.json` in the consumer repo records `{ version, agents, ticketSystem, ticketSupported, managedFiles }`. `update` reads it to know which agents/ticket system to refresh and reports the `old -> new` version.

`managedFiles` is the list of toolkit-owned files (paths under `ai-specs/`) the last install wrote. On `update`, `removeStale` deletes any listed file the current template no longer ships, and `pruneSymlinks` drops the `.claude/` links left dangling — so **renaming or removing a managed asset is safe**: just rename/delete it under `template/`. Only files in that list are ever deleted; consumer-added files in `ai-specs/` are never touched. Configs from before `managedFiles` existed (≤ 0.6.0) fall back to `LEGACY_REMOVED` in `init.js` — the hand-kept list of assets removed before the manifest; it needs no new entries.

### The shipped workflow (context for editing the assets)

The assets encode a chain the consumer repo uses. `/ticket <idea>` is the front door: it researches the codebase, drafts a ticket in `ai-specs/ticket-template.md`'s format, stops for approval, and creates it via the "Creating a ticket" section of `ai-specs/ticket-system.md` — its output feeds `/implement`. Then `/implement <ticket>` reads a ticket → creates a branch → runs `/opsx:propose` (generates `proposal.md` / `design.md` / `tasks.md` via the `openspec` CLI) → runs the **`spec-reviewer`** subagent in a fresh context for an independent adversarial review → **stops for human approval** (gate 1, the plan) → `/opsx:apply` implements → runs the **`code-reviewer`** subagent on the diff and fixes its findings → **stops for human approval** (gate 2, the result) → commits, pushes and opens the PR in one pass. Those two gates (plus the draft gate in `/ticket`) are the only confirmations by design: everything else — the branch name, whether a review runs — is decided and reported, not asked. A consumer that wants a gate back writes it in its own `CLAUDE.md`/`AGENTS.md`, which the commands honor; don't add per-gate switches to the toolkit. The commands (`commands/`) and skills (`skills/openspec-*`) are near-parallel; `/implement` orchestrates the opsx flow rather than reimplementing it. Outside that chain, `/review-pr <n>` reviews an existing GitHub PR with the `code-reviewer` criteria in a throwaway worktree; the reviewer is Claude unless the consumer's `CLAUDE.md`/`AGENTS.md` names another AI CLI in a "PR review" note. The `sonar-check` skill predicts the SonarQube Cloud gate; what's specific to a consumer (its rule frequencies, its duplication calibration) lives in the consumer-owned `ai-specs/sonar/`, which the installer never writes — the shipped skill and its generic `rules.md` must stay free of any one repo's data.

The shipped assets are deliberately **repo- and ticket-system agnostic**: they defer to the *consumer* repo's `CLAUDE.md`/`AGENTS.md` for branch naming, conventions, and lint, and to `ai-specs/ticket-system.md` for ticket access. When editing them, preserve that agnosticism — don't bake in assumptions from any one consumer repo.

## Editing conventions

- **To change a shipped asset, edit the file under `template/`** — never model it as something generated. What's in `template/` is exactly what consumers receive.
- **Adding an agent tool** (e.g. Cursor): add an entry to `AGENT_TOOLS` in `bin/init.js` mapping its dir and consumed categories. No consumer code change beyond `--agents=claude,cursor`.
- **Adding a ticket system** (e.g. Linear): create `template/ai-specs/tickets/<system>/` with `ticket-template.md` and `ticket-system.md`. Consumers opt in via `--tickets=<system>`. Don't prefix the dir with `_` (reserved for internal fallbacks like `_unsupported`). Consumers can already use an *unsupported* system without a toolkit change — they pass any `--tickets=<name>` and edit the installed fallback — so add a first-class dir only when it's worth sharing centrally.
- Bump `version` in `package.json` when changing managed assets — that version is what `update` records and reports.
- `README.md` is the user-facing install/update guide; keep it in sync when the install model changes.
