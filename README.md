<p align="center"><img src="media/icon.png" width="128" alt=""></p>

<h1 align="center">CC Reader</h1>

<p align="center">Find an old Claude Code conversation by a few words you remember, read the exchange in context, and give your next agent the exact message.</p>

<p align="center"><a href="README.md">English</a> | <a href="README.zh-CN.md">简体中文</a></p>

[![Search for Parakeet, open the original exchange, and paste its reference into a new prompt](media/cc-reader.gif)](media/cc-reader.mp4)

## Why I built this

I use Claude Code in the terminal and in VS Code, and my history has grown to about 4.5 GB of transcripts from 37 projects. Weeks later I can often remember a model name, sometimes even half a sentence Claude wrote, but rarely which session it came from. I used to open my whole `.claude` directory in VS Code and search the JSONL files. Sometimes I'd ask Codex to look for me. Even with the right word on screen, I still had a question. Was this an option we'd considered, or what we'd actually decided to do?

| Existing option | What it finds | What's still missing for me |
| --- | --- | --- |
| Claude Code's `/resume` | I can preview an old session and pick up where I left off. | Once a message has been summarized, resuming gives Claude the summary. To see the original wording, I still need the transcript on disk. [What a resumed session restores](https://code.claude.com/docs/en/sessions#what-a-resumed-session-restores) |
| Searching JSONL in VS Code | One search across projects takes me straight to the matching line. | A question and its answer can sit several tool calls apart. I have to sort my follow-ups from tool output to read the exchange. |
| [claude-history](https://github.com/raine/claude-history) | I can find a message in the terminal and press `y` to copy it. | That puts the raw Markdown on my clipboard. The file path and session ID have separate copy commands, so I still have to assemble the quote and its source for Codex. [Viewer shortcuts](https://github.com/raine/claude-history#keyboard-navigation-viewer-mode) |
| [Omnilogue](https://github.com/jhlee0409/omnilogue) | A desktop app that searches sessions from Claude Code, Codex and many other assistants, and opens a hit at that message. | A message's copy button gives me its text. The session ID and file path are in the session's menu, so I still put the quote and its source together myself. |
| [Claude Code Chat Explorer](https://github.com/drewburchfield/claude-code-chat-explorer) | I can search messages and tool output in the browser. An agent can find matching excerpts over MCP, too. | The browser exports a whole conversation, and an MCP result links to the conversation transcript. I still have to point the next agent to the particular message I picked. [Conversation viewer and MCP search](https://github.com/drewburchfield/claude-code-chat-explorer#conversation-viewer) |

That's why there's a **Copy reference** button beside each matching passage. In the video above, `Parakeet` turns up in four messages across two projects: a lecture transcription test, an oversized installer, a subagent tracing a callback, and the conversation where Claude answers my question about which model finalizes a caption. I open that last one, read my question and the reply together, then copy the message with its speaker, transcript path and line number. All I need to add when I paste it into Codex is “Does the code still follow this split?”

## Quick start

You need **Python 3.9+**. Clone the repository, then open the browser interface or [read a session in the terminal](#read-a-session-in-the-terminal).

```sh
git clone https://github.com/narmi924/cc-reader.git
cd cc-reader
```

- **Windows** — Double-click **CC Reader.pyw** in `launch/`. Point any existing reader shortcut to this file.
- **macOS** — Double-click **CC Reader.app** in `launch/`. Keep the app in the checkout.
- **Linux** — Run `python3 launch/install-linux.py` once, then open **CC Reader** from your application menu.

The launcher opens your local sessions in the default browser. Closing the last reader tab stops the server after a few seconds. Choose **简体中文** in the sidebar to switch languages.

To launch from a terminal, run `python3 reader.py` (`py -3 reader.py` on Windows). You can also ask your agent:

> Clone https://github.com/narmi924/cc-reader, start the reader, and open my local sessions.

**Keep older sessions.** Claude Code deletes transcripts after 30 days by default. To keep more of them searchable, set `"cleanupPeriodDays": 365` or longer in `~/.claude/settings.json`. [Where transcripts are stored](https://code.claude.com/docs/en/sessions#where-transcripts-are-stored)

**On a remote machine**, run `python3 reader.py --serve` there, forward the port from your computer, and open the link it printed.

```sh
ssh -L 48763:127.0.0.1:48763 you@server
```

I haven't tried the full workflow with real Claude Code sessions on macOS or Linux yet, so please open an issue or send a fix if you run into trouble.

## Finding a conversation

- **Remember a few words?** Search across projects or within one project. A message matches when it contains all of the words, in any order. Results show the original words from you, Claude and subagents. Select a snippet to jump to it.
- **Need the reasoning around it?** Read the surrounding turns. Expand **Activity** for recorded thinking, tool inputs and results, or choose a subagent from the conversation menu.
- **Handing it to another agent?** **Copy ID** gives a local agent the session ID. **Copy reference** adds the transcript path, line number, speaker and the message itself, so an agent with file access can go straight to it.

## Read a session in the terminal

Copy a session ID from the reader or search for a phrase. Run these commands from the checkout, using `py -3` in place of `python3` on Windows.

```sh
python3 reader.py --search "Parakeet"
python3 reader.py --read SESSION_ID
python3 reader.py --read SESSION_ID --at LINE
```

Each hit starts with an ID and `--at LINE`. Paste both after `--read` to see the matching turn and its neighbors. The line number starts at 1 in the original JSONL file. A subagent hit uses its own `agent-…` ID.

`--read` prints Markdown without opening a browser. Add `--tools` when you need the recorded tool inputs and results. These can include private file contents.

## How it works

![Local JSONL transcripts feed a SQLite message index for search. The reader opens the original transcript for context and serves the result to the local browser.](media/architecture.png)

The Python server reads `~/.claude/projects/` or the `projects/` directory under `CLAUDE_CONFIG_DIR`, and never changes your transcripts. On my 4.5 GB history, the first index takes about 20 seconds and a search takes about a tenth of a second.

The search index and the reader's key are kept in your user cache: `%LOCALAPPDATA%\cc-reader` on Windows, `~/Library/Caches/cc-reader` on macOS and `~/.cache/cc-reader` on Linux. CC Reader imports the previous index and key on first launch. To clear all cached data, close the reader and delete this folder and any older `claude-session-reader` folder alongside it.

The server listens only on `127.0.0.1`, and the browser gets in through the link with the key. Other accounts on a shared machine can't read your sessions.

Use `--serve` to print the link without opening a browser, or `--port 48800` to choose another port.

Released under the [MIT license](LICENSE). The bundled Markdown renderer keeps [its own license](markdown-it.LICENSE).
