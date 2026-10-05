# Release notes

## 0.5.1-SNAPSHOT — 2026-10-05

This wiki is synchronized from its earlier 0.2 documentation to the delivered
**0.5.1-SNAPSHOT** plugin and CLI. TachyonScript retains its own compiler, IR and interpreter.
Language level and IR format remain at 2; the build uses Java 21, Paper 1.21.11 and Gradle 9.7.1.
Future delivered updates increment the runtime version and update the matching documentation.

### Menus

Generic inventory click/drag handlers no longer receive events anywhere in a `Menu(...)`
view, including bottom slots and outside clicks. This holds at every priority and with
`allowTaking = true`. Slot callbacks still run once, and `MenuClick.cancelled` starts as
`!allowTaking` and remains writable. Ordinary inventories and other plugins' GUIs retain
their generic cancellation API. See [Menus](Menus) and [Events](Events).

### Operating scripts

* A targeted reload reads only its selected file and uses active sources for importers.
  Unrelated disk changes stay unapplied; a failed selected group rolls back together.
* Persistent `/tys disable` / `/tys enable` support emergency stops and dependent scripts.
  Emergency stops skip unload hooks and revoke old callbacks and owned resources.
* Slow execution warnings are off by default; the opt-in threshold defaults to 50 ms,
  applies on tick threads, and is throttled per function. The profiler remains available.
* Server logs use compact diagnostics with source lines, carets and line/column locations.
* [Security](Security) documents the existing activation checks, quarantine, review,
  approvals, audit and optional integrations alongside these operator controls.

### Library additions

* [Player statistics](Players#statistics) with typed material/entity overloads.
* [Temporary metadata](Custom-Data-Tags#temporary-metadata) on Entity, Block and World,
  owned by the latest writing script revision and cleaned up with that revision.
* [Typed BlockData and sign sides](Worlds-Blocks-and-Effects#typed-block-states-and-signs).
* [Display transforms, Quaternion and Brightness](Titles-Boss-Bars-and-Sidebars#typed-display-transforms).
* [Copied bounding-box operations](Entities#bounding-boxes).

The generated [API reference](API-Reference) has 111 events, 239 global entries and
780 members in 187 type sections. Type members listed there exclude inherited members.

### Verification and limits

The delivered plugin passed the Gradle build/check and 36 live GUI cases on an isolated
Paper 1.21.11 server. This update did not run live Folia tests. Menu callbacks that explicitly
allow taking, and external plugins' Java listeners, retain their existing authority.

The Skript source audit recorded decisions for 29 of 941 classes; 912 remain unreviewed.
This is selective API expansion, not full parity. Loot/AnvilView APIs and offline statistics
remain gaps. See [Coming from Skript](Coming-from-Skript#migration-scope).

To verify a separate wiki checkout against the matching source tree, run from the plugin repo:

```sh
./gradlew :tachyon-cli:test -Ptachyon.wiki=../wiki
```

This compiles the `tys` and `tys-body` examples and checks that `API-Reference.md` exactly
matches `tys docs --wiki`. Regenerate that page with the matching CLI whenever the registry
changes; handwritten pages keep their own examples and explanations.
