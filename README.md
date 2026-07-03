# Maze for Cursor

Connect [Maze](https://maze.co) to look up research studies, review session results, and surface
user insights without leaving the workflow. Find studies by topic even when the study name is
unknown, go through participant responses and task metrics, retrieve highlights and themes from
moderated and unmoderated sessions, and pull recordings or transcripts for deeper analysis. Useful
for pulling evidence for a product decision, synthesizing research before a design review, or
catching up on studies that have not been reviewed yet.

Connects to the hosted Maze MCP server at `https://connect.maze.co/mcp`. **Read-only** and scoped to
your existing Maze workspace permissions — the server never writes to your research or stores your
prompts.

## Install

### Add to Cursor (one click)

[![Add Maze to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=maze-connect&config=eyJ1cmwiOiJodHRwczovL2Nvbm5lY3QubWF6ZS5jby9tY3AifQ%3D%3D)

Click the button, confirm in the dialog, then sign in to Maze in your browser when prompted.

### Via the Cursor Marketplace

Open the Marketplace in Cursor, search for **Maze**, and install.

### Manual

Add the server to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per project):

```json
{
  "mcpServers": {
    "maze-connect": {
      "url": "https://connect.maze.co/mcp"
    }
  }
}
```

Then open **Settings → Tools & MCPs**, and complete the browser sign-in when Cursor prompts for
authentication.

## Requirements

- A Maze account with access to a research workspace.
- Authentication is handled automatically via OAuth — no API keys or tokens to copy.

## What you can do

Once connected, ask Cursor things like:

- "Search my Maze workspace for studies about onboarding."
- "Walk me through the results of my latest usability study."
- "Pull the participant quotes about pricing confusion from this study."
- "What pain points show up across my last three interview studies?"
- "Summarize the transcript for this interview session."

Behind the scenes, Maze exposes tools to search your workspace, read unmoderated, moderated, and
AI-moderated studies and their sessions/transcripts, resolve the signed-in user and their teams,
and send feedback to the Maze team. Every quote and finding links back to its source in Maze.

## Privacy & permissions

- **Read-only.** The connector cannot modify your studies, sessions, or workspace.
- **Respects your permissions.** You only see research you already have access to in Maze.
- **No prompt storage.** Your questions are not retained by the server.

## Support

- Docs: https://help.maze.co/articles/3603930517-maze-mcp
- Contact: help@maze.design
