# Connecting MCP clients

The client starts the Python server over stdio; no manual launch or API key. Port `55557` is the plugin's TCP port, not an HTTP/SSE URL. uv builds the environment from `Python/uv.lock` on first launch.

Use the absolute path to the repository's `Python/` directory:

```json
{
  "mcpServers": {
    "unreal-mcp": {
      "command": "uv",
      "args": ["--directory", "/path/to/unreal-mcp/Python", "run", "--frozen", "unreal_mcp_server.py"]
    }
  }
}
```

| Client | Location |
| --- | --- |
| Claude Code | `claude mcp add --scope user unreal-mcp -- uv --directory "/path/to/unreal-mcp/Python" run --frozen unreal_mcp_server.py` |
| OMP | `~/.omp/agent/mcp.json` (user) or `.omp/mcp.json` (project) |
| Pi | `~/.pi/agent/mcp.json` or `.pi/mcp.json` |
| Codex | `~/.codex/config.toml` (TOML below) |
| OpenCode | `opencode.json` (shape below) |
| WorkBuddy | **Plugins → MCP Servers → Configure MCP** (`~/.workbuddy/mcp.json`) |
| ZCode | **Settings → MCP Servers → New MCP Server → Full configuration** |

Codex:

```toml
[mcp_servers.unreal-mcp]
command = "uv"
args = ["--directory", "/path/to/unreal-mcp/Python", "run", "--frozen", "unreal_mcp_server.py"]
```

OpenCode:

```json
{
  "mcp": {
    "unreal-mcp": {
      "type": "local",
      "command": ["uv", "--directory", "/path/to/unreal-mcp/Python", "run", "--frozen", "unreal_mcp_server.py"],
      "enabled": true
    }
  }
}
```

## Verify

Ask the client: "Use unreal-mcp to list actors in the current level." Tool discovery works without the editor; calls need the running plugin.

## Logs

Each Unreal command is logged with parameters, result and duration to stderr (failures in red) and to per-process files under `Python/logs/` (5 MB per file, 3 backups). Restart the server or reconnect the client after updating the code.
