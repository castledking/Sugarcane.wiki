# Canvas compatibility

This page describes the `canvas/26.4.1` branch as of 25 December 2026. The newest fixes are in the source, and no download has been published for them yet.

Canvas splits the server into regions that tick on different threads. A player, entity, block or chunk may only be touched by the region that owns it. Most Bukkit plugins were written for one main thread. Sugarcane works out who owns each piece of work and runs it there. When it cannot tell, it refuses the work and says so in the console.

## What is routed for you

| Work started from | Runs on |
| --- | --- |
| A player's command, event or menu click | That player's owner. It follows the player through teleports and stops when they leave. |
| An event about an entity | That entity's owner |
| A command block, or an event about a block or chunk | The region that owns that location |
| The console, RCON, plugin startup or a global event | The global region |
| An asynchronous Bukkit task | A background thread |
| The result of a background task that a player, entity, block or chunk started | The owner that started it. It is dropped if the player has left. |
| A command that a plugin runs for the console or another player | The thread that owns that sender, about one tick later |

Tasks a plugin starts with the Bukkit scheduler inherit the owner of the code that started them. This includes delayed and repeating tasks, nested commands, and commands that a command framework adds straight to the command map.

Callbacks on a `CompletableFuture` keep the owner they were registered from.

The global region does not own players, entities, inventories or chunks. Sugarcane therefore never sends unknown work there as a fallback.

## What is refused

| Work | Why |
| --- | --- |
| A main-thread task from background work that started at startup, from the console or from a global timer | Nothing says which player or region the result is about |
| A main-thread task from an asynchronous event (except an immediate reply to a chat message), a repeating background timer or a plugin's own thread | The same |
| `callSyncMethod` | It waits for another thread, which can lock up a region |
| Touching a player, entity or block in another region | Another thread is using it |

A plugin that uses one long-lived background worker for everyone can still fail. Each result goes to whoever started the worker, and the server refuses access to anyone else from there.

A few exact plugin builds have been reviewed and get extra support for one of these cases. Sugarcane recognizes them by the contents of the jar and turns the support on by itself. An edited or different version does not get it.

## Reading a refusal

Console messages from Sugarcane start with `[SugarcaneLegacy]`. Touching something in another region is caught by Canvas itself, which prints its own thread check error. A Sugarcane refusal looks like this:

```
[SugarcaneLegacy] ExamplePlugin <operation> owner=<owner> thread=<thread> denied (<reason>). Use an explicit Folia scheduler for the target.
```

- `owner` is who the server thinks the work belongs to. `unknown` means it could not tell.
- The text in brackets is the reason.

What to do:

1. Look for a version of the plugin that supports Folia or Canvas.
2. Check [Player-tested plugins](Player-tested-plugins). Some plugins need a setting or an exact build.
3. Plugin authors: use the player's or entity's scheduler for work on that player or entity, and the region scheduler for work on a location. Use the global scheduler only for work that touches neither.
4. [Open an issue](https://github.com/castledking/Sugarcane/issues) with the plugin version and the full error, including the stack trace.

A refused operation did not happen. The rest of that command or task may not have run either, so check rewards and payments before you use the plugin on a live server.

## A list of what was refused

`/sugarcane doctor` lists plugins that did not load and the work Sugarcane refused since the server started, with the reason and how often it happened. Thread check errors from Canvas itself are not in it, so look for those in the console. `/sugarcane doctor export` writes the report to a file without player names, addresses or coordinates, so you can attach it to an issue.

The command is in `canvas/26.4.1` builds made after commit `954add8759`.

## Settings

Eligible Bukkit plugins are let in automatically. The startup log names each one. You can change this in `config/sugarcane-legacy.properties`, then restart:

```properties
# Block one plugin
ExamplePlugin=deny
# Block every Bukkit plugin that has no rule of its own, including reviewed builds
admission.default=strict
```

Plugins that already support Folia or Canvas normally skip this layer. Some replace server internals and need their own update for each Minecraft version.

## More detail

- [Compatibility reference](https://github.com/castledking/Sugarcane/blob/canvas/26.4.1/dev/legacy/README.md)
- [Test descriptions](https://github.com/castledking/Sugarcane/blob/canvas/26.4.1/dev/compat/README.md)
- [Changes and known problems](https://github.com/castledking/Sugarcane/blob/canvas/26.4.1/docs/release-notes/canvas-26.4.1.md)
