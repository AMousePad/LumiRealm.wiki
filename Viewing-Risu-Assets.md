# Viewing Risu Assets

![1777609348942](image/Viewing-Risu-Assets/1777609348942.png)

The Viewer tab lets you inspect and edit what's inside a character or module.

Pick one from the **Source** dropdown. Characters with attached modules show a "+N modules" tag. Hit **Refresh** if your list looks outdated.

## Sections

## Assets

![1777609358230](image/Viewing-Risu-Assets/1777609358230.png)
Images, audio, and video bundled with the card. Each tile shows the asset name (the name CBS macros use to reference it).

* **+ Add asset** picks a file and asks for a name.
* **Rename** changes the macro name.
* **Delete** removes the asset.

## Triggers

![1777609366782](image/Viewing-Risu-Assets/1777609366782.png)
Lists every trigger with its name, binding, and effect count. Expand a trigger to see its Lua. **Edit lua** or **Add lua** opens an editor. Ctrl+Enter saves, Esc cancels.

## Background HTML

![1777609376307](image/Viewing-Risu-Assets/1777609376307.png)
The card's full-page HTML and CSS. **Edit bg-html** opens an editor. **Clear** wipes it.

## Lorebook / Regex (characters)

![1777609392813](image/Viewing-Risu-Assets/1777609392813.png)
A note pointing back to the standard Lumiverse UI for editing these.

## Regex / Lorebook (modules)

![1777609410894](image/Viewing-Risu-Assets/1777609410894.png)
Read-only views of the module's regex rules and lore entries. Disabled rules are dimmed.

## CJS module body (modules)

(TODO)
Read-only. LumiRealm does not run module CJS for safety reasons.
