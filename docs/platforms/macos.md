# macOS

Verified with UE 4.27.2 on Apple Silicon. The 4.27 editor is an x86_64 binary and runs under Rosetta 2, so the plugin is built for x86_64; no arm64 build is possible with this engine.

## Toolchain: Xcode 13.2.1

UE 4.27 builds with warnings as errors and does not compile with current Xcode releases:

| Xcode | Result |
| --- | --- |
| 27.x | Fails in engine headers (`libc++` platform floor, deprecated builtins) |
| 13.4.1 | Fails in `Material.h` (`-Wunused-but-set-variable`) |
| 13.2.1 | Builds |

Install Xcode 13.2.1 next to your current Xcode without switching `xcode-select`:

1. Download `Xcode_13.2.1.xip` from [Apple Developer downloads](https://developer.apple.com/download/all/?q=Xcode%2013.2.1).
2. Expand it. If `xip -x` reports insufficient space, expand the payload manually with `ditto -x`; `cpio` and `tar` leave compressed files as `NULLcanary` placeholders.
3. Optionally delete `Contents/Developer/Platforms/AppleTV*` and `Watch*` to save about 10 GB.
4. Move it to `/Applications/Xcode_13.2.1.app`.

Xcode 13 does not launch as an app on recent macOS; only its command-line toolchain is used.

## Build the plugin

```sh
DEVELOPER_DIR=/Applications/Xcode_13.2.1.app/Contents/Developer \
  "/Users/Shared/Epic Games/UE_4.27/Engine/Build/BatchFiles/RunUAT.sh" BuildPlugin \
  -Plugin="$PWD/UnrealMCP.uplugin" -Package=/tmp/unrealmcp-pkg -TargetPlatforms=Mac -Rocket
```

Copy `/tmp/unrealmcp-pkg` into `<YourProject>/Plugins/UnrealMCP`, enable the plugin in the `.uproject`, and open the editor. The log shows `UnrealMCPBridge: Server started on 127.0.0.1:55557`.

## Headless check

```sh
"/Users/Shared/Epic Games/UE_4.27/Engine/Binaries/Mac/UE4Editor.app/Contents/MacOS/UE4Editor" \
  <YourProject>.uproject -nullrhi -unattended -nosplash \
  -ExecCmds="Automation RunTests UnrealMCP; Quit" -TestExit="Automation Test Queue Empty"
```

Launching the editor this way may also start the Epic Games Launcher.
