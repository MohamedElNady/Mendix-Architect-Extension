# Agents and the command line

*New in 1.1.* The same analysis outside the pane: for AI agents, and for pipelines.

Both are part of the module you installed. Nothing else needs downloading: they run on the Node
runtime that Studio Pro installs.

## MCP server for AI agents

**System → Agents → Start server.** An AI agent can then ask the questions the pane answers: what
to fix first, how much debt a module carries, what breaks if an entity is deleted, what blocks
Mendix 12.

- It speaks the Model Context Protocol, which Maia (Studio Pro 11.8 and later), Claude Code,
  Cursor, VS Code and most other agents support.
- It is **off until you start it**, listens on `127.0.0.1` only (port 7791 by default), refuses
  requests from web pages, and requires a token. It stops when Studio Pro closes.
- **39 tools** (15 since 1.1, 21 since 1.2, 37 since 1.3). They answer from the last scan; rescan in
  the pane to update what agents see. 1.3 added the access matrix, page flow, module health, the
  rename plan, compare with a commit, the review of a change, entity lifecycle, documentation
  coverage and drafts, the documentation set, deprecations and the cleanup plan; 1.4 added
  `portfolio` and `repeated_steps`.
- **Four tools change the app**: `delete_unused_documents` (delete or exclude), `include_excluded_documents`,
  `apply_renames` and `write_documentation`. Each takes **two calls**: the first changes nothing and returns
  the exact list with a confirmation code the agent must show you; the second, with the code, asks the
  extension in Studio Pro, and **Studio Pro shows its own question dialog**. Nothing changes unless you
  confirm there. They work only through the server the pane starts.

The Agents tab shows a ready-made snippet for each client. The token is filled in only after you
tick *Show token*.

**Connecting Maia** (Studio Pro 11.8 and later):

1. **View → MCP Settings**, or the *Configure MCP Connections* icon under *Maia Chat*.
2. **Add MCP Server**: name *Mendix Architect*, URL `http://127.0.0.1:7791/mcp`, connection type
   **HTTP (Streamable)**.
3. **Authentication**: **Bearer Token**, and paste the token from the Agents tab.
4. Expand the card and enable the tools: tools from a new server start disabled.

## Maia tools, without a server *(1.4)*

On **Studio Pro 11.12 and later**, Maia can call the analyses directly, with no server and no token.
They come in the same package, as a small web add-on that stays off until you turn it on:

1. **System → Agents → Maia → Turn on Maia tools.** The pane says what it writes (two files in
   `extensions/MendixArchitectWeb`, nothing in the model) and asks first.
2. Close the app and open it again: Studio Pro loads web extensions when an app opens. Then open
   Mendix Architect once.
3. **View → Extensions Overview → MendixArchitectWeb**: tick **register-ai-tools**. The tools
   register at once. System → Agents shows whether they did, or why not.
4. Ask Maia, for example *"Which user roles can change Order, and where is it deleted?"*.

16 analyses and the same 4 actions become tools named `mendix_architect_<tool>`. Studio Pro asks
before Maia runs each one, and the actions keep the confirmation code and Studio Pro's own dialog,
with undo. Commit the folder with the app and the team gets the tools; when the module is updated,
the copy is brought up to date. **Turn off** removes the two files and nothing else. Tool
registration needs 11.12.5 or later; it was verified on 11.14.

With the add-on on, the pane also hears about changes and rescans by itself: see
[live rescan](studio-pro.md#live-rescan-14).

## Command line and pull-request gate

The command-line tool is `extensions/MendixArchitect/cli/mendix-architect.mjs` in your app folder.
It reads the model with Mendix's own `mx` tool, so Studio Pro does not need to be running.

```bash
node mendix-architect.mjs scan   --mpr App.mpr --out scan.json
node mendix-architect.mjs check  --mpr App.mpr --base-mpr base/App.mpr --sarif out.sarif --summary gate.md
node mendix-architect.mjs diff   --base a.json --head b.json --out diff.md
node mendix-architect.mjs report --mpr App.mpr --out dossier.md
node mendix-architect.mjs c4     --mpr App.mpr --format structurizr --out workspace.dsl
node mendix-architect.mjs check  --mpr App.mpr --base-commit main --review review.md   # 1.3
node mendix-architect.mjs workitems --mpr App.mpr --out workitems.csv                  # 1.3
node mendix-architect.mjs docs   --mpr App.mpr --out-dir docs --format md              # 1.3
node mendix-architect.mjs portfolio --apps D:/apps --out portfolio.md                  # 1.4
node mendix-architect.mjs check  --mpr App.mpr --base-commit main --comment comment.md # 1.4
node mendix-architect.mjs pr-comment --file comment.md                                # 1.4
```

`commits` lists the commits that changed the model, and `scan-commit` scans one. The command line
never changes the app.

`check` compares the pull request with its base branch and **fails only on findings that are new**,
so an existing app can adopt it without fixing everything first. Findings you accept can be
suppressed in the rule file with a reason; they are shown but never fail the gate.
`--fail-on new-warnings` ignores new notes, `any` fails on any finding, `never` only reports.
The summary also says how much debt the change adds and how much it pays off.

**System → CI** in the pane previews the gate against a saved scan and has pipeline snippets.
From 1.4 the gate and the review can be one comment on every pull request: see the
[pull-request bot](pull-request-bot.md).
