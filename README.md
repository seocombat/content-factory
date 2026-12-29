# Content factory

A free skill for Claude and ChatGPT that makes a short vertical video for
TikTok, Reels or Shorts from a chat. It needs a free
[Clipwright.io](https://clipwright.io/free/content-factory?ref=gh-cf) account:
the skill uses Clipwright's tools to find reels and render the video. A new
account comes with 500 trial credits, no card. They cover a presenter video,
a faceless video or one short phone-style ad; an ad cut from several clips or a
cartoon needs bought credits.

## What it does

1. Connects your agent to Clipwright and checks your balance.
2. Finds reels in your niche that took off in the last week, measured against each
   creator's usual views.
3. Writes your script on the mechanics of the reel you pick. You choose one of
   three openings.
4. Shows the price before anything is spent and waits for your yes.
5. Returns a link to the MP4 and a caption. The link expires after 7 days, so
   download the file.

After the first video it offers a week of videos from the same search and a
weekly trend check on your saved niches.

Videos made with it are on
[clipwright.io/free/content-factory](https://clipwright.io/free/content-factory?ref=gh-cf).

## Install

- **Claude Code:**
  ```bash
  claude plugin marketplace add seocombat/clipwright-mcp
  claude plugin install clipwright@clipwright
  ```
  Then run `/mcp`, choose `clipwright` and sign in.
- **Codex:**
  ```bash
  codex plugin marketplace add seocombat/clipwright-mcp
  codex plugin add clipwright@clipwright
  ```
  Then run `codex mcp login clipwright`, sign in and start a new session.
- **Claude on the web or in Claude Desktop:** add the connector
  `https://mcp.clipwright.io/mcp` (Customize → Connectors → Add custom connector),
  then upload
  [the skill as a zip](https://clipwright.io/free/content-factory/content-factory.zip)
  where Claude's settings list your skills. The zip is this repo's
  [`content-factory`](content-factory) folder.
- **ChatGPT on the web:** chatgpt.com/plugins → Add → Add custom MCP server.
  Name it Clipwright, paste `https://chatgpt.clipwright.io/mcp` as the Server
  URL and leave OAuth on. Scroll down, tick "I understand and want to
  continue", press Create as a plugin, then install it and sign in. Start a
  new chat and paste [`content-factory/SKILL.md`](content-factory/SKILL.md) as
  your first message.

Then say "make my first video".

## License

MIT. The skill text is free to copy and change. Clipwright™ is a trademark of
Dimantika Sp. z o.o.
