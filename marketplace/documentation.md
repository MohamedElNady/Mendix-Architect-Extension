# Mendix Architect

**Understand a Mendix application without opening hundreds of documents.**

Mendix Architect is a Studio Pro extension for developers, technical leads and solution architects. It scans the model once and answers the questions that otherwise cost an afternoon of clicking: what depends on this, what breaks if I change it, what can I safely remove, what blocks Mendix 12, and how did this app end up shaped like this.

Version **1.4.0**. Works with Studio Pro **10.24.10 and later, including 11.x**, from a single build. Version 1.4 was verified live on 10.24.10 and 11.14.0. Maia tools and the live rescan need 11.12 or later.

What's new in 1.4 (2 min 31 s): https://youtu.be/oAjOh0niq8U

What was new in 1.3 (3 min 38 s): https://youtu.be/qnJHF9jg8OM

What was new in 1.2 (2 min 47 s): https://youtu.be/CBsv5-0Jl5Y

Screenshots and the full guides are on GitHub: https://github.com/MohamedElNady/Mendix-Architect-Extension

## Typical usage scenarios

- **Taking over an app.** Get a written handover summary, the module structure, the cycles and the riskiest areas before opening a single microflow.
- **Before changing something.** See everything that depends on an entity, attribute, microflow or page, and what would break if you removed it.
- **Cleaning up.** Find removal candidates, then delete or exclude them in waves, with a check that nothing you keep still uses them. Also copied-and-renamed microflows and pages, and code no test reaches.
- **Documenting an app.** See what is undocumented, draft Documentation from the model, and export a documentation set per module.
- **An audit.** See which role may create, read, write and delete each entity, and open each page.
- **Planning the next release.** Size the Mendix 12 (React client) upgrade, find the hotspots in your Git history, and see your technical debt in days.
- **Going live.** Get the production review as a checklist: security settings, published services, performance anti-patterns, integration error handling and missing translations.
- **Looking after several apps.** See every app you have scanned side by side: debt per document, module grades, go-live and Mendix 12 readiness, and the trend.
- **Reviewing a pull request.** Get the review of the change as one comment on every pull request, from a GitHub Action or an Azure Pipelines template, and fail only on findings that are new.
- **Working with AI agents.** Let Maia, Claude Code, Cursor or VS Code ask the same questions the pane answers. On Studio Pro 11.12 and later, Maia can call them directly.

## Features

The pane has 36 views in six groups.

**Overview**
- Portfolio (new in 1.4): every app scanned on this computer side by side: size against debt per document, module grades, go-live and Mendix 12 readiness, documentation coverage, the trend and the weakest modules, exported as Markdown

**Explore**
- Explorer: search every document, filter by type and module, with usage counts
- Find usages, grouped by kind, each showing the property the reference came through
- Impact analysis, direct and indirect, depth-limited
- Paths: every route between two elements, and the chokepoints all routes pass through
- Dependency graph, module network with cycle collapse, and a dependency-structure matrix
- Treemap of the whole app, sized by weight and coloured by severity
- Domain model: entities, associations, and who reads or writes each
- Inventory of background load, configuration and integration surface
- Workflows (new in 1.1): each workflow as a process diagram, and what can stall it
- Page flow (new in 1.3): from the menu to every page, in clicks, and what each page triggers
- Entity lifecycle (new in 1.3): where each entity is created, changed, committed and deleted
- Deprecation register (new in 1.3) and Tidy layout for a domain model, with undo
- C4 model (new in 1.1): context, containers and modules, exported as Structurizr DSL, C4-PlantUML or Mermaid

**Review**
- Recommendations: what to split, simplify, move or replace
- Naming (new in 1.2): prefixes and suffixes checked against what each microflow actually does; from 1.3 a rename plan and Apply renames, with undo
- Layering rules in a checked-in rule file, with baseline generation
- Policies (new in 1.1): must and must-not rules on individual elements, checked live
- Unused: removal candidates with a confidence rating and the reasoning behind it; from 1.3 cleanup: delete or exclude in waves, include again, a team keep list
- Reachability across six kinds of entry point
- Tests (new in 1.1): which microflows the unit tests reach, and the risky ones none reach
- Duplicates (new in 1.1): copied-and-renamed microflows and pages; from 1.4 repeated steps, the same chain of actions pasted into several flows, with the actions a sub-microflow would save
- Safe delete: what breaks, and what is freed, if an element were removed

