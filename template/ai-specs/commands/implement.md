---
name: "Implement a ticket"
description: From a ticket key, create the branch, generate the OpenSpec artifacts, and — after approval — implement the code, review it, and open the PR.
category: Workflow
tags: [workflow, ticket, openspec]
---

End-to-end implementation of a ticket. This command orchestrates the existing OpenSpec flow
(`/opsx:propose` → review → `/opsx:apply`) but starts from a ticket: it reads the ticket,
creates the branch following this repo's convention, generates the change artifacts, runs an
independent `spec-reviewer` pass, **stops for your approval of the plan**, writes the code, runs
an independent `code-reviewer` pass on the diff, **stops for your approval of the result**, and
then commits, pushes and opens the PR.

**Input**: The argument after `/implement` is the ticket key (e.g. `/implement MOOV-5147`).

This command is **repo- and ticket-system agnostic**. It reads two sources of truth instead of
hardcoding specifics:
- **`ai-specs/ticket-system.md`** — how to extract the ticket key and fetch the ticket (installed per `--tickets=<system>`).
- **This repo's agent instructions** (`CLAUDE.md` / `AGENTS.md`) — branch naming, commit/PR conventions,
  lint, and codebase conventions. Follow them; do not assume conventions from other repos.

**Two human gates, and only two**: the plan (Step 5) and the result (Step 7). Everything else
runs without asking — say what you did and keep going. Stop outside those gates only when you
are genuinely blocked (no ticket key, a dirty working tree, an ambiguous task, a failing
environment), never to confirm a choice that has an obvious default.

**The repo can change this.** Every automatic step here is a default. If this repo's
`CLAUDE.md` / `AGENTS.md` asks for a confirmation at some step (e.g. "confirm the branch name
before creating it", "ask before running the code review") or asks to skip one, do what it says.

---

## Step 0 — Resolve the ticket key

- Read `ai-specs/ticket-system.md` for the key format. Extract a matching key from `$ARGUMENTS` and normalize it.
- If no valid key is present, use the **AskUserQuestion tool** to ask for it. Do NOT proceed without a key.

## Step 1 — Read the ticket

- Follow the **fetch instructions in `ai-specs/ticket-system.md`** to read the ticket (MCP tool, auth flow,
  and any tenant resolution live there — not here).
- Show the user a short summary: key, title, type, status, and a 2–3 line digest of the description.
  This is informational — keep going, don't wait for a reply.
- If the ticket is thin (no clear scope or acceptance criteria), note it and point the user to the ticket
  template at `ai-specs/ticket-template.md` — a better-structured description produces better artifacts.
  Proceed only with what the ticket provides; do not invent requirements.
- If the ticket system is unreachable, follow its fallback (ask the user to paste the ticket) rather than guessing.

## Step 2 — Pre-flight git state

- Fetch the repo's default branch (e.g. `git fetch origin <default-branch>`).
- Check the working tree is clean enough to branch. If there are uncommitted changes that would be carried over,
  warn the user and ask how to proceed (stash / continue / abort).
- **Branch first** — never implement directly on the default branch.

## Step 3 — Create the branch

- Derive a kebab-case slug (~3–6 words) from the ticket summary. Build the branch name following **this repo's
  branch-naming convention** (see `CLAUDE.md` / `AGENTS.md`); it MUST include the ticket key.
- Create it from the fresh default branch — **no confirmation**:
  ```bash
  git checkout -b <branch-name> origin/<default-branch>
  ```
  If a branch for this ticket already exists, check it out instead (a resumed cycle).
- Tell the user the branch name in one line. The ticket key is in it, so a slug that turns out
  imperfect is cheap; if they want another name, rename it now — before the PR exists, a rename
  costs nothing.

## Step 4 — Generate OpenSpec artifacts (propose)

- **First check whether this ticket already has a change** under `openspec/changes/` (its name
  includes the ticket key). If it does and its artifacts are complete, this is a resumed cycle:
  confirm with the user that they already approved these artifacts, then **skip to Step 6**. Do
  not regenerate artifacts or re-run the review that was already paid for.
- Follow the **`openspec-propose` skill** / `/opsx:propose` flow, but use the **ticket content as the input
  description** instead of asking the user what to build.
- Use a change name consistent with the branch (a lower-case slug that includes the ticket key).
- Create the change and all artifacts required for apply (`proposal.md`, `design.md`, `tasks.md`) by following
  the `openspec` CLI exactly as `/opsx:propose` describes:
  `openspec new change` → `openspec status --json` → `openspec instructions <artifact> --json` per artifact.
- Ground the artifacts in the actual codebase: explore the relevant modules so the design and tasks match the
  repo's existing conventions and structure (see `CLAUDE.md` / `AGENTS.md`).

## Step 5 — Independent spec review, then GATE 1: approval of the plan (do NOT write code yet)

- **Decide whether to run the `spec-reviewer` subagent** (Agent tool, `subagent_type: "spec-reviewer"`),
  passing the change path `openspec/changes/<change-name>/` and the ticket key. It reviews the
  artifacts against the real codebase in a fresh, independent context and returns a prioritized
  findings report with a verdict. Running it *before* human approval is the point: it catches
  scope gaps, convention mismatches, and invariant risks the authoring context is biased to miss.
  - **Default to running it.** An independent review pass costs real time and tokens, so it is
    not unconditional — but the bar for skipping is high, and when in doubt, run it.
  - **Run it** whenever the change is non-trivial (several tasks, more than a couple of files)
    **or** touches load-bearing surface: authentication, authorization, application bootstrap or
    service providers, public endpoints, migrations, money, queues, or anything this repo's
    `CLAUDE.md` / `AGENTS.md` marks as an invariant.
  - **Skip it** only when the change is *both* small *and* mechanical — a handful of
    tasks, no sensitive surface, no new behavior (a rename, a config value, a copy change).
  - **This is your call — don't ask.** State in one line which way you went and why; the user
    can ask for the review anyway at the gate.
- If the review surfaces `APPROVE-WITH-CHANGES` or `REJECT`, address the findings (update
  the artifacts) before asking for approval, or explain why a finding is being deferred.
- **Put the artifacts in front of the user — a path is not a presentation.**
  - **Open the files** (`proposal.md`, `design.md`, `tasks.md`) so they can read them rendered or
    in their editor: use the open command this repo's `CLAUDE.md` / `AGENTS.md` names if it names
    one, otherwise the platform's default opener (`open` on macOS, `xdg-open` on Linux, `start`
    on Windows).
  - **If this session has a tool that publishes a private page** (e.g. an artifacts connector),
    also publish **one review page** — the three documents rendered, plus the reviewer's verdict
    and findings — and give the link. One link reads better than three files and can be
    forwarded to a teammate. Keep it private; sharing it is the user's decision.
  - If neither works (headless or remote session, no such tool), fall back to the paths. Never
    block on this.
