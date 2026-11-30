# UnrealMCP

[中文](README.zh-CN.md) | English

Unreal Engine 4 editor plugin plus Python MCP server that lets AI clients drive the editor: actors, Blueprints, UMG, materials and asset properties.

```text
AI client → MCP stdio → Python server → TCP 127.0.0.1:55557 → Unreal editor plugin
```

Fork of [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp) for UE 4.26/4.27.

## Quick start

1. Build and enable the plugin: [Windows (UE 4.26)](docs/platforms/windows.md) · [macOS (UE 4.27)](docs/platforms/macos.md)
2. Add the server to your MCP client ([details](docs/mcp-clients.md)):

   ```json
   { "mcpServers": { "unreal-mcp": { "command": "uv",
     "args": ["--directory", "/path/to/unreal-mcp/Python", "run", "--frozen", "unreal_mcp_server.py"] } } }
   ```

3. With the editor open, ask the client to list actors in the current level.

## Documentation

Full docs live in [`docs/`](docs/index.md): [tool reference](docs/tools.md), [development and testing](docs/development.md). Build the site with `uvx --from mkdocs-material==9.5.39 mkdocs build --strict`.

## License

MIT; see [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
