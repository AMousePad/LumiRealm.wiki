# Architecture

*For developers + contributors · Last reviewed: 2026-09-18*

A bird's-eye look at the main parts of LumiRealm and the Lumiverse features they use. Source links below follow the current `staging` branch; see [Branches](Home#branches) for the difference from `main`.

**RisuAI defines the behavior. LumiRealm runs the compatibility code. Lumiverse owns the chat, storage, model connections, and final message rendering.** Importing a card prepares its data; its macros and scripts still run when the chat needs them.

## 1. Import & translation

Character cards can be `.charx`, `.png`, `.json`, or `.jpg`/`.jpeg`. Modules can be `.risum` or `.charx`. Standalone lorebooks and regex exports use JSON.

```mermaid
flowchart LR
  File[Card or module file] --> Upload[Browser upload]
  Realm[RisuRealm browser] --> Download[Backend download]
  Upload --> Read[Read and translate]
  Download --> Read
  Read --> Consent[Check requirements and script consent]
  Consent --> Rows[Create character, lorebooks and regex]
  Consent --> Assets[Upload assets]
  Rows --> Saved[Save source and runtime data]
  Assets --> Saved
  Saved --> Ready[Refresh the library]
```

- **Uploads** use the host's resumable upload service. Native `.risum` files are read in chunks; a card CharX is read as a complete archive. Assets upload in bounded batches. Large lorebook/regex JSON uploads also use the upload service instead of one oversized WebSocket message.
- **Translation** maps Risu fields to host characters, world books, and regex rows, while retaining the Risu data needed at runtime. Lua and structured trigger effects are kept for execution later. Generated trigger code is an artifact, not the code the live dispatcher executes.
- **Assets** get host image IDs and name indexes for card macros. Eligible inline SVGs are converted to images in the browser. The import keeps track of uploaded IDs for cleanup.
- **Source** is saved alongside the imported data so later migrations can rebuild it. Older imports without that source may need re-importing. Successful import alone does not prove every runtime feature is supported.

Modules have their own stored data and asset indexes. Attaching one adds its rules, lore, and runtime data to the character. Its world book is shared by its attachments, so refreshing one attachment must not delete that book. Uploading a module again creates a separate module ID.

Exports combine saved source with supported live edits. Card exports exclude attached modules; those have their own exports. Missing-asset warnings matter when checking whether an export is complete.

## 2. Generation lifecycle

Generation work stays on the backend. Display work is a separate browser path (§3).

```mermaid
flowchart LR
  Send[User sends a message] --> Start[Input and start triggers]
  Start --> Assemble[Lumiverse builds the prompt]
  Assemble --> Hooks[Request hooks and owned prompt regex]
  Hooks --> Model[Model generation and streaming]
  Model --> Output[Output hooks and triggers]
  Output --> State[Save changes and refresh the frontend]
```

- **Input/start:** the awaited context handler runs these before prompt assembly and can stop sending. Input triggers apply to normal sends; regeneration is a separate path. They are not dispatched by the `GENERATION_STARTED` notification.
- **Prompt assembly:** the host combines character, persona, world-book, preset, and message data. LumiRealm supplies CBS macro handling and supported lorebook decorators. The host still owns keyword/vector activation; decorators do not replace that engine.
- **Request:** Lua `editRequest` receives the assembled message array, then request triggers run. LumiRealm-owned prompt regex runs through a managed process using a prepared macro context, without one host call per match. A failed runner is logged and leaves the original prompt, so a successful generation is not proof that those rules ran.
- **Output:** completed generation runs output processing, including `editOutput` and output triggers. Display triggers run when rendering, not as an output binding. Stopped generation has its own event and must not be treated as a successful completion.
- **Model calls:** card scripts use the host's generation APIs. Auxiliary and submodel settings route the relevant calls; they do not replace the main chat connection. Lua `LLMMain` uses the host default connection.

