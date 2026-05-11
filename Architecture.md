# Architecture

*For developers + contributors · Last reviewed: 2026-05-11*

A bird's-eye look at every moving piece of LumiRealm and the parts of Lumiverse it talks to.

LumiRealm is a Lumiverse extension: it ports the **RisuAI** card runtime (Lua triggers, ~179 CBS macros, lorebook decorators, fixed-position widgets, custom toggles, modules, aux LLM dispatch, RisuRealm browse) onto Lumiverse's host APIs. The diagram is dense on purpose: every box exists in the source tree, and they all get exercised by even a moderately-complex card.

## 1. Import & translation

How a `.charx` / `.risum` / `.json` becomes installed: chunked WS upload → translator stages → world_books + character + assets.

```mermaid
%%{init: {"theme":"dark","flowchart":{"defaultRenderer":"elk","curve":"basis"}}}%%
graph LR
  classDef ext fill:#1d3a52,stroke:#5dadec,color:#e6f1fa
  classDef host fill:#3b2d52,stroke:#b388ff,color:#f1eafa
  classDef external fill:#4a3320,stroke:#ffb86c,color:#fdf3e6
  classDef user fill:#1f4a32,stroke:#7be495,color:#e6faec

  CARD[".charx / .png / .json"]:::user
  MOD[".risum module"]:::user
  LB[".json lorebook"]:::user
  E_RR["RisuRealm: realm.risuai.net + sv.risuai.xyz"]:::external

  subgraph EXT["LumiRealm extension"]
    F_IMP["modules-tab.ts: Import drawer (chunked 40KB WS upload)"]:::ext
    F_REALM["realm/frontend.ts: RisuRealm browse modal"]:::ext
    F_SVG["svg-raster.ts: canvas rasterizer (Image+OffscreenCanvas → PNG)"]:::ext

    B_BE["backend.ts: WS router + import session map"]:::ext
    B_IMP["payload/import.ts: translate → world_books → characters → assets"]:::ext
    B_LDI["payload/lorebook-direct-import.ts: standalone Risu/CCSv3 JSON"]:::ext
    B_RM["realm/backend.ts: search/info/download + convertToCharx"]:::ext
    B_RIF["realm/import-formats: PNG/JSON → .charx ZIP synthesis"]:::ext

    subgraph TR["core/ translator"]
      T_RD["charx/reader + zip + polyglot: JPEG+ZIP polyglot, fault isolation, zip-bomb defense"]:::ext
      T_RP["rpack: Risu's 512-byte byte-sub codec"]:::ext
      T_PIP["pipeline/translate: orchestrator (full/walking-skeleton/diagnostic)"]:::ext
      T_MCH["mappers/character: CCSv2/v3 → LumiCharacter"]:::ext
      T_MLO["mappers/lorebook: Risu lorebook → WorldBookEntry"]:::ext
      T_MLD["mappers/lorebook-decorators: Tier 1 parse + apply"]:::ext
      T_MRX["mappers/regex: customScripts → regex_script + substitute_macros picker"]:::ext
      T_MAA["mappers/at-actions: @@emo/@@repeat_back → ScriptPackEntry"]:::ext
      T_MTR["mappers/triggers: 96-opcode V1+V2 compiler"]:::ext
      T_MBG["mappers/background-html: translate-time CBS resolve"]:::ext
      T_MIM["mappers/island-merge: multi-top-level wrap"]:::ext
      T_MFH["mappers/font-hoist: @font-face lift"]:::ext
      T_MIF["mappers/iframe-policy: YouTube allowlist + strip rest"]:::ext
      T_SVG["svg-rasterize: classify simple/theme/anim/templated/dangerous"]:::ext
      T_REW["cbs/rewrite: collision rename + opaque PUA encode"]:::ext
      T_TC["triggers/compile + opcodes/v1+v2: emits AsyncFunction body"]:::ext
    end

    S_LC["state/lumirealm-character: extensions.lumirealm CRUD + buildSyntheticStoredCard"]:::ext
    S_MS["state/modules-store: envelope + index.json + namespace lookup"]:::ext
    S_MAP["state/module-artifact-project: Risu module → ModuleLorebookEntry + PendingRegex"]:::ext
    S_IJ["state/image-journal + module-image-journal: forensic record (no auto-delete)"]:::ext
    S_OD["state/orphan-detect: buildLiveImageIdSet + extractImageUrlIds (DI-shaped, tested)"]:::ext
    S_SRC["LumirealmStoredSource: raw card.json + module body, captured at import for future retranslation"]:::ext
    S_TM["state/translator-migrations: lazy retranslate on chat-open, fires once per worker boot"]:::ext
    F_LRM["ui/legacy-reimport-modal: one-time 0.2.4 → 0.3 transition notice for source-less cards"]:::ext
  end

  subgraph LV["Lumiverse host"]
    L_API["Spindle API: characters/chats/world_books/personas/images/userStorage"]:::host
    L_WH["worker-host: IPC + per-userId scope + extensions shallow-merge"]:::host
    L_MGR["manager.service: manifest scan + buildExtension"]:::host
    L_SAN["richHtmlSanitizer: DOMPurify + isAllowedCustomAttributeName"]:::host
  end

  E_DB[("Lumiverse SQLite")]:::external

  CARD --> F_IMP -.WS chunked.-> B_BE --> B_IMP
  MOD --> F_IMP
  LB --> F_IMP --> B_LDI --> L_API
  E_RR -.search/download.-> B_RM --> B_RIF --> B_IMP
  F_REALM --> B_RM

  B_IMP --> T_PIP
  T_PIP --> T_RD --> T_RP
  T_PIP --> T_MCH
  T_PIP --> T_MLO --> T_MLD
  T_PIP --> T_MRX --> T_MIM
  T_MRX --> T_MIF
  T_PIP --> T_MAA
  T_PIP --> T_MTR --> T_TC
  T_PIP --> T_MBG --> T_MFH
  T_PIP --> T_REW
  T_PIP --> T_SVG

  B_IMP --> S_LC
  B_IMP --> S_MS --> S_MAP --> L_API
  B_IMP --> S_IJ
  S_IJ -.read by detect.-> S_OD
  S_LC -.live-set source.-> S_OD
  S_MS -.live-set source.-> S_OD
  B_IMP --> S_SRC --> S_LC
  B_IMP --> L_API
  B_IMP -.install_regex_scripts WS.-> F_IMP
  B_IMP -.rasterize_svgs WS.-> F_SVG --> L_API
  S_LC -.chat-open check.-> S_TM -.retranslate from source.-> T_PIP
  S_TM -.notify_legacy WS.-> F_LRM

  L_API --> L_WH --> L_MGR
  L_API --> L_SAN
  L_API --> E_DB
```

