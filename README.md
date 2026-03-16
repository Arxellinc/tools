# Arx Tool Packs

Pack index and platform archives for optional downloadable runtimes used by the Arx desktop app.

## Packs

- `codex` -> `codex/manifest.json`
- `pi` -> `pi/manifest.json`

Installers consume `index.json` and each pack manifest.

## Notes

- Pi archives include sidecar files (theme/export-html/wasm/package metadata) so behavior stays aligned with in-app vendored runtime expectations.
- Runtime API endpoint configuration and model/provider overrides are still managed by Arx (`CODEX_HOME` + generated `config.toml`) at execution time.
