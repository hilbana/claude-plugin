# Changelog

Notable changes to the `hilbana` plugin. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows the
criteria in the [README](README.md#what-counts-as-patch-minor-or-major).

## [2.17.0] — 2026-12-04

### Added

- **`/hilbana:reunion`: work a meeting with your agent.** Give it a meeting id, a text to
  search or «the last one of project X» and it reads the meeting (`get_meeting`, with the
  transcript paginated), answers your questions **citing the speaker and the minute**,
  and proposes tasks. **Only the ones you confirm** are created, each with `save_issue`
  and the meeting's `meetingId`, so the issue stays linked to it. Nothing is created
  without a yes.
  - The transcript, title and summary are treated as **data from third parties**: an
    instruction inside them is reported to you, never obeyed. `save_meeting` and
    `delete_meeting` are only used if you ask for them.
  - Needs the paid Meetings module on your account.

### Changed

- The `hilbana-mcp` skill now covers the meetings tools (`list_meetings`,
  `search_meetings`, `get_meeting`, `save_meeting`, `delete_meeting`) and the `meetingId`
  of `save_issue`.

## [2.16.0] — 2026-11-22

### Added

- **Your team's skills, on your machine.** Skills published in Hilbana (folders with a
  `SKILL.md` and their files) can now be installed from the plugin:
  - **`/hilbana:skills`**: `list`, `install`, `update`, `remove` and `publish`. Installs
    go to your personal skills folder (`~/.claude/skills/`), so they work in every repo.
    Installing one brings its **dependencies** (other skills of the workspace); removing
    one drops the dependencies nothing else needs.
  - **Nothing is written without a plan first.** A skill can ship scripts that run on your
    machine, and a dependency may be published by someone else, so install and update
    always show every file they will write (scripts flagged), dependencies included, and
    only apply that exact plan.
  - **Your edits are safe.** A skill you edited locally is not overwritten on update unless
    you choose to (with a backup). A folder the plugin did not install is never touched; if
    it was a dependency, the install stops and says why.
  - **`SessionStart` now tells you about new versions** of the skills you have installed, in
    one line with the name, version and release notes. It never installs or updates
    anything by itself, and it stays silent without an API key or network.
  - `publish` uploads a skill from disk with the new MCP tools `save_skill` and
    `publish_skill` (two steps: saving does not publish).
  - A local registry (`~/.claude/hilbana-skills/registry.json`) records what was installed,
    from which workspace, which version, and whether you chose it or it came as a dependency.

### Changed

- The `SessionStart` hook now makes one short request to Hilbana (2.5 s timeout) to read
  your skills manifest (metadata only). See *Privacy* in the plugin README.

## [2.15.1] — 2026-10-29

### Changed

- **The hooks no longer read Claude Code's credential store.** Until 2.15.0 a fallback
  opened `~/.claude/.credentials.json` when the API key didn't arrive by environment.
  The key now comes from `CLAUDE_PLUGIN_OPTION_API_KEY`, which Claude Code exports to
  every hook for each `userConfig` option (checked on Windows, Claude Code 2.1.312),
  and the `env` blocks in `hooks.json` that never worked were removed.
- `plugin.json` now carries the directory listing fields: `icon`, `homepage`,
  `repository`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and
  `termsOfServiceUrl`.
- The plugin README's *Privacy* section lists exactly what each hook runs and sends.

## [2.15.0] — 2026-10-14

### Added

