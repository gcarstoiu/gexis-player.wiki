# Roadmap

What Gexis Player is working on, what comes next, and what is planned after
that. Work is done in phases, one at a time. Each phase starts with a
written decision (an ADR in [`docs/decisions`](https://github.com/gcarstoiu/gexis-player/tree/main/docs/decisions))
before anything is built, and reaches users through a release on the Testing
channel first, then Stable.

Each phase has a number and an ID that never changes; the order of the
phases under *Later* can still change.

*Last updated: 19 October 2026.*

## Now

| Phase | ID | What it covers | Where it stands |
|---|---|---|---|
| 16 — A sound bar on optical | `ph-optical` | A USB-to-optical adapter to a sound bar, with a maximum sample rate per output for bars that take only 44.1 or 48 kHz. | Starting: an adapter is at hand to test with; its decision record comes first |

## Next

| Phase | ID | What it will cover |
|---|---|---|
| 17 — DSI screens | `ph-dsi` | Screens on the Raspberry Pi's own display connector (DSI), alongside today's HDMI screens, leaving both HDMI ports free for a receiver or a TV. A DSI screen is at hand to test with. |
| 18 — Room correction with a USB microphone | `ph-room-correction` | The player measures the room through a USB measurement microphone at the listening position, and corrects what the room does to the sound, for everything it plays. |

## Later

In the order they are planned.

| Phase | ID | What it will cover |
|---|---|---|
| 19 — The player in Home Assistant | `ph-home-assistant` | The player inside an existing Home Assistant as a media player: what plays, artwork, volume, transport, source and screen standby, built on the documented API. |
| 20 — Themes | `ph-themes` | Other looks for the panel and the phone, beyond today's single set of colours. |
| 21 — The library answers for itself | `ph-library` | Artist and album information from the Plex server's own metadata first, internet sources as the fallback. |
| 22 — Lyrion's own menus: the look | `ph-lyrion-menus` | A design pass over Lyrion's own menus behind Extended navigation, My Apps and plugin menus included, and whether they stay an option. |

## Ideas

Ideas recorded but not yet a phase, sorted by how much they matter. An idea
becomes a phase, with the next free number and its own ID, when it is chosen.

### Must

| Idea | What it would cover |
|---|---|
| AirPlay 2 | Play from any iPhone, iPad or Mac, as a plugin like Plexamp. |
| Multiroom for every source | Spotify, AirPlay and Bluetooth playing in sync on several players, as Lyrion's own playback already does. |
| Plugin catalogue | An index on GitHub that the player lists, so a developer's plugin reaches users without waiting for a release. |

### Should

| Idea | What it would cover |
|---|---|
| Releases built on GitHub | The packages and the image built on GitHub's ARM machines from the release tag, instead of on a local build machine: every image made from a clean machine, with its build log kept beside the release. Signing stays local; the release signing key never leaves the maintainer's machine. A trial build comes first, to see whether the image fits the machines' disk. |
| Weather on the waiting screen | The weather beside the clock on the screen shown while nothing plays, as the idle screen already shows it. |
| Control from the TV remote (HDMI-CEC) | Volume, play/pause and standby from the TV's own remote. |
| A simple equaliser | Bass, treble and loudness, ahead of room correction. |
| Internet radio without Lyrion | A radio directory for players that only stream. |
| Languages | The interface translated, with translations contributed through Weblate. |
| Physical controls | An IR remote, a volume knob and buttons on GPIO. |

### Could

| Idea | What it would cover |
|---|---|
| Multichannel to an AV receiver (MPD) | True 5.1 and 7.1 to a receiver through MPD. Planned as a phase, then parked: multichannel music files are a niche, and the measurements found real costs, among them a risk for multiroom. |
| Multichannel folded down on the Lyrion server | A fold-down of 5.1 and 7.1 to stereo on the Lyrion server, for players other than Gexis. Gexis players fold multichannel down themselves. |
| Sleep timer and alarms for every source | Beyond Lyrion's own alarms. |
| Voice control | Through Home Assistant's own voice, once the player is in Home Assistant. |
| Roon | RoonBridge as a plugin; Roon Ready would need Roon's certification. |
| CD playback and ripping | A USB CD drive played from, and ripped to the library. |
| Library on NVMe or SATA | Faster, larger storage for the library. Drives in a USB enclosure work today as USB drives; a direct NVMe connection needs a Raspberry Pi 5. |

## Done

Phases 0 to 15 are complete and in the releases - the last, 15, a
documented public API, in 1.2.0, with its description
[on GitHub](https://gcarstoiu.github.io/gexis-player/); the
[release notes](https://github.com/gcarstoiu/gexis-player/blob/main/CHANGELOG.md)
say what each release brought.
