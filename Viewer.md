# Viewing Risu Assets

*For end users · Last reviewed: 2026-05-06*

![1778055591318](image/Viewer/1778055591318.png)

The Viewer tab lets you inspect and edit what's inside a character or module.

Pick one from the **Source** dropdown. Characters with attached modules show a "+N modules" tag. Hit **Refresh** if your list looks outdated.

## Subtabs

The available subtabs depend on the source. Characters get Assets / Triggers / Lorebook. Modules add Regex and a CJS view.

## Assets

![1778055603686](image/Viewer/1778055603686.png)

Images, audio, and video bundled with the card. Each tile shows the asset name (the name CBS macros use to reference it). Large asset lists are virtualized: scroll to see more, and use the search box to narrow down.

* **+ Add asset** picks a file and asks for a name.
* **Rename** changes the macro name.
* **Delete** removes the asset.

## Triggers

![1778055637368](image/Viewer/1778055637368.png)

Lists every trigger with its name, binding, and effect count. Expand a trigger to see its Lua. **Edit lua** or **Add lua** opens an editor. Ctrl+Enter saves, Esc cancels.

## Background HTML

![1778055650147](image/Viewer/1778055650147.png)

The card's full-page HTML and CSS. **Edit bg-html** opens an editor. **Clear** wipes it.

## Lorebook (characters)

A note pointing back to the standard Lumiverse UI for editing these.

## Regex / Lorebook (modules)

![1778055672516](image/Viewer/1778055672516.png)

Read-only views of the module's regex rules and lore entries. Disabled rules are dimmed.

## CJS module body (modules)

(TODO)
Read-only. LumiRealm does not run module CJS for safety reasons.

---

## See also

[Import](Import) · [State](State) · [Settings](Settings)