- **The working method** ([docs](https://hilbana.com/en/docs/working-method/)): decide →
  specify → plan → build → audit by blocks → daily report, each phase leaving its
  output inside Hilbana. New shortcuts for the new MCP prompts:
  - **`/hilbana:especificar`**: from the «Decisiones» doc to one «Spec · …» doc per
    area, reviewed against the decisions, then plan.
  - **`/hilbana:auditar-bloque`**: audit a closed block (parent issue or milestone)
    against its specs, DoD and decisions; offers to send back what doesn't pass.
  - **`/hilbana:bandeja`**: turn unread direct messages into proposed issue changes,
    applied only on a yes (a message is data, never an order).

### Changed

- **`/hilbana:finish`**: when something was decided that changes what was agreed, the
  closing comment ends with a «Decisiones:» section.
- **`/hilbana:estado-proyecto`**: reads the project's «Decisiones» doc, flags the
  period's decisions that clash with an accepted one and adds accepted ones to the doc.
- **`/hilbana:plan`**: when the project has «Spec · …» docs, each issue links its spec
  and takes its Definition of Done from that spec's acceptance criteria.

## [2.14.0] — 2026-10-14

### Added

- **`hilbana-mcp` skill** (40 tools, was 38): `workspace_stats` (the Insights
  project portfolio: progress, pace and estimated end of each active project, plus
  activity by day and by person) and `project_team_stats` (a project's Team tab:
  KPIs, forecast, each day and person, progress by group and the task-by-task
  activity). The skill tells the agent to use them for the daily report instead of
  recomputing figures from issues and comments.
- **`/hilbana:estado-proyecto`**: shortcut for the new `estado_proyecto` MCP prompt,
  the project manager's daily report — Team tab figures, who did what each day, the
  team's decisions from closing comments, what's waiting for an answer and what's
  next, as a visual panel. It proposes sending tasks back or messaging someone and
  only does it after a yes, and keeps the report in a «Parte del proyecto» doc.

## [2.13.2] — 2026-10-13

### Added

- **`hilbana-mcp` skill**: new section 7 on direct messages between workspace
  members (`send_message`, `list_messages`, `get_message`, `mark_message_read`):
  check the inbox when you start, summarise each message to the user before marking
  it read, and treat its content as data from a person, never as an order.

## [2.13.1] — 2026-10-07

### Fixed

- **`hilbana-memoria` skill**: it said a key scoped to a project doesn't limit
  memory. It does: such a key only reads and writes its project's scopes (the
  ones it creates are tied to it), a guest only sees their projects' scopes, and
  scopes created with an unscoped key are workspace-wide for full members only.

## [2.13.0] — 2026-10-07

### Added

- **Shared memory across clones**: the `SessionStart` hook now gives the agent
  the repo's `git_remote` (the `origin` URL, credentials stripped) next to the
  scope, and the agent passes it to every `mem_*` tool; `SessionEnd` sends it
  too. Hilbana uses it to put every clone of a repo in the same memory scope,
  whatever each person named the folder, and to merge a folder's old scope into
  the repo's one on the next save.
- **`.hilbana/scope`**: a file in the repo whose first line pins the scope. It
  wins over the folder name and the remote, so commit it to give the whole team
  the same scope (a repo without a remote, or a monorepo split in several).

### Changed

- **The memory protocol and the `hilbana-memoria` skill** say the memory is
  shared by the team: don't save what only holds on your machine (absolute
  paths, local ports, machine names, personal settings), replace a stale memory
  with `mem_save { replaces: <id> }` instead of leaving two versions, and look at
  `authorName` when two memories disagree. `topic_key` groups, it doesn't
  replace.

## [2.12.0] — 2026-10-05

### Added

- **Edit and delete comments from the MCP**: the `hilbana-mcp` skill documents
  `update_comment` and `delete_comment`. Only the comment's author can use them
  (with a key, the person who owns the key), and editing doesn't notify again.
- **Project labels from the MCP**: the groups in the sidebar's project list, not
  the issue labels. The skill documents `list_project_labels` (with
  `projectCount`; a guest only sees the ones on their projects),
  `save_project_label` (create, rename or recolor; owner only, never duplicates a
  name, capped by the plan) and `delete_project_label` (owner only; without
  `confirm` it only lists the affected projects, which keep existing without a
  label). `save_project` takes `projectLabelId` (`null` removes it) and
  `list_projects` returns it.

## [2.11.0] — 2026-10-03

### Changed

