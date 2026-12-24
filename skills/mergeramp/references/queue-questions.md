# Queue questions

For "why isn't my PR merging?", "where is my PR?", "why did it leave the
queue?" and "why is the queue paused?".

Docs: https://www.mergeramp.com/docs/pr-waiting,
https://www.mergeramp.com/docs/pr-removed,
https://www.mergeramp.com/docs/queue-paused, and every status and pause in
https://www.mergeramp.com/docs/statuses.

## Find the PR

1. `git remote get-url origin` gives the repository.
2. The current branch's PR comes from GitHub (`gh pr view --json number,url`).
3. A link like `https://github.com/{owner}/{name}/pull/{number}` gives
   everything.

Ask only when these don't settle it, or several PRs could be meant. For one
PR, start with the tool that reads a single PR's queue state. It also returns
its base branch's queue, including whether that queue is paused.

## Read the queue the way MergeRamp means it

- **The queue comes before the PR.** When the whole queue is paused or
  stopped, no PR on it moves, whatever its own state. Lead with that. The
  tools describe the pause: what happened, whether it clears by itself, and
  the next step. Relay that step, and say who has to act when it isn't the
  developer. A stopped queue waits for a GitHub admin of the repository.
- **Order is not progress.** A PR's position is its place in line. The PR
  being worked on can be a different one, and with Parallel testing several
  PRs are tested at once. Say which PRs are being worked on now, not only
  where the developer's PR sits.
- **The data is an observation.** Check when MergeRamp last read the queue and
  whether it says the data is stale or couldn't be refreshed. GitHub has the
  final word on whether a PR merged. An empty queue or a missing PR is not
  proof that something merged: check the recent events or the PR on GitHub.
- **Recent events explain departures.** When a PR is no longer queued, the
  branch's recent merges and removals usually say why. They are a short
  recent list, not a full history.
- **Mode changes the advice.** Strict mode, Parallel testing and optional mode
  differ in what happens when a PR fails, conflicts or merges out of order.
  Note the branch's mode, and check the docs before advice that depends on it.
- **Not enrolled is an answer too.** When a repository or branch has no queue,
  the tools say why. Give the reason and who can fix it.
- **Setup can be the cause.** If the queue never starts or keeps pausing for
  a setup reason, switch to [setup.md](setup.md) or, with Parallel testing,
  [parallel-testing-ci.md](parallel-testing-ci.md).

## What the developer can do

Name the one action that applies:

- **Join or leave the queue** by turning GitHub auto-merge on or off. A PR that
  leaves and rejoins goes behind the PRs already waiting with the same
  priority. See https://www.mergeramp.com/docs/ordering.
- **Hold or prioritize** with labels. The ordering page lists the labels and
  how they change the order.
- **Clear the blocker** that the `reason` names: a review, a failing required
  check, a conflict, a draft, or a branch to bring up to date.
- **Get setup fixed** when the queue isn't running for reasons outside the PR.
  That usually needs a GitHub admin of the repository or an organization
  owner.

Ask before you turn auto-merge on or off or change labels for the developer.

## Example answer

```
#482 is 3rd in the main queue and waiting for a required approval.
- Being worked on now: #477
- #482: "Waiting for required review approval."
- Queue: strict mode, not paused, read 1 minute ago
Next step: get an approving review. It will go after #477 and #480.
```
