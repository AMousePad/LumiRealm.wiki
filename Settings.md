# Settings

*For end users · Last reviewed: 2026-09-18*

![1778050800262](image/Settings/1778050800262.png)

Four subtabs: Auxiliary, Sub, Debug, and Cleanup.

## Auxiliary model

![1778050952966](image/Settings/1778050952966.png)

Some cards use a second model for status panel updates, summaries, and similar background tasks.

These settings apply to the card's auxiliary calls. They do not change the main model used for your chat.

* **Connection** picks which Lumiverse connection to use.
* **Model override** lets you force a specific model name. Leave empty to use the connection's default.
* **Save** commits your choice. **Reset** reverts. **Refresh** re-pulls the connection list.

Sampler sliders below let you override temperature, max tokens, top-p, top-k, etc. Drag or type to set; double-click the track or empty the input to clear (null = inherit from the connection's preset).

**Prefill compatibility** is for models that don't accept a partially written assistant response. It turns that prefill into a user instruction asking the model to begin with the supplied text.

## Submodel

![1778050968418](image/Settings/1778050968418.png)

Same shape as Aux. Some cards use this tier for lighter tasks. Empty fields inherit from Aux, so you can override just the connection, model, or samplers you need. It has its own **Prefill compatibility** setting.

## Debug

![1778050999554](image/Settings/1778050999554.png)

Capture settings, compatibility options, import settings, and logs.

**Debug capture** has two checkboxes for capturing aux + submodel LLM requests and responses. Useful when a card's background logic isn't doing what you expect. The captured events show up in a floating panel with a channel badge so you can tell aux vs submodel calls apart.

**Parity toggles**

* **Legacy media findings:** Strict matching for asset macros. Leave off unless a card specifically misbehaves with fuzzy matching.

**Import**

* **Skip asset thumbnails:** On by default. Skips generating thumbnails for future card/module imports to save processing time and disk space. Full-size assets still upload; views that need a thumbnail can fall back to the original image.

**Logging**

Off by default. Keep it that way unless you're filing a bug report.

* **Enable logging** starts capturing diagnostics.
* **Include chat data** includes chat content in the diagnostics. Leave it off unless that content is needed for the report, and review the downloaded file before sharing it.
* **Verbosity** controls how much detail is captured. **Trace** is useful for a short bug reproduction.
* **Download** saves the bundle as JSON and turns logging back off.
* **Clear** drops the buffer.

Logging can hurt performance. Don't leave it on.

## Cleanup

![1778143890218](image/Settings/1778143890218.png)

LumiRealm will clean up assets correctly if it's enabled when you delete characters, but if you turned it off before deleting a Risu character, you could end up with orphaned assets.

This tab finds and deletes image assets left over from cards you've imported and removed. Click **Scan for orphans**. The scan checks every image LumiRealm uploaded against your live cards and modules. Anything not referenced is an orphan. Tick what you want gone, click **Delete selected**, confirm. Deletes are permanent.

![1778370003188](image/Settings/1778370003188.png)

### Repair extension card states

Use this for broken imports, failed migrations, or leftover extension records.

1. Click **Scan for problems**.
2. Review the results and select the repairs you need: stale character regex rows, stale module regex rows, or image records whose owner is gone.
3. If imported data needs rebuilding, enable **Force re-translate** and choose the cards and modules to repair.
4. Click **Apply repair** and review the confirmation.

Force re-translate rebuilds the selected cards from their saved import source and refreshes selected module attachments. Missing modules can have their dangling attachments removed. Older cards without saved source cannot be rebuilt this way; re-import them instead.

This is not a blanket reset of every card or every edit. It can replace generated rules and other imported data for your selection, so export important edits before rebuilding. Deleting stale rows is permanent.

## Permission warnings

If LumiRealm reports missing permissions, open its entry in Lumiverse's **Extensions** panel and grant the listed permissions. Restart the extension and refresh the browser after updating it.

A **LumiAgent bridge offline** banner concerns the connection between those two extensions. Check which extension the warning names and its requested grants. If the listed permission isn't available, include the exact warning and both extension versions in your report; don't grant unrelated permissions to guess around it.

---

## See also

[State](State) · [Unsupported](Unsupported) · [Architecture](Architecture)