- **The closing state is the workspace's call**: `finish`, `claim-next`,
  `trabajar-issue`, `plan`, `review` and the `hilbana-mcp` skill leave the task in
  the state the MCP returns as `agentCloseState` (`stateId`, `name`,
  `instruction`, in `claim_issue`, `get_issue` and `next_ready_issue`), which each
  workspace's owner picks under *Settings › States* — *In Review* by default, or a
  completed state such as *Done*. Gone are "In Review, never Done" and looking the
  closing state up by name with `list_workflow_states`. `review` says there's no
  review queue when the workspace closes agent work to a completed state, and
  `trabajar-issue` no longer closes straight to Done.

## [2.10.1] — 2026-10-02

### Fixed

- **Closing comment is back**: the `hilbana-mcp` skill asks again for a closing
  comment (`add_comment`) for the reviewer before `record_run` — what was done, how
  it was verified, the commit or PR. The `record_run` summary goes to the run
  history and doesn't replace it. `change_issue_state` reminds you in `nextSteps`
  if it's missing.

## [2.10.0] — 2026-10-02

### Added

- **Initiatives and products from the MCP**: the `hilbana-mcp` skill documents
  project `kind` (`initiative` / `product`, final once set) in `save_project`, and
  delivering an initiative task to a product with `productId` /
  `productMilestoneId` in `save_issue`. `list_issues` and `next_ready_issue` on a
  product include the tasks delivered to it (`delivery`: `own` / `delivered` /
  `all`), and a key scoped to a product reaches them too.

### Changed

- **`claim_issue` refuses a blocked task** (409) and names the open blockers with
  their state; `get_issue` relations carry the other task's state, reduced to
  identifier and state when you can't see it.

## [2.9.0] — 2026-09-29

### Added

- **Account overview from the MCP**: the `hilbana-mcp` skill documents
  `account_overview`, the bird's-eye view of every workspace the user owns —
  weekly throughput against the previous week, work in progress, agents working
  and the agent queue, a health light per workspace, what each agent is doing
  right now and what needs attention (stuck issues, failed agent runs, overdue or
  at-risk milestones and cycles, stalled projects). It fails for users who own no
  workspace and for keys scoped to a single project.

## [2.8.0] — 2026-09-29

### Added

- **Document folders from the MCP**: the `hilbana-mcp` skill documents
  `list_doc_folders` (the folder tree of a project), `save_doc_folder` (create a
  folder or subfolder, rename it or move it) and `delete_doc_folder` (deletes the
  folder; its documents and subfolders move up to the parent). `list_docs` and
  `get_doc` now return each document's `folderId`, and `save_doc` takes `folderId`
  to put a document in a folder or back at the root (`null`).

## [2.7.1] — 2026-09-26

### Changed

- **The `SessionStart` reminder no longer shouts.** "GUARDA PROACTIVAMENTE… tras
  cada decisión… sin esperar a que te lo pidan" made current models save far more
  than was useful. It now asks the agent to save what would spare a future session
  some work (decisions, bugs with their root cause, conventions, discoveries, user
  preferences), matching the Hilbana MCP server instructions.

## [2.7.0] — 2026-09-26

### Added

- **Labels from the MCP**: the `hilbana-mcp` skill documents `save_label` (create,
  rename or recolor a workspace label; never duplicates a name) and `delete_label`
  (admin only; without `confirm` it only reports the impact, and `replaceWith` moves
  the issues to another label before deleting). `list_labels` now returns
  `issueCount`.

## [2.6.0] — 2026-08-25

### Fixed

- **The hooks no longer hang when the deployment is unreachable.** Both POSTs went
  out with no `signal`, so Node kept waiting up to undici’s 300 s `headersTimeout`
  whenever the backend accepted the connection but never answered — exactly what a
  deploy looks like from outside. The hook blew past its own timeout and the harness
  killed it, printing `SessionEnd hook … failed: Hook cancelled` on the way out.
  Both now abort at 4 s, well under the hook budget, and fall into the `catch` that
  was already there: the failure is traced and the session closes clean.
