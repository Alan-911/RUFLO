# Ruflo & Claude Code Integration

This repository contains the configuration files for running [Ruflo](https://github.com/ruvnet/ruflo) locally alongside Claude Code.

## Quick Start

1. Ensure you have Claude Code installed (`npm install -g @anthropic-ai/claude-code`).
2. Clone this repository.
3. Start the Ruflo MCP server using Claude Code:
   ```bash
   claude mcp add ruflo -- npx ruflo@latest mcp start
   ```

Ruflo brings multi-agent coordination, vector memory, and self-learning capabilities to your local Claude Code workflow.
