# Parallel testing and CI on test PRs

For turning on Parallel testing, and for CI that doesn't run on MergeRamp's
test PRs: a queue paused with "Checks haven't started" or "A required check
was skipped", or **GitHub setup** showing **Not verified** for **Run your CI
on MergeRamp's test pull requests**.

Docs: https://www.mergeramp.com/docs/parallel-testing-setup (prerequisites,
turning it on and the workflow checklist),
https://www.mergeramp.com/docs/parallel-testing (how it works) and
https://www.mergeramp.com/docs/queue-paused#checks-havent-started.

## What test PRs are

To test queued PRs together, MergeRamp opens draft PRs from branches that
start with `mergeramp/test/` into the queue's branch. The MergeRamp App opens
them, and each test pushes a new commit, so GitHub sends the `pull_request`
event with the `synchronize` action. Every check the queue's branch requires
must run on them. If the setup page describes this differently, follow the
page.

## Before turning it on

Check the "Before you turn it on" list on
https://www.mergeramp.com/docs/parallel-testing-setup.md. Two items you can
check from here:

- **Strict mode is verified:** see [setup.md](setup.md).
- **CI runs on test PRs:** the docs list it as a prerequisite, though MergeRamp
  only warns when it isn't met. Recommend fixing CI first, with steps 1 to 5
  below, so the queue doesn't pause as soon as Parallel testing starts.
- **No ruleset covers test branches:** rules for a branch name are returned
  even if the branch doesn't exist, so this should print an empty list:

  ```sh
  gh api repos/OWNER/REPO/rules/branches/mergeramp/test/probe
  ```

  If a ruleset applies, its owner (a GitHub admin of the repository, or an
  organization owner for an organization ruleset) leaves that prefix out of
  it.

## 1. Gather the evidence

- **MergeRamp's verdict:** The enrolled branch's setup problems name the
  check, workflow file and job that need a change. The queue read's `testCi`
  says what each required check did on the latest test PR: ran, missing (none
  reported a few minutes after the test commit) or skipped. A paused queue
  says what happened and the next step.
- **The required checks:** read them as in [setup.md](setup.md), step 3.
- **The test PR itself:** look at what GitHub ran on it.

  ```sh
  gh pr list --state all --limit 20 --json number,headRefName,isDraft \
    --jq '.[] | select(.headRefName | startswith("mergeramp/test/"))'
  gh pr checks NUMBER
  ```

  A check that ran on the PR but is skipped or absent on its test PR is the
  one to fix. Without `gh` porcelain, read the test commit's checks over REST:
  `gh api repos/OWNER/REPO/commits/SHA/check-runs --jq '.check_runs[] | [.name, .conclusion] | @tsv'`.

## 2. Find the job behind each check

For each required check except `mergeramp`, find the workflow and job in
`.github/workflows/` that reports it. The MergeRamp App reports `mergeramp`
itself, so it isn't one of your CI checks. A GitHub Actions check is named after the job's `name:`, or
its key when it has none. A matrix job adds its values in parentheses, and a
job in a reusable workflow is named "caller job / called job". If no job
reports the check, another service does: say which, and that it must run for
draft PRs from branches that start with `mergeramp/test/`. If the job exists
but can't run on any PR, for example it runs only on `push`, the check can't be
reporting on PRs today either: point out the mismatch and ask what reports it.

## 3. Check each job

Use the checklist under "Make sure CI runs on test PRs" on
https://www.mergeramp.com/docs/parallel-testing-setup.md. When this was
written it checked:

- **Trigger:** the workflow has a `pull_request` trigger. One that runs only
  on `push` doesn't start.
- **Event types:** its `types`, if listed, include `synchronize`.
- **Branches:** its `branches` or `branches-ignore` filter includes the
  queue's branch.
- **Paths:** a `paths` filter runs it only when matching files change.
- **Job conditions:** no `if:` on the job, or on a job it `needs`, skips
  drafts or PRs opened by an app.

## 4. Propose the smallest change

Show each change as a diff and wait for approval before you edit. The setup
page shows the usual fixes. To keep skipping your own drafts but run on test
PRs:

```diff
-    if: github.event.pull_request.draft == false
+    if: github.event.pull_request.draft == false || startsWith(github.head_ref, 'mergeramp/test/')
```

To start on drafts that get new commits, add `synchronize` to `types`, or
remove `types` to use GitHub's default.

Never make a check pass without running it: don't add `continue-on-error`,
don't make the job skip, and don't remove the check from the required checks.
GitHub counts a skipped check as passing, which is why MergeRamp pauses the
queue when one is skipped on a test PR.

## 5. After the change

If the queue is already paused because a check was skipped, it can't merge
the fix while it waits. The docs' way out is to turn Parallel testing off,
merge the fix, then turn it back on. Relay the steps under "A required check
was skipped" on https://www.mergeramp.com/docs/queue-paused.md rather than
giving them from memory.


The change has to reach the queue's branch, because test PRs are built on
it. Then a GitHub admin of the repository selects **Check again** in
**GitHub setup**. The warning clears on the next test PR that shows every
required check running.

Turning Parallel testing on or off, and its settings, are changed in MergeRamp
by a GitHub admin of the repository. Turning it on also needs GitHub's "Require
branches to be up to date before merging" turned off for the queue's branch,
and turning it off needs that rule turned back on. Point to the setup page for
both rather than giving the steps from memory.
