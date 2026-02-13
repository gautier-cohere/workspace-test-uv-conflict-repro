# uv workspace conflict repro

Minimal reproduction for `uv lock` conflict behavior in a workspace.

## Environment

- `uv 0.10.2 (a788db7e5 2026-02-10)`
- macOS `darwin 25.2.0`

## Repro

From the repository root:

```bash
uv lock
```

Expected: conflict declarations in `tool.uv.conflicts` cover incompatible combinations.

Actual: resolver fails with unsatisfiable workspace requirements.
