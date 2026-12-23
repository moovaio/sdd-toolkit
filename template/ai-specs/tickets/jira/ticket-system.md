# Ticket system profile — Jira (Atlassian)

`/implement`, `/ticket` and `/daily` read this profile to know how to reach the ticket system. It is installed as
`ai-specs/ticket-system.md` when the toolkit is set up with `--tickets=jira`. Switch systems by
re-running the installer with a different `--tickets=<system>`; add a system by creating
`template/ai-specs/tickets/<system>/ticket-system.md` in the toolkit.

## Key format

- Ticket keys match `MOOV-\d+` (case-insensitive; normalize to upper-case).
- Example: `MOOV-5147`.
- If no valid key is present in the arguments, ask the user for it (AskUserQuestion). Do NOT proceed without one.

## Connector and tool prefix

The claude.ai Atlassian connector exists under two names, and the name is part of every tool name. Work out
which one this session has **before** the first call, and use its prefix wherever this profile writes `<prefix>`:

| Connector (as `/mcp` lists it) | Endpoint | `<prefix>` |
| --- | --- | --- |
| **claude.ai Atlassian MCP** | `https://mcp.atlassian.com/v2/mcp` | `mcp__claude_ai_Atlassian_MCP__` |
| **claude.ai Atlassian Rovo** | `https://mcp.atlassian.com/v1/mcp` (deprecated, removed 2027-03-01) | `mcp__claude_ai_Atlassian_Rovo__` |

- The tools are deferred in fresh sessions. Probe with **ToolSearch** `select:<prefix>getJiraIssue`, trying
  `Atlassian_MCP` first and `Atlassian_Rovo` second; the one that returns a schema is the connector to use. If both
  are present, use `Atlassian_MCP`.
- The two connectors are **not** call-compatible: the tool names used here are the same, but some parameters and
  response shapes differ. Each section below spells out the difference — follow the loaded tool's schema when in doubt.
- If neither is available, or a call fails asking for auth, stop and tell the user to run `/mcp` and authorize the
  Atlassian connector, then re-run the command.
- A user still on **Atlassian Rovo** gets a deprecation notice on every session. The fix is theirs, in claude.ai →
  Settings → Customize → Connectors: add **Atlassian** (the v2 entry) and remove **Atlassian Rovo**. Re-adding
  Atlassian Rovo does not migrate it — that directory entry still points at v1 (checked 2026-12).

## Reading a ticket (Atlassian MCP)

- Load the tools with **ToolSearch**: `select:<prefix>getJiraIssue,<prefix>getAccessibleAtlassianResources`.
- Resolve the `cloudId` dynamically via `getAccessibleAtlassianResources` and pick the resource whose `url` is
  `https://moova1.atlassian.net` (Moova's site is `moova1`). Prefer this over any hardcoded value — it stays correct
  if the tenant ever changes. Only if that call fails, fall back to the known `moova1` cloudId
  `59e666bf-d9f2-4276-892e-4890b9daeb13` (verified 2026-07 against `getAccessibleAtlassianResources`).
- Fetch the issue with `getJiraIssue` (`responseContentFormat: "markdown"`, fields:
  `summary`, `description`, `status`, `issuetype`, `labels`, `comment`). On **Atlassian MCP** also pass
  `fieldsByKeys: true` — there `fields` holds field ids unless that flag is set.

## Creating a ticket (Atlassian MCP)

Used by `/ticket` to create a new issue after the user approves the draft.

- Load the create tools with **ToolSearch**:
  `select:<prefix>createJiraIssue,<prefix>searchJiraIssuesUsingJql,<prefix>atlassianUserInfo`.
  Same connector detection and auth flow as in "Connector and tool prefix".
- Resolve `cloudId` as in "Reading a ticket".
- **Project key, issue type, and title prefix are repo conventions** — take them from the consumer's
  `CLAUDE.md` / `AGENTS.md`; if absent, ask the user (AskUserQuestion). Default issue type: `Story`.
- **Assignee**: the current user — get the accountId from `atlassianUserInfo`.
- **Active sprint** (optional; do NOT hard-code the sprint number — it changes): on Moova's instance the
  sprint field is `customfield_10020`. Resolve the current sprint id by querying an issue already in the
  open sprint:
  ```
  searchJiraIssuesUsingJql(jql: "project = <KEY> AND sprint IN openSprints() ORDER BY created DESC",
    fields: ["customfield_10020"], maxResults: 1)
  ```
  Read the sprint list from the result — on **Atlassian Rovo** it is `fields.customfield_10020`, on
  **Atlassian MCP** it is `fields.customFields.Sprint.value` — pick the entry whose `state` is `active`, and
  use its `id`. If there is no open sprint, target the backlog and say so where the draft is presented.
- Create with `createJiraIssue`: `cloudId`, `projectKey`, `summary` (with the repo's title prefix),
  `contentFormat: "markdown"`, `description` (the approved text), plus the connector-specific parameters:

  | | Atlassian MCP | Atlassian Rovo |
  | --- | --- | --- |
  | issue type | `issueType` | `issueTypeName` |
  | assignee | `assignee: { "id": "<accountId>" }` | `assignee_account_id: "<accountId>"` |
  | sprint (omit if backlog) | `sprint: { "id": "<activeSprintId>" }` | `additional_fields: { "customfield_10020": <activeSprintId> }` |

- On **Atlassian MCP** a failed sprint assignment does not fail the create: the response carries the new key and
  `sprintAssignment.assigned: false`. Do **not** create the issue again — report it, or assign the sprint separately.
- Report the created key + URL (e.g. `https://moova1.atlassian.net/browse/<KEY>-XXXX`).

## Listing recent activity (Atlassian MCP)

Used by `/daily` to find the tickets you touched in a date window `D`..`D+1` (`yyyy-MM-dd`).

- Load the tools with **ToolSearch**:
  `select:<prefix>searchJiraIssuesUsingJql,<prefix>getAccessibleAtlassianResources`.
  Same connector detection, auth flow and `cloudId` resolution as "Reading a ticket".
- One query covers it — created by you, moved by you, or assigned to you and changed:
  ```
  searchJiraIssuesUsingJql(jql:
    "(reporter = currentUser() AND created >= \"D\" AND created < \"D+1\")
     OR status CHANGED DURING (\"D\", \"D+1\") BY currentUser()
     OR (assignee = currentUser() AND updated >= \"D\" AND updated < \"D+1\")
     ORDER BY updated DESC",
    fields: ["summary", "status", "issuetype", "created", "reporter"], maxResults: 50)
  ```
- A ticket whose `created` falls in the window and whose reporter is you goes under
  the created tickets; for the rest, `status` is where it stands now.

## Fallback

- If the ticket system is unreachable, ask the user to paste the ticket content instead of guessing.
- When creating (`/ticket`), if the MCP is unavailable, present the finished ticket as Markdown for the
  user to paste into Jira by hand.