**Production** (new in 1.2)
- Go-live: the production review as a checklist of passed, warning and blocker; names and passwords are never read
- Security: roles as first-class nodes, with a role inventory, and Sensitive data (personal and secret attributes, and who can reach them); from 1.3 the access matrix for entities, pages and flows
- Performance: commits, retrieves, deletes and service calls inside loops, also hidden in a sub-microflow; deep page nesting and per-row fetches
- Integrations: what every outbound call does when the other side fails, by external system
- Translations: per language, what users will not read in their own language

**Evolve** (new in 1.1)
- Upgrade: what stands between the app and Mendix 12's React client, page by page with rough hours, and Java library conflicts; from 1.2 also the Mendix 11 target for apps on 10
- Hotspots: what changes most and what changes together, from the app's Git history
- Debt: every finding priced in minutes, summed into days, ranked by how often its document changes; from 1.3 module health grades A to F and work items for Azure DevOps or Jira
- Documentation (new in 1.3): coverage, drafts written from the model, and a documentation set

**Report**
- Explain this app: a written handover summary
- Guided review: the architecture review as an agenda, each question with its answer
- Architecture dossier: every view's answer in one Markdown document
- SARIF export for GitHub Code Scanning, Azure DevOps, SonarQube and VS Code
- Findings in Studio Pro's own Errors pane
- Compare: what a branch changed architecturally, against a saved scan or any commit, with a review of the change for pull requests
- Pull-request bot (new in 1.4): the review of the change and the gate as one comment on every pull request, from a GitHub Action or an Azure Pipelines template

**System**
- Ask: questions in plain language, answered from the measured facts, using a local model (Ollama) or any OpenAI-compatible endpoint
- Agents (new in 1.1): an MCP server for AI agents, 39 tools from 1.4; on Studio Pro 11.12 and later, Maia tools without a server (new in 1.4)
- CI (new in 1.1): a preview of the pull-request gate, and pipeline snippets
- Diagnostics: scan coverage and what the scanner saw
- English and Dutch: the whole interface (1.2)

## Dependencies

- Mendix Studio Pro 10.24.10 or later, including 11.x. One build serves both.
- Nothing else to install. The extension, its command-line tool and its MCP server ship inside the module and run on the Node that comes with Studio Pro.
- Optional: Git history in the app folder, for Hotspots.
- Optional: a local Ollama model or any OpenAI-compatible endpoint, for Ask.
- Optional, for pipelines: Mendix's `mx` tool, which every Studio Pro installation includes. The pull-request bot downloads MxBuild of the app's version from Mendix.
- Optional: Studio Pro 11.12 or later, for the Maia tools and the live rescan.

## Installation

1. Open your app in Studio Pro (10.24.10 or later) and sign in.
2. Open the Marketplace: **View → Marketplace**, or the Marketplace icon on the right of the top bar.
3. Search for **Mendix Architect** and open it.
4. Click **Download**.
5. In the **Import Module** dialog, choose **Add as a new module** and click **Import**.
6. Studio Pro asks whether to trust the module's extension. Choose **Trust module and enable extension**, then **OK**. No restart is needed.
7. Open it from **Extensions → Mendix Architect → Open Architect**.

**Updating:** download the new version the same way and choose **Replace existing module**. The first time the app opens after the update, it is scanned again.

## Configuration

None is required. The first scan starts on its own: a 52 MB app takes 15 to 20 seconds, and the result is cached, so everything after it is instant, also after restarting Studio Pro. Click **Rescan** after you change the model.

Optional:
- **Rule file.** Layering rules, policies, sensitive attributes, your naming convention, a keep list, team labels and your own debt prices live in `mendix-architect.rules.json` in the app folder, so they are reviewed and committed with the app. Create and edit it from **Review → Rules**.
- **Ask.** Point it at a local Ollama model, or at any OpenAI-compatible endpoint, under **System → Ask**.
- **Maia tools** (Studio Pro 11.12 and later). Under **System → Agents → Maia**, click **Turn on Maia tools** and confirm. Reopen the app, open Mendix Architect once, then tick **register-ai-tools** under **View → Extensions Overview → MendixArchitectWeb**. With the tools on, the pane also rescans by itself after you change the model.
- **AI agents.** Under **System → Agents**, click **Start server**. To connect Maia (Studio Pro 11.8 and later): **View → MCP Settings → Add MCP Server**, URL `http://127.0.0.1:7791/mcp`, connection type **HTTP (Streamable)**, authentication **Bearer Token** with the token from the Agents tab, then enable the tools.
- **Pipelines.** The command-line tool ships inside the module, at `extensions/MendixArchitect/cli/mendix-architect.mjs`. It runs on Node and reads the model with Mendix's own `mx` tool, so no Studio Pro is needed. **System → CI** has ready-made snippets for the GitHub Action and the Azure Pipelines template that post one comment on every pull request.

