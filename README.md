# localllm-catalog

Maintainer-vetted model catalog releases for [localllm](https://github.com/fvsion/Local_LLM_Auto_Deploy)'s
`update-catalog` flow.

This repo holds nothing but catalog releases -- no source code. Each release's `catalog.json` asset is
fetched by `localllm update-catalog`, validated (schema + `min_tool_version`), shown to you as a dry-run
diff, and only applied on your explicit confirmation. It is never fetched automatically.

See `ADR-LLAD-P12-1`/`-2` in the main repo for the full design rationale.
