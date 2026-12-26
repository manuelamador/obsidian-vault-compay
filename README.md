# Vault Compay

Chat with [Claude Code](https://claude.com/product/claude-code) or [Codex](https://developers.openai.com/codex) inside [Obsidian](https://obsidian.md). The plugin runs the command-line tools installed on your computer with your vault as their working folder, so they can read your notes and help you edit them. Claude Code runs through the Claude Agent SDK with your existing sign-in, so a Claude subscription works without an API key; Codex uses your ChatGPT sign-in.

> [!NOTE]
> I built this plugin for my own use. Use it at your own risk.

> [!IMPORTANT]
> Vault Compay is an independent project, not affiliated with, endorsed by or sponsored by Anthropic or OpenAI. It runs the Claude Code and Codex installed on your computer, signed in with your own account, and never handles your credentials. Your use of them is governed by your own agreements with Anthropic and OpenAI. Claude, Claude Code and Codex are trademarks of their owners.

Built by **Claude Opus 5** and **Claude Opus 5.5** in Claude Code.

<img src="docs/chat.webp" width="800" alt="A Solow model teaching note with equations beside the Vault Compay chat, which shows the model's main equations and a figure of the transition after a rise in the saving rate.">

## Requirements

- **Obsidian desktop** on macOS or Windows, with the Bases core plugin on if you want the Memos table.
- **Claude Code, Codex, or both**, installed and signed in:
  - Claude Code: the [native installer](https://docs.claude.com/en/docs/claude-code/setup) (`curl -fsSL https://claude.ai/install.sh | bash` on macOS, `irm https://claude.ai/install.ps1 | iex` in Windows PowerShell), then run `claude` once to sign in. Windows also needs [Git for Windows](https://git-scm.com/downloads/win) and the native `claude.exe`, not an npm-installed `claude.cmd`.
  - Codex: `npm install -g @openai/codex` or `brew install codex`, or the copy that comes with the ChatGPT desktop app. Run `codex` once to sign in.

## Installation

Vault Compay is not yet in Obsidian's community plugin directory.

- **By hand:** download `main.js`, `manifest.json` and `styles.css` from the latest [release](https://github.com/manuelamador/obsidian-vault-compay/releases) into `<vault>/.obsidian/plugins/vault-claude/`, creating the folder if needed. Then enable **Vault Compay** under **Settings → Community plugins**. The folder keeps the plugin's original id. To update, replace the three files and turn the plugin off and on again.
- **With [BRAT](https://github.com/TfTHacker/obsidian42-brat):** run **BRAT: Add a beta plugin for testing**, enter `manuelamador/obsidian-vault-compay` and choose **Add Plugin**. BRAT can keep it updated.

Open the chat from the robot icon in the ribbon or with **Vault Compay: Open chat**. If the plugin cannot find Claude Code or Codex, set its path under **Settings → Vault Compay**.

## Features

**Chatting**

- Replies render as Obsidian Markdown as they stream: wikilinks, callouts, equations and vault images. Thinking and tool calls fold into a **Steps** line.
- Figures a reply names show under it and open large. Files a reply changed are listed with their diffs.
- Quote a passage, open a side chat on it, copy a reply, insert it into a note, or branch the chat from any point.
- Questions, plans and approvals come as cards in the panel. An answered question folds to its answer.
- Background agents and shell commands each get a card that shows their progress and what they made.
- Lists of things for you to do come as checkboxes, and your ticks are kept.

**Working with notes**

- Attach the open note, selected text, or any note, file or folder with `@` or **+**.
- Select text in a note and ask about it, or have it edited and review a word diff before accepting.
- Select a passage in a PDF to quote it in the chat.
- Save passages of a chat as **memos**, collected in a Bases table, and continue from a memo in a new chat.
- **Follow chats** keeps the note or PDF beside the panel in step with the chat on screen.
- Chats keep their association with the notes they read, changed or mentioned, and the open note lists the chats that worked on it. **Connections** shows a chat's notes, its related chats, and the code, images and PDFs it used.
- **Activity** lists the notes and files the chats of today, this week or this month used or changed.
- Works a reply cites are linked and listed at its end as reference cards, with the DOI or web page and a citation or BibTeX to copy; hovering a citation shows its card. The same lists show as cards in notes, and the **References** tab gathers every work a chat and its notes cite.
- With Zotero integration on, mention Zotero items with `@`, open cited works and their PDFs in Zotero, add a work to Zotero, and make notes on papers.
- Gmail results show as message cards you can open, quote, save as a note or turn into a todo.
- Export a note to PDF beside it, and use `obsidian://vault-claude` links to start a chat with a prompt or open a note at a line.

**Managing chats**

- Keep several chats running. A tab on the panel's edge marks one that finished or is waiting for you.
- Move a chat into its own window, and back to the sidebar, or show it over the full window.
- Search history by title, prompt, reply or note. Pin, rename or delete chats.
- A scratch chat for quick questions, and **Pick up where you left off** for suggested chats to return to.
- Hand a message to a background chat that reports back, or continue a long chat in a fresh one with a summary.
- Link two chats, and send a short digest of one with your next message in the other.
- Group chats into projects.

**Controls**

- Choose Claude Code or Codex when you start a chat, and the model, effort, permission mode and fast mode under the input.
- Give a Claude chat the use of your Chrome, with your own logins, through Claude in Chrome.
- Rings under the input show the context used and your account limits.
- Make the panel's chats available on your phone through the Claude app or Codex remote control.
- Notifications tell you when a long reply finishes or needs you while Obsidian is in the background.

Everything else is in the command palette under **Vault Compay**, and in the plugin's settings.

## Your data

- Claude conversations stay in Claude Code's session files under `~/.claude/projects/`, and Codex conversations in Codex's store under `~/.codex/`.
- The plugin's own chat records (titles, pins, drafts, links, projects, ticks) are in `<vault>/.obsidian/plugins/vault-claude/chats.json`, and its settings and input history in `data.json` beside it.
- Messages and context reach Anthropic or OpenAI only through Claude Code or Codex. With Zotero integration on, the plugin also uses Zotero's local API on your computer.
- Replies load images only from the vault, and most raw HTML shows as text. Email is shown as data, never as HTML.

## Limitations

- Each Claude chat is its own process, so many open chats can use a lot of memory.
- Background tasks end when Obsidian quits.
- Tested on macOS. Windows support is written but untested, and Linux is untested.

## Troubleshooting

- **Blank panel after an update:** close the panel and reopen it from the ribbon.
- **Claude Code or Codex not found:** install it as above, or set its path in the plugin's settings.
- **Failed to authenticate:** run `claude` (then `/login`) or `codex` in a terminal and sign in.
- **Version notice:** update Claude Code (**Update in a terminal** on a new chat does it), or update the plugin.
- **Codex chat held by another app:** quit the ChatGPT desktop app and try again.

## Alternatives

Other Obsidian chat plugins include [Claudian](https://github.com/YishenTu/claudian), [Copilot for Obsidian](https://github.com/logancyang/obsidian-copilot) and [Agent Client](https://github.com/RAIT-09/obsidian-agent-client).

## License

[MIT](LICENSE), for this plugin's own code. The released `main.js` also bundles Anthropic's [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-typescript), which is not covered by the MIT licence: it remains © Anthropic PBC, under [Anthropic's terms](https://code.claude.com/docs/en/legal-and-compliance).

Some workarounds for running the Agent SDK inside Obsidian follow [Claudian](https://github.com/YishenTu/claudian) (MIT).
