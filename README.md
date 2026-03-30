# Sequential Thinking Skill for Claude Code

A Claude Code skill that provides structured, backtrackable chain-of-thought reasoning through the [Sequential Thinking MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking).

## What It Does

Wraps the `sequentialthinking` MCP tool into a reusable skill with:

- **Structured methodology** for breaking down complex problems step by step
- **Revision support** — mark thoughts that correct earlier reasoning
- **Branching** — explore alternative paths in parallel
- **Dynamic adjustment** — change total steps as understanding evolves

## Install

### Option 1: Clone & Link

```bash
git clone https://github.com/<your-username>/sequential-thinking-skill.git
ln -s $(pwd)/sequential-thinking-skill ~/.claude/skills/sequential-thinking
```

### Option 2: npx skills

```bash
npx skills add <your-username>/sequential-thinking-skill
```

## Prerequisites

Requires the Sequential Thinking MCP Server configured in your Claude Code settings:

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

## Usage

The skill activates automatically when facing:

- Complex architecture decisions
- Multi-step debugging reasoning
- Solution comparison and analysis
- Ambiguous requirement decomposition
- Planning tasks that need backtracking

## License

MIT
