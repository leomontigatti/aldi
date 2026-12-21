# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --comments`, filtering comments by `jq` and also fetching labels.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> --comment "..."`

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

## Labels

Every project carries the shared label set; what each label means, how triage uses them, the queue and
the sync are `~/.agents/workflow/labels/README.md`. **Triaged means ready.** A triaged issue (one
`priority:*`, at least one type) without `question` is ready for an agent; a decision Leo owes adds
`question`; hands-on work is assigned to Leo, not labelled.

**`priority:urgent`** here: she cannot translate a document today, or a release broke her install.

This repo's one extra label lives in [`.github/labels.json`](../../.github/labels.json); after changing it,
run `uv run just labels-sync --dry-run` and read its plan: a label it deletes is stripped from every issue that
carries it, so relabel those issues first (the README's § Syncing a repo). Then run `uv run just labels-sync`.

- **`source:app`** marks an **Error Report**: the app opens it from her laptop with `bug` and `needs-triage`,
  and adds a comment instead of a new issue when the same problem repeats
  ([ADR 4](../adr/0004-errors-reported-as-public-issues.md)). Triage it like any bug; the report names the app
  version and the failed pages, never the document, so reproducing it means asking her which document it was.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments` then keep only `authorAssociation` of `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE` (drop `OWNER`/`MEMBER`/`COLLABORATOR`).
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> --comments`.

## PRD workflow

A PRD is one issue with a `## Problem Statement`, `## Solution`, numbered user stories, `## Implementation
Decisions`, `## Testing Decisions`, `## Out of Scope` and `## Further Notes`, written by `/to-spec` from the
conversation and triaged like any issue. Its slices are sub-issues created by `/to-tickets`
([Ticket operations](#ticket-operations)). The PRD is closed by the PR that closes its chain, never by hand.

## Ticket operations

- **Sub-issue**: a child of the PRD (or of any parent issue) through GitHub's sub-issues. `gh api` on the
  sub-issues endpoint adds one; `gh issue view <PRD> --json subIssues` lists them.
- **Blocking**: GitHub's native issue dependencies:
  `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`,
  where `<blocker-db-id>` is the blocker's numeric database id (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`,
  not its `#number`). `gh issue view <n> --json blockedBy --jq '[.blockedBy.nodes[] | select(.state == "OPEN") | .number]'`
  lists the open blockers (the raw field keeps closed ones too); an issue with one is not in the queue.
- **Frontier**: the open tickets whose blockers are all closed, in the order the PRD lists them.
- **Creating a slice**: `gh issue create --title ... --body ...` with the PRD's priority, type and milestone.
  The body names the behaviour the slice delivers and its acceptance criteria, not
  file paths.

## Closing an issue

Close with `gh issue close <n> --comment "..."`. A closure that is a decision not to do the work adds
`--reason "not planned"` and starts its comment with `Closure:` saying why; a closure that is done says what landed (a commit or a PR).