Structured triggers run through `interpreter/trigger-interpreter.ts`. Their control-flow helper is shared with the generated artifact, including Risu's effect-index jumps and local-variable cleanup. Backend Lua uses Fengari; the browser's keyed `editDisplay` path uses Wasmoon.

An invocation shares state between sibling triggers. A nested trigger gets a cloned chat frame and fresh local scopes; a successful child returns its changes to the parent. An aborted child does not return its chat changes, but variable writes can already be visible through Risu's live stored-state behavior. Host message writes are separate asynchronous operations, not one atomic transaction.

## 3. Render-time pipeline

Normal LumiRealm display resolution runs in the browser. A snapshot supplies the current chat, variables, identity, assets, lore, and scripts so each visible message doesn't need a backend round trip to run its display Lua, macros, or regex.

```mermaid
flowchart LR
  Backend[Backend state updates] --> Snapshot[Browser display snapshot]
  Raw[Stored message text] --> Caller[Caller macros and assets]
  Snapshot --> Caller
  Caller --> Hooks[Display Lua and triggers]
  Hooks --> Body[Remaining body macros and actions]
  Body --> Regex[Local display regex in rule order]
  Regex --> Host[Lumiverse Markdown, HTML and sanitizer]
  Host --> Message[Rendered message]
  Styles[Background and rendered card styles] --> Message
```

The character's `display_owner` flag directs the host to LumiRealm's registered resolver. If the snapshot or resolver is unavailable, the host shows raw content and reports the failure. It does not silently switch to slower backend compatibility rendering.

The initial caller pass expands macros/assets before display hooks, following Risu's caller order. The current bubble is overlaid into the snapshot by message ID so hooks can see a recent edit before the next backend snapshot arrives. Stored message text remains the source; ordinary display evaluation does not rewrite it. Explicit script edits and the message-variable strip pass are separate write paths.

### Native preset rules and buttons

The resolver preserves the supplied rule order. Imported Risu rows carry `metadata._risu` and receive Risu macro semantics; native preset rows retain their own macro modes and native variable behavior. This distinction does not tell the renderer which output elements belong to which rule.

Native regex actions are decorated per match with the host's click payload. Lumiverse still validates and executes the action when clicked. A button displaying correctly is not enough: its action must also have the right rule, match captures, and payload.

Native preset activation patterns are one exception to entirely local preparation. Eligible rules use the cached `/api/v1/regex-scripts/activation-patterns` endpoint to resolve saved preset/profile choices. Pending requests are shared and results are invalidated when their inputs change. Regex matching and replacement still run locally. Cold or invalidated preparation can wait for the host.

The old backend render processor, its caches, and PUA protection remain for explicit comparison diagnostics. They are not the normal owned-display path.

### HTML, styles, and fixed panels

Lumiverse chooses HTML islands, which are isolated parts of a message with their own shadow roots. LumiRealm returns the evaluated string without a whole-message wrapper or tag-balance repair. The host no longer makes an island merely because a block has three inline `style=` attributes; stylesheet-bearing fragments and qualifying full documents can still become islands.

`bghtml/island-styles.ts` shares the Risu environment, background CSS, and actual rendered message styles with native island roots in the active compatibility chat. It does not evaluate styles from rules that never matched, or adopt arbitrary extension shadow roots. Ordinary prose keeps the host theme.

