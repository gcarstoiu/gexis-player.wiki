# Roadmap

What Gexis Player is working on, what comes next, and what is planned after
that. Work is done in phases, one at a time. Each phase starts with a
written decision (an ADR in [`docs/decisions`](https://github.com/gcarstoiu/gexis-player/tree/main/docs/decisions))
before anything is built, and reaches users through a release on the Testing
channel first, then Stable.

Each phase has a number and an ID that never changes; the order of the
phases under *Later* can still change.

*Last updated: 26 October 2026.*

## Now

| Phase | ID | What it covers | Where it stands |
|---|---|---|---|
| 20 — A simple equaliser | `ph-equaliser` | An equaliser with a few presets and a manual setup, for everything the player plays: the filter stage that room correction then builds on. | In progress |
| 21 — The phone's quick actions and touchpad, redesigned | `ph-phone-controls` | A new design for the phone page's quick actions and its touchpad, the area that drives the player's screen from the phone. | In progress |

## Next

| Phase | ID | What it will cover |
|---|---|---|
| 22 — Room correction for the bass | `ph-room-correction` | The player measures the room's bass through a USB measurement microphone at several positions around the listening seat, and corrects it - mostly by cutting the peaks rooms make below about 200-300 Hz - for everything it plays. |
| 23 — Room correction for the full range | `ph-room-correction-full` | Above the bass: more positions across the listening area, a target curve and gentle correction; later, the time-domain part that commercial room correction adds. |

## Later

In the order they are planned.

| Phase | ID | What it will cover |
|---|---|---|
| 24 — AirPlay 2 | `ph-airplay` | Play from any iPhone, iPad or Mac, as a plugin like Plexamp. |
| 25 — Multiroom for every source | `ph-multiroom` | Spotify, AirPlay and Bluetooth playing in sync on several players, as Lyrion's own playback already does. |
| 26 — Plugin catalogue | `ph-plugin-catalogue` | An index on GitHub that the player lists, so a developer's plugin reaches users without waiting for a release. |
| 27 — Internet radio without Lyrion | `ph-radio` | A radio directory for players that only stream. |
| 28 — Themes | `ph-themes` | Other looks for the panel and the phone, beyond today's single set of colours. |
| 29 — The library answers for itself | `ph-library` | Artist and album information from the Plex server's own metadata first, internet sources as the fallback. |
| 30 — Lyrion's own menus: the look | `ph-lyrion-menus` | A design pass over Lyrion's own menus behind Extended navigation, My Apps and plugin menus included, and whether they stay an option. |

## Ideas

Ideas recorded but not yet a phase, sorted by how much they matter. An idea
becomes a phase, with the next free number and its own ID, when it is chosen.

### Must

None at the moment: the last ones became Phases 24 to 26.

### Should

| Idea | What it would cover |
|---|---|
| Releases built on GitHub | The packages and the image built on GitHub's ARM machines from the release tag, instead of on a local build machine: every image made from a clean machine, with its build log kept beside the release. Signing stays local; the release signing key never leaves the maintainer's machine. A trial build comes first, to see whether the image fits the machines' disk. |
| Weather on the waiting screen | The weather beside the clock on the screen shown while nothing plays, as the idle screen already shows it. |
| Control from the TV remote (HDMI-CEC) | Volume, play/pause and standby from the TV's own remote. |
| Languages | The interface translated, with translations contributed through Weblate. |
| Physical controls | An IR remote, a volume knob and buttons on GPIO. |

### Could

| Idea | What it would cover |
|---|---|
| Multichannel to an AV receiver (MPD) | True 5.1 and 7.1 to a receiver through MPD. Planned as a phase, then parked: multichannel music files are a niche, and the measurements found real costs, among them a risk for multiroom. |
| Multichannel folded down on the Lyrion server | A fold-down of 5.1 and 7.1 to stereo on the Lyrion server, for players other than Gexis. Gexis players fold multichannel down themselves. |
| Sleep timer and alarms for every source | Beyond Lyrion's own alarms. |
| Voice control | Through Home Assistant's own voice, now that the player is in Home Assistant. |
| Roon | RoonBridge as a plugin; Roon Ready would need Roon's certification. |
| CD playback and ripping | A USB CD drive played from, and ripped to the library. |
| Library on NVMe or SATA | Faster, larger storage for the library. Drives in a USB enclosure work today as USB drives; a direct NVMe connection needs a Raspberry Pi 5. |

## Done

Phases 0 to 19 are complete and in the releases - the last, 19, the player
inside Home Assistant, with a D-pad for its screen and a dashboard card, in
1.6.0; 17, screens on
the Raspberry Pi's own display connector (DSI), in 1.5.0; 18, a
Home Assistant dashboard on the player's screen, in 1.4.0; 16, a sound
system on optical through a USB adapter, in 1.3.0; 15, the documented public
API, in 1.2.0, with its description
[on GitHub](https://gcarstoiu.github.io/gexis-player/); the
[release notes](https://github.com/gcarstoiu/gexis-player/blob/main/CHANGELOG.md)
say what each release brought.
