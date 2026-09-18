# Quickstart

*For end users · Last reviewed: 2026-09-18*

![1778242815878](image/Home/1778242815878.png)

LumiRealm lives in the Lumiverse sidebar under the LumiRealm tab. It runs RisuAI character cards inside Lumiverse.

To get characters into Lumiverse, use the built-in **Browse RisuRealm** button (globe icon at the top of the tab), or upload a card in **Import → Characters**.

![1778054214871](image/Home/1778054214871.png)

The **Translate** button shows character and module names, lorebook entry names, and toggle labels in English. It changes what you see in the drawer, not the card's scripts or chat messages. When browser translation isn't available, it uses Google Translate; those labels are sent to that service.

## Installation

1. Open **Extensions** in Lumiverse and add `https://github.com/AMousePad/LumiRealm`.
2. Grant the permissions requested by the extension, then enable it.
3. Open **LumiRealm** in the sidebar.

After an update, restart the extension and refresh your browser. If Lumiverse reports that your version is too old, update it before troubleshooting the card.

## Branches

LumiRealm has two branches. Pick the one that matches the Lumiverse you're running.

- **`main`** is the default for released Lumiverse versions.
- **`staging`** is for development. It can require Lumiverse changes that haven't been released yet. Features move to `main` once those changes are released.

This guide follows the current `staging` build. Some newer controls and fixes may not be in `main` yet. Check the minimum Lumiverse version for your branch: [main](https://github.com/AMousePad/LumiRealm/blob/main/spindle.json) / [staging](https://github.com/AMousePad/LumiRealm/blob/staging/spindle.json). The current staging build requires **Lumiverse 1.2.0 or later**, plus any unreleased host changes it depends on.

To switch branches after installing, go to the extensions tab and use the **Branch** button on the LumiRealm entry.

The LumiRealm drawer has four sections.

## [Import Tab](Import)

![1778051117286](image/Home/1778051117286.png)

Upload character cards (`.charx`, `.png`, `.json`, or `.jpg`/`.jpeg`), modules (`.risum` or `.charx`), standalone lorebooks, and regex scripts. Attach modules to individual characters or choose **Global modules** to apply them to every character. Export cards and modules here too.

## [Viewer Tab](Viewer)

![1778051127558](image/Home/1778051127558.png)

Pick a character or module to inspect its assets, lore, triggers, and background HTML. Character defaults live here too. Modules also show their regex rules.

## [State Tab](State)

![1778051160937](image/Home/1778051160937.png)

Here you can see the behind the scenes of a chat.

- *Variables* shows the live variables for the current chat. Local variables are editable; Lumi-native scopes are read-only. Edit character-wide defaults in **Viewer → Defaults**.
- *Toggles* shows module-defined toggles for the current chat.

Card panels render inside the chat. Most need no setup, but HTML layout and styling can differ from RisuAI. See [known compatibility gaps](Unsupported).

## [Settings](Settings)

![1778051172002](image/Home/1778051172002.png)

Pick the auxiliary model connection and samplers, plus a separate submodel. Logging lives under the Debug subtab and is off by default. Keep it off unless you need a diagnostic bundle.

## Reporting a problem

Include your LumiRealm and Lumiverse versions and branches, browser/device, what you did, and what happened. If possible, compare the same card and action in RisuAI.

For logs, open **Settings → Debug → Logs**, enable logging, reproduce the problem, then click **Download**. Downloading turns logging off. Only enable **Include chat data** if you intend to share that content, and review the file before posting it. Report bugs in [Issues](https://github.com/AMousePad/LumiRealm/issues) or [Discord](Discord).

---

## See also

[Import](Import) · [Viewer](Viewer) · [State](State) · [Settings](Settings) · [Architecture](Architecture)