CSS sharing cannot restore a split HTML tree. For example, a checkbox outside an island cannot control an element inside it through a CSS sibling selector. Card CSS can also affect native replacement content in the same chat because output elements have no reliable source ownership. Markdown and sanitization still differ from Risu. See [Unsupported](Unsupported#works-with-differences).

Fixed panels stay in their rendered DOM. The per-chat `extension-relaxed` style mode removes containing-block constraints, while position-based virtual rows avoid transforms that would trap fixed elements. LumiRealm claims this mode for active compatibility chats and replays it after frontend remount. There is no DOM-cloning panel lifter or quote-mark observer.

### State, invalidation, and cost

- **Saved variables:** trigger variables live in chat metadata. Missing, empty, and JSON-null values are distinct. Failed runtime saves retain dirty state and report an error. The separate message-macro strip pass still lacks an atomic save-and-consume guarantee.
- **Display writes:** frontend hooks send changed variables rather than their whole snapshot. Backend metadata updates are serialized to avoid overwriting an unrelated recent change with an old snapshot value.
- **Refreshes:** CBS reads and Lua variable reads report dependencies. Variable changes invalidate affected results; explicit GUI reloads repaint against a fresh snapshot. Lua history reads do not yet have complete dependency coverage.
- **Cost:** cached content can survive unrelated rerenders. Changed text, invalidated variables, and streaming updates still require work proportional to the content, rules, and scripts involved. An efficient island scanner does not bound regex, Lua, Markdown, or browser layout costs. Browser-local regex is outside the backend regex worker's timeout.

## Component glossary

Start with the part of the flow that fails, then follow its caller. The [repository](https://github.com/AMousePad/LumiRealm/tree/staging/src) contains the full implementation.

### Import, storage, and export

| Area | Main files |
| --- | --- |
| Archive reading and translation | `core/charx/`, `core/risum/upload-reader.ts`, `core/pipeline/translate.ts`, `core/mappers/` |
| Card import and host records | `payload/import.ts`, `boot/import-card.ts`, `handlers/import.ts` |
| Character state and module attachments | `state/lumirealm-character.ts`, `state/character-module-attach.ts` |
| Module storage and projections | `state/modules-store.ts`, `state/module-upload.ts`, `state/module-artifact-project.ts`, `state/world-book-ops.ts` |
| Migrations and repair | `migrations/`, `state/repair-orchestrator.ts`, `state/repair-targets.ts` |
| Asset cleanup | `state/image-journal.ts`, `state/module-image-journal.ts`, `state/orphan-detect.ts`, `state/orphan-orchestrator.ts` |
| Export | `handlers/export.ts`, `core/export/`, `export/archive-writer.ts` |

Migrations use saved source and verify installed replacements before ordinary stale-row cleanup. They preserve unrelated imports and ownership boundaries. Repair can target selected cards and module attachments; it is not a reason to rebuild the whole library for every display bug. Asset deletion checks for live references so shared assets survive.

### Runtime and backend

| Area | Main files |
| --- | --- |
| Worker setup and event handlers | `backend.ts`, `boot/`, `events/`, `handlers/` |
| Generation and macro hooks | `interceptors/lumi-hooks.ts`, `interceptors/prompt-regex-runner-client.ts`, `regex-runner.ts` |
| Trigger selection and execution | `interpreter/dispatcher.ts`, `interpreter/trigger-interpreter.ts`, `core/triggers/control-flow.ts` |
| Invocation state and host calls | `interpreter/runtime/invocation.ts`, `interpreter/runtime.ts`, `interpreter/spindle-host.ts` |
| Lua and edit hooks | `interpreter/lua-bridge.ts`, `interpreter/lua-wasmoon.ts`, `interpreter/listen-edit.ts` |
| CBS macros | `interpreter/evaluator/`, `risu-compat/handlers/`, `core/cbs/catalog/` |
| Lorebook decorators | `payload/lorebook-decorator-runtime.ts`, `interpreter/decorator-buffers.ts` |
| LumiAgent communication | `lumiagent-phoneline.ts`, `bridge-permissions.ts` |

- **state/lorebook-cache + lorebook-fetch**: per-character world-book entries (Risu `loreBook` shape) backing the `{{lorebook}}`/`{{worldinfo}}` macros. Filled at chat-open from the character's world books; refreshed on the `WORLD_BOOK_*` events so edits in Lumiverse's lore editor show up without a reload.

Message/history adapters distinguish the host's stored greeting from Risu's trigger history. Preserve the requested frame when cutting chat history; don't strip a newly leading assistant message as though it were another greeting.

User-scoped events, caches, and pending modal requests retain owner identity. This prevents one user's asynchronous request or reply from being applied to another user's chat.

### Frontend

| Area | Main files |
| --- | --- |
| Resolver registration and snapshots | `frontend.ts`, `display/resolver.ts`, `display/snapshot.ts` |
| Display caller, Lua, and triggers | `display/caller-parser.ts`, `display/lua-runner.ts`, `display/trigger-runner.ts` |
| Local regex, actions, and activation inputs | `display/regex-core.ts`, `display/regex-actions.ts`, `display/activation-patterns.ts` |
| Background HTML and island styles | `bghtml/render.ts`, `bghtml/mount.ts`, `bghtml/rewriter.ts`, `bghtml/island-styles.ts` |
| Import, Viewer, State, and Settings | `ui/modules-tab.ts`, `ui/viewer-tab.ts`, `ui/variables-tab.ts`, `ui/toggles-tab.ts`, `ui/settings-tab.ts` |
| RisuRealm and translated labels | `realm/frontend.ts`, `ui/browser-translator.ts`, `ui/translate-toggle.ts` |
| Audio and SVG conversion | `audio/bgm.ts`, `svg-raster.ts` |
| Diagnostics | `log/`, `ui/logs-tab.ts`, `ui/aux-debug.ts` |

BGM discovery includes open shadow roots. Browser autoplay policy can still block playback. Label translation uses the browser's translator when available, with an external Google Translate fallback; it does not translate the card's executable source.

Logs are opt-in. State polling and export replies are excluded from transport diagnostics so the logging UI doesn't fill its own buffer just by checking it.

### Lumiverse host

The host provides storage, extension permissions, uploads, model calls, world-book activation, and UI APIs. Its frontend display resolver contract calls LumiRealm for owned chats, caches dependency-aware results, and renders the returned text through its own Markdown/HTML pipeline.

The required version is declared in [spindle.json](https://github.com/AMousePad/LumiRealm/blob/staging/spindle.json). Development changes can require host changes beyond that released minimum; check the branch before diagnosing a missing API as a card bug.

## Permissions

LumiRealm needs several host permissions because a card can do more than replace message text:

- **Characters, world books, regex, and images** let it import and maintain the card's data.
- **Chats and chat mutation** let scripts read history, save state, and make explicit message edits.
- **Generation and prompt hooks** let card scripts call models and modify the prompt at the required stages.
- **UI and app manipulation** let it mount the drawer, show script dialogs, and apply the chat's layout mode.

The [manifest](https://github.com/AMousePad/LumiRealm/blob/staging/spindle.json) lists requested permissions; `state/permissions.ts` identifies those required directly by LumiRealm. Bridge permissions are checked separately against the RPC endpoint's requirements. A missing LumiAgent endpoint is not itself a missing LumiRealm permission.

Some imports also ask for Risu low-level script consent. That per-card/module choice is separate from the extension's host permissions.

## End-to-end flows

- **Open a chat:** load its card and attached modules, perform applicable migrations, prepare state, claim its layout mode, then send background HTML and a display snapshot. The browser resolves visible messages locally.
- **Click a Risu button:** frontend click delegation sends the trigger name to the backend. Manual dispatch runs the matching Lua function and/or named structured trigger, saves changes, and sends refreshed state. Native preset action buttons use the host's action handler instead.
- **Attach a module:** save the attachment, link its shared world book, install its projected regex rows, and refresh the character's combined runtime data and assets.
- **Delete a module:** detach it, remove its stored data and shared book, then delete only assets that no remaining live character or module references.

For development commands, tests, and contribution rules, see [CONTRIBUTING.md](https://github.com/AMousePad/LumiRealm/blob/staging/CONTRIBUTING.md). Runtime correctness is checked against Risu's callers and behavior, not just whether a file imports or a test compiles.

---

The repo is GPL-3.0-or-later.

## See also

[Home](Home) · [Unsupported](Unsupported) · [Repository](https://github.com/AMousePad/LumiRealm)
