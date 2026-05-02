# Variables and Toggles

![1777609335856](image/Variables-and-Toggles/1777609335856.png)

Both live under the **State** tab. They show data for the chat you currently have open.

## Variables

![1777609296921](image/Variables-and-Toggles/1777609296921.png)

Live view of the current chat's variables. Useful when you want to see what a card is tracking, or fix a bad value.

* **Filter** narrows the list by key or value.
* **Refresh** pulls a fresh snapshot.
* **Copy JSON** copies everything to clipboard.

Variables are split into four groups.

**Local (chat-scoped)** is editable. Use **Edit** to change a value, **×** to delete a row, or **+ Add variable** for a new one. A row tagged "override" is one you've changed away from the character's default. A row tagged "lua" stores Lua-side state.

**Defaults**, **Global**, and **Chat** are read-only.

Long values truncate. Click to expand.

## Toggles

![1777609307917](image/Variables-and-Toggles/1777609307917.png)

Not sure if this works bc I can't find a good card to test it on. Please let me know @ `amousepad` on Discord.

Some modules expose toggles (checkboxes, dropdowns, text fields). They show up here when a module that defines them is attached to the active character.

Each toggle has a small badge naming the module it came from. Changes save automatically when you check, blur, or press Enter.
