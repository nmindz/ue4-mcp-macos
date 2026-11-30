# UnrealMCP

An Unreal Engine 4 editor plugin plus a Python MCP server that lets AI clients drive the editor: levels and actors, Blueprint assets and graphs, UMG widgets, materials, project settings and asset properties.

```text
AI client → MCP stdio → Python server → TCP 127.0.0.1:55557 → Unreal editor plugin
```

Fork of [chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp) (upstream commit `4e5f00da5073`), adapted for UE 4.26/4.27 on Windows and macOS.

## Supported platforms

| Platform | Engine | Guide |
| --- | --- | --- |
| Windows | UE 4.26.2 | [Windows](platforms/windows.md) |
| macOS (Apple Silicon or Intel) | UE 4.27.2 | [macOS](platforms/macos.md) |

## Next steps

1. Build and enable the plugin following your platform guide.
2. [Connect an MCP client](mcp-clients.md).
3. Browse the [tool reference](tools.md).
