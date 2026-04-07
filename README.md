# OpenCode Configuration

Personal [OpenCode](https://opencode.ai) configuration — MCP servers, skills, commands, agents, and context system.

## What's Included

| Directory / File | Purpose |
|-----------------|---------|
| `agent/` | Subagent definitions (code, core, system-builder) |
| `command/` | Custom slash commands (clean, commit, context, test, etc.) |
| `context/` | Context system configs, standards, and task management |
| `skill/` | Skills (context-mode, greenfield-scaffolding, research-first, etc.) |
| `tool/` | Tool configurations |
| `opencode.json` | MCP server configuration |
| `package.json` | Node dependencies (plugins) |
| `env.example` | Required environment variables template |

## MCP Servers Configured

| Server | Type | Purpose |
|--------|------|---------|
| Context7 | Remote | Documentation lookup |
| Supabase | Remote | Database management |
| Figma | Remote | Design system integration |
| Chrome DevTools | Local | Browser debugging |
| Git | Local | Git operations |
| GitHub | Local | GitHub API |
| context-mode | Local | Context window optimization |

## Installation

See the [ai-coding-configs](https://github.com/max8989/ai-coding-configs) repo for the full setup guide and install script.

### Quick Manual Setup

```bash
# Back up existing config
cp -r ~/.opencode ~/.opencode.bak 2>/dev/null

# Symlink this repo's contents
for item in agent command context skill tool opencode.json package.json env.example; do
    ln -sf "$(pwd)/$item" ~/.opencode/"$item"
done

# Install dependencies
cd ~/.opencode && npm install
```
