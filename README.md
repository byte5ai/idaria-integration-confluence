<div align="center">

# @idaria/integration-confluence

### Space-scoped Atlassian Confluence layer for idaria's agents — read-only by default, opt-in guarded writes.

A **Confluence** integration for [idaria](https://github.com/byte5ai/idaria).
Publishes the `confluence.client` and `confluence.toolkit` services; proactively
syncs page entities into the knowledge graph.

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/built%20with-TypeScript-3178C6.svg?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

</div>

---

## How it works

| Concern | Implementation |
|---|---|
| Confluence access | Space-scoped REST client (`confluenceClient.ts`) |
| Tools | `createConfluenceTools` factory (`confluenceToolkit.ts`) |
| Entity sync | `confluenceEntitySync.ts`, `confluenceEntityExtractor.ts` — proactive page-entity sync into the knowledge graph |
| Writes | Read-only by default; optional writes (create/update page, comment) via `confluence_write_enabled`, gated by a two-step preview/confirm flow (`confluenceWriteCore.ts`, `confluenceWriteStore.ts`) |
| Service surface | Publishes `confluence.client` and `confluence.toolkit` to the service registry |
| Agent tools | `search_confluence_pages` + `list_confluence_child_pages` (`confluenceAgentTools.ts`, setting `confluence_orchestrator_tools_enabled`, default on): read-only, space-scoped page lists as flat rows — the kernel's fast lane lists Confluence pages without a model |

## Build, typecheck & test

```bash
npm ci
npm run typecheck   # tsc --noEmit
npm run build        # tsc
npm test             # esbuild-transpile tests/ → node --test
```

`@idaria/plugin-api` is a **peer dependency**, provided by the idaria host at
runtime; the plugin imports only types from it. For building and typechecking it
comes from npm, pinned to an exact version in `devDependencies`; `npm ci` is the
whole setup, no kernel checkout is needed. That version equals the lower bound of
`compat.core` in `manifest.yaml` (ADR 0405 in byte5ai/idaria): `npm run package`
fails if they differ, so raise both together.

A version built this way installs only on an idaria release of the kernel 2.x line
(`compat.core` `>=2.4.0 <3.0`); check the target hosts before publishing to the idaria Hub.

## Manifest

See [`manifest.yaml`](manifest.yaml) for the full plugin manifest.

## License

MIT © byte5 GmbH — see [LICENSE](LICENSE).
