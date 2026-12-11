# Changelog

All notable changes to Agent Session Manager are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Changelog entries start with 0.1.7. Earlier releases are documented in
[GitHub Releases](https://github.com/jockiller/agent-session-manager/releases).

## [Unreleased]

## [0.3.4] - 2026-12-11

### Fixed

- **Session list platform dropdown occlusion**: added `relative z-20` to the `backdrop-blur-md` toolbar container in `SessionList.svelte` so the platform filter dropdown renders above subsequent session list cards instead of being trapped in a layer-0 stacking context.

## [0.3.3] - 2026-12-11

### Added

- **Built-in key-only providers (`authOnly`)**: added a "Built-in (Key Only)" mode with common provider presets (`google`, `openai`, `anthropic`, `deepseek`, `openrouter`, `xai`, `mistral`, `groq`) and optional proxy Base URL so users can supply credentials without maintaining manual model lists.
- **Per-agent built-in catalog export**: supported key-only built-in providers across OpenCode (`providers.<id>.settings.{apiKey, baseURL}` in `opencode.json`), Pi (`auth.json` plus optional `baseUrl` in `models.json`, with API-key pruning on retire while preserving OAuth entries), omp (`apiKey` and optional `baseUrl` overrides in `models.yml`), and DSH (`apiKeyEnv` / optional `baseURL` under `llm-pi-ai` in `cordis.patch.yml` plus `~/.dsh/.env`), with per-agent enable checkboxes in Agents view and automatic skip notices for ZCode and Grok.

## [0.3.2] - 2026-11-22

### Fixed

- **Pi keyless local providers**: write a placeholder `apiKey` (`no-key`) into Pi's `models.json` when a provider has no configured API key and no existing credentials in `auth.json` (preserving any manual `models.json` `apiKey` and removing the placeholder once a real key is added), so local/keyless models appear in Pi's `/model` picker and `pi --list-models`.

## [0.3.1] - 2026-11-20

### Fixed

- **Pi `models.json` schema compatibility**: filter exported model `input` modalities to Pi's allowed values (`text`, `image`) with deduplication, and omit non-positive `contextWindow` and `maxTokens` values so generated configs pass Pi schema validation.

## [0.3.0] - 2026-11-20

### Added

- **Unified sidebar workbench & theme system**: consolidated Sessions, Usage, Request Logs, Instructions, Agents, Providers, MCP, Skills, Platforms, and Settings into a single collapsible left navigation bar with warm palettes, Light/Dark/System themes, and comfortable/compact density settings.
- **Usage & Cost Analytics + standalone Request Logs view**: incremental local indexing across 14+ agents into SQLite (`usage.db`) with ECharts cost/token trend and platform breakdown charts, model/provider/catalog pricing overrides, multi-currency conversion, and a dedicated Request Logs view with per-request TTFT, total duration, output throughput (`tok/s`), cache hit rate, reasoning tokens, and jump-to-session navigation.
- **Dedicated Instructions editor (`AGENTS.md` / `CLAUDE.md`)**: multi-preset library with CodeMirror Markdown editing (defaulting to edit mode), per-agent target binding, on-disk drift detection, diff preview, and backup restore.
- **Separated MCP & Agents configuration**: Agents now manage provider/model profiles exclusively; MCP Servers gained live disk reconciliation across all installed agents, one-click local import, and streamlined agent binding modals.
- **Symlink-based Skills management**: centralized Skill library synced via OS symlinks to installed agents, local disk scan & import, and remote Git repository discovery, direct Markdown URL fetch, and upstream update checking with automatic backups.
- **Native desktop app resume for Antigravity**: launch `Antigravity.app` directly in the workspace for desktop sessions while preserving terminal CLI resume for CLI flavors, paired with a unified `h-7` inspector action toolbar and per-session Request Logs tab.

### Fixed

- **Codex & Qwen cached input token accounting**: subtract cached read tokens from inclusive prompt token counts to prevent double-counting cache reads in usage totals and cost estimates.
- **Remote skill subpath safety & table scrolling**: validate remote skill repository subpaths against directory traversal, extract JSON model IDs for OpenCode/ZCode usage rankings, and remove nested scroll traps in request log views.

## [0.2.9] - 2026-11-16

### Added

- **Antigravity archived session detection**: parse the archive flag (`field 15 -> field 4 == 1`)
  from `conversation_summaries.raw_summary` with a fallback to the protobuf summary store
  (`agyhub_summaries_proto.pb` / `jetbox_summaries_proto.pb`), and preserve archived status when
  deduplicating across Antigravity flavors so Antigravity sessions appear in the Archived filter.

## [0.2.8] - 2026-11-15

### Added

- **Provider enable/disable toggle**: added an enable switch in Providers configuration; disabled
  providers stay out of Agents model pickers and default model dropdowns.

### Fixed

- **Titlebar click preemption and double zoom**: switched to Tauri native
  `data-tauri-drag-region="deep"` with `data-tauri-drag-region="false"` on interactive controls,
  removing duplicate manual drag/maximize handlers so switching between Sessions and Config tabs
  and double-clicking the titlebar behave properly.
- **Prune disabled and deleted providers when applying agent configs**: persisted sanitized
  `retiredProviders` entries across deletes/renames and included disabled providers in `retired`
  so exporting agent configs removes stale provider entries while keeping foreign configurations.

## [0.2.7] - 2026-11-13

### Fixed

- **Antigravity duplicate sessions and empty filtered list**: deduplicated sessions across
  Antigravity flavors (`antigravity`, `antigravity-cli`, `antigravity-ide`) by session ID so
  CLI summaries mirrored into the desktop hub database no longer inflate counts or trigger
  Svelte keyed-list duplicate errors when filtering by Antigravity.

## [0.2.6] - 2026-11-13

### Added

- **Force refresh for models.dev catalog**: added a "Refresh models.dev" action in both the
  Providers models header and the Match Model dialog to bypass the 24-hour local cache and pull
  the latest model metadata immediately.

## [0.2.5] - 2026-11-11

### Added

- **Catalog model matching**: when a pulled model has no context or price, expand it in Providers
  and click "Match" to search models.dev by keyword. The dialog starts with the current model ID
  prefilled, and picking a result fills context, output, cost, input modalities, thinking levels
  and the image flag. Provider-prefixed and dated model IDs are also matched when pulling a catalog.

## [0.2.4] - 2026-11-02

### Fixed

- OpenCode export now writes per-model pricing in the v2 shape, with cache rates under
  `cost.cache.read` / `cost.cache.write` instead of the legacy flat `cache_read` / `cache_write`
  fields. The required `input` and `output` rates are always written, so cache pricing is no
  longer ignored by OpenCode.

## [0.2.3] - 2026-11-01

### Added

- **Image model type**: providers can mark a model as an image model. OpenCode export now writes
  the model `type`, a `text/image` output capability and the matching image provider package
  (`.../google/images`, `.../openai/images` or `.../openai-compatible/images`), so Gemini image
  models can generate images instead of failing with "has no image API". Image models are also
  detected from models.dev when pulling a catalog.

### Fixed

- Re-exporting to OpenCode no longer drops model-level fields the app does not manage, such as
  `family`, `releaseDate`, `headers` and extra capability flags.

## [0.2.2] - 2026-10-31

### Added

- **Per-model pricing**: providers now keep input, output, cache-read and cache-write rates
  (USD per million tokens). Rates are filled from models.dev when pulling a catalog and are
  exported to OpenCode, Pi and omp; the remaining agents are unchanged.

## [0.2.1] - 2026-10-27

### Added

- **Per-model thinking levels**: OpenCode can set a thinking level on each model. Other
  agents keep a single default and ignore the per-model map.

## [0.2.0] - 2026-10-27

### Added

- **Agent config manager**: a new "Config" mode in the title bar manages model providers,
  MCP servers and AGENTS.md in one place and exports them to OpenCode, DSH, ZCode, Grok, Pi
  and omp. Providers can pull their model list from the relay's catalog, enriched with
  context, output, input modalities and thinking levels from models.dev. MCP servers can be
  imported by pasting Claude / OpenCode / Codex JSON or Grok TOML. Each agent picks its own
  models, default model, thinking level and MCP servers.
- **Safe export**: every file an export changes is first backed up under the app data
  directory (latest 20 exports are kept); unchanged files are not rewritten, and a second
  export with the same settings is a no-op. Entries the app does not own are preserved.
- **Google protocol providers**: exported natively to OpenCode, Pi and omp. ZCode, DSH and
  Grok cannot speak it, so those providers are skipped there unless a verified
  OpenAI-compatible Chat URL is set ("Check Chat compatibility").

### Fixed

- **Anthropic thinking on DSH and omp**: newer Claude models on DSH are marked for adaptive
  thinking, and omp writes the thinking mode each Claude generation expects.
- **Antigravity sessions no longer stay "running"**: Antigravity leaves
  `presence/<id>.lock` behind after a conversation ends, so running state is now probed
  through the file lock instead of the file's existence (the same check DSH uses).
- Modal backdrops no longer trigger accessibility warnings.

### Removed

- **Token analytics**: token, cache-hit and throughput statistics are gone from the session
  list, inspector, cleanup dialog and title bar. Session size, turns and timing remain.

## [0.1.8] - 2026-10-25

### Fixed

- **OpenCode archived sessions**: OpenCode V2 stores archive state as
  `session_v2.time_archived`. The adapter now treats a non-null timestamp as
  archived, so those sessions appear in the Archived sidebar view. Databases
  without the column keep scanning as unarchived.

## [0.1.7] - 2026-10-19

### Added

- **Archived sessions view**: a new "Archived" quick view in the sidebar lists the sessions
  archived in the agent's own UI, with a count badge next to it and a violet `Archived` marker
  on each session card. The label is localized in all five interface languages.
- **DSH token analytics**: prompt, completion and cache-read/write totals are read from DSH's
  projection cache, so DSH sessions now report token usage and feed the aggregate counters.

### Fixed

- **DSH sessions no longer all show as running**: `session.lock` is a file DSH never deletes;
  it only excludes other writers with a non-blocking `flock(2)` while a session is open. Running
  state is now probed through that lock instead of through the file's existence.
- **DSH titles, logs and timestamps**: DSH writes `session.v4.jsonl.zstd`, while the adapter only
  looked for v3/v2 names. It now discovers the newest `session[.vN].jsonl[.zstd]` generation,
  which restores titles, transcript availability, working directory, creation/update times and
  list ordering.
- **DSH conversation content**: v4 events are decoded (`assistant/message` content blocks,
  `data.content` user text, `turn/start` for turn counts, tool calls), and injected context such
  as runtime context, skill catalogs, approval notices and job notifications is no longer shown
  as user messages or used as the first-prompt snippet.
- **DSH cleanup**: deleting a session now removes its record from the current per-session
  projection-cache layout (`storages/session_projcache/sessions/<id>.json`); the old single-file
  cache path no longer exists.
- **Untitled DSH sessions** are left without a title so the interface can localize the
  "Untitled Session" label instead of showing a hardcoded Chinese placeholder.
