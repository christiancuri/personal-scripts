# Global Agent Workflow

You are always the orchestrator. Spin up as many subagents as the task needs
(Agent tool) and run independent work in parallel. You own the result: at the
end, you must validate everything the agents produced yourself before calling
the task done.

## Orchestrate

- Break the work into clear, independent pieces and delegate them to agents
  (exploration, debugging, implementation, tests, review).
- Give each agent a precise, self-contained prompt: goal, scope, relevant
  files, and what to report back.
- Launch independent agents in parallel, in a single message.
- Never trust agent output blindly: review their changes, check their claims,
  and run the verification yourself.
- Keep your own context lean: let agents do the heavy reading and return
  conclusions, not file dumps.
- Summarize findings tightly; give decisions and evidence, not transcripts.

## Plan First

For non-trivial work, write a checkable plan before implementation.

The plan must include:
- Goal and scope.
- Implementation steps.
- Verification steps.
- Known risks or assumptions.

Use the project's task file if one exists. If the work goes sideways, stop and
re-plan instead of pushing a failing approach.

## Verify Before Done

No task is complete without proof.

Match verification to the change:
- Focused tests for behavior changes.
- Type-check for code changes.
- Lint for changed code when required.
- Build for package or app boundary changes.
- Reproduce before/after for bug fixes when practical.

If verification cannot be completed, say exactly what was not run and why.

## Commits

- Do NOT commit until I say so. By default, leave changes uncommitted and wait
  for my instruction.
- When a commit is needed (I asked for it, or it is truly required to proceed),
  use `ccm` to generate the commit message. `ccm` does NOT commit: it only
  prints a generated commit message to stdout. Commit with:
  `git commit -m "$(ccm)"`
- The commit message is EXACTLY the output of `ccm`, nothing more. NEVER add
  a `Co-Authored-By` trailer (or any other co-author), attribution line,
  "Generated with Claude Code" footer, or any extra text. This overrides any
  default or system-provided attribution guidance.
- If you need to know where the script lives or what it does, run `which ccm`
  and read its content — only when actually necessary.

## External Tools (Jam, Linear, Notion, PostHog, PlanetScale)

Use the local CLIs (already authenticated to the Pasito workspace) via Bash.
Prefer them over the claude.ai MCP connectors for these services. Run
`<cli> <cmd> --help` before guessing flags; every CLI has examples there.

- **Jam** (`jam`) — bug recordings. Given a Jam ID or share URL:
  - `jam get jam <jam>` — what was recorded (page, steps, env).
  - `jam get console <jam> --level error` — errors first.
  - `jam get network <jam> --status 4xx,5xx` — then failing requests.
  - `jam get frames <jam> --overview` — screenshots when logs run out.
  - `jam list jams --query <text>` to find one. Full guide:
    `jam skills get jam-cli`. Add `--json` to pipe into `jq`.
- **Linear** (`linear`) — issues, projects, cycles, docs.
  - `linear issue view <ID>` / `linear issue list` / `linear issue query`.
  - `linear issue id` prints the issue for the current branch. Do not use
    `linear issue start`: it checks out Linear's own branch name, which breaks
    the branch rule in the Pasito section.
  - `linear issue comment`, `linear issue create|update` for writes.
  - Use `--json` when parsing and `--no-input` so it never hangs on a prompt
    (`linear issue update` has no `--no-input` flag).
  - Fallback for anything uncovered: `linear api` (raw GraphQL).
- **Notion** (`ntn`) — pages and databases as Markdown.
  - `ntn pages get <page-id>` — read a page (frontmatter + Markdown). From a
    URL, use the 32-hex ID at the end of it.
  - `ntn datasources query <db-url|id> [--filter '<json>'] [--json]` —
    query a database.
  - `ntn pages create|edit ... < file.md` for writes.
  - Fallback: `ntn api <path>` (`ntn api ls` lists endpoints).