## 2. Generation lifecycle

What happens between user-send and assistant stream-finish: prompt assembly hooks, trigger bindings, Lua/LLM, output writeback. Lorebook decorator runtime fires inside this loop.

```mermaid
%%{init: {"theme":"dark","flowchart":{"defaultRenderer":"elk","curve":"basis"}}}%%
graph LR
  classDef ext fill:#1d3a52,stroke:#5dadec,color:#e6f1fa
  classDef host fill:#3b2d52,stroke:#b388ff,color:#f1eafa
  classDef external fill:#4a3320,stroke:#ffb86c,color:#fdf3e6
  classDef user fill:#1f4a32,stroke:#7be495,color:#e6faec

  USER["User clicks send / button"]:::user
  E_LLM["LLM provider: OpenAI / Anthropic / Google / OpenRouter"]:::external

  subgraph LV["Lumiverse host"]
    L_PA["prompt-assembly: world-info + persona + author note + interceptor chain"]:::host
    L_WI["world-info-activation: scan + activate + worldInfoInterceptor"]:::host
    L_GEN["generate.service: STARTED / ENDED / STOPPED + streaming"]:::host
    L_VC["vectorization-content: resolve macros pre-vectorize"]:::host
    L_BUS["ws/bus: event fan-out to extension"]:::host
    L_API_G["Spindle API: chats / variables / generate.raw / tokens.countText"]:::host
  end

  subgraph EXT["LumiRealm extension"]
    B_ALS["runtime/als: per-event userIdAls + dispatchAls + inheritedVarsAls (concurrent-user isolation)"]:::ext
    B_BE["backend.ts: event subscribers (STARTED / ENDED / STOPPED / MESSAGE_*)"]:::ext

    subgraph DISP["dispatch + Lua"]
      B_DISP["dispatcher + dispatch: binding (start/request/output/display/manual) + type-bypass"]:::ext
      B_RT["runtime + runtime/*: ~37 Lua globals (chat/var/llm/state/lorebook)"]:::ext
      B_LBR["lua-bridge: fengari + Promise→coroutine yield + prelude"]:::ext
      B_RCV["risu-chat-view: strips trailing empty assistant"]:::ext
    end

    subgraph LISTEN["listenEdit + at-actions"]
      B_LE["listen-edit: editInput / editRequest / editOutput chains"]:::ext
      B_LEP["listenedit-preload: per-chain hoist + 150ms TTL"]:::ext
      B_AAR["at-actions-runtime: @@emo + @@repeat_back per phase"]:::ext
    end

    subgraph DEC["lorebook decorators"]
      B_LDR["lorebook-decorator-runtime: Tier 2/3 gates + inject_lore + inject_at + pt_*"]:::ext
      B_DBUF["decorator-buffers: per-chat injectAt + positionPt 60s"]:::ext
    end

    subgraph LLM["LLM bridge"]
      B_HOST["host.ts: HostApi seam"]:::ext
      B_SH["spindle-host: llm.generate + tokens.count + setMetadata"]:::ext
      B_SW["util/samplers-wire: camelCase → snake_case"]:::ext
    end

    subgraph STATE["state writes"]
      S_RW["recent-writes: self-echo filter (60s, content-hash)"]:::ext
      S_VS["variables-state: per-chat snapshot + sig-dedup push"]:::ext
      S_OCC["own-chat-change + own-character-edit: echo suppression counters"]:::ext
      S_SCD["state-changed-debouncer: 50ms reloadDisplay coalesce"]:::ext
      S_SS["settings-store: aux/submodel connections + samplers"]:::ext
    end

    F_AD["aux-debug.ts: floating capture panel"]:::ext
    F_VAR["variables-tab + toggles-tab: State tab live updates"]:::ext
  end

  USER --> L_PA --> L_WI -- worldInfoInterceptor --> B_ALS --> B_LDR --> B_DBUF --> L_PA
  L_PA -- registerInterceptor --> B_ALS
  L_PA --> L_VC

  L_GEN -- STARTED --> L_BUS --> B_ALS --> B_BE
  L_GEN -- ENDED --> L_BUS
  L_GEN -- STOPPED --> L_BUS

  B_BE --> B_DISP --> B_RT --> B_LBR
  B_RT --> B_RCV
  B_RT --> B_HOST --> B_SH --> B_SW
  B_SH --> L_API_G --> E_LLM
  L_GEN --> E_LLM

  B_BE --> B_LE --> B_LEP
  B_LE --> B_LBR
  B_BE --> B_AAR

  B_RT --> S_RW
  B_BE --> S_OCC
  B_BE --> S_SCD
  B_RT --> S_VS --> F_VAR
  B_SH --> S_SS
  B_SH -.capture event.-> F_AD
```

