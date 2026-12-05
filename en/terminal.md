---
title: "The terminal"
description: "zenyth in a terminal: how to start it, its options, and every slash command."
---

The same agent, in a terminal, with the same account, sessions and settings as the app.

## Starting it

| Command | Does |
|---|---|
| `zenyth` | open a conversation |
| `zenyth -p "question"` | ask once, print the answer and exit |
| `zenyth --continue` | pick up the most recent session |
| `zenyth --resume` | choose from the recent sessions; with an id, open that one |
| `zenyth gui` | open the window instead |
| `zenyth setup` | name, sign in, provider, model, install |
| `zenyth --uninstall` | take it off again |

`--plan` starts in plan mode: read and search only, never write or run. `--yes` runs tools without asking first — use it only where that is safe.

## Slash commands

Type `/` in a conversation to see these:

| Command | Does |
|---|---|
| `/help` | what Zenyth can do here |
| `/new` | start a fresh session |
| `/plan` | read and search only, never write or run |
| `/model` | show or change the model; add image, speech or video for those |
| `/gateways` | see, add or remove gateways |
| `/team` | bill hosted models to a team or to yourself |
| `/login` | sign in to Zenyth |
| `/logout` | sign out on this machine |
| `/whoami` | who is signed in |
| `/effort` | how hard the model should think |
| `/thinking` | show the model's thinking, or hide it |
| `/search` | let the model search the web |
| `/jobs` | commands still running in the background |
| `/skills` | saved instructions you can hand the model |
| `/resume` | pick up a session from before |
| `/where` | show the project folder and session file |
| `/clear` | clear the screen |
| `/exit` | leave |
