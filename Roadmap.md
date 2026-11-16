# Roadmap

What Gexis Player is working on, what comes next, and what is planned after
that. Work is done in phases, one at a time. Each phase starts with a
written decision (an ADR in [`docs/decisions`](https://github.com/gcarstoiu/gexis-player/tree/main/docs/decisions))
before anything is built, and reaches users through a release on the Testing
channel first, then Stable.

Each phase has a number and an ID that never changes; the order of the
phases under *Later* can still change.

*Last updated: 13 November 2026.*

## Now

| Phase | ID | What it covers | Where it stands |
|---|---|---|---|
| 22 — Multiroom for every source | `ph-multiroom` | Every source - Spotify, Bluetooth, Plexamp and other plugins - playing in sync on several players, with Lyrion's own sync kept for Lyrion. | On Stable (1.10.0) |
| 23 — AirPlay 2 | `ph-airplay` | Play from any iPhone, iPad or Mac, as a plugin like Plexamp. | On Stable (1.10.0), limited testing |
| 27 — Releases built on GitHub | `ph-github-builds` | The packages and the image built on GitHub's ARM machines from the release tag, instead of on a local build machine: every image made from a clean machine, with its build log kept beside the release. Signing stays local; the release signing key never leaves the maintainer's machine. | On Stable (1.13.0) |
| 28 — Plexamp and Beszel as catalogue plugins | `ph-catalogue-plugins` | Plexamp, and Beszel's agent and hub, installed from the plugin catalogue and updated on their own, instead of shipping with every release. | On Stable (1.13.0) |
| 29 — Room correction for the bass | `ph-room-correction` | The player measures the room's bass through a USB measurement microphone at several positions around the listening seat, and corrects it - by cutting the peaks rooms make below about 250 Hz - for everything it plays. | On Stable (1.16.1) |
| 30 — Room correction for the full range | `ph-room-correction-full` | Above the bass, from the same measurement at the listening seat: a gentle correction of the level that keeps the speaker's own character. | On Stable (1.16.1) |
| 31 — Internet radio without Lyrion | `ph-radio` | The player's own radio, with or without a Lyrion server: stations from the radio-browser.info directory, found by country, genre, language or name, the player's own favourites, on the screen, the phone and in Home Assistant. | On Testing (1.17.0) |
| 35 — A page from Home Assistant on the screen | `ph-ha-page` | Home Assistant can put a page of its own on the player's screen for a while - live cameras when the doorbell rings - over whatever is shown, and the player goes back to it afterwards. Off until the owner switches it on. | On Stable (1.16.1) |

## Next

| Phase | ID | What it will cover |
|---|---|---|
| 32 — The library answers for itself | `ph-library` | Artist and album information from the Plex server's own metadata first, internet sources as the fallback. |
| 33 — Lyrion's own menus: the look | `ph-lyrion-menus` | A design pass over Lyrion's own menus behind Extended navigation, My Apps and plugin menus included, and whether they stay an option. |

## Later

In the order they are planned.

| Phase | ID | What it will cover |
|---|---|---|
| 34 — Room correction in time | `ph-room-correction-time` | The timing part that commercial room correction adds beyond the level. Research first: it may not be built, as listening tests have not shown that it sounds better. |
| 36 — Glass in place of the visualiser's engines | `ph-glass` | The visualiser drawn by [Glass](https://github.com/foonerd/glass), a Rust engine for PeppyMeter themes that measured cheaper on every skin, in place of the engines it runs today, whose sources are now archived. An investigation first: what keeping an engine of our own would mean. |

## Ideas

Ideas recorded but not yet a phase, sorted by how much they matter. An idea
becomes a phase, with the next free number and its own ID, when it is chosen.

### Must

None at the moment: the last ones became Phases 22, 23 and 24.

### Should

| Idea | What it would cover |
|---|---|
| Weather on the waiting screen | The weather beside the clock on the screen shown while nothing plays, as the idle screen already shows it. |
| Languages | The interface translated, with translations contributed through Weblate. |
| Physical controls | An infrared receiver on GPIO for any IR remote, a Logitech Harmony Hub included; a volume knob and buttons on GPIO. |
| Bluetooth remotes and keyboards | A Bluetooth remote or keyboard paired with the player drives its screen as a USB keyboard does, with play/pause and volume keys; a Logitech Harmony Hub can pair as one. |
| Dolby Atmos to a receiver or sound bar | Atmos music sent unchanged over HDMI to an AV receiver or sound bar that decodes it, directly or through the TV. |

### Could

| Idea | What it would cover |
|---|---|
| Multichannel to an AV receiver (MPD) | True 5.1 and 7.1 to a receiver through MPD. Planned as a phase, then parked: multichannel music files are a niche, and the measurements found real costs, among them a risk for multiroom. |
| Multichannel folded down on the Lyrion server | A fold-down of 5.1 and 7.1 to stereo on the Lyrion server, for players other than Gexis. Gexis players fold multichannel down themselves. |
| Sleep timer and alarms for every source | Beyond Lyrion's own alarms. |
| Voice control | Through Home Assistant's own voice, now that the player is in Home Assistant. |
| CD playback and ripping | A USB CD drive played from, and ripped to the library. |
| Library on NVMe or SATA | Faster, larger storage for the library. Drives in a USB enclosure work today as USB drives; a direct NVMe connection needs a Raspberry Pi 5. |

## Done

Phases 0 to 21 and 24 to 26 are complete and in the releases - the last,
26, Roon, with the player as a Roon device and Roon's Now Playing on its
screen, in 1.12.0; 25, themes, six looks for the screen and the phone, in
1.11.0; 24, the
[plugin catalogue](https://github.com/gcarstoiu/gexis-plugins): one
store for the player's own plugins and other authors', with the TV's own
remote over HDMI-CEC the first listed, in 1.10.0; 20, a simple equaliser,
and 21, the phone as a remote with a trackpad or a D-pad for the screen, in
1.7.0; 19, the player inside Home Assistant, with a D-pad
for its screen and a dashboard card, in 1.6.0; 17, screens on
the Raspberry Pi's own display connector (DSI), in 1.5.0; 18, a
Home Assistant dashboard on the player's screen, in 1.4.0; 16, a sound
system on optical through a USB adapter, in 1.3.0; 15, the documented public
API, in 1.2.0, with its description
[on GitHub](https://gcarstoiu.github.io/gexis-player/); the
[release notes](https://github.com/gcarstoiu/gexis-player/blob/main/CHANGELOG.md)
say what each release brought.
