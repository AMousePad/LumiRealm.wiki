# Viewing Risu Assets

*For end users · Last reviewed: 2026-09-18*

![1778370772283](image/Viewer/1778370772283.png)

The Viewer tab lets you inspect and edit what's inside a character or module.

Pick one from the **Source** dropdown. Characters with attached modules show a "+N modules" tag. Hit **Refresh** if your list looks outdated. Hit **Current** to jump to the currently selected character.

## Notes

![1778370574425](image/Viewer/1778370574425.png)
See the creator notes of the card. Useful information is usually here. Same as what is in the RisuRealm browser's character description.

### Assets

![1778370799269](image/Viewer/1778370799269.png)

Images, audio, and video bundled with the card. Each tile shows the asset name (the name CBS macros use to reference it). Large asset lists are virtualized: scroll to see more, and use the search box to narrow down.

* **+ Add asset** allows you to add files in bulk.
* **Open** shows the full image or plays the audio/video in a new tab.
* **Rename** changes the name used to find the asset. Update any scripts that refer to the old name.
* **Select** lets you choose several assets to delete. With a search active, you can also delete all matching assets.

### Lore

![1778374228036](image/Viewer/1778374228036.png)

Expand an entry to see its content and settings. The status dots mean **Constant**, **Enabled**, or **Disabled**; the legend shows the colors. An enabled entry still needs to meet its activation conditions.

Folders fold and unfold, with their entries nested inside. Entries you've added through Lumiverse appear in a separate **User Additions** group.

For live world-book entries, use **Enable entry** / **Disable entry**, or **Open in Lumiverse** to edit the entry in Lumiverse's World Book Editor. Module source entries without a live world-book link are read-only here.

### Defaults

Characters have a **Defaults** tab. Edit one `name=value` per line, then click **Save**. **Revert** discards unsaved edits; **Reset to card defaults** removes your saved override.

These are the character's fallback values, shared by its chats. They do not overwrite a value already saved in a chat. To change that value, use [State → Variables → Local](State#variables).

### Regex

Modules have a **Regex** tab showing each rule's find pattern, replacement, and flags. This is an inspection view, not a regex editor.

### Triggers

![1778374263225](image/Viewer/1778374263225.png)

Can be called the "code" of a card. Lists every trigger with its name, binding, and effect count. **Edit lua** or **Add lua** opens an editor. Ctrl+Enter saves, Esc cancels.

### HTML

![1778374273051](image/Viewer/1778374273051.png)

The card or module's background HTML and CSS. Edit the text and click **Save**, or **Revert** to discard unsaved edits. For a character, **Reset to card defaults** restores the imported version; saving an empty value also requests a reset. For a module, saving an empty value clears its background HTML.

---

## See also

[Import](Import) · [State](State) · [Settings](Settings)
