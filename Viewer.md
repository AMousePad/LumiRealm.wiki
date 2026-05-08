# Viewing Risu Assets

*For end users · Last reviewed: 2026-05-08*

![1778216745302](image/Viewer/1778216745302.png)

The Viewer tab lets you inspect and edit what's inside a character or module.

Pick one from the **Source** dropdown. Characters with attached modules show a "+N modules" tag. Hit **Refresh** if your list looks outdated.

## Subtabs

The available subtabs depend on the source. Characters get Assets / Lorebook / Triggers / HTML.

## Assets

![1778216813238](image/Viewer/1778216813238.png)

Images, audio, and video bundled with the card. Each tile shows the asset name (the name CBS macros use to reference it). Large asset lists are virtualized: scroll to see more, and use the search box to narrow down.

* **+ Add asset** allows you to add files in bulk.

## Lore

![1778216690714](image/Viewer/1778216690714.png)

A read-only view of the character/module's lorebooks in RisuAI's authoring order. One line per entry: a status dot (filled = always-active, hollow = key-based) and the entry name. Click any row to expand a small read-only form with activation keys, position, insert order, and the prompt body. Folders fold and unfold, with their entries nested inside. Entries you've added through Lumiverse's UI surface in a separate "User Additions" group at the bottom of each lorebook.

Cards imported before LumiRealm 0.3.0 won't have enough source data to drive the Risu-style ordering — that subtab will ask you to re-import the card.

## Triggers

![1778216847661](image/Viewer/1778216847661.png)

Can be called the "code" of a card. Lists every trigger with its name, binding, and effect count. **Edit lua** or **Add lua** opens an editor. Ctrl+Enter saves, Esc cancels.

## HTML

![1778216906637](image/Viewer/1778216906637.png)

The card's full-page HTML and CSS. **Edit bg-html** opens an editor. **Clear** wipes it.

---

## See also

[Import](Import) · [State](State) · [Settings](Settings)
