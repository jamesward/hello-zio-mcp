# AGENTS.md: hello-zio-mcp

## Agent tooling

- Follow the `zen-of-projects` Skill; this file records only project-specific facts and exceptions.
- For Scala 3 and ZIO code (writing or reviewing it), follow `zen-of-scala`. For design, domain modeling, effects and testing strategy, follow `zen-of-james`. Read the relevant Skills before working: they come from the `skills` MCP server (`https://mcp.jamesward.com/`, in `.mcp.json`), read as resources (`ListMcpResourcesTool` / `ReadMcpResourceTool`, deferred in Claude Code: load them with ToolSearch).
- MCP server `sbta` (this build's `./sbta --mcp`, configured in `.mcp.json` and `.kiro/settings/mcp.json`, approved in `.claude/settings.json`): use it for all sbt work: `compile`, `test` (`full` for all), `run`, `check` after editing Scala 3 sources, `glob-search` / `inspect` / `symbol-location` for symbols, `sbt-task` for any other command. Its tools are deferred in Claude Code: load them with ToolSearch (search `sbta`). If it's unavailable, say so and use `./sbta <command>`. Logs: `project/target/sbta/mcp.log`.
- Maintenance routine: `.factory/MAINTENANCE.md` (weekly), following the `zen-of-projects` Skill.
- Validation: `Test / compile; testFull` (the project is a plain app with no `stage` task and has no tests yet). CI runs `./sbta test` on Java 25.
