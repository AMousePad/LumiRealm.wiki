# Unsupported

*For end users · Last reviewed: 2026-09-18*

If you want a feature to be implemented or improved, please contact me at `amousepad` on Discord.

## Not supported yet

These parts of a card won't work as they do in RisuAI. The rest of the card may still work, depending on what it needs them for.

- **MCP server connections.** Modules that try to attach to an MCP server won't connect.
- **Risu slash commands and the `command` API.** LumiRealm doesn't implement Risu's command processor. You can edit variables through [State](State), but scripts that call commands such as `/setvar` or `/buttons` need that missing processor.
- **`runImgGen` and `checkSimilarity`.** These trigger operations are not connected to equivalent host features. Calling them reports an unsupported-operation error.
- **`tokenize` (V2 trigger operation).** This is unsupported; it does not return a rough token estimate. Other model/token APIs are separate.
- **`utilityBot`.** Its special prompt setup isn't reproduced. It uses the normal Lumiverse preset, which may add roleplay instructions the bot wasn't designed for.

Import warnings flag known unsupported features, but they cannot find every problem in arbitrary scripts. A successful import doesn't prove that every button or trigger works. New or unknown trigger operations also aren't guaranteed to work or produce a warning.

## Works, with differences

RisuAI is the reference, but these areas still have differences.

- **HTML, Markdown, and themes.** Lumiverse handles the final message layout. It can put styled sections inside HTML islands, which separate them from the rest of the message. For example, a checkbox outside an island can't open a menu inside it using a CSS sibling rule. Shared styles cannot repair that relationship. Your Risu theme, font, and zoom settings aren't imported either.
- **Risu's "Additional Description" (RAG).** The field is preserved but isn't used for retrieval at runtime. Lumiverse's memory features are separate; they don't reproduce this field automatically.
- **`{{original}}` inside `replaceGlobalNote`.** The authored text is preserved, but LumiRealm doesn't substitute the Risu preset's original global note. Extra instructions that depend on that prefix can therefore behave differently.
- **Module toggles.** Values are saved per chat in LumiRealm, rather than application-wide as in RisuAI.
- **State and refresh timing.** Chat writes pass through Lumiverse, and some display dependencies are still incomplete. A script that reads history can leave a panel stale even when its variables look correct. Report the first action that fails, including whether reopening or refreshing changes it.
- **Runtime card changes.** Some script APIs don't update the live card: for example, `setBackgroundEmbedding` does not change the rendered background. A runtime global-note write also doesn't update Lumiverse's character prompt field.
- **SVGs.** Some are converted to PNG during import, so animation or later theme changes may not carry over. SVGs with replacement captures or macros are left for runtime rendering and sanitization; they are not all removed at import.

Music markers are detected inside native HTML islands as well as ordinary messages. Your browser may still require a click before it allows audio playback.

## Stripped for safety

Lumiverse sanitizes rendered HTML. Scripts, event-handler attributes, unsafe embedded content, and unsupported iframes can be removed. Supported YouTube embeds use the host's dedicated embed path; that doesn't allow arbitrary iframes.

A module's CommonJS body is preserved for round-trip export but isn't executed. It is not shown as an editable code tab.

## Reporting a difference

Include the card/module version, the first action that fails, and what the same action does in RisuAI. Include your extension and host versions, branches, and browser/device too. See [Settings → Debug](Settings#debug) for logs. This makes it possible to check the failing behavior without guessing from a screenshot.

---

## See also

[Home](Home) · [Settings](Settings) · [Discord](Discord)