## 3. Render-time pipeline

What runs on every message paint: render-MCP origin → editDisplay → @@-actions → macro evaluator → display-regex → DOM rendering → island-style adoption → fixed-widget lifting.

```mermaid
%%{init: {"theme":"dark","flowchart":{"defaultRenderer":"elk","curve":"basis"}}}%%
graph LR
  classDef ext fill:#1d3a52,stroke:#5dadec,color:#e6f1fa
  classDef host fill:#3b2d52,stroke:#b388ff,color:#f1eafa
  classDef external fill:#4a3320,stroke:#ffb86c,color:#fdf3e6
  classDef user fill:#1f4a32,stroke:#7be495,color:#e6faec

  USER["User browser tab"]:::user

  subgraph LV["Lumiverse host"]
    L_MC["MessageContent.tsx: extractHtmlIslands + IsolatedHtml shadow wrap"]:::host
    L_UDR["useDisplayRegex: per-message cv + display-preprocess + apply"]:::host
    L_RDM["resolveDisplayMacros: {{user}}/{{char}}/{{notChar}} per render"]:::host
    L_MCP["message-content-processor: render origin (non-persisting)"]:::host
    L_RX["regex-scripts.service: applyRegexScripts (none/escaped/raw/after)"]:::host
    L_SBX["regex-sandbox + bun-worker-guard: pool + 500ms timeout"]:::host
    L_MAC["MacroEvaluator: fixed-point eval + interceptor + touched_vars + cacheable"]:::host
    L_MR["MacroRegistry: built-in + extension macros"]:::host
    L_MI["MacroInterceptor chain: extension hooks fire pre-evaluate"]:::host
    L_TYE["TrustedYouTubeEmbed: youtube-nocookie iframe whitelist"]:::host
  end

  subgraph EXT["LumiRealm extension"]
    subgraph BE_R["Worker"]
      B_BE2["backend.ts: render MCP handler + macroInterceptor"]:::ext
      B_LE2["listen-edit: editDisplay chain"]:::ext
      B_LEP2["listenedit-preload: chain hoist + cross-chain TTL"]:::ext
      B_AAR2["at-actions-runtime: @@emo / @@repeat_back"]:::ext
      B_PUA["util/pua-roundtrip: PUA-encode FE-resolved macros"]:::ext
      B_RC["util/role-coerce: Risu char ↔ Lumi assistant"]:::ext
      B_SD["util/sanitizer-doc-shape: strip doctype/html/body, lift head style"]:::ext

      subgraph EVAL["CBS evaluator"]
        B_MAC2["macros.ts: ~179 macro registrations"]:::ext
        B_EVP["evaluator/pipeline: runPipeline orchestrator"]:::ext
        B_EVS["evaluator/scanner: risuChatParser port"]:::ext
        B_EVD["evaluator/dispatch: handler lookup + alias normalize"]:::ext
        B_EVC["evaluator/context: varOverlay LRU + null fallback"]:::ext
        B_EVSC["evaluator/scoped: risu_if / risu_when / risu_each"]:::ext
        B_HND["risu-compat/handlers: 16 categories (arrays/assets/math/logic/...)"]:::ext
      end

      S_RMC["state/render-mcp-cache: 5s TTL, fnv1a-validated"]:::ext
      C_AC["asset-cache + screen-dims-cache + defaults-cache + image-cache + modules-by-namespace"]:::ext
    end

    subgraph FE_R["Frontend"]
      F_FE["frontend.ts: fetch-tap + click delegation + __riCompat"]:::ext
      F_BG["bghtml/render: three-pass rewrite + mount"]:::ext
      F_BGM["bghtml/mount: shadow-DOM host as body.firstChild"]:::ext
      F_BGW["bghtml/rewriter: pure-string CSS parser"]:::ext
      F_IS["bghtml/island-styles: adopts envSheet+perCard+crossRule"]:::ext
      F_SI["bghtml/strip-imports: splits @import for replaceSync"]:::ext
      F_ENV["risu-environment.css: 143KB Risu CSS rescoped to :host"]:::ext
      F_PORT["portal/message-portal: DOM-clone lifter via getComputedStyle"]:::ext
      F_HIDE["portal/hide-panel-css: reactive source-hiding"]:::ext
      F_BGM2["audio/bgm: singleton player + shadow-DOM walk"]:::ext
      F_DEV["__riCompat / __riCompatDump: DevTools introspection"]:::ext
    end
  end

  L_MC --> L_UDR --> L_MCP -- render origin --> B_BE2
  L_UDR --> L_RDM --> USER
  L_UDR --> L_RX --> L_MAC
  L_RX --> L_SBX
  L_MAC --> L_MR
  L_MAC --> L_MI -- macroInterceptor --> B_BE2

  B_BE2 --> S_RMC
  B_BE2 --> B_LE2 --> B_LEP2
  B_BE2 --> B_AAR2
  B_BE2 --> B_PUA --> B_EVP
  B_BE2 --> B_RC
  B_BE2 --> B_SD

  B_EVP --> B_EVS --> B_EVD --> B_HND
  B_EVS --> B_EVSC
  B_EVC --> C_AC
  B_HND --> B_EVC
  B_MAC2 --> B_EVP

  L_MC --> F_FE
  F_FE --> F_BG --> F_BGW
  F_BG --> F_BGM
  F_BG --> F_SI
  F_BG --> F_IS --> F_ENV
  F_IS --> L_MC
  F_FE --> F_PORT --> F_HIDE
  F_PORT --> L_MC
  F_FE --> F_BGM2 --> L_MC
  F_FE --> F_DEV

  L_TYE --> USER
  L_MC --> USER
```