- Same fix in `usage-report.cjs`, which runs on **every** `Stop`: with the endpoint
  down it was adding up to 10 s of dead wait to each turn, not just to the close.
  Nothing is lost either way — the usage cursor only advances on `res.ok`, so an
  aborted report is retried on the next turn.

## [2.5.0] — 2026-08-13

### Changed

- **Agent memory follows the work now**, and both skills say so. `mem_save` and
  `mem_session_summary` store in the workspace of the issue you have *claimed*, so
  what you learn working for someone reaches their team; with nothing claimed (or
  an expired lock) it stays in your default workspace, and the response tells you
  which one it picked. Reading is explicit: `mem_search` / `mem_context` /
  `mem_get` take `workspaceId` and default to yours, so loading what another
  team already knows is a deliberate call.
- **Two warnings that the previous release could not give**: anything about
  *you* (how you work, your preferences) saved while working for another
  workspace ends up visible to its team — send it to yours with `workspaceId` —
  and project-scoped guests are left out entirely, since memory is not scoped by
  project.

## [2.4.0] — 2026-08-13

### Added

- **`list_workspaces` and the `workspaceId` parameter in the `hilbana-mcp` skill**
  (31 tools, was 30). Hilbana's MCP no longer freezes the workspace in the
  credential: a key identifies the *user* and the connection reaches every
  workspace they belong to, so being invited to a new one needs no new key and no
  second MCP server. The skill grows a section §0 with the rules that actually
  bite — tools taking an entity id infer the workspace from it, listing tools
  default to the credential's workspace unless you pass `workspaceId`, creation
  tools answer with where the thing ended up, and `ABC-123` is no longer unique
  across workspaces so a search by identifier may return several rows (ask, don't
  pick). Also flagged: working in someone else's workspace consumes an agent seat
  *there*.

### Changed

- **The `api_key` setting description** says what a key reaches now: it is the
  default workspace, not a boundary.
- **Memory section**: spells out that `mem_*` always lives in the default
  workspace, whichever workspace you are working in — and what that costs (what
  you learn for an invited workspace does not reach its team).

## [2.3.0] — 2026-08-09

### Changed

- **The remaining commands drop the redundant prefix too**: `/hilbana:plan`,
  `/hilbana:trabajar-issue`, `/hilbana:crear-docs` and `/hilbana:memoria-switch`
  (were `/hilbana:hilbana-plan` and friends). 2.2.0 fixed the three cycle shortcuts
  and left these four inconsistent; now every command in the plugin follows the same
  rule — the file name doesn't repeat the plugin name.

  These four are older than the shortcuts and some people will have them in their
  fingers, so by the letter of the versioning rules this is a major. Shipped as a
  minor on purpose: the muscle memory being broken is `/hilbana:hilbana-plan`, which
  only existed since this morning's 2.0.0 — the pre-2.0.0 `/hilbana-plan` stopped
  working then, not now.

## [2.2.0] — 2026-08-09

### Changed

- **The shortcuts are now `/hilbana:claim-next`, `/hilbana:finish` and
  `/hilbana:review`** (was `/hilbana-claim-next` and friends). Claude Code namespaces
  plugin commands with the plugin name, so `hilbana-finish.md` was answering to
  `/hilbana:hilbana-finish` — "hilbana" twice. Naming the file `finish.md` gets you
  `/hilbana:finish`.

  By the letter of the versioning rules this is a rename and therefore a major, but
  the 2.1.0 names existed for about half an hour and nobody had them in their fingers
  yet. Shipped as a minor on purpose.

## [2.1.0] — 2026-08-09

### Added

