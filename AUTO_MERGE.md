# Auto-merge rules: the-ai-team-plugin

An automated merge check reads this file from the base branch of each pull request opened by an
agent. It runs in shadow mode: it reports "would merge" or "would hand it to a maintainer" and
merges nothing.

Only documentation can pass, because a merge to main reaches users:

- The marketplace entry points at this repository without a pinned version, so a new install copies
  main. The agents, commands, skills, playbooks and hooks in it run on the user's machine.
- Every merge to main runs the `Release` workflow. A `feat`, `fix`, `perf` or breaking commit
  publishes a new version, the CLI binaries and the `kanban-viewer` image. A `docs` commit does not.
  The release follows the commit type and ignores which files changed, so title a docs change
  `docs:`. The check cannot read the commit type, so whoever merges has to look at it.

## What "would merge" requires

- `Detect Changes`, `Validate Commit Messages` and `OKtoMerge / Review` each concluded `success` on
  the PR head. They run on every PR to main. `skipped` and `neutral` do not count as success.
- At most 200 changed lines and 8 files.
- Every file is in `allow_paths` and none is in `deny_paths`. `.github/**` and agent instruction
  files are always denied.
- No dependency change, no test change that removes or loosens a check, and a `Refs #n` to an issue
  labelled `agent`.

The test jobs (`Root Test Suite`, `Go CLI`, `Kanban Viewer`, `MCP Server`, `Shared Package`,
`dist freshness check`) are left out. Each runs only when its own files change and is skipped on
other PRs, so requiring one would block every docs PR.

```yaml
max_changed_lines: 200  # small enough to read in one sitting
max_changed_files: 8  # keeps a verdict to one focused change
required_checks:
  - "Detect Changes"  # shows that CI ran on this head
  - "Validate Commit Messages"  # the commit type decides whether a merge publishes a release
  - "OKtoMerge / Review"  # review check, and the only one that reads the prose
allow_paths:
  - "docs/**"  # guides and notes, except the ones denied below
  - "README.md"  # root readme
deny_paths:
  - ".github/**"  # CI and release workflows; the check also denies these on its own
  - "docs/ORCHESTRATION.md"  # the playbooks tell the orchestrator to read it at run time
  - "docs/PLUGIN-DEV.md"  # CLAUDE.md sends agents to it
  - "{agents,commands,skills,playbooks}/**"  # prompts that run on users' machines
  - "{hooks,scripts,bin,src}/**"  # hooks, the CLI launcher, release script and their tests
  - "packages/**"  # CLI, API server, dashboard, database schema and migrations
  - ".claude-plugin/**"  # plugin manifest, marketplace entry and version
  - ".mcp.json"  # MCP servers the plugin starts
  - "{prd,adr}/**"  # plans and decisions that agents build from
  - "{.releaserc.json,.commitlintrc.yml}"  # what counts as a release
  - "CHANGELOG.md"  # release history
  - "**/Dockerfile*"  # image build
  - "**/docker-compose*.yml"  # stacks that users start
  - "**/.env*"  # environment files and secrets
  - "**/SKILL.md"  # agent skills
  - "**/CLAUDE*.md"  # agent instructions
  - "**/AGENTS*.md"  # nested agent instructions
  - "**/.claude/**"  # agent settings at any depth
  - "ateam.config.json"  # commands that agents run
  - "AUTO_MERGE.md"  # a PR must not loosen the rules it is judged by
deny_kinds:
  - new_or_bumped_dependency  # any package.json, go.mod or lockfile change
  - test_deleted_skipped_or_loosened  # deleted test, added skip/only, or fewer assertion lines
  - expected_value_edited  # a removed or edited assertion line in a test file
  # new or changed handler in an API route; packages/ is denied above as well:
  - route_action_added_or_changed  # diff matches export ((async )?function|const) (GET|POST|PUT|PATCH|DELETE)\b
  - missing_issue_reference  # PR body must say Refs #n to an issue labelled agent
```
