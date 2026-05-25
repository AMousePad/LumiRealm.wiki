# Quickstart

*For end users · Last reviewed: 2026-05-08*

![1778242815878](image/Home/1778242815878.png)

LumiRealm lives in the Lumiverse sidebar under the LumiRealm tab. It runs RisuAI character cards inside Lumiverse.

To get characters into Lumiverse. The recommended way is the built-in RisuRealm browser (globe icon at the top of the tab).

![1778054214871](image/Home/1778054214871.png)

You can also automatically translate Lorebook entry names which show up in the Viewer tab under then lorebook viewer, as well as Module names, toggles, and character card names for easy reading.

## Branches

LumiRealm has two branches. Pick the one that matches the Lumiverse you're running.

- **`main`** is the default. Tracks the latest released Lumiverse. Use this unless you're running Lumiverse from source on `staging`.
- **`staging`** tracks unreleased Lumiverse APIs. Requires you to run Lumiverse `staging` from source. Bleeding-edge features land here first. They migrate to `main` once the Lumiverse changes they depend on ship in a release.

To switch branches after installing, go to the extensions tab and use the **Branch** button on the LumiRealm entry.

Below that, there are four sections.

## [Import Tab](Import)

![1778051117286](image/Home/1778051117286.png)

You can also upload `.charx`, `.png`, or `.json` character cards manually. Modules (`.risum`) upload here too. You may attach it to any character that needs them. Standalone lorebooks (`.json`) can be uploaded here too.

## [Viewer Tab](Viewer)

![1778051127558](image/Home/1778051127558.png)

Pick a character or module to inspect. See, upload, and edit assets (images, audio, video), trigger Lua, and background HTML. Modules also show their regex rules and lorebook.

## [State Tab](State)

![1778051160937](image/Home/1778051160937.png)

Here you can see the behind the scenes of a chat.

- *Variables* shows the live variables for the current chat. Default and Local scopes are editable; Lumi-native global/chat scopes are read-only.
- *Toggles* shows module-defined toggles for the current chat.

Floating panels (status sheets, HUDs, sidebars) lift to a chat-wide overlay automatically. There's nothing to configure.

## [Settings](Settings)

![1778051172002](image/Home/1778051172002.png)

Pick the auxiliary model connection and samplers, plus a separate submodel. Logging lives under the Debug subtab and is off by default. Keep it off unless you need a diagnostic bundle.

---

## See also

[Import](Import) · [Viewer](Viewer) · [State](State) · [Settings](Settings) · [Architecture](Architecture)