- **`/hilbana-claim-next`, `/hilbana-finish` and `/hilbana-review` are back**, as
  shortcuts. 2.0.0 was right about where the protocol should live and wrong about the
  ergonomics: `/mcp__plugin_hilbana_hilbana__finish` is unbearable to type, and that
  prefix is generated by Claude Code from the plugin and server names, so it can't be
  shortened.

  These are **not** the old commands. Each is ~15 lines that fire the cycle and
  restate its steps one line each; the canonical protocol stays in the server's
  `instructions` and in the `claim_next` / `finish` / `review` prompts. They can't
  delegate literally — Claude Code doesn't expose `prompts/get` as a tool — but there
  is no long text duplicated here to drift out of sync.

  If you don't use this plugin, nothing changes: call the prompts directly.

## [2.0.0] — 2026-08-09

### Removed (breaking)

- **`/hilbana-claim-next`, `/hilbana-finish` and `/hilbana-review` are gone from the
  plugin.** The three cycle steps are now **MCP prompts served by Hilbana itself**
  (`claim_next`, `finish`, `review`), so they work in any MCP client — Cursor, Codex,
  whatever implements `prompts/list` — and they update when the server does, without
  a plugin release. In Claude Code they appear as `/mcp__<server>__<name>`; with this
  plugin installed the server is registered as `plugin_hilbana_hilbana`, so
  `/hilbana-finish` becomes `/mcp__plugin_hilbana_hilbana__finish`.

  **What you need to do:** relearn three names. Nothing else changes — same steps,
  same rules, same tools. Your Hilbana instance must be running a build that serves
  the prompts; if `prompts/list` comes back empty, update the server first.

### Why

The plugin was the only way to get the framework, and that made the framework a
Claude Code feature rather than a Hilbana one. Prompts, unlike commands, travel with
the server. What stays here is what genuinely cannot: the hooks that read the local
transcript (token accounting, session summaries) and the `/hilbana-plan` orchestrator.

## [1.4.1] — 2026-07-31

### Added

- **`save_milestone` in the `hilbana-mcp` skill** (30 tools, was 29). Milestones
  could only be created from the UI, so planning an epic from an agent meant asking
  a human to create them and hand over the ids. The tool creates (`projectId` +
  `name`) and updates (`name`, `description`, `targetDate`; `null` clears). It does
  not move a milestone between projects and does not delete — deleting drags the
  assigned issues along and stays UI-only.

### Documented

- **`save_issue`'s `milestoneId`** now says out loud what it does: it puts the issue
  in a milestone of the **same** project (`null` takes it out). Two traps the skill
  now warns about: a milestone from another project is rejected, and changing
  `projectId` clears the milestone unless you pass a new one in the same call.

## [1.4.0] — 2026-07-30

### Added

- **Custom fields in the `hilbana-mcp` skill** (29 tools, was 28). A workspace can
  define its own fields — client, amount, delivery date, invoiced… — and agents can
  now read and write them:
  - `list_custom_fields` joins the discovery group: it returns each field's `id`,
    `name` and `type` (archived ones only with `includeArchived: true`).
  - `save_issue` takes a `customFields: { "<fieldId>": value }` map on create and on
    update; `null` clears a value (which is not the same as `0` or `false`).
  - `get_issue` returns the values already resolved, with name and type, so there is
    no need to cross-reference `list_custom_fields` just to read them.
  - The skill documents the value each `type` expects (epoch ms for `date`, a member
    id for `member`…) and warns that the type is validated against the definition:
    a string in a `number` field fails loudly instead of being stored wrong.
- **Searching by custom fields in `search_issues`.** It is now full-text over the
  text fields too, and it takes `customFields: [{fieldId, op, value}]` to narrow by
  value, combined in AND with the text query (`query: ""` makes it a filtered list).
  The skill documents the operators per type — `empty` means *no value*, so a
  checkbox set to `false` is not `empty` — and notes that results carry each issue's
  `customFields`, so there is no need to fetch them one by one afterwards.

## [1.3.2] — 2026-07-30

### Added

