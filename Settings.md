# Settings

*For end users · Last reviewed: 2026-05-06*

![1778050800262](image/Settings/1778050800262.png)

Three subtabs: Auxiliary, Sub, and Debug.

## Auxiliary model

![1778050952966](image/Settings/1778050952966.png)

Some cards use a second model for status panel updates, summaries, and similar background tasks.

* **Connection** picks which Lumiverse connection to use.
* **Model override** lets you force a specific model name. Leave empty to use the connection's default.
* **Save** commits your choice. **Reset** reverts. **Refresh** re-pulls the connection list.

Sampler sliders below let you override temperature, max tokens, top-p, top-k, etc. Drag or type to set; double-click the track or empty the input to clear (null = inherit from the connection's preset).

## Submodel

![1778050968418](image/Settings/1778050968418.png)

Same shape as Aux. Some cards use this tier for lighter tasks. If empty, falls back to the Aux model.

## Debug

![1778050999554](image/Settings/1778050999554.png)

Three subsections.

**Debug capture** has two checkboxes for capturing aux + submodel LLM requests and responses. Useful when a card's background logic isn't doing what you expect. The captured events show up in a floating panel with a channel badge so you can tell aux vs submodel calls apart.

**Parity toggles**

* **Legacy media findings:** Strict matching for asset macros. Leave off unless a card specifically misbehaves with fuzzy matching.

**Logging**

Off by default. Keep it that way unless you're filing a bug report.

* **Enable logging** starts capturing diagnostics.
* **Include chat data** keeps your message text and DOM in the bundle. Off means redacted. Only available while logging is on.
* **Verbosity** decides the... verbosity... of your logs. Turn to "trace" for a bug report.
* **Download** saves the bundle as JSON and turns logging back off.
* **Clear** drops the buffer.

Logging can hurt performance. Don't leave it on.

---

## See also

[State](State) · [Unsupported](Unsupported) · [Architecture](Architecture)