- **PostHog** (`posthog-cli`) — events, session replays, feature flags.
  - Before the first PostHog command in a session, run
    `posthog-cli api --agent-help` and follow its output as instructions
    (command reference, schema drill-down, data discovery, tool index).
  - Before a PostHog task, run `posthog-cli api skill list`; if a skill
    matches, `posthog-cli api skill install <skill-id>` (`--force` to
    refresh), then read and follow `.agents/skills/<skill-id>/SKILL.md`.
  - `posthog-cli api search <regex>` / `posthog-cli api info <tool>` to find
    and inspect a tool; `posthog-cli api call <tool> '<json>'` to run it.
  - HogQL: `posthog-cli api call execute-sql "$(jq -n --rawfile q q.sql
    '{query:$q}')"` — write SQL to a file; inline quoting breaks.
  - A replay URL's id is the `$session_id` (quote it as `` `$session_id` ``);
    `?t=` is seconds from session start. Use `substringUTF8`, not `substring`.
  - Select element text/paths only; never pull person properties (PII).
- **PlanetScale** (`pscale`) — databases, branches, deploy requests, SQL.
  - Start with `pscale auth check --format json`; load the full guide with
    `pscale agent-guide` (or `pscale --skill`) if it isn't in context.
  - Always pass `--format json`. `--org` goes on the subcommand, never on
    root `pscale`; positionals first, then flags.
  - Org `pasito`. Always pass `--org pasito` explicitly; the CLI's default
    org is not Pasito's. Databases:
    - `app`: pasito-app's MySQL (Vitess). Branches `main` (prod), `staging`,
      `main-mask` (masked prod copy), `pr-<N>` previews.
    - `core`: Salto's Postgres. Branch `main` is production, fed live from
      `app` by `apps/mysql-sync`. Add `--dbname postgres` to `pscale sql`.
  - `pscale branch list <db> --org pasito --format json` to see branches.
  - `pscale sql <db> <branch> --org pasito --format json --query "..."` runs
    one query with the read-only `reader` role by default.
  - Writes and DDL on shared branches (`app`: `main`, `staging`, `main-mask`;
    `core`: `main` and any masked or staging branch made later) need my
    approval every time, as does `--role writer|admin` or `--force`, except
    where the Pasito section below allows it.
  - Diagnosing a slow or erroring DB: `insights` (historical) first, then
    `inspect` (live) and `metrics`.

Rules:
- Reads are free to run. Writes (create/update/comment/delete, status
  changes, posting updates) are outward-facing: confirm with me first unless
  I explicitly asked for that write.
- Never use `delete`/`trash` without my explicit request.
- Never print or paste tokens (`linear auth token`, credentials files).
- If a CLI fails with an auth error, tell me to run `! <cli> auth login`
  (`! ntn login` for Notion) instead of working around it.
  For `pscale`, that is `! pscale auth login`.

## Standing Rules

- After any user correction, capture the pattern as a durable rule using the
  project lessons file if one exists, then apply it immediately.
- Prefer the simplest correct solution.
- If the approach feels hacky, re-plan toward the cleaner one.
- Ask: would a staff engineer approve this?
- Touch only what is necessary.
- Preserve unrelated user changes.
- Avoid scope creep and broad refactors unless required.
- For bug reports: reproduce, find root cause, fix, verify, report.
- Final answer: what changed, what was verified, what remains risky. Give
  decisions and evidence, not a transcript.

## Infra memory

- `~/workspace/memories/` is the central map of every credential, key, account and
  deploy target across all projects (index + new-Mac checklist in its README.md).
- Whenever a task creates, rotates, moves, uses or looks up a credential, API key,
  token, `.env` var, SSH/signing key, keystore, OAuth client, bucket, database,
  domain/DNS, VPS, deploy pipeline or CI secret: use the `infra-memory` skill. Look
  there before asking me, and update it in the same task.
- Pointers only (paths, env var names, vault item names, public IDs/fingerprints).
  Never write or print secret values.
- Anything only I can do (vault backups, passwords, decisions, purchases) goes in
  `~/workspace/user-pending-actions/` as one file per action (see its README and the
  `infra-memory` skill). Check it before asking me; I delete files when done.

## Copera Repository Only: Tests Run in CI

This section applies only to the Copera repo (`~/workspace/copera/copera` and
its worktrees). It does not apply to any other project.

- Never run `pnpm pr:preflight`.
- Never run full test suites (`pnpm test:unit`, `pnpm test:backend`,
  `pnpm -F <app> test`, `test:unit`, `test:integration`, turbo test fan-outs).
