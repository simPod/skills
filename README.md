# simpod/skills

AI agent skills for software development.

This repository contains these skills:

- `gitlab`: explicitly enable and verify squash on merge for GitLab merge
  requests.
- `opencode-session-db`: OpenCode V2 session lookup, rename, and native
  archive/restore through the API, with guidance for legacy transcript archives.
- `opencode-session-id`: exact current-chat ID lookup through the V2 API.
- `onepassword-cli`: safe 1Password CLI secret injection.
- `php`: general PHP typing, testing, style, and verification guidance.
- `php-doctrine-orm`: Doctrine ORM mapping, queries, persistence, and JSONB
  guidance.
- `php-ext-ds-v1`: `ext-ds:^1` API notes.
- `php-ext-ds-v2`: `ext-ds:^2` API notes.
- `php-symfony`: attribute-first Symfony service wiring and container
  verification.
- `renovate-ship`: track open Renovate PRs and MRs in OpenCode, summarize
  release notes for one or all, or fix CI or merge a selected update.
- `test-audit`: test authoring and audit guidance for any repository.
- `testing`: shared policy for test selection, review, analyzer results,
  validation, and CI.
- `typescript-testing`: type-safe TypeScript tests with native assertions.

## Install

With `skills`:

```sh
npx skills add simPod/skills --skill gitlab
npx skills add simPod/skills --skill opencode-session-db
npx skills add simPod/skills --skill opencode-session-id
npx skills add simPod/skills --skill onepassword-cli
npx skills add simPod/skills --skill php
npx skills add simPod/skills --skill php-doctrine-orm
npx skills add simPod/skills --skill php-ext-ds-v1
npx skills add simPod/skills --skill php-ext-ds-v2
npx skills add simPod/skills --skill php-symfony
npx skills add simPod/skills --skill renovate-ship
npx skills add simPod/skills --skill test-audit
npx skills add simPod/skills --skill testing
npx skills add simPod/skills --skill typescript-testing
```

With `dotagents`:

```sh
npx @sentry/dotagents init
npx @sentry/dotagents add simPod/skills --name gitlab
npx @sentry/dotagents add simPod/skills --name opencode-session-db
npx @sentry/dotagents add simPod/skills --name opencode-session-id
npx @sentry/dotagents add simPod/skills --name onepassword-cli
npx @sentry/dotagents add simPod/skills --name php
npx @sentry/dotagents add simPod/skills --name php-doctrine-orm
npx @sentry/dotagents add simPod/skills --name php-ext-ds-v1
npx @sentry/dotagents add simPod/skills --name php-ext-ds-v2
npx @sentry/dotagents add simPod/skills --name php-symfony
npx @sentry/dotagents add simPod/skills --name renovate-ship
npx @sentry/dotagents add simPod/skills --name test-audit
npx @sentry/dotagents add simPod/skills --name testing
npx @sentry/dotagents add simPod/skills --name typescript-testing
npx @sentry/dotagents install
```

### OpenCode `/renovate-ship` command

Install the skill, then copy its bundled
[`commands/renovate-ship.md`](skills/renovate-ship/commands/renovate-ship.md)
into `~/.config/opencode/commands/` (or `.opencode/commands/` for one project).
Installing the skill alone does not register the command.

Run `/renovate-ship` in a GitHub or GitLab repository with authenticated `gh` or
`glab`, respectively, and the OpenCode PR tracker installed. With no arguments,
it discovers open Renovate requests and tracks those that are unassigned or
assigned to you. Use `see all` (or `see all mrs`) to summarize release notes for all open Renovate requests without
tracking. `see`, `fix`, and `merge` accept one dependency, a comma-separated
list, or clear shorthand. For example, `/renovate-ship merge types all` selects
all open `@types/*` updates. `fix` repairs CI without approving or merging.
`merge` waits for CI, fixes in-scope failures, and merges each selected request
in order.
