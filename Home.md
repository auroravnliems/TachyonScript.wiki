# TachyonScript

This wiki documents **2.0.0**, language level 2 and IR format 2, built for
Paper and Folia 26.3 and Paper 26.4.1 with Java 25. See the [release notes](Release-Notes) for this update.

**TachyonScript** is a scripting language for Paper and Folia Minecraft servers.
Scripts are small text files you drop into `plugins/TachyonScript/scripts/`. They are
compiled when they load: every name, type and argument is checked, so mistakes are
reported with the line, the column and a suggestion *before* anything runs — and a
script with a mistake never replaces one that works.

```tys
playerdata var coins: int = 100

event player.join {
    player.send("<green>Welcome back, {player.name}! You have {player.coins} coins.")
}

@playerOnly
@cooldown(1 day)
command daily {
    player.coins += 50
    player.playSound(Sound.ENTITY_PLAYER_LEVELUP)
    player.send("<gold>+50 coins! You now have {player.coins}.")
}
```

## Why TachyonScript

* **Everything built in.** Events, commands with typed arguments, timers, variables
  saved per server or per player, SQL databases, menus, items, inventories, boss bars,
  sidebars, holograms, particles, sounds, web requests, JSON, Vault and PlaceholderAPI —
  more than 1,700 functions and properties and 266 events, without addons.
* **Checked before it runs.** Typos, wrong types and missing arguments are compile
  errors with suggestions, not surprises at 3 a.m.
* **Compiled once.** Scripts run as compact register code in TachyonScript's own engine,
  or, with the optional bytecode backend, as JVM code that HotSpot compiles; a message
  with values is sent without parsing MiniMessage again.
* **Safe.** Values in messages are plain text (no formatting injection), SQL can only be
  written in the script (no SQL injection), and runaway loops are stopped.
* **Controlled updates.** `/tys reload <file>` applies only that file and the necessary
  importers. `/tys disable` stops scripts immediately and remembers the stop across restarts.
* **Review before activation.** Deterministic [security checks](Security) run before scripts
  activate. Optional AI review and Discord alerts are off by default. A damaged security
  folder is repaired at startup, and quarantines stay in force.
* **Paper and Folia integration.** See the threading rules and limits in
  [Performance and Folia](Performance-and-Folia); this update was tested live on Paper and
  Folia with both execution backends.

## New in this update

* The security scan finds dangerous scripts it used to let through, such as `player.setOp(true)` in a
  command for everyone, and no longer blocks large scripts or typed text that was checked. Read
  [before you update](Release-Notes#before-you-update).
* Addon projects get the library from a Maven repository instead of the plugin jar
  ([Writing addons](Writing-Addons)).

Compared with 1.1.0, this version also has regions, mob types, Minecraft 26.4 and more than twice
as many events. All changes are in the [release notes](Release-Notes).

## Start here

1. [Installation](Installation)
2. [Your first script](Your-First-Script)
3. [Language basics](Language-Basics)
4. [Recipes](Recipes) — complete scripts to copy

Coming from Skript? Read [Coming from Skript](Coming-from-Skript). Looking for a function?
Search the [API reference](API-Reference).

## All pages

| The language | The server | Running it |
|--------------|------------|------------|
| [Language basics](Language-Basics) | [Players](Players) | [Installation](Installation) |
| [Control flow](Control-Flow) | [Entities](Entities) | [Configuration](Configuration) |
| [Functions and lambdas](Functions-and-Lambdas) | [Items and inventories](Items-and-Inventories) | [Admin commands](Admin-Commands) |
| [Lists, maps and records](Lists-Maps-and-Records) | [Menus](Menus) | [Performance and Folia](Performance-and-Folia) |
| [Events](Events) | [Worlds, blocks and effects](Worlds-Blocks-and-Effects) | [Error handling](Error-Handling) |
| [Commands](Commands) | [Messages and text](Messages-and-Text) | [Writing addons](Writing-Addons) |
| [Timers and tasks](Timers-and-Tasks) | [Titles, boss bars and sidebars](Titles-Boss-Bars-and-Sidebars) | [API reference](API-Reference) |
| [Saving data](Saving-Data) | [Custom data tags](Custom-Data-Tags) | [FAQ](FAQ) |
| [Databases](Databases) | [Vault and PlaceholderAPI](Vault-and-PlaceholderAPI) | [Security](Security) |
| [Modules](Modules) | [Files, web and JSON](Files-Web-and-JSON) | [Release notes](Release-Notes) |
