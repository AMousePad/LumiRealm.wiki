# State

*For end users · Last reviewed: 2026-09-18*

![1778054106871](image/State/1778054106871.png)

There are two things that are chat-specific: Variables, and Toggles. These make up a chat's state.

## Variables

![1778054261577](image/State/1778054261577.png)

Live view of the current chat's variables. Useful when you want to see what a card is tracking, or fix a bad value.

* **Filter** narrows the list by key or value.
* **Refresh** pulls a fresh snapshot.
* **Copy JSON** copies everything to clipboard.

Variables have two subtabs.

**Local** holds values saved for this chat by the card's macros and scripts. Edit a value, use **×** to delete it, or **+ Add variable** to create one. Deleting a value lets the card's default take effect again, if it has one. An empty value is different from a deleted value.

A row tagged **lua** stores Lua-side state as JSON. Keep that format when editing it: for example, a text value is `"happy"`, including the quotes.

**Lumi** shows Lumiverse's native global and chat scopes, read-only. These are useful for checking interactions with native presets and features.

Character-wide defaults have moved to **[Viewer → Defaults](Viewer#defaults)**. Changing a default does not replace a value already saved in this chat.

Long values truncate. Click to expand.

## Toggles

![1778055394266](image/State/1778055394266.png)

Some modules expose toggles (checkboxes, dropdowns, text fields). They show up here when the module is attached to the active character or enabled globally.

Each tab has a small badge naming the module it came from. Changes save automatically when you check, click off, or press Enter.

Toggle values are saved for the current chat. Changing one here does not change it in every other chat, which differs from RisuAI's application-wide toggles.

---

## See also

[Viewer](Viewer) · [Settings](Settings) · [Architecture](Architecture)
