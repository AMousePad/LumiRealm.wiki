# State

*For end users · Last reviewed: 2026-05-06*

![1778054106871](image/State/1778054106871.png)

There are two things that are chat-specific: Variables, and Toggles. These make up a chat's state.

## Variables

![1778054261577](image/State/1778054261577.png)

Live view of the current chat's variables. Useful when you want to see what a card is tracking, or fix a bad value.

* **Filter** narrows the list by key or value.
* **Refresh** pulls a fresh snapshot.
* **Copy JSON** copies everything to clipboard.

Variables nest into three sub-subtabs.

**Default** is the character's seed values. Edits here override the card's baked-in defaults and propagate to every chat with that character. Use **Edit** to change a value, **×** to delete a row, or **+ Add variable** for a new one. Reset returns to the card-side default.

**Local** is the chat-scoped store that Risu's `setvar` / `setChatVar` and Lua `setState` write to. Editable, same row controls as Default. A row tagged "lua" stores Lua-side state.

**Lumi** is Lumiverse's native global + chat scopes, read-only. Risu cards don't write here; surfaced for Lumi-native interop and diagnostics.

Long values truncate. Click to expand.

## Toggles

![1778055394266](image/State/1778055394266.png)

Some modules expose toggles (checkboxes, dropdowns, text fields). They show up here when a module that defines them is attached to the active character.

Each tab has a small badge naming the module it came from. Changes save automatically when you check, click off, or press Enter.

---

## See also

[Viewer](Viewer) · [Settings](Settings) · [Architecture](Architecture)
