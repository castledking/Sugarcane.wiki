# ResourcePackManager on Canvas

**ResourcePackManager 2.4.6 is player-tested on `canvas/26.4.1` and `canvas/26.4`, with the limits below.** The support is in the source. No download has been published for it yet.

Two players in different regions received the pack when they joined, after a reload, after a failed download, after rejoining and after a restart. The plugin's own web server sent the pack.

| Feature | Status |
| --- | --- |
| Building the pack and sending it from the plugin's own web server | Tested |
| Changelog notices | Off. They would edit data that player regions also edit. |
| Built-in updater and plugin hot swap | Refused. Replace the jar while the server is stopped. |
| `/logify` | The command and its reply work on 26.4.1. The upload itself is untested. Refused on 26.4. |
| External hosting | Untested |
| Geyser | Untested |
| Integrations with other plugins | Untested |
| Versions 2.4.15 and 2.4.16 | Not covered. Each needs its own review of the original jar. |

## The changelog message

This appears once per start or reload, and you can ignore it:

```
[ResourcePackManager] Could not apply fetched changelogs: [SugarcaneLegacy] ResourcePackManager 2.4.6 changelog notices are turned off on Canvas because they edit data that player regions also use. Resource packs are not affected. You can ignore this message.
```

Only this one message is shortened. Any other refusal still prints its full details, so report those.
