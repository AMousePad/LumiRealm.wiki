# Unsupported

*For end users · Last reviewed: 2026-05-06*

If you want a feature to be implemented or improved, please contact me at `amousepad` on Discord.

## Planned for the Future

These affect a very small subset of cards, and will degrade performance on them.

- **MCP server connections.** Modules that try to attach to an MCP server won't connect.
- **`/setvar`, `/echo`, `/buttons`, etc.** Lumiverse has no slash commands. Variables can be set in the UI. More surfaces can be added if requested.
- **`runImgGen` and `checkSimilarity`.** Not yet atleast. Can be added if requested.
- **The Lua `command` API.** idk what this even is? All other Lua works though. (Via Fengari Runtime)
- **`utilityBot`** LumiRealm sends the full Lumiverse prompt scaffold instead of the ones specified in the bot. utilityBots can be properly added if you request me!.

LumiRealm shows a one-line warning at import time when any of these are detected.

## Works, with differences

These run, but not exactly the way Risu runs them. I can probably improve most of them but I need more cards to properly test them on/stop being lazy.

- **Risu's "Additional Description" (RAG).** The field is preserved but isn't used for retrieval at runtime. Use Lumiverse's Memory Cortex for the same effect.
- **`{{original}}` inside `replaceGlobalNote`.** The placeholder is dropped because LumiRealm can't read your active preset. Cards that wrap `{{original}}` with extra rules lose that prefix. Can attempt improvement requested.
- **`{{bgm}}` inside styled HTML blocks.** When the BGM marker lives inside a styled card panel, the frontend can't pick it up. Plain-text BGM markers work.
- **Custom Risu themes.** Your Risu color scheme, font, and zoom level aren't imported. Cards designed against a custom theme may look slightly different.
- **`tokenize` (V2 trigger op).** Falls back to a rough `length / 4` estimate.
- **Post-release Risu opcodes.** As of May 4th, 2026 all Risu opcodes are supported. If a card uses a trigger opcode that LumiRealm hasn't implemented yet in the future, that step is skipped and the trigger continues. You will get a warning if this happens. Please ping `amousepad` on Discord.

## Stripped for safety

These are blocked because they're a permanent security risk. ~0.09% of cards use them, that's like 5 cards in whole of RisuRealm btw. They also probably still work without them.

- `<svg>` blocks containing `<script>` or `<foreignObject>`, `<iframe>`, `<frame>`, `<object>`, `<embed>`, `<meta>`, `<base>`, `<link>`, `<math>`. Most of these are also disallowed on RisuAI.
- SVGs containing capture references like `$1` or `{{...}}` (we can't safely convert these at import)
- A module's CommonJS body (visible in the Viewer, never executed)

If your card uses any of these, it imports but those parts are gone.
If your `<iframe>` is pointing to youtube, that and that alone is allowed.

---

## See also

[Home](Home) · [Settings](Settings) · [Discord](Discord)
