# App Fuel Agent Skill

The `appfuel-data` skill teaches an agent (Claude Code, Codex, Cursor and other skill-aware clients) to research mobile apps and their marketing with the App Fuel MCP tools: app discovery and revenue, App Store chart history and reviews, paid Meta ads, organic videos from the apps' own accounts and from creators, creator rankings and saved collections.

## Install

```bash
npx -y skills add TheAppFuel/appfuel-agent-skill
```

The same command updates an installed copy. Without the skills CLI, copy the `appfuel-data` folder into your client's skills folder (for example `~/.claude/skills/appfuel-data` or `~/.codex/skills/appfuel-data`).

## Connect the MCP server

The skill needs the hosted App Fuel MCP server (Streamable HTTP, browser login):

```text
https://new.theappfuel.com/api/elite/v1/elite/mcp
```

Claude Code:

```bash
claude mcp add --transport http appfuel-data 'https://new.theappfuel.com/api/elite/v1/elite/mcp' --scope user
claude mcp login appfuel-data
```

Codex:

```bash
codex mcp add appfuel-data --url 'https://new.theappfuel.com/api/elite/v1/elite/mcp'
codex mcp login appfuel-data
```

Cursor:

```json
{
  "mcpServers": {
    "appfuel-data": {
      "url": "https://new.theappfuel.com/api/elite/v1/elite/mcp"
    }
  }
}
```

Other clients: add a remote Streamable HTTP MCP server at that address and approve App Fuel in the browser when asked. Clients without OAuth can use an API key from the App Fuel MCP page. A client that was just configured usually needs a new session before the tools appear.

## Get the skill through the MCP

A connected agent can install or update the skill by itself. Ask it:

```text
Call get_appfuel_skill and install the App Fuel skill from the GitHub repository it returns.
```

`get_appfuel_skill` returns this repository, the install command and the link of every skill file. Given `installed_version` (the `metadata.version` in `SKILL.md`), it also says whether that copy is current.

## What is in the skill

```text
appfuel-data/
|-- SKILL.md                    entry file: tools, rules, which file to read
|-- workflows/
|   |-- app-research.md         apps, revenue, rankings
|   |-- creative-research.md    paid ads, organic videos, creators
|   |-- review-research.md      App Store reviews
|   `-- saved-research.md       collections and saved filters
|-- references/
|   |-- response-fields.md      what the response fields mean, error payloads
|   `-- endpoints.md            REST calls, for when MCP is unavailable
`-- agents/openai.yaml          Codex display metadata
```

An agent reads `SKILL.md` first and opens one of the other files only when the task needs it.

## Agents without skills

Point the agent at the hosted guide, which carries the same rules and is always current:

```text
https://new.theappfuel.com/api/elite/v1/elite/agent/instructions.md
```

## Versions

`metadata.version` in `SKILL.md` follows the hosted guide's version. The two are released together, and a check in the App Fuel backend fails when they differ.
