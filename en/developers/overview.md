---
title: "Developers"
description: "Using Zenyth from your own programs: scripts, editors and other agents."
---

Zenyth runs on your computer, and your programs reach it through the `zenyth` command. There are three ways in:

| You want to | Use | See |
|---|---|---|
| ask once from a script or a CI job, and read the answer | `zenyth -p` | [Scripts and one-shot runs](../terminal/scripts.md) |
| have an editor use Zenyth as its agent | `zenyth acp` | [Zed and JetBrains](../plugins.md) |
| give another agent Zenyth's browser, media and search tools | `zenyth mcp serve` | [Zenyth as an MCP server](../mcp.md) |

[Building on Zenyth](building-on-zenyth.md) says which to pick and what each one gives your program.

## Keys and the hosted models

There are no API keys to create for the hosted models. A program that uses Zenyth through one of the commands above is paid from the credit of the account that computer is signed in to, at the prices on the [models page](https://zenyth.sbs/dashboard/models). See [Hosted models and credit](../hosted-models.md).

To point Zenyth at a server of your own instead, see [Gateways](../gateways.md), or [Running with nothing set up](../terminal/scripts.md) for a one-off run.
