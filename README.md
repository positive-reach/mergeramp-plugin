# MergeRamp plugin

[MergeRamp](https://www.mergeramp.com) is a merge queue for GitHub. This plugin
lets your coding agent answer questions about your queues and help you set them
up. It works in Claude Code and Codex.

- **Your queue:** why a pull request isn't merging, where it is in line, why it
  left the queue, and why a queue is paused or stopped, with the next step.
- **Setup:** compare a branch's GitHub rules and required checks with what its
  queue mode needs, and say who fixes each gap.
- **Parallel testing:** check that every required check runs on MergeRamp's
  test pull requests, and propose the smallest workflow change when one
  doesn't.

## What it adds

- **The MergeRamp skill:** teaches your agent how to look into a queue and
  explain what it finds. It takes the facts from your workspace, GitHub and the
  [MergeRamp docs](https://www.mergeramp.com/docs).
- **The [MergeRamp MCP server](https://www.mergeramp.com/docs/mcp):** reads one
  workspace you choose, as you. It can't change your queues, pull requests or
  settings.

The skill tells your agent to show you each workflow change and wait for your
approval before editing a file, and never to change branch rules, required
checks, auto-merge or MergeRamp settings.

## Install

You need to be a member of a MergeRamp workspace.
[Set one up](https://www.mergeramp.com/docs/getting-started) if your team
doesn't have one yet.

### Claude Code

In Claude Code:

```text
/plugin marketplace add positive-reach/mergeramp-plugin
/plugin install mergeramp@mergeramp
```

Then enter `/mcp`, select **mergeramp** and sign in to MergeRamp with GitHub.

To install from a shell instead:

```sh
claude plugin install mergeramp --marketplace positive-reach/mergeramp-plugin
```

### Codex

```sh
codex plugin marketplace add positive-reach/mergeramp-plugin
codex plugin add mergeramp@mergeramp
codex mcp login mergeramp
```

The last command opens your browser to sign in to MergeRamp with GitHub.

### Other apps

Claude on the web and desktop, ChatGPT, Cursor and other apps can connect to
the MCP server without the plugin. See
[Connect Claude and other AI apps](https://www.mergeramp.com/docs/mcp).

## Use it

Ask in plain words, for example:

- "Why isn't my PR merging?"
- "Why was PR 482 removed from the queue?"
- "Is main set up correctly for a strict queue?"
- "Will our CI run on MergeRamp's test pull requests?"

Your agent sees only the repositories you can see on GitHub.

## Update

- **Claude Code:** Run `/plugin`, open **Marketplaces**, and update
  **mergeramp**, or turn on auto-update there.
- **Codex:** Run `codex plugin marketplace upgrade mergeramp`.

## Help

- [Documentation](https://www.mergeramp.com/docs)
- [What the MCP connection reads and records](https://www.mergeramp.com/docs/mcp)
- [Privacy Policy](https://www.mergeramp.com/privacy)
- Support: [info@mergeramp.com](mailto:info@mergeramp.com)

## License

Apache-2.0. See [LICENSE](LICENSE). The license does not cover the MergeRamp
name or logo.
