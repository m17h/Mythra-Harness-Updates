<img src="assets/icon.svg" width="64" height="64" alt="">

# Mythra Harness

A lightweight agent harness for local models running in [LM Studio](https://lmstudio.ai). It finds your
downloaded models, loads and ejects them for you, and turns them into agents that can run commands, write and
run code, edit files, search the web, drive a real browser, and use MCP servers — all on your own machine.

This repository hosts the **releases**. Download the latest version from the
[Releases page](https://github.com/m17h/mythra-harness/releases/latest).

## Install

You need [Node.js](https://nodejs.org) 20 or newer and [LM Studio](https://lmstudio.ai) with at least one model downloaded.

1. Download `mythra-harness-<version>.zip` from the latest release and unzip it anywhere.
2. **Windows:** double-click `start.cmd`. **macOS / Linux:** run `./start.sh`.
3. Mythra Harness opens in your browser at http://localhost:4317.

The first start installs its dependencies, which takes a minute. After that it starts in a few seconds.

## Updates

Mythra Harness checks this repository for a new release shortly after it opens, and you can check any time from
**Settings → About & updates**. Updating is one click; your chats and settings are kept.

## What the agent can do

- Run shell and PowerShell commands, including long-running dev servers in the background
- Write and run Python
- Read, write and edit files (with diffs), and delete safely to the Recycle Bin / Trash
- Search code and files
- Search the web (DuckDuckGo/Bing, or Brave / Tavily with a free API key) and read pages
- Drive Chrome or Edge: open pages, click, fill in forms and take screenshots
- Keep a visible task checklist
- See and control the desktop (off by default)
- Use any MCP server from LM Studio's `mcp.json` or your own settings

Every edit and command asks for your approval unless you choose Auto-edit or Full auto.
