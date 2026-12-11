# Changelog

## Unreleased

- Breaking (0.9.0): follows the kernel's glossary code names (byte5ai/idaria#2978). `compat.core` is `>=2.0.0 <3.0`, so this version installs only on idaria core 2.x; a 1.x kernel refuses it. Builds against `@idaria/plugin-api` 2.0.0 (exact devDependency). The toolkit type `LocalSubAgentTool` is `LocalHelperTool`. The agent tools module is `confluenceAgentTools.ts` with `createAgentTools` / `AgentTool` (was `confluenceOrchestratorTools.ts`, `createOrchestratorTools`, `OrchestratorTool`). The setup key `confluence_orchestrator_tools_enabled` keeps its name: it is stored in installed instances and the plugin has no config migration. The privacy recommendation texts say "shielded" (the mode's new value); the recommended mode stays `bypass`.
- Packaging: `npm run package` now runs `tsc` itself on an empty `dist/` (no `composite`, no build-info cache) and stops on type errors, so the ZIP can no longer miss a module or carry files of deleted sources (byte5ai/idaria-plugin-starter#15). `npm run build` beforehand is no longer needed. No version bump.
- Build: `@idaria/plugin-api` comes from npm as the exact devDependency `1.120.0` (ADR 0405 in byte5ai/idaria); no core checkout is needed any more.
- The manifest's `compat.core` is now `>=1.120.0 <2.0`, equal to that devDependency; the packaging script fails if the two differ.
- Rollout: the next published version installs only on idaria v0.271.1 or later. idaria.byte5.net runs v0.267, so publish to the idaria Hub only after its next update.
- Texts use the words of the binding glossary of 2026-12-08 (`docs/terminology.md` in byte5ai/idaria): administrator, helper, agent, kernel, fast lane, model, secret, integration, Wissensgraph, idaria Admin, idaria Hub. The plugin's display name is now "Confluence Integration" (was "Confluence Connector"). Manifest labels and help texts, tool prompt text, comments and docs only; code names, setting keys and tool names are unchanged. No version bump.

## 0.8.0

<!-- rebrand-keep:start -->
### Product rename omadia -> idaria

- The plugin id is now `@idaria/integration-confluence` (was `@omadia/integration-confluence`). Hard cut, no alias for the old id. `service_types` (`confluence.client`) and the peer dependency (`@idaria/plugin-api`) follow.
- Authors/homepage/repository point at idaria (`byte5ai/idaria-integration-confluence`).
<!-- rebrand-keep:end -->
- Unchanged: tools, services, permissions, behaviour. The plugin persists nothing under its own name (no SQL, no memory scope).

## 0.7.0

- Entity sync writes again (#10). `/rest/api/search` wraps each page in `results[].content`; the sync read `raw.id` / `raw.title` and skipped every result, so `ingestEntities` was never called (live: `read=20 ingested=0 skip=20`). It now maps `content` (falling back to the result's own `title` without highlight markers, `lastModified` and `url`), and skips non-page content.
- Entity sync pages properly. `ConfluenceClient.search` takes an optional `{ start, cursor }`, and the sync follows the `_links.next` cursor (sending `next=true` with it, as Cloud documents) until the answer has no next link, instead of re-reading the first page until `confluence_entity_sync_max_pages`. A server that repeats the same next link stops the run; `max_pages` still caps it.
- Tests: `tests/confluenceEntitySync.test.ts` against a Confluence Cloud search-response fixture (`tests/fixtures/confluenceSearchPages.json`).

## 0.6.1

- Manifest: `permissions.graph.entity_systems: ["confluence"]` (ADR 0167, byte5ai/idaria#2242). The kernel holds this plugin's `knowledgeGraph@1` entity and fact writes to its declared systems; the entity sync writes only `confluence` entities. Without the declaration the kernel logs a `[security-audit]` warning now and refuses the writes once the ADR 0167 transition ends (byte5ai/idaria#2244). Kernels before ADR 0167 strip `confluence` from the list, so the plugin still runs there unchanged.

## 0.6.0

- Manifest: all 11 tools have a `capabilities:` entry with `side_effects` (spec 2042 plugin boundary): 10 `read` (`search_confluence_pages`, `list_confluence_child_pages`, `confluence_search`, `confluence_get_page`, `confluence_get_page_by_title`, `confluence_get_children`, `confluence_get_space`, and the three staging tools `confluence_create_page`, `confluence_update_page`, `confluence_add_comment`, which only read the page and stage a preview), 1 `write` (`confluence_commit_write`, which executes the confirmed write).
- `permissions.network.outbound` now lists `$config.confluence_base_url` (the operator-entered host the client reaches).
- `compat.core` is now `>=1.78.0 <2.0`.
- Known, not changed: the REST client still uses global `fetch` (src/confluenceClient.ts:99), not `ctx.http`; `verifyConnection` relies on it (tests/connectionStatus.test.ts). Switch is a follow-up once the kernel observes it.
