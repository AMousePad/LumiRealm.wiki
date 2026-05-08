# Quickstart

*For end users · Last reviewed: 2026-05-08*

![1778242815878](image/Home/1778242815878.png)

LumiRealm lives in the Lumiverse sidebar under the LumiRealm tab. It runs RisuAI character cards inside Lumiverse.

To get characters into Lumiverse. The recommended way is the built-in RisuRealm browser (globe icon at the top of the tab).

![1778242935233](https://file+.vscode-resource.vscode-cdn.net/g%3A/mousepad_git/LumiRealm.wiki/image/Home/1778242935233.png)

![1778054214871](image/Home/1778054214871.png)

You can also automatically translate Lorebook entry names which show up in the Viewer tab under then lorebook viewer, as well as Module names for easy reading.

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
