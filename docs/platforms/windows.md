# Windows

Requirements: UE 4.26.2, the Visual Studio toolchain for that engine, and [uv](https://docs.astral.sh/uv/getting-started/installation/).

## Build and enable the plugin

1. Copy the repository into `<YourProject>/Plugins/UnrealMCP` so `UnrealMCP.uplugin` sits directly in that folder. A Blueprint-only project needs one C++ class first to enable compilation.
2. Generate project files and build the project's Editor target.
3. In **Edit → Plugins**, enable **Editor Scripting Utilities** and **UnrealMCP**, then restart the editor.
4. The Output Log shows `UnrealMCPBridge: Server started on 127.0.0.1:55557`. Only one editor can hold the port at a time.

## Paths

Client configs use forward slashes, e.g. `C:/path/to/unreal-mcp/Python`. `~` means `%USERPROFILE%`.
