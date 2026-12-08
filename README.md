# SyncVerse demo games

Two complete multiplayer games built on [SyncVerse](https://syncverse.online), free to play in the browser and free to download as Unity packages.

| Game | Play | Unity package |
|---|---|---|
| **Mafia Night** (ليلة المافيا). 3D social deduction around a campfire, with voice and text chat inside. Roles, night rooms, day votes, bots fill empty seats. | [mafia.syncverse.online](https://mafia.syncverse.online) | [Mafia Night 1.0.0](https://github.com/simple-yet-efficient/syncverse-demos/releases/tag/mafia-night-v1.0.0) |
| **Hot Potato**. Pass the glowing bomb before it blows. Up to 16 players a room, bots fill the gaps. | [play.syncverse.online](https://play.syncverse.online) | [Hot Potato 1.0.0](https://github.com/simple-yet-efficient/syncverse-demos/releases/tag/hot-potato-v1.0.0) |

## What each one shows

- **Mafia Night:** rooms and matchmaking, per-player secret roles, moving players between rooms (town and night alleys), [SyncVerse Voice](https://voiceverse.online) with push-to-talk and per-phase mic holds, [SyncVerse Chat](https://sendverse.online), bots, late join, a web UI on top of a Unity WebGL canvas.
- **Hot Potato:** ownership transfer, room properties, buffered RPCs, late joiners, touch controls.

## Using a package

Both need Unity 6000.3 and the SyncVerse Unity SDK ([syncverse-unity](https://github.com/simple-yet-efficient/syncverse-unity), plus [syncverse-voice](https://github.com/simple-yet-efficient/syncverse-voice) and [syncverse-chat](https://github.com/simple-yet-efficient/syncverse-chat) for Mafia Night). Each release has its own setup notes. Get a free app id at [syncverse.online](https://syncverse.online) and allow your origin in the console.

## Licences

Game code: MIT. Mafia Night art, animation and audio are CC0 (Quaternius, Kenney, OpenGameArt); see `CREDITS.md` on the release. The games' source repos are private; these releases are the public builds.
