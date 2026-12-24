# Setup

For setting up a queue, checking a repository's setup, "setup incomplete", a
queue that never starts, a missing `mergeramp` check, and choosing or
switching a mode.

Docs: https://www.mergeramp.com/docs/getting-started (setup steps and the
branch rules for each mode), https://www.mergeramp.com/docs/queue-modes,
https://www.mergeramp.com/docs/configuration and
https://www.mergeramp.com/docs/mergeramp-check.

## Who does what

People do the setup steps. In MergeRamp: signing in, creating the workspace,
installing the GitHub App, picking a plan, enrolling a branch, changing its
mode or Parallel testing, and selecting **Check again**. In GitHub: branch
rules, rulesets, required checks and "Allow auto-merge". The quickstart and
the workspace roles page say which role each step needs. You compare what is
there with what the mode needs, and say exactly what is missing and who fixes
it.

## 1. Where things stand in MergeRamp

With the MergeRamp tools:

- **The workspace:** its plan and the user's role. A plan that isn't active
  stops every queue. See
  https://www.mergeramp.com/docs/workspace-and-billing#who-can-do-what.
- **The branch:** the enrolled branches give each one's mode, Parallel testing
  settings, setup state and problems. Relay the problems as written: they are
  MergeRamp's own "GitHub setup" checklist.
- **No queue:** reading the repository by name says why, for example the App
  can't see it or no branch is enrolled. For the App's repository access, see
  https://www.mergeramp.com/docs/github-permissions#repository-access. To
  enroll, see https://www.mergeramp.com/docs/configuration#enroll-a-branch.

Without the tools, ask the user what MergeRamp's **GitHub setup** checklist
shows on the repository's page.

## 2. What the mode needs

Read the requirements for the branch's mode from the docs each time, not from
memory: the "Set the GitHub branch rules" section of
https://www.mergeramp.com/docs/getting-started.md, and for Parallel testing
the "Before you turn it on" section of
https://www.mergeramp.com/docs/parallel-testing-setup.md. Turn the steps into
a checklist.

## 3. What GitHub has

Read the effective rules for the branch. They combine repository rulesets,
organization rulesets and classic branch protection:

```sh
# Repository, from the checkout
gh repo view --json nameWithOwner --jq .nameWithOwner

# Rulesets that apply to the branch: required checks, their source and the up-to-date rule
gh api repos/OWNER/REPO/rules/branches/BRANCH

# Classic branch protection, including its required checks
gh api repos/OWNER/REPO/branches/BRANCH --jq .protection

# Whether "Allow auto-merge" is on (often hidden without admin access)
gh api repos/OWNER/REPO --jq .allow_auto_merge

# The MergeRamp App's ID, to compare with a required check's source
gh api apps/mergeramp --jq .id
```

How to read them:

- **Required checks:** In a ruleset, the `required_status_checks` rule lists
  each check's `context` and `integration_id`. The
  `strict_required_status_checks_policy` field is GitHub's "Require branches to
  be up to date before merging" rule. In classic protection, the `checks`
  list gives each check's `app_id`.
- **The `mergeramp` check's source:** In strict mode, its `integration_id` or
  `app_id` should be the MergeRamp App's ID. A required `mergeramp` with no
  source or another source is a common cause of trouble. See
  https://www.mergeramp.com/docs/mergeramp-check.
- **Where a rule comes from:** Each ruleset rule names its source, the
  repository or the organization. An organization ruleset needs an
  organization owner to change.
- **What you can't read:** A 403, a 404 or a missing field usually means the
  user lacks admin access. Say which setting you couldn't read, and ask a
  GitHub admin of the repository to check it in the repository's settings.

## 4. Report the gaps

List each requirement from step 2 with what you found, who fixes it and
where. Then say that a GitHub admin of the repository selects **Check again**
on the repository's page in MergeRamp once the changes are made.

## Common symptoms

Go to the page that owns each one:

- **The queue never started:**
  https://www.mergeramp.com/docs/queue-paused#the-queue-hasnt-started
- **GitHub doesn't suggest the `mergeramp` check:** the "Set the GitHub branch
  rules" section of https://www.mergeramp.com/docs/getting-started
- **A private repository on a GitHub plan without branch rules:**
  https://www.mergeramp.com/docs/queue-paused#githubs-plan-doesnt-include-branch-rules
- **The App lost access to the repository:**
  https://www.mergeramp.com/docs/queue-paused#repository-removed-from-the-github-app
- **Choosing a mode:**
  https://www.mergeramp.com/docs/queue-modes#which-one-to-choose
- **Switching mode:**
  https://www.mergeramp.com/docs/configuration#change-a-branchs-mode
- **Stopping the queue on a branch:**
  https://www.mergeramp.com/docs/configuration#unenroll-a-branch
- **Parallel testing:** [parallel-testing-ci.md](parallel-testing-ci.md)
