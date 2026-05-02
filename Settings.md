# Settings

![1777609164661](image/Settings/1777609164661.png)

## Aux model

![1777609175937](image/Settings/1777609175937.png)

Some cards use a second model for status panel updates, summaries, and similar background tasks.

* **Connection** picks which Lumiverse connection to use.
* **Model override** lets you force a specific model name. Leave empty to use the connection's default.
* **Save** commits your choice. **Reset** reverts. **Refresh** re-pulls the connection list.

**Debug capture** has two checkboxes for capturing aux LLM requests and responses. Useful when a card's background logic isn't doing what you expect.

## Submodel

![1777609183259](image/Settings/1777609183259.png)

Same shape as Aux. Some cards use a third tier for lighter tasks. If empty, falls back to the Aux model.

## Parity toggles

![1777609201490](image/Settings/1777609201490.png)

* **Legacy media findings:** Strict matching for asset macros. Leave off unless a card specifically misbehaves with fuzzy matching.

## Logging

![1777609214204](image/Settings/1777609214204.png)

Off by default. Keep it that way unless you're filing a bug report.

* **Enable logging** starts capturing diagnostics.
* **Include chat data** keeps your message text and DOM in the bundle. Off means redacted. Only available while logging is on.
* **Download** saves the bundle as JSON and turns logging back off.
* **Clear** drops the buffer.

Logging can hurt performance. Don't leave it on.