- Alongside that, present a concise summary (what changes, the design approach, the task list)
  **together with the spec-reviewer's report** when one was run, including what you already
  changed in response to it.
- **Explicitly wait for the user's approval.** Do not modify any application code until the user agrees.
- **In that same message, mention once that the implementation can run in a fresh session**: the
  approved artifacts in `openspec/changes/<change-name>/` are the complete handoff, and a new
  session drops the ticket fetch, the codebase exploration and the review report out of the
  context every implementation turn re-reads. Give the exact way to resume
  (`/opsx:apply <change-name>`, or `/implement <KEY>`, which finds the existing change). It is a
  note, not a question: if they approve here, continue with Step 6 immediately and don't raise it again.
- If the user requests changes to the artifacts, update them and re-present. Iterate until they approve.

## Step 6 — Implement (apply)

- Only after explicit approval, follow the **`openspec-apply-change` skill** / `/opsx:apply` flow for the
  change: implement tasks one by one, marking each `- [ ]` → `- [x]` as you go.
- Keep changes minimal and scoped per task. Pause and ask if a task is ambiguous or implementation reveals a
  design issue (suggest updating the artifacts rather than guessing).
- Respect this repo's project constraints from `CLAUDE.md` / `AGENTS.md` (lint/format commands, protected
  strings, routing/DB conventions, etc. — run the repo's lint before considering a task done where relevant).

## Step 7 — Independent code review, then GATE 2: approval of the result (before any commit or PR)

- **Decide whether to run the `code-reviewer` subagent** (Agent tool, `subagent_type: "code-reviewer"`),
  passing the change path and the ticket key. It reviews the **implementation diff** against the
  approved artifacts and the real codebase in a fresh, independent context, and its distinctive
  job is conformance — did the code do what was approved in Step 5? Use **the same rule as the
  spec review in Step 5**: run it by default, skip it only when the change is both small and
  mechanical, don't ask, and say in one line which way you went.
- **If the diff touches security-sensitive surface** (auth, public endpoints, data handling,
  query building, secrets), **also run `/security-review`** on it when this session offers it —
  a dedicated pass tuned for vulnerabilities, complementary to the `code-reviewer`. Run the two
  in parallel when you can.
- If a review surfaces `APPROVE-WITH-CHANGES` or `REJECT`, **fix the findings** (following the
  same skills/conventions as Step 6) before the gate. Re-run the reviewer once after non-trivial
  fixes; don't loop beyond that — bring what is left to the user.
- **Bring to the user only what needs them**: a finding that is a product or scope decision, one
  you disagree with, or one whose fix would go beyond the approved artifacts. Don't fix those on
  your own and don't bury them — list them as open decisions at the gate.
- Present **one** concise summary: what changed, which tasks are done, checks run, the review
  verdict(s), what you fixed in response, and any open decisions. Say plainly what approval will
  trigger: commit, push and PR (Step 8).
- **Explicitly wait for the user's approval.** Do not commit, push, or open a PR until the user agrees.

## Step 8 — Commit, push and open the PR

- The Step 7 approval covers all three — **do them in one pass, without asking again**, unless the
  user approved only part of it (e.g. "commit but don't push yet"); then do exactly that part.
- Run the repo's lint, then commit, push the branch and open the PR, following this repo's
  commit-message and PR conventions (language, format, target branch, and anything else its PR
  conventions ask for) from `CLAUDE.md` / `AGENTS.md`.
- Report the PR URL and the final task progress.
- When all tasks are done, suggest `/opsx:archive` to archive the change.

**Guardrails**
- Two gates: never write application code before the user approves the artifacts (Step 5), and
  never commit, push, or open a PR before the user approves the implementation (Step 7).
- Outside those gates, don't ask for confirmation of a choice you can make — the branch name,
  whether a review runs, fixing a reviewer's finding. Decide, say what you decided, continue.
- If this repo's `CLAUDE.md` / `AGENTS.md` asks for a confirmation this command doesn't, or
  waives one, the repo wins.
- The fresh-session note (Step 5) is a note. Never wait on it, and never refuse to continue here.
- If the ticket system is unreachable, ask the user to paste the ticket content instead of guessing.
- Reuse the existing `opsx` / `openspec-*` flows — do not reimplement their logic here.