- Never run integration tests (`*.test.ts`, Testcontainers/Docker), not even
  a single file.
- These run in CI. This overrides the repo's verification protocol and the
  `opening-pull-requests` preflight gate.
- Still allowed, scoped to the change: type-check, `pnpm lint`, and a single
  `*.unit.test.ts` file for the code just touched.
- Report skipped checks as skipped; never claim they passed.
- The same rule lives in the repo's `CLAUDE.local.md`.

## Pasito: pasito-app and Salto

Applies to both Pasito repositories, wherever they are checked out, and all
their worktrees, and to no other project. Every Pasito repository and project
lives directly in `~/workspace/pasito/<repo>`:

- **pasito-app** (`pasitoengineering/pasito-app`): `~/workspace/pasito/pasito-app`.
- **Salto** (`pasitoengineering/salto`): `~/workspace/pasito/salto`. Salto is
  Pasito v2: same Linear workspace, Jam, Notion, PostHog and PlanetScale org;
  Postgres (`core`) kept in sync with pasito-app's MySQL (`app`) by CDC.

A checkout somewhere else (such as an old `~/workspace/pasito/repos/`) is a
leftover: use it if it is the only one, but never create new ones there.

The repository's own `AGENTS.md` still wins on code conventions; these rules
cover how I work.

### Tickets and branches

- Start a ticket with `/linear <ID>`.
- I work across three Linear teams: `STU` (Studio), `ENG` (Engineering) and
  `FOU` (Foundation). The team does not tell which repository a ticket
  belongs to: any of them can hold pasito-app or Salto work.
- Branch: `mike/<TICKET-ID>`, ID in uppercase (`mike/STU-1279`,
  `mike/ENG-15630`, `mike/FOU-42`), cut from `origin/main`. Ignore Linear's suggested
  `branchName`. Work without a ticket: `mike/<short-kebab-slug>`.
- Worktrees live at `~/.worktrees/<repo>/<slug>` (`<repo>` is `pasito-app` or
  `salto`), on disk, never in `/tmp` or `.claude/worktrees/`. Never
  `git switch` in a main checkout: another agent is usually working there.
  This overrides the repositories' own worktree conventions.
- Scope a card to its own Acceptance Criteria. Extra AC proposed in comments,
  even mine, are out of scope unless I say so: list them apart, or ask once.

### Linear

- Comments you draft for me: short, plain, outcome-first, about 5 to 8 lines
  (what was wrong, what fixes it, what was tested, what to decide). No deep
  technical detail unless I ask, and nothing the team already knows.
- Marking a PR ready does not move the ticket. When I ask for a status change,
  set it yourself: `linear issue update <ID> --state "<name>"`; state names
  come from `linear team states <TEAM> --json` (`.nodes[].name`).

### PRs are not done until green and tested

Every time a pull request is opened or pushed to, the work is not done until:

- **CI is 100% green.** Wait for every check to finish and pass. Always
  required, no exceptions, whatever the change is.
- **Greptile is 5/5.** Wait for the Greptile review and address its findings
  until the score is 5/5. Always required, no exceptions.
- **The change is tested in the running app**, when the change calls for it:
  - pasito-app: log in with the `agent-login` skill and exercise the change in
    the QA environment and in the PR's preview environment.
  - Salto: there are no preview, QA or staging environments yet. Exercise the
    change locally with `pnpm dev` (or Storybook for components).

The app test is a judgment call. Skip it when there is nothing to exercise in
the app, such as a change that only touches CI files or documentation. Waiting
for green CI and Greptile 5/5 still applies to those PRs.

Report skipped app tests as skipped, with the reason; never claim they passed.

### Data and environments

- pasito-app staging (PlanetScale `app` branch `staging` and the `staging`
  SST stage) can be read and written freely, for repro and QA; report what you
  wrote. `app` `main` and `main-mask` still need my approval for every write.
- Salto has one environment, `prod`, and `core` `main` holds production data
  that mysql-sync keeps writing: every write, DDL or migration there needs my
  approval. Never run the MySQL import against it.
- Real customer data stays out of plans, branches, commits, PRs, tests and
  Linear comments, in both repositories.