## Component glossary

50+ components, grouped by cluster.

### LumiRealm: Translator (`src/core/`, runs at import time)

- **charx reader**: opens a `.charx` (bare ZIP or polyglot JPEG+ZIP), extracts character + module + assets with per-entity fault isolation and zip-bomb defense.
- **rpack codec**: decodes Risu's 512-byte byte-substitution table into JSON.
- **pipeline/translate**: orchestrates the mapper sequence in `full` / `walking-skeleton` / `diagnostic` mode.
- **mappers/character**: projects CCSv2/v3 fields into Lumi's character shape, stashing Risu-specific fields for downstream stages.
- **mappers/lorebook**: converts Risu lorebook entries to Lumi `WorldBookEntry` shape preserving every flag (constant, disabled, position, priority, etc.).
- **mappers/lorebook-decorators**: Tier 1 parser: applies `@@position`/`@@depth`/`@@role`/`@@priority`/etc. directly to the entry, stashes Tier 2/3 decorators on `extensions._risu_decorators`.
- **mappers/regex**: converts Risu `customScripts[]` into Lumi `regex_script` rows; picks `none`/`escaped`/`after` substitute_macros mode based on capture-ref + macro presence.
- **mappers/at-actions**: compiles `@@emo` and `@@repeat_back` rules to `ScriptPackEntry` files for the runtime; `@@move_top`/`@@move_bottom`/`@@inject` translate to native Lumi regex rows.
- **mappers/triggers**: emits AsyncFunction-body trigger code via the 96-opcode V1+V2 compiler.
- **mappers/background-html**: translate-time CBS resolution + island-merge wrap.
- **mappers/island-merge**: wraps multi-top-level rule output in a single `<div>` so Lumi's `extractHtmlIslands` doesn't split across shadows.
- **mappers/font-hoist**: pulls `@font-face` declarations out of per-rule CSS and prepends them to bg-html.
- **mappers/iframe-policy**: rewrites Risu YouTube iframes to `youtube-nocookie.com/embed/<id>` (Lumi's allow-listed form) and strips other iframes.
- **svg-rasterize**: classifies inline SVGs (simple / theme-reactive / animated / templated / dangerous) and emits placeholders for FE rasterization.
- **cbs/rewrite**: renames Lumi-incompatible macro names to `risu_*`, restructures blocks, PUA-encodes opaque-block bodies, rewrites `{{? expr}}` to `{{calc::expr}}`.
- **triggers/compile + opcodes**: emits AsyncFunction bodies with V2 control flow (`if`/`else`/`loop`/`break`/`forEach`) and a loop-tick for worker responsiveness.
- **toggle-syntax**: parses module `customModuleToggle` DSL into typed cells (group/select/text/textarea/checkbox/divider/caption).

### LumiRealm: Worker / Backend (`src/backend.ts` + helpers)

- **backend.ts**: Spindle worker entry, 13+ event subscribers (`SETTINGS_UPDATED`, `CHAT_CHANGED`, `MESSAGE_*`, `GENERATION_STARTED/ENDED/STOPPED`, `CHAT_DELETED`, `CHARACTER_*`), MCP + macroInterceptor + worldInfoInterceptor + interceptor handlers.
- **payload/import.ts**: chunked WS card upload → translate → world_books + character + assets + asset_index → `extensions['lumirealm']` write. Tags every uploaded image with `owner_character_id` so Lumi's image table records ownership for the Cleanup tab.
- **payload/installer.ts**: `UserStorageLike` type seam (legacy save/load helpers reserved for tests).
- **payload/lorebook-direct-import.ts**: standalone `.json` lorebook import path (Risu native or CCSv3 shape).
- **payload/lorebook-decorator-runtime.ts**: Tier 2 + Tier 3 decorator runtime: pre-activation gates (`is_greeting`, `activate_only_after`, `keep_activate_after_match`, `exclude_keys`, …) plus `inject_lore` / `inject_at` / `pt_*`.
- **decorator-buffers**: per-chat 60s buffer staging `injectAt` plans for the post-assembly mutator and `positionPt` content for the `{{position::NAME}}` macro.
- **runtime + runtime/\***: implements ~37 Lua globals (chat / vars / LLM / state / lorebook / regex / etc.) with `inheritedVarsAls` for nested `runTrigger` varsCache sharing.
- **runtime/als**: per-event `AsyncLocalStorage` frames (`userIdAls`, `inheritedVarsAls`, plus `dispatchAls` in `runtime/dispatch-context`) so concurrent dispatches for different users don't cross-attribute. Pairs with owner-stamped caches (`ActiveCard.ownerUserId`, `ImportSession.ownerUserId`, pending consent/alert/pick records) and the `send()` broadcast guard.
- **lua-bridge**: fengari (Lua 5.3 in JS) + Promise-to-coroutine yield bridge + 80-line prelude. Prelude wraps async JS-side globals (`LLMMain`/`axLLMMain`/`cbsMain`/`getCharacterImageMain`/`getPersonaImageMain`/`loadLoreBooksMain`) with `:await` so user code stays sync. listenEdit hook signature is `(id, value, meta)`.
- **dispatcher / dispatch**: binding dispatch (`start`/`request`/`output`/`display`/`manual`) with Risu's `triggerlua`/`triggercode` type-bypass; manual dispatch by Lua name AND comment match.
- **listen-edit**: runs `editDisplay` / `editOutput` / `editInput` / `editRequest` chains with fresh Lua state per call. Any chat-var or `setState` writes the hook makes are saved after each call, so init-on-first-render patterns work correctly.
- **listenedit-preload**: hoists chat-state IPCs out of the per-trigger loop (one fetch per chain) + 150ms cross-chain TTL cache.
- **at-actions-runtime**: applies `@@emo` (`ctx.api.characters.setExpression`) and `@@repeat_back` (sibling-message walk) per phase.
- **host.ts**: `HostApi` interface: abstraction the interpreter needs from its host (test seam).
- **spindle-host.ts**: production `HostApi`: routes `host.llm.generate` through `spindle.generate.raw`, `host.tokens.count` through `spindle.tokens.countText`.
- **alert-bridge / pick-bridge**: `request_alert` / `request_pick` WS round-trips backing Lua's `alertNormal/Error/Confirm/Input/Select`.
- **risu-chat-view**: strips trailing empty assistant message Lumi stages pre-stream.
- **macros.ts**: registers ~179 CBS macro handlers via `spindle.registerMacro` + the `macroInterceptor` short-circuit.
- **evaluator/scanner**: port of Risu's `risuChatParser` (in-worker character scanner).
- **evaluator/scoped + dispatch + context + pipeline + legacy**: block dispatch, handler lookup, var-overlay LRU, single-orchestrator entry, `{#if cond...#}` legacy parser.
- **risu-compat/handlers**: 16 category files (`arrays`, `assets`, `chat-context`, `context-reads`, `display`, `iteration-blocks`, `logic`, `math`, `metadata`, `misc`, `opaque-blocks`, `random`, `strings`, `structural-blocks`, `trigger-id`, `variables`).
- **risu-macros.json**: handler↔Risu source citation catalog enforced by registry alignment tests.
- **state/lumirealm-character**: `extensions['lumirealm']` CRUD + synthetic `StoredRisuCard` build + module attachment merge.
- **state/asset-index-mutate**: pure RMW for character/module asset + emotion indexes.
- **state/modules-store + module-artifact-project**: module envelope CRUD + index.json + namespace lookup; project module body to entry/regex shapes.
- **state/image-journal + module-image-journal**: forensic record of "the extension was watching when this character or module owned these IDs". Cleared on `CHARACTER_DELETED` and `delete_module` (no auto-deletion). Drives `detectDeletedWhileOff` and the manual Cleanup tab.
- **state/orphan-detect**: pure DI-shaped `buildLiveImageIdSet(deps)` + `extractImageUrlIds(text)`. Live-set computation walks live characters (avatar + asset_index + emotion_index + regex_scripts URLs + bg-html URLs), live modules (asset_index), and **only** journals whose owner still exists. Existence-gate is the safety invariant that makes the duplicate-card scenario safe and surfaces real orphans for the Cleanup scan. Tested in `local/tests/state-orphan-detect.test.ts`.
- **state/recent-writes**: self-echo filter (60s TTL, content-hash) for Lua `setChat` and `editOutput` writeback.
- **state/render-mcp-cache**: content-hash-validated 5s/500-entry LRU caching the editDisplay output per bubble, plus an in-flight promise table so racing requests for the same body share one scan instead of all starting their own.
- **state/macro-interceptor-cache**: same shape, applied to macroInterceptor results so cv-bumped re-renders with identical templates replay instantly.
- **state/recent-flush-cache**: holds the var map written by the last trigger flush so the next chain skips the chat-metadata fetch IPC after our own writes; cleared on external writes.
- **state/translator-migrations**: lazy chat-open re-translation runner. Reads raw `card` + `module` from `extensions.lumirealm.source`, runs the current translator, replaces stored regex_scripts + `risuPayload`, bumps `translator_schema_version` through a per-step registry. Fires once per character per worker boot. Source-less legacy cards trigger a one-shot `notify_legacy_card_needs_reimport` instead.
- **state/module-migrations**: parallel runner for module envelopes, detaching + reattaching every attached character so existing imports pick up the new regex projection without manual re-upload.
- **state/settings-store**: per-user JSON storing aux + submodel connections + 9-field sampler bags + debug flags.
- **state/variables-state + toggle-state**: per-chat snapshot diffs + signature-deduped pushes to the State tabs.
- **state/depth-prompt-seed**: seeds CCSv3 `depth_prompt` into `chat.metadata.authors_note` once per chat.
- **state/state-changed-debouncer**: 50ms coalescer for `reloadDisplay`/`reloadChat`/`v2UpdateGUI`.
- **state/own-chat-change + own-character-edit**: counter pair to suppress own-event echoes.
- **state/viewer-data**: projects character + module shapes for the Viewer tab.
- **interpreter/asset-cache + screen-dims-cache + defaults-cache + image-cache + modules-by-namespace-cache + messages-cache**: per-chat or per-character lookup tables backing `{{img}}`, `{{screen_width}}`, `getvar`-default-fallback, `{{module_assetlist}}`, etc. The messages-cache holds the full chat history (greeting stripped) so per-message macros like `{{previous_user_chat}}` and `{{risu_message::N}}` resolve against real history instead of the last two messages alone.
- **realm/backend + api + import-formats**: RisuRealm browse + download + non-`.charx` (PNG/JSON) → `.charx` ZIP synthesis.
- **util/pua-roundtrip**: encodes `{{user/char/charName/notChar/not_char}}` to Private Use Area sentinels so Lumi's frontend resolves them with current persona.
- **util/role-coerce**: Risu `'char'` ↔ Lumi `'assistant'` boundary for Lua chat APIs.
- **util/sanitizer-doc-shape**: strips `<!doctype>`/`<html>`/`<body>`, lifts head `<style>`, defends against DOMPurify fragment-mode dropping leading style.
- **util/samplers-wire**: camelCase → snake_case sampler bag for the Spindle generate call.
- **util/safe-log**: log wrapper routing through `spindle.log`.
- **patch-bundle**: post-build patch neutralizing fengari's sandbox-incompatible `eval` / `Function` patterns + DangerousBackend safety check mirror.

### LumiRealm: Frontend (`src/frontend.ts` + helpers)

- **frontend.ts**: ctx-scoped setup, click delegation (capture phase `[risu-trigger]`/`[risu-btn]`), `__riCompat` hooks, fetch-tap for resolve-batch / regex-scripts/apply / display-preprocess.
- **sidebar.ts + drawer.ts**: single drawer tab mounting the four top-level panels.
- **modules-tab (Import)**: chunked upload of characters / modules / standalone lorebooks.
- **viewer-tab**: virtualized assets / triggers / lorebook / regex / HTML / cjs viewer per character or module. Asset grid uses the shared `createVirtualGrid` primitive. Lorebook subtab renders read-only Risu-faithful per-entry rows (one line collapsed, expand for the read-only mini form), nests folder rows as click-to-toggle `<details>` containing their children, partitions user-added entries (no `_risu_source_hash`) into a "User Additions" sub-group, and shows a re-import notice for pre-0.3 cards lacking `LumirealmStoredSource`. Adds an "Overview" subtab that renders the character's `creator_notes` as sanitized markdown when present. A "Current" button next to Refresh jumps to the character of the open chat; the source dropdown also auto-follows chat changes.
- **virtual-grid**: shared windowed-virtualization primitive used by both the asset viewer (multi-column grid) and the Cleanup orphan list (single column). Mounts only the visible window + overscan, supports pinned indices for inline-editing rows. Tested in `local/tests/ui-virtual-grid.test.ts`.
- **variables-tab + toggles-tab**: State sub-tabs: editable Default/Local variables + module-defined toggles.
- **settings-tab**: Aux / Sub / Debug / Cleanup subtabs. The Cleanup subtab walks `spindle.images.list({onlyOwned: true})` cross-checked against `buildLiveImageIdSet`, surfaces orphans capped at 10k per scan with a virtualized list, and deletes selected IDs after a delete-time re-verify. The Cleanup subtab also has a Repair section: a two-step Scan → Apply that reconciles drift after the extension was reinstalled (stale character / module regex rows, dead image journals, optional force re-translate of every lumirealm character with module reattachment).
- **logs-tab**: opt-in console capture + downloadable bundle export.
- **alert-modal + pick-modal + legacy-reimport-modal + import-overlay + aux-debug**: modals + floating capture panel. The legacy-reimport modal is the one-time 0.2.4 → 0.3 transition notice that fires when an old card without raw-source storage gets opened. The import-overlay also handles `operation_progress` events for non-import operations (`delete_orphan_assets`, `delete_module`, `delete_card`), reusing the same loading-bar modal so deletes get the same UX as imports.
- **realm/frontend**: RisuRealm browse modal with markdown descriptions.
- **svg-raster**: canvas rasterizer (Image + OffscreenCanvas → PNG → POST `/api/v1/images`).
- **bghtml/render**: three-pass CSS rewrite (shadow / chat-scope / island-sheet) with cross-rule preamble injection.
- **bghtml/mount**: shadow-DOM host inserted as `body.firstChild` to dodge stacking-context grey-screen.
- **bghtml/rewriter**: pure-string CSS parser doing class-prefix / universal-to-host / scope-prefix rewrites.
- **bghtml/island-styles**: adopts envSheet + perCardSheet + crossRuleSheets into every chat-message shadow via MutationObserver.
- **bghtml/strip-imports**: `@import` strip / split (illegal in `replaceSync`).
- **risu-environment.css**: verbatim 143KB Risu compiled CSS bundle, rescoped at sheet-build time so `.prose` / `.chattext` / `.chat-width` map to `:host`. Card text inherits Lumi's font-scale setting now that the bundle no longer pins `font-size` / `line-height` at the host.
- **bghtml/quote-marks**: wraps straight `"..."` and `'...'` runs in `<mark risu-mark="quote{1,2}">` inside each adopted chat-message shadow so card themes can color dialogue and inner thought. Skips non-Risu chats automatically.
- **portal/message-portal**: runtime DOM-clone lifter using `getComputedStyle().position === 'fixed'` post-cascade; clones into a body-level overlay so virtualization-trapped widgets render correctly.
- **portal/hide-panel-css**: declarative source-hiding via class + id rules in document head + adopted shadow sheet.
- **audio/bgm**: singleton `<audio>` player with shadow-DOM walk + 100ms poll for `risu-ctrl="bgm___..."` markers.
- **ui/browser-translator + translate-toggle + translate-orchestrator**: display-only translation of module + lorebook names + module-toggle labels (caption, divider, group, option text). Default path uses Chrome 138+ on-device `Translator` API; mobile / non-Chromium falls back to the unofficial `translate.googleapis.com/translate_a/single?client=gtx` endpoint. On HTTP 429 the fallback self-disables, the toggle shows a toast and flips off.
- **log/store + frontend-capture + frontend-log**: circular log buffer + console mirror + named-LogFn factory.
- **\_\_riCompat / \_\_riCompatDump**: DevTools introspection: `dumpPortalState`, `sweepPortals`, `fire`, `setDiagPortalTrace`, `dumpBalloonState`, `minHeightClears`, `bubble`, `styleScope`, `hidePanel`.

### Lumiverse: Host (modified-but-upstreamable)

- **spindle/manager.service**: extension lifecycle, manifest scan, build-from-GitHub, permissions, identifier validation.
- **spindle/worker-host**: postMessage IPC, per-userId scoping, `extensions` shallow-merge on character update.
- **Spindle API surface**: operator-scoped CRUD: `characters` / `chats` / `world_books` / `personas` / `images` / `variables` / `connections` / `userStorage` / `generate.raw` / `tokens.countText` / `macros.resolve`.
- **ws/bus + handler + events**: event fan-out, WS envelope routing, ticket auth.
- **services/chats**: `updateChat` emits `CHAT_CHANGED` with `diffChatChangedFields` so subscribers can act on var-only changes.
- **services/characters**: create/update/delete; `duplicateCharacter` aliases to `CHARACTER_CREATED`.
- **spindle/message-content-processor**: registered hook chain firing on `create` / `update` / `swipe_add` / `swipe_update` / **`render`** origins; the `render` origin is non-persisting and load-bearing for our editDisplay pipeline. `/regex-scripts/apply` also invokes the render chain on its input body so the regex rules see the same collapsed body the frontend's `/display-preprocess` produces, instead of racing against it.
- **macros/MacroEvaluator + MacroRegistry + MacroInterceptor chain**: fixed-point macro evaluation; extension `macroInterceptor` fires at the top of each iteration; `touched_vars` + `cacheable` returned for FE per-message cache invalidation.
- **services/regex-scripts**: `applyRegexScripts` with four substitute_macros modes (`none`/`escaped`/`raw`/`after`) + per-script timing diagnostics.
- **services/prompt-assembly**: composes the OpenAI-shape `messages[]` from character + persona + author note + world-info + chat history; runs `registerInterceptor` chain.
- **services/generate**: emits `GENERATION_STARTED` / `GENERATION_ENDED` / `GENERATION_STOPPED` (the abort path is STOPPED, not ENDED).
- **services/vectorization-content**: resolves macros before vectorization so baked-now-raw `{{getvar}}` doesn't pollute embeddings (Lumi PR `fix/cortex-resolve-macros-in-vectorization`).
- **services/world-info-activation**: runs the `worldInfoInterceptor` hook before computing active entries; consumes our Tier 2/3 decorator outcomes.
- **utils/richHtmlSanitizer**: DOMPurify wrapper accepting hyphenated custom attrs (`risu-trigger` etc.).
- **utils/regex-sandbox + bun-worker-guard**: Bun worker pool with a 500ms per-script timeout; Windows-Bun fallback bypasses the timeout unless `LUMIVERSE_FORCE_BUN_WORKERS=1`.
- **frontend MessageContent**: `extractHtmlIslands` heuristic shadow-wraps styled HTML blocks via declarative shadow root.
- **frontend useDisplayRegex**: per-message cv counters + `display-preprocess` POST + `regex-scripts/apply` POST + cv-mitigation cache layers.
- **frontend resolveDisplayMacros**: resolves the 5 persona-scoped macros (`{{user}}`/`{{char}}`/`{{charName}}`/`{{notChar}}`/`{{not_char}}`) per render.
- **frontend TrustedYouTubeEmbed**: youtube-nocookie iframe whitelist component our iframe-policy mapper feeds.

### External

- **LLM provider**: OpenAI-compatible HTTP endpoint dispatched via `spindle.connections` + `spindle.generate.raw`.
- **RisuRealm**: `realm.risuai.net` (download) + `sv.risuai.xyz` (search) for the in-app browser.
- **Lumiverse SQLite**: durable storage for chats / messages / characters / world_books / images.

## End-to-end flows (where the boxes light up)

- **Card import**: `.charx` → drawer chunked WS → `backend.importCardFromBytes` → translator → world_books + character + assets + asset_index + extension blob (now including raw `LumirealmStoredSource` for future retranslation) → `install_regex_scripts` → `rasterize_svgs` → `phase=done` (deferred until raster ack).
- **Chat open + greeting render**: `SETTINGS_UPDATED activeChatId` → cache warm + bg-html refresh → translator-schema migration check (lazy, fires once per worker boot if envelope's `translator_schema_version` is older than current) → frontend `useDisplayRegex` → `display-preprocess` and `regex-scripts/apply` both invoke the render-MCP origin (the second hit-shares the in-flight scan) → editDisplay listenEdit + at-actions + macro pipeline → display-regex rules run on the collapsed body → `extractHtmlIslands` shadow-wraps → island-styles adopts → portal-lifter sweeps fixed widgets to body overlay.
- **Translator schema bump**: bump `CURRENT_TRANSLATOR_SCHEMA_VERSION` + add a step in `CHARACTER_MIGRATIONS` → existing 0.3.0+ cards auto-retranslate on next chat-open (regex_scripts replaced, `risuPayload` refreshed, attached modules reinstalled, SVG-bearing cards re-rasterized, world-book entries patched in-place via `entries.update` for non-destructive field additions). Source-less legacy cards (pre-0.3) get the one-time legacy-reimport modal asking the user to re-import only if the card renders incorrectly.
- **User send → assistant stream**: prompt-assembly with macroInterceptor + worldInfoInterceptor + registerInterceptor (editInput/editRequest + injectAt drain) → `GENERATION_STARTED` (start + request bindings) → LLM stream → `GENERATION_ENDED` (output + display bindings + editOutput listenEdit writeback + at-actions for editoutput AND edittrans phases).
- **Button click**: capture-phase `[risu-trigger]` → WS `manual_trigger` → backend dispatcher fires Lua-by-name AND comment-match branches → runtime Lua → flush vars → state-tick fan-out → `'render'` MCP origin re-resolves bodies on the next render.
- **Module attach**: `.risum` upload (Risu-parity: every upload assigned a fresh UUID, two uploads of the same file produce two independent module entries) → consent (if `lowLevelAccess`) → asset upload (6-way pool, journaled) → world_book sync → character `world_book_ids` append → `install_module_artifacts` → `attached_module_ids` updated → next chat-tick re-synthesizes the runtime payload with merged module triggers + lua_scripts + assets.
- **Module delete**: detach from every attached character → delete shared world book → delete envelope → `buildLiveImageIdSet` (now naturally excludes the just-deleted module) → filter journal IDs against live set → `spindle.images.delete` the survivors with progress callback driving `operation_progress` → clear journal. Cross-reference filter shields IDs other live characters or modules still reference (reported as `skipped`).

---

The repo is GPL-3.0-or-later.

---

## See also

[Home](Home) · [Unsupported](Unsupported) · [Repository](https://github.com/AMousePad/LumiRealm)
