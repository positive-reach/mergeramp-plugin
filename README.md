# MergeRamp for Claude Code

[MergeRamp](https://www.mergeramp.com) is a merge queue for GitHub. This plugin
lets Claude Code answer questions about your queues and help you set them up:

- **Your queue:** why a pull request isn't merging, where it is in line, why it
  left the queue, and why a queue is paused or stopped, with the next step.
- **Setup:** compare a branch's GitHub rules and required checks with what its
  queue mode needs, and say who fixes each gap.
- **Parallel testing:** check that every required check runs on MergeRamp's
  test pull requests, and propose the smallest workflow change when one
  doesn't.

It adds the MergeRamp skill and connects the
[MergeRamp MCP server](https://www.mergeramp.com/docs/mcp), which reads your
workspace and changes nothing. Claude shows you each workflow change and waits
for your approval before editing a file. It never changes branch rules,
required checks, auto-merge or MergeRamp settings.

## Install

In Claude Code:

```text
/plugin marketplace add positive-reach/mergeramp-claude-plugin
/plugin install mergeramp@mergeramp
```

Then enter `/mcp`, select **mergeramp** and sign in to MergeRamp with GitHub.
Claude sees only the repositories you can see on GitHub.

From a shell:

```sh
claude plugin install mergeramp --marketplace positive-reach/mergeramp-claude-plugin
```

## Use it

Ask in plain words, for example:

- "Why isn't my PR merging?"
- "Is main set up correctly for a strict queue?"
- "Will our CI run on MergeRamp's test pull requests?"

## Update

Run `/plugin`, open **Marketplaces**, and update **mergeramp**, or turn on
auto-update there.

## Help

- Docs: https://www.mergeramp.com/docs
- What the MCP connection records: https://www.mergeramp.com/docs/mcp
- Support: info@mergeramp.com

## License

Apache-2.0. See [LICENSE](LICENSE). The license does not cover the MergeRamp name or logo.
