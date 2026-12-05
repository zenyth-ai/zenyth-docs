---
title: "Commands and options"
description: "Everything zenyth takes on the command line: its commands and its options."
---

`zenyth --help` prints this list too.

## Commands

| Command | Does |
|---|---|
| `zenyth` | open a conversation |
| `zenyth -p "question"` | ask once, print the answer and exit; see [Scripts and one-shot runs](scripts.md) |
| `zenyth gui` | open the window instead |
| `zenyth serve` | answer chat apps and run scheduled jobs, with no window |
| `zenyth setup` | name, sign in, provider, model, install |
| `zenyth doctor` | check the setup, the disk and the gateway |
| `zenyth cloud` | run a task on Zenyth's servers (Pro); see [Zenyth Cloud](../cloud.md) |
| `zenyth wallet` | the wallet the agent pays from, and its limits; see [Wallet](../wallet.md) |
| `zenyth mcp` | add, list, get or remove MCP servers; see [MCP servers](../mcp.md) |
| `zenyth mcp serve` | offer the browser, media and search tools to another agent over MCP |
| `zenyth acp` | serve an editor over the Agent Client Protocol |
| `zenyth --uninstall` | take it off again |

## Options

| Option | Does |
|---|---|
| `-c`, `--continue` | resume this folder's most recent session |
| `-r`, `--resume [id]` | choose a session, or open the one with this id (the id `/where` shows) |
| `--worktree` | work in a git worktree of its own, on a branch made from HEAD, leaving your checkout alone |
| `--mode <mode>` | how much runs without asking: `default`, `accept-edits`, `plan`, `auto`, `dont-ask` or `bypass` |
| `--yes` | the same as `--mode bypass`: run tools without asking, except risky ones |
| `--plan` | the same as `--mode plan`: read and search only |
| `--model <id>` | this session's model, leaving the default as it is |
| `--gateway <name>` | the gateway that model is on |
| `--effort <level>` | how hard it thinks in this session, or `auto` |
| `--memory <when>` | when this session saves to memory: `when-asked`, `ask` or `auto` |
| `--memory-scope <where>` | where it keeps memory: `auto` (everywhere), `project` or `chat` |
| `--private` | a new private chat: only its own notes load, and it saves only when asked |
| `--offline` | with `doctor`: leave the network alone |
| `-h`, `--help` | the list of commands and options |
| `-V`, `--version` | which version this is |

The modes are explained in [Asking first and modes](../app/permissions.md), and memory in [Memory](../app/memory.md).

## Examples

```sh
zenyth --mode accept-edits --worktree
zenyth -r 16
zenyth doctor --offline
```

With no mode option, the terminal starts in the mode the window starts sessions in.
