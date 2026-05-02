# Unsupported

If you want a feature to be implemented or improved, please contact me at `amousepad` on Discord.

## Planned for the Future

These affect a very small subset of cards, and will degrade performance on them.

- **MCP server connections.** Modules that try to attach to an MCP server won't connect.
- **`@@`-actions.** None of `@@move_top`, `@@move_bottom`, `@@inject`, `@@emo`, or `@@repeat_back` are running. Support is deferred until LumiRealm reimplements it. Rules that used these markers still load, but they no longer move, inject, or strip content the way Risu does. No RisuRealm cards even have `@@inject` or `@@repeat_back`.
- **`/setvar`, `/echo`, `/buttons`, etc.** Lumiverse has no slash commands. Variables can be set in the UI. More surfaces can be added if requested.
- **`runImgGen` and `checkSimilarity`.** Not yet atleast. Can be added if requested.
- **The Lua `command` API.** idk what this even is?
- **`utilityBot`** LumiRealm sends the full Lumiverse prompt scaffold instead of the ones specified in the bot. utilityBots can be added if requested.

LumiRealm shows a one-line warning at import time when any of these are detected.

## Works, with differences

These run, but not exactly the way Risu runs them. I can probably improve most of them but I need more cards to properly test them on/stop being lazy.

- **Risu's "Additional Description" (RAG).** The field is preserved but isn't used for retrieval at runtime. Use Lumiverse's Memory Cortex for the same effect.
- **`{{original}}` inside `replaceGlobalNote`.** The placeholder is dropped because LumiRealm can't read your active preset. Cards that wrap `{{original}}` with extra rules lose that prefix. Can attempt improvement requested.
- **`display` triggers.** After an LLM response, Risu transforms the rendered text without saving the change. LumiRealm bakes the transformation into the stored message, so editing or copying shows the transformed text. Can be properly added if requested.
- **Per-message `chat_index`.** Inside portals it's correct. In prompt assembly and lorebook content it's chat-wide, not per-message.
- **`{{bgm}}` inside styled HTML blocks.** When the BGM marker lives inside a styled card panel, the frontend can't pick it up. Plain-text BGM markers work.
- **Custom Risu themes.** Your Risu color scheme, font, and zoom level aren't imported. Cards designed against a custom theme may look slightly different.
- **`tokenize` (V2 trigger op).** Falls back to a rough `length / 4` estimate.
- **Newer Risu opcodes.** If a card uses a trigger opcode that LumiRealm hasn't implemented yet, that step is skipped and the trigger continues. The manifest warns, please ping `amousepad` on Discord.

## Stripped for safety

These are blocked because they're a permanent security risk. ~0.09% of cards use them, that's like 5 cards in whole of RisuRealm btw. They also probably still work without them.

- `<svg>` blocks containing `<script>` or `<foreignObject>`
- `<iframe>`, `<frame>`, `<object>`, `<embed>`
- `<meta>`, `<base>`, `<link>`, `<math>`
- SVGs containing capture references like `$1` or `{{...}}` (we can't safely convert these at import)
- A module's CommonJS body (visible in the Viewer, never executed)

If your card uses any of these, it imports but those parts are gone.

## Might land later

- `@@`-actions, once LumiRealm reimplements support.
- MCP, once Lumiverse adds a host-side runtime.
- `{{original}}` substitution, once Lumiverse exposes preset content to extensions.
- Slash commands, "once" Lumiverse adds a slash-command surface for extensions.
- `runImgGen`, once Lumiverse adds an image-gen pipeline to SpindleAPI.