## Privacy and security

- Your model never leaves your machine. The extension reads the open app and keeps the result in memory and in a local cache under your user profile. There is no telemetry.
- The extension changes your app only when you ask and confirm: deleting, excluding or including documents, renaming, writing documentation or tidying a domain model. Each change is listed first, happens in one Studio Pro step and is never committed for you. The command-line tool never changes anything.
- AI agents cannot change your app on their own: a change takes a confirmation code, and Studio Pro shows its own question dialog before anything happens.
- The go-live checklist never reads names or passwords: the administrator is recorded only as "default name or not", demo users as a count, constants without values.
- Turning on the Maia tools writes two files in `extensions/MendixArchitectWeb`, after you confirm, and nothing in the model. Turning them off removes them.
- Portfolio cards stay under your user profile and hold figures and module names, never document contents.
- The MCP server is off until you start it. It listens on `127.0.0.1` only, refuses requests from web pages, and requires a token.
- Ask is the only feature that contacts another machine, and only after you configure it. It sends a digest of measured facts (counts, coupling, findings), never document contents. With Ollama, nothing leaves the machine.
- Git authors are shown as opaque hashes, never names or e-mail addresses. Outbound calls are recorded by location only; headers and credentials are never read.

## Limitations

- **Impact means "potentially affected", not "broken".** A reference means something could be affected; the model cannot prove it will break.
- **Unused means "candidate", never "dead code".** A document can still be used by reflection or runtime configuration. Platform entry points, Mendix's "mark as used", URLs, excluded documents and Marketplace modules are ruled out first.
- **Java and JavaScript action bodies are not in the model**, only their signatures. Calls made from inside them are not visible.
- **XPath is read, not evaluated.** Names inside constraints are resolved against the model; anything that does not resolve is reported, not guessed.
- **There are no model-change events** in the C# extension API, so on Studio Pro 10.24 the scan does not refresh by itself: click Rescan. On 11.12 and later, with the Maia tools on, the pane rescans by itself.
- **Thresholds come from your app**, not from a rulebook, and every finding shows what was measured. Debt prices are averages: use them for order of magnitude and trend.
- **Hotspots needs Git history.** Without it, that view says so.
- Nothing is reported at severity `error`: these are architectural opinions and must not fail a build on their own.

## Troubleshooting

- **The extension does not appear under Extensions.** Make sure you chose *Trust module and enable extension* when importing. If you declined, re-open the app, or trust the module from the extension prompt.
- **A number looks wrong.** Open **System → Diagnostics**. It reports scan coverage, unresolved references by property, and the metamodel types the scanner saw. That page usually explains what happened without sharing your model.
- **The pipeline cannot find `mx`.** Pass `--mx`, set `MX_EXE`, or put `mx` on the PATH. Otherwise the tool looks for an installed Studio Pro that matches the app's version.

## Release notes: 1.4.0

Many apps, every pull request, and Maia.

- Portfolio: every app scanned on this computer side by side: size against debt per document, module grades, readiness for go-live and Mendix 12, documentation, the trend and the weakest modules. Export Markdown; `portfolio` on the command line.
- Pull-request bot: the review of the change and the gate as one comment on every pull request, updated on every push, failing only on new findings. A GitHub Action and an Azure Pipelines template.
- Maia tools in the same package (Studio Pro 11.12 and later): 16 analyses and 4 actions as Maia tools, without a server or token, turned on from the pane.
- Live rescan (Studio Pro 11.12 and later, Maia tools on): the pane sees Studio Pro's changes and rescans by itself once the model is quiet.
- Repeated steps: the same chain of actions pasted into several microflows or nanoflows, with what one sub-microflow would save. New rule MF010.
- Faster scans: about twice as fast on Studio Pro 11 and a quarter faster on 10.24, with the same result.
- Fixed: comparing with a commit no longer reports the app's own Java libraries, JavaScript, widgets and theme as new; two chart layout fixes.
- 39 MCP tools.
- Note: your app is scanned again once after updating. In pipelines, the first run on 1.4 may report MF010 as new: accept it with a baseline, or use --fail-on new-warnings.

## Release notes: 1.3.0

Clean up, document, decide. The first release that can change your app, and only when you confirm.

