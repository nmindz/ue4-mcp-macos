# Development

Python tests:

```sh
uv --directory Python run --frozen python -m unittest discover -s tests
```

Editor automation tests, in the Unreal console: `Automation RunTests UnrealMCP`.

Scripts under `Python/scripts/` create or modify editor content; run them deliberately. Python API notes: `Python/README.md`.

## Documentation

```sh
uvx --from mkdocs-material==9.5.39 mkdocs serve   # preview
uvx --from mkdocs-material==9.5.39 mkdocs build --strict   # output in site/
```
