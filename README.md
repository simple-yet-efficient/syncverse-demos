# SyncVerse games

Four multiplayer games built on [SyncVerse](https://syncverse.online), all free to play in the browser. Mafia Night and Flaming Potato are also free to download as Unity packages. All four are on one page at [play.syncverse.online](https://play.syncverse.online).

| Game | Play | Unity package |
|---|---|---|
| **Mafia Night** (ليلة المافيا). 3D social deduction around a campfire, with voice and text chat inside. Roles, night rooms, day votes, bots fill empty seats. | [mafia.syncverse.online](https://mafia.syncverse.online) | [Mafia Night 1.0.0](https://github.com/simple-yet-efficient/syncverse-demos/releases/tag/mafia-night-v1.0.0) |
| **Flaming Potato** (formerly Hot Potato). Pass the glowing bomb before it blows. Up to 16 players a room, bots fill the gaps. | [hotpotato.syncverse.online](https://hotpotato.syncverse.online) | [Hot Potato 1.0.0](https://github.com/simple-yet-efficient/syncverse-demos/releases/tag/hot-potato-v1.0.0) (released under the old name) |
| **Shootout Night** (ليلة الترجيح). Penalty shootout in Unity 6: swipe to shoot, flick to dive. Play the computer, a friend online 1v1, or teams. Arabic commentary. | [penalty.syncverse.online](https://penalty.syncverse.online) | Not available |
| **Duskbolt**. Rooftop light-tag for up to 8 runners, made with three.js. Three hits burst a runner's lantern; first to 15 tags wins. | [duskbolt.syncverse.online](https://duskbolt.syncverse.online) | Not available |

## What each one shows

- **Mafia Night:** rooms and matchmaking, per-player secret roles, moving players between rooms (town and night alleys), [SyncVerse Voice](https://voiceverse.online) with push-to-talk and per-phase mic holds, [SyncVerse Chat](https://sendverse.online), bots, late join, a web UI on top of a Unity WebGL canvas.
- **Flaming Potato:** ownership transfer, room properties, buffered RPCs, late joiners, touch controls.

## Using a package

The two packages (Mafia Night and Flaming Potato) both need Unity 6000.3 and the SyncVerse Unity SDK ([syncverse-unity](https://github.com/simple-yet-efficient/syncverse-unity), plus [syncverse-voice](https://github.com/simple-yet-efficient/syncverse-voice) and [syncverse-chat](https://github.com/simple-yet-efficient/syncverse-chat) for Mafia Night). Each release has its own setup notes. Get a free app id at [syncverse.online](https://syncverse.online) and allow your origin in the console.

## Licences

Game code: MIT. Mafia Night art, animation and audio are CC0 (Quaternius, Kenney, OpenGameArt); see `CREDITS.md` on the release. The games' source repos are private; these releases are the public builds. Shootout Night and Duskbolt are browser-only for now.
