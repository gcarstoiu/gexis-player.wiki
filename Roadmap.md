# Roadmap

What Gexis Player is working on, what comes next, and what is planned after
that. Work is done in phases, one at a time. Each phase starts with a
written decision (an ADR in [`docs/decisions`](https://github.com/gcarstoiu/gexis-player/tree/main/docs/decisions))
before anything is built, and reaches users through a release on the Testing
channel first, then Stable.

Phases are numbered in the order they come, so a later phase always has a
higher number; each also has an ID that never changes. When the order
changes, the phases not yet started are numbered again.

*Last updated: 8 December 2026.*

## Now

| Phase | ID | What it covers | Where it stands |
|---|---|---|---|
| 39 — The equaliser and multiroom through the amplifiers | `ph-amp-measure` | The equaliser and multiroom measured through real amplifiers in two rooms: the players staying together, changes of rate, clicks, clipping and DSD with the equaliser on, an hour of radio over Wi-Fi without a dropout, and what it all costs a Raspberry Pi 4. Anything the measurements find is fixed. | Prepared |
| 40 — Lyrion's own menus: the look | `ph-lyrion-menus` | A design pass over Lyrion's own menus behind Extended navigation, My Apps and plugin menus included, and whether they stay an option. | In progress |

## Next

| Phase | ID | What it will cover |
|---|---|---|
| 41 — Glass in place of the visualiser's engines | `ph-glass` | The visualiser drawn by [Glass](https://github.com/foonerd/glass), a Rust engine for PeppyMeter themes that measured cheaper on every skin, in place of the engines it runs today, whose sources are now archived. An investigation first: what keeping an engine of our own would mean. |

## Later

Nothing planned after these yet; an idea below becomes a phase when it is chosen.

## Recently closed

- **38 — Spotify's own receiver** (`ph-soloist`), closed on 7 December
  2026: Spotify has started refusing some accounts on independent Spotify
  Connect receivers, the one Gexis uses among them; this comes from Spotify
  and Gexis cannot change it. Spotify's own receiver, Soloist, is a plugin
  from the catalogue: while it is on, it stands in for the player's own
  Spotify receiver, and its sound reaches the DAC unchanged.
- **37 — Room measurement reworked** (`ph-room-measurement`), closed on
  7 December 2026 with 1.20.0 on Stable: a check of the speakers' wiring,
  distance and level before measuring, five microphone positions around the
  seat, a check afterwards that takes out what does not help, and every
  measurement kept to go back to. Its two measurements through real
  amplifiers became Phase 39.
- **32 — The library answers for itself** (`ph-library`), closed on
  21 November 2026 with 1.18.1 on Stable: artist and album information,
  covers and lyrics from the Plex server's own metadata first, internet
  sources as the fallback.
- **34 — Room correction in time** (`ph-room-correction-time`), closed on
  21 November 2026 without being built: the research found no listening
  test showing that it sounds better than the level correction the player
  already makes ([Finding 155](https://github.com/gcarstoiu/gexis-player/blob/docs/docs/findings/155-room-correction-in-time-what-research-shows.md)).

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
| Room correction's level checked with a sound level meter | The level a room measurement reads at the seat, checked against a calibrated sound level meter. Until then, the levels it shows in dB are approximate. |
| Album shuffle and music that keeps going | For Lyrion: the shuffle button also shuffles whole albums, each played in order; and a switch that lets Lyrion carry on with similar music when the queue ends. |
| Balance | Left-right balance between the speakers. |
| The amplifier on and off with the music | An AV receiver or TV switched on over HDMI-CEC when music starts and to standby after a while of silence; a 12 V trigger or relay on GPIO for other amplifiers. Both as plugins. |
| Credits for each track | The composer, conductor and orchestra or band of each track, from the music files' own tags. |
| An input as a source | A turntable, CD player or TV played through the player, from a sound card or USB interface with an analogue or digital input, and sent to a group. |
| Play next | *Play next* beside *Play* and *Add to queue* in the library's own views, as Lyrion's own menus already offer it. |
| Joining another multiroom system | The player as a speaker of another Snapcast server, Music Assistant's included. |
| Raspberry Pi 5 | The player tried and supported on a Raspberry Pi 5, and on the Pi 400 and Compute Module 4. |

### Could

| Idea | What it would cover |
|---|---|
| Multichannel to an AV receiver (MPD) | True 5.1 and 7.1 to a receiver through MPD. Planned as a phase, then parked: multichannel music files are a niche, and the measurements found real costs, among them a risk for multiroom. |
| Multichannel folded down on the Lyrion server | A fold-down of 5.1 and 7.1 to stereo on the Lyrion server, for players other than Gexis. Gexis players fold multichannel down themselves. |
| Sleep timer and alarms for every source | Beyond Lyrion's own alarms. |
| Voice control | Through Home Assistant's own voice, now that the player is in Home Assistant. |
| CD playback and ripping | A USB CD drive played from, and ripped to the library. |
| Library on NVMe or SATA | Faster, larger storage for the library. Drives in a USB enclosure work today as USB drives; a direct NVMe connection needs a Raspberry Pi 5. |
| The player's sound on other speakers | Any source sent on from the player to Bluetooth headphones or speakers (not bit-perfect), or to AirPlay, Chromecast and Sonos speakers. |
| A fuller equaliser | Bands with free frequency, width and gain; shelves; each channel set on its own; headphone profiles (AutoEQ); crossfeed for headphones; loudness that follows the volume. |
| Random mixes by genre | Lyrion's Random Mix with its choice of genres. |
| The amplifier by infrared | An infrared sender on GPIO for amplifiers with neither HDMI-CEC nor a trigger input. |
| Fuller credits and booklets | Performers, producers and engineers from MusicBrainz; the album's booklet or liner notes. |
| An input that starts itself | The player switching to its input when a signal arrives there. |
| What a tap does | A choice of whether a tap in the library plays now or adds to the queue. |
| Sendspin | The player as a speaker through Music Assistant's newer protocol, once it settles. |
| Small status displays | A small OLED or LCD on GPIO showing what plays, and DAC boards with a screen of their own, as a plugin. |
| FM and DAB+ radio | Stations from a USB tuner and an aerial, as a plugin. |
| Other computers | PCs, other boards and Docker. Worth a look, but whether it can work for a player built around the Raspberry Pi is very uncertain. |
| The DAC's own filter and polarity | The DAC's own filter and polarity options, chosen in Settings; the sound stays bit-perfect to the DAC. |
| Self-hosted music servers | Jellyfin and Subsonic servers as plugins, as Plex is through Plexamp. |
| A UPnP/DLNA renderer | The player as a renderer for the apps that send to one, without MPD. |

## Done

Phases 0 to 31 and 35 are complete and in the releases - the last, 31,
internet radio with or without a Lyrion server, in 1.17.0; 29 and 30, room
correction for the bass and for the full range (the full range in limited
testing), and 35, a page from Home Assistant on the screen, in 1.16.1; 27,
releases built on GitHub, and 28, Plexamp and Beszel from the plugin
catalogue, in 1.13.0; 26, Roon, with the player as a Roon device and Roon's
Now Playing on its screen, in 1.12.0; 25, themes, six looks for the screen
and the phone, in 1.11.0; 22, multiroom for every source, 23, AirPlay 2 (in
limited testing), and 24, the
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
