# Mendix Architect — documentation

Thirty-six views in six groups, arranged by what you are trying to do rather than by what the data
is. Version 1.1 added the Evolve group, eight views and two ways to use it outside Studio Pro; 1.2 added
the Production group, Naming and a Mendix 11 target; 1.3 added Page flow, Documentation, cleanup and
the first changes to the app, each confirmed by you; 1.4 added Portfolio, repeated steps, a
pull-request bot, Maia tools and a pane that rescans by itself on Studio Pro 11.12 and later.

| Guide | Covers |
|---|---|
| [Getting started](getting-started.md) | Install, first scan, what the numbers mean |
| [Explore](explore.md) | Explorer, Graph, Network, Domain, Paths, Impact, Cycles, Inventory, Workflows, Page flow, C4 model |
| [Review](review.md) | Recommendations, Rules (with Policies), Naming, Unused, Reach, Tests, Duplicates (with repeated steps) |
| [Portfolio](portfolio.md) | Every app scanned on this computer, side by side, and the command line for many apps |
| [Cleanup](cleanup.md) | Delete, exclude and include unused documents, waves, the keep list |
| [Production](production.md) | Go-live, Security (with Sensitive data), Performance, Integrations, Translations |
| [Reports and CI](reports-and-ci.md) | Explain this app, guided review, dossier, SARIF, Compare |
| [Evolve](evolve.md) | Upgrade (Mendix 12, Java libraries, Mendix 11), Hotspots, Debt, module health |
| [Documentation](documentation.md) | Coverage, drafts, documentation set, deprecation register |
| [Studio Pro integration](studio-pro.md) | Right-click questions, editor tabs, Find Results, pickers, badge, tidy layout, live rescan |
| [Agents and the command line](agents-and-cli.md) | MCP server for AI agents, Maia tools, CLI, pull-request gate |
| [Pull-request bot](pull-request-bot.md) | One comment per pull request, GitHub Action, Azure Pipelines |
| [Ask](ask.md) | Questions in plain language, local or cloud |
| [What it cannot see](limits.md) | The honest limits, and why each one exists |
| [Troubleshooting](troubleshooting.md) | When something looks wrong |

## The one idea worth reading first

Every number in this tool comes from the model, and the tool is careful about the difference
between *what it measured* and *what that means*.

Impact says "potentially affected", never "broken". Unused says "candidates", never "dead
code". Thresholds come from your app's own distribution, not from a rulebook, and every
finding shows what was measured and which threshold it crossed.

That is not hedging for its own sake. A tool that overstates once is a tool nobody checks
again, and the whole point of this one is that you can argue with it.

[What it cannot see](limits.md) is the shortest guide here and the most useful.
