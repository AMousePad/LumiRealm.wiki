# Broken HTML and Persistent UIs

![1777609051878](image/Broken-HTML-and-Persistent-UIs/1777609051878.png)

If a panel is broken on a card, this is where you fix it.

Some cards render floating panels (status sheets, HUDs, sidebars). Lumiverse's chat layout can trap them in the wrong place. The **Persistent UIs** sub-tab fixes that.

Open the State tab, click **Persistent UIs**, and pick a character from the **Card** dropdown.

You see up to three groups.

* **High confidence** — Auto-promoted to a floating overlay. Usually correct.
* **Mid confidence** — A judgment call. Open by default so you can decide.
* **Low confidence** — Renders inline inside the message bubble.

Each candidate shows where it came from (a regex rule, a greeting, etc.) and the CSS selectors that matched.

The **decision dropdown** on each row is the fix.

* **Auto** uses LumiRealm's guess.
* **Persistent UI (overlay)** lifts the panel out of the message and pins it to the screen. Use this when a panel is supposed to float but ended up stuck in a bubble.
* **Inline (in bubble)** keeps the panel inside the message. Use this when LumiRealm wrongly lifted something that should stay put.

![1777609098843](image/Broken-HTML-and-Persistent-UIs/1777609098843.png)

Click **Preview** to render the candidate in a sandbox so you can see what it looks like before deciding. **Raw template** shows the source HTML. This feature is not properly implemented and will be improved in the future.