- Cleanup: delete or exclude unused documents in waves, with a check for references left dangling; include again; a team keep list. Java and JavaScript are read, so a document named in code is protected.
- Fewer false "unused": published OData, business events, unit tests and scheduled events switched off locally count as ways in.
- Security: an access matrix of who may create, read, write and delete each entity, and which roles may open each page and run each flow. New rules SEC006 and SEC007; SEC002 and SEC003 corrected.
- Page flow: from the menu to every page, in clicks.
- Entity lifecycle, a deprecation register and Tidy layout for a domain model.
- Compare with any commit, read from Git, and a review of the change for pull requests.
- Module health grades A to F, and work items for Azure DevOps or Jira.
- Rename plan and Apply renames: Studio Pro updates every reference, XPath included, with undo.
- Documentation: coverage, drafts written from the model, and a documentation set per module.
- Studio Pro integration: right-click questions, editor tabs, Find Results, pickers, a badge for new findings.
- Results from mxlint, mxcli lint and CLEVR Lint; labels and favourites; MF008 and MF009; an Apple-like look.
- 37 MCP tools. Four change the app, each after a confirmation code and Studio Pro's own dialog.
- Note: your app is scanned again once after updating. In pipelines, the first run on 1.3 reports the new rules as new findings: accept them with a baseline, or use --fail-on new-warnings.

## Release notes: 1.2.0

Ready for production.

- New Production group: Go-live checklist, Performance, Integrations and Translations. Security moves here.
- Go-live checklist: the production review as passed, warning or blocker. Security level, demo users, the default administrator name, password rules, strict mode, services without authentication, constants sent to the browser. Names and passwords are never read.
- Performance: commits, retrieves, deletes and service calls inside loops, also when hidden in a sub-microflow; deeply nested pages and per-row fetches.
- Integrations: what every outbound call does when the other side fails, grouped by external system.
- Translations: per language, the texts users will not read in their own language.
- Naming: prefixes checked against what each microflow actually does.
- Mendix 11 target: what the move from Mendix 10 to 11 breaks or deprecates.
- The whole interface in Dutch. Tab rows switch to icons instead of hiding tabs; Go to (Ctrl+K) has a button in the title bar.
- 21 MCP tools for Maia, Claude Code, Cursor and VS Code.
- Note: your app is scanned again once after updating. In pipelines, the first run on 1.2 reports six new rule groups as new findings: accept them with a baseline, or use --fail-on new-warnings.

## Release notes: 1.1.0

- Eight new views and a new Evolve group: Workflows, C4 model, Tests, Duplicates, Sensitive data, Policies, Upgrade (Mendix 12), Hotspots and Debt.
- A command-line tool and pull-request gate that fails only on new findings.
- An MCP server for AI agents (Maia, Claude Code, Cursor, VS Code): local, token-protected, read-only.
- Charts in every new view, checked for colour-vision deficiency, in light and dark, and in Dutch.
- Changed: apps are scanned again once after updating. SARIF gains new rule groups and a fix time per result, so the first pipeline run on 1.1 reports those as new: accept them with a baseline, or run the gate with `--fail-on new-warnings`.
- Fixed: a page or snippet parameter named like a module no longer resolves to that module; project-level findings are no longer sent to the Errors pane.

## Frequently asked questions

**Does it change my app?**
Only when you ask and confirm. Deleting, excluding or including documents, renaming, writing documentation and tidying a domain model are each listed first, happen in one Studio Pro step and are never committed for you. Everything else only reads the model, and the command-line tool never changes anything.

**Does my model leave my machine?**
No. The scan runs locally and is cached under your user profile. Ask is the only feature that contacts another machine, only after you configure it, and it sends measured facts, never document contents.

**How long does a scan take?**
A 52 MB app takes 15 to 20 seconds the first time. After that the cached result opens instantly, also after restarting Studio Pro.

**Does it work with Mendix 11?**
Yes. The same module works in Studio Pro 10.24.10 and later, including 11.x. On 11.12 and later it can also give Maia its tools and rescan by itself after a change.

**Does Maia need the MCP server?**
No. On Studio Pro 11.12 and later, turn on the Maia tools under System → Agents → Maia: Maia then calls them directly, and Studio Pro asks you before each call. The MCP server is for other agents, and for Maia on older versions.

**Why does a finding say "candidate"?**
Because the model cannot prove everything. Reflection, runtime configuration and Java code can use a document the scanner cannot see, so Unused lists candidates with a confidence rating and the reason, never "dead code".

**Can I use it in a pipeline?**
Yes. The command-line tool reads the model with Mendix's own `mx` tool, needs no Studio Pro, exports SARIF and can fail a pull request only on new findings. From 1.4 it also posts one comment on every pull request, from a GitHub Action or an Azure Pipelines template. System → CI has the snippets.

## Support

Report problems or ideas on GitHub: https://github.com/MohamedElNady/Mendix-Architect-Extension/issues

When reporting a problem, include what **System → Diagnostics** shows.
