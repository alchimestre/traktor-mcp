# AGENTS.md

Guidance for coding agents working on `traktor-mcp`.

## What this is

An MCP server over stdio exposing four tools for a Traktor collection: `status`, `plan`, `purge`, and `apply`.
The reconciliation itself lives in the [traktor-nml](https://github.com/alchimestre/traktor-nml) library; this
repository is the MCP surface over it. `src/traktor_mcp/server.py` holds the whole server, including the
`INSTRUCTIONS` text clients see.

## Rules the tools enforce

1. **Traktor must be closed before any write.** Traktor rewrites `collection.nml` whole on exit, over anything
   written while it was up. `apply` and `purge(apply=true)` refuse while it is running; report that rather than
   retrying.
2. **Read `status` and `plan` first; they write nothing.** Show the report to the user whenever it is anything
   other than `0 repointed · 0 added`.
3. **`purge` is a dry run unless `apply` is true.** Review its per-entry costs (playlist references moved or
   dropped, cues, play counts) before calling it with `apply: true`.
4. **`apply` writes to a live DJ library.** It takes one backup beside the collection first; afterwards the user
   runs Check Consistency -> Analyze in Traktor for the replaced tracks.

## Layout

- `src/traktor_mcp/server.py` - `build(config)`, the four tools, `main` (`--config <traktor.toml>`).
- `tests/test_server.py` - exercises the tools over throwaway collections.
- `server.json` - MCP registry metadata; `README.md` - setup and client configuration; `pyproject.toml` pins
  `traktor-nml`.

## Configuration

`traktor.toml` `[paths]`: `collection`, `lossless`, `lossy`, optional `state`. Documented in
[traktor-nml](https://github.com/alchimestre/traktor-nml) (`config.example.toml` there). Default is
`config.toml` beside the traktor-nml checkout; pass `--config` explicitly.

## Development

```sh
uv sync
uv run pytest
```

To work against a local checkout of the library:

```sh
uv pip install -e ../traktor-nml
```

The library's own agent guidance is https://github.com/alchimestre/traktor-nml/blob/main/AGENTS.md.
