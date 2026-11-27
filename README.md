# Hummingville MCP server

Music for ear and voice: music lessons, free music tools and a daily music puzzle.

Hummingville (https://hummingville.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://hummingville.com/mcp` (Streamable HTTP)

## Tools

- `search_music`: Search instruments, melodies, composers and music theory
- `free_music_tools`: Free music tools in the browser
- `daily_music_puzzle`: Today's melody puzzle and the town game

Every answer is a short summary with a link to the full page on Hummingville.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://hummingville.com/mcp`.
- **Claude Code:** `claude mcp add --transport http hummingville https://hummingville.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://hummingville.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/hummingville`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "hummingville": { "url": "https://hummingville.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "hummingville": { "type": "http", "url": "https://hummingville.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://hummingville.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.hummingville/hummingville`.

## Privacy

The server is read only and keeps no conversation data. See https://hummingville.com/privacy.

## Support

https://hummingville.com/contact