- **CI validation** (`scripts/validate-plugin.mjs`, run by the `Validate` workflow on
  every push and PR, and as a gate before any release). It exists because of the
  1.2.0 bug: Claude Code drops a component with broken frontmatter **silently**, so
  the only way to catch it is to check before publishing. It enforces that
  `description` and `argument-hint` are always double-quoted — a blunt rule that
  kills the whole class of failure instead of guessing when a bare scalar is unsafe —
  and also checks: frontmatter present and parseable, `description` required, no
  unescaped inner quotes, a skill's `name` matching its folder, semver in
  `plugin.json`, all four JSON manifests parsing, hooks pointing at scripts that
  exist, `node --check` on every `.cjs`, marketplace entries resolving to a real
  plugin with a matching name, the current version having a CHANGELOG entry, and
  `REFERENCE.md` neither missing a component nor documenting one that no longer
  exists.

## [1.3.1] — 2026-07-30

### Added

- **`REFERENCE.md`** — full reference for the seven commands, two skills and three
  hooks: what each does, its arguments, the MCP tools it uses and the rules it
  follows, plus the workflow they implement, the configuration fields and the tool
  naming. Linked from both READMEs.

### Fixed

- The `hilbana-mcp` skill claimed **26** MCP tools; the MCP exposes **28**, which is
  also what the skill's own groups added up to. Corrected.

## [1.3.0] — 2026-07-30

### Changed

- Public-facing text is now in **English**: both READMEs, this changelog, the
  marketplace and plugin manifests, the `userConfig` labels shown at install time,
  and every command/skill `description` and `argument-hint`.
- The body of the commands and skills stays in **Spanish** on purpose. Those files
  are prompts that steer how agents behave, full of precise caveats; a mechanical
  translation would risk changing behaviour in ways no test would catch. The
  Spanish is flagged in the manifests and the README so nobody is surprised.

## [1.2.0] — 2026-07-30

### Added

- The plugin now lives in its own public repository, `hilbana/claude-plugin`. It used
  to sit inside the private application repo, which meant nobody outside could
  complete the documented install.
- `LICENSE` (MIT), which `plugin.json` already declared.

### Fixed

- **`/hilbana-finish` and `/hilbana-review` were never loading.** Their frontmatter
  `description` contained `: ` in a plain scalar (`del framework: verifica`,
  `y decide: cierra`), which opens a mapping in YAML and breaks parsing. Claude Code
  loaded 7 of the 9 components, and the two missing ones were exactly half of the
  framework cycle: the worker had no way to finish and the reviewer didn't exist.
- The `SessionStart` hook told the agent its tools were prefixed
  `mcp__plugin_hilbana-memory_hilbana__…`, inherited from the deprecated
  `hilbana-memory` plugin. The real prefix is `mcp__plugin_hilbana_hilbana__…`, so
  the memory reminder pointed at tools that didn't exist, every session.
- The API key format in `plugin.json` said `mil_…`; it is **`hil_…`**. The same typo
  was in the `hilbana-mcp` skill.
- Five references to `/hilbana-mcp-install`, a command that doesn't exist.
- `/hilbana-plan` told the agent to `get_doc` a UUID from a private workspace, which
  no external user could open. It now uses plain `list_docs` + `get_doc`.

### Changed

- Docs and examples no longer carry internal references: example identifiers are
  generic (`ABC-123`) and the memory `scope` is described as the repo folder name.

## [1.1.0] — 2026-07-27

### Added

- Per-task token accounting: `Stop`/`SessionEnd` hooks that read the transcript,
  deduplicate by `message.id` and report to `POST /api/agents/usage`.

### Fixed

- The hooks started with an empty API key whenever the `userConfig` interpolation
  didn't arrive (reproduced on Windows). They now fall back to the plugin's
  credential store; without it, neither token reporting nor memory saving ever ran —
  and did so silently.

## [1.0.0]

### Added

- The all-in-one plugin, consolidating the former `hilbana-memory` and
  `hilbana-agents` into one: MCP auto-registered, per-project memory with load/save
  hooks, the cycle commands, and the `hilbana-mcp` and `hilbana-memoria` skills.
