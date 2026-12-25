# FAQ

### Which servers does TachyonScript run on?

TachyonScript 2.0.0 targets Paper and Folia for Minecraft 26.3, and Paper 26.4.1, with Java 25.
Servers on 1.21.x can keep using TachyonScript 1.0.0. Scripts that use virtual entities
or packet listeners also need the Spigot build of PacketEvents 2.15.1.

### Can it run my Skript scripts?

No — TachyonScript is its own language. Converting is usually quick; the
[Coming from Skript](Coming-from-Skript) page maps Skript syntax to TachyonScript line by line.
Both plugins can be installed at the same time while you migrate.

### Do I have to restart the server after changing a script?

No. Use `/tys reload <file>` to apply that file and necessary importers from their active
sources, or `/tys reload` for all directory changes. Failed targeted groups roll back together.
General configuration edits and plugin JAR updates need a restart; slow-warning settings
and security settings have dedicated live commands in [Configuration](Configuration).

### How do I disable a script without deleting it?

Use `/tys disable shop.tys` to stop it and its importers immediately, or `/tys disable all`
for a global stop. It skips unload hooks and persists across reloads/restarts. After repair,
use `/tys enable shop.tys` and enable stopped importers separately, or `enable all`.
Renaming a file/folder to start with `-` still excludes it on a normal reload, which runs
the normal unload path. See [Admin commands](Admin-Commands#tys-disable-and-tys-enable).

### Why did a script compile but fail security activation?

Compilation checks types and syntax; security review checks the compiled graph before it
can run. Inspect the incident with `/tys security inspect <incident>`, repair and review its
source/dependency context, then explicitly approve and restore it when appropriate.
`/tys enable` alone does not clear quarantine. See [Security](Security).

### TachyonScript says "failed to start (... Security audit integrity check failed; activation blocked)"

0.5.1 and 0.6.0 could damage `plugins/TachyonScript/security/` when the server stopped while
a background AI review was being saved (most often after switching the AI reviewer off and
on, each time with a restart). They then refused to start until the folder was repaired by
hand: every `/tys` command answered with this message, or with
`Invalid incomplete security report`.

Install 0.7.0 or later and start the server; do not delete the folder. The first start keeps
the damaged journal as `security/audit-damaged-<time>.jsonl`, rebuilds the journal from the
per-incident reports and logs one line starting with `Security journal damaged:` (or
`Set aside ... security report(s)`). Quarantined scripts stay quarantined; check them with
`/tys security incidents`. See [Security](Security#audit-and-recovery).

### TachyonScript says "failed to start" with "Invalid security configuration"

A value in the `security:` section of `config.yml` is not accepted. The message names the
setting and what it accepts, for example `security.ai.endpoint must be an https:// URL`;
the value itself is never printed, because it may be a key. Fix that line and restart the
server: until then every `/tys` command repeats the message. Builds before the 0.7.0 fix
printed only `check provider, HTTPS endpoints, ...`; the most common cause was
`security.provider` set to the name of the AI service or model (such as `gpt-oss`). Keep
`provider: qwen`: the service is chosen by `security.ai.endpoint` and the model by
`security.ai.model`.

### Can the AI reviewer use Groq, OpenRouter or another service?

Yes, any service with OpenAI-style chat completions: set `security.ai.endpoint`,
`security.ai.model` and `security.ai.api-key`. Free plans have small limits; the
[values for Groq's free plan](Security#providers-with-small-limits) were measured on a real
server's scripts. The AI is optional: the built-in checks block dangerous code without it.

### Why do generic inventory handlers not run in my menu?

The whole `Menu(...)` view belongs to its menu callbacks. Generic click/drag events are
excluded from top slots, bottom inventory and outside clicks, even with `allowTaking = true`.
Use `MenuClick` for buttons. This restriction does not apply to ordinary inventories or
other plugins' GUIs. See [Menus](Menus#the-click).

### How do I turn slow script warnings on or off?

They are off by default. `/tys performance 50` enables tick-thread warnings at 50 ms;
`/tys performance off` disables them. Both save the setting. `/tys profile` can measure
execution independently, including async work.

### Where are my saved variables?

In `plugins/TachyonScript/data.db` (SQLite) by default, or in your MySQL database if
`storage.type: mysql`. See [Saving data](Saving-Data). They survive reloads and restarts;
renaming a variable or the script's module starts a new, empty variable.

### Why does `player.send(text)` say "This text is only known while the script runs"?

Text that comes from a variable could contain MiniMessage tags typed by a player (a chat
message, a sign, a player name). TachyonScript never formats such text by accident. Write
`player.send("{text}")` to show it as plain text, or `player.send(text.mini(text))` if it is your
own trusted MiniMessage. See [Messages and text](Messages-and-Text).

### Why doesn't my code wait after `after 5 seconds`?

`after` schedules its block and continues immediately; it does not pause. Put everything that
should happen later **inside** the block.

### Why can't I use my variable inside `after` or a lambda?

A scheduled block copies the local variables it uses when it is created. If the variable changes
later, the block would silently see an old value, so the compiler refuses (`TYS0236`). Copy the
value into a `let` first, or use a script variable (declared at the top of the file). See
[Functions and lambdas](Functions-and-Lambdas#what-a-lambda-can-see).

### How do I save a player?

Save the `uuid` or the `OfflinePlayer`, not the `Player`: players leave and come back as new
objects. Per-player values are easiest with `playerdata var`.

### How do I make a cooldown that survives restarts?

`@cooldown` is kept in memory. For long cooldowns, save the time of the last use:

```tys
playerdata var lastKit: Instant? = null

@playerOnly
command kit {
    let last = player.lastKit
    if last != null && time.since(last) < 1 day {
        player.send("<red>Come back in {format.duration(1 day - time.since(last))}.")
        return
    }
    player.lastKit = time.now
    player.give(Material.IRON_SWORD, 1)
    player.give(Material.BREAD, 16)
}
```

### How do I run something for every player every second?

```tys
every 1 second {
    for p in server.players {
        p.actionBar("<gray>Level {p.level}")
    }
}
```

### My command says "Another plugin already uses /x"

Another plugin registered the same command name first. The script command is still available as
`/tachyonscript:x`; rename one of them, or use `@aliases` to give yours a free name.

### My placeholder does not show up

* PlaceholderAPI must be installed when the server starts (TachyonScript registers its `tys`
  expansion then).
* Use `%tys_<name>%` with the name of the `placeholder` declaration.
* `/tys status` lists the placeholders and whether PlaceholderAPI is connected.

### Can scripts use Java classes directly, like skript-reflect?

No, on purpose: every name a script uses is known and type-checked, and scripts cannot reach into
the server in ways that break it. To give scripts access to your plugin, write an
[addon](Writing-Addons) — a few lines of Java per function, checked like the standard library.

### Is it faster than Skript?

TachyonScript compiles scripts and resolves names, types, constants and message formats when they
load, so that work is not repeated on each execution. Historical benchmarks measured a small
handler at about 44 ns and a message with values at about 0.26 µs; they are not a published
head-to-head comparison with Skript. The optional bytecode backend runs script loops about
11 times faster than the interpreter. The setup and numbers are on
[Performance and Folia](Performance-and-Folia).

### Does it work on Folia?

The plugin has Folia integration, with region ownership rules and restrictions on sidebars,
world creation and cross-region entity creation. The checks of 2.0.0 on real
Folia and Paper 26.3 servers passed with both execution backends. They cover region ownership,
teleport, reload, SQLite shutdown and PacketEvents 2.15.1, but not client menus or load.
See [Performance and Folia](Performance-and-Folia#folia).

### Security warns about (or blocked) a script that does nothing dangerous

Update to 0.8.0: earlier versions treated every value they could not prove constant as text
a player typed, so commands a player runs as themselves, player names in `lp` commands, menu
commands from JSON files or one `after` per loop element were reported. Run
`tys security plugins/TachyonScript/scripts` on your computer to see each finding with its
rule and line. A rule you never want to hear about again goes into `security.ignored-rules`
(see [Security](Security#false-positives-and-ignored-rules)).

### Is there syntax highlighting or autocompletion for editors?

Yes, since 0.8.0: install the VS Code extension (`tachyonscript-<version>.vsix`, *Extensions →
… → Install from VSIX*) and point `tachyonscript.server.path` at `bin/tys.bat` (Windows) or
`bin/tys` of the `tys` download. You get highlighting, snippets, errors and security findings
as you type, completion, hover documentation, an outline and *Format Document*. Other editors
can start `tys lsp` as a language server (see
[Admin commands](Admin-Commands#checking-scripts-without-a-server)).

### Can players' messages be translated?

The messages of script commands are in `config.yml` (`commands.messages`). Scripts can check
`player.locale` (`en_us`, `vi_vn`, ...) to answer in the player's language, and
`text.translatable(key)` shows Minecraft's own texts in every language.

### Does TachyonScript send anything about my server?

Yes, usage numbers to [bStats](https://bstats.org/plugin/bukkit/TachyonScript/36263): the plugin,
server, Minecraft and Java versions, the operating system, the number of CPU cores, online mode, how
many players are online and a random server id. bStats adds the country. Scripts, player names and
settings are not sent. To turn it off, set `enabled: false` in `plugins/bStats/config.yml` and
restart. The same switch covers Paper's own report and every other plugin that uses bStats.

The AI review and the Discord alerts also send data, and both are off until you configure them. See
[Security](Security).

### How do I update TachyonScript?

Replace the jar in `plugins/` and restart. Scripts written for the same language level (shown by
`/tys version`) keep working; the [release notes](Release-Notes)
list what changed. Keep the `plugins/TachyonScript/` folder, including `security/`: 0.7.0
repairs a security folder damaged by 0.5.1 or 0.6.0 on its first start. Do not upload a copy
of that folder over a running server.

### How do I report a bug?

Open an issue on [GitHub](https://github.com/auroravnliems/TachyonScript/issues) with the output of
`/tys version`, the smallest script that shows the problem, and the console output. For internal
compiler errors, attach the file from `plugins/TachyonScript/logs/`.
