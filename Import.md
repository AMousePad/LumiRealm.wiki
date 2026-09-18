# Import

*For end users · Last reviewed: 2026-09-18*

There are two ways to get characters in.

## One: RisuRealm Browser

![1778052713487](image/Import/1778052713487.png)

Click the globe icon at the top of the LumiRealm tab. A bot browser opens.

* Search by name or tag.
* Sort pills switch between Recommended, Recent, Trending, Downloads, and Random.
* NSFW toggle shows or hides adult cards.
* Click any card to see its full description, then hit **Import to Lumiverse**.
* **Import by URL/ID** lets you paste a realm.risuai.net link directly.
* **Copy share link** copies the card link to clipboard.

## Two: Manual upload

![1778053944157](image/Import/1778053944157.png)

The Import tab has four subtabs.

**Characters**: Click **Upload card** and pick a `.charx`, `.png`, `.json`, or `.jpg`/`.jpeg` card. A progress bar shows the upload and processing. Once done, the character appears in the list below. Open a row to manage its attached modules. Some cards ask for low-level script access during import; declining cancels that import.

**Modules**: Click **Upload .risum / .charx** to add a module. To use it on one character, open that character's row in **Characters**, choose it in **Attach module**, and hit **Attach**. **Detach** removes the attachment without deleting the module.

To use a module across your characters, select it in **Global modules**. Remove it from that selection to stop applying it globally. Uploading the same module file again creates another module; it does not update the previous copy.

In the module list itself, click a row to expand it and see what's inside. **Delete** removes the module from your library and detaches it from every character that had it attached.

**Lorebooks**: Standalone lorebook (`.json`) imports go here. Drop a Risu world-info JSON to add it as a Lumiverse-native world book that you can attach to any character through Lumiverse's normal world-book UI.

**Regex**: Choose **Global (all chats)** or a character, then click **Upload regex…** and select a Risu regex export (`.json`). The imported rules appear in a folder named after the file. Importing again adds another copy of the rules.

## Exporting cards and modules

Open a character row and click **Export card** to download a `.lumirealm.charx` archive. In the module list, **Export** downloads a `.lumirealm.module.charx` archive.

Attached modules are not included in a card export. Export them separately. Exports use the saved Risu source and supported live edits; check any warnings about missing assets before relying on the archive as a backup.

## Deleting characters

Use Lumiverse's normal character delete. LumiRealm cleans up its own data on its own.

---

## See also

[Home](Home) · [Viewer](Viewer) · [Unsupported](Unsupported)
