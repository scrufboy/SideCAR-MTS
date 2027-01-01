# SideCAR MTS
**Music Transport System for Online Broadcasting** · V5 Studio · Windows · Electron · MPV · OBS

You’re talking over an ambient playlist. It’s time for a break. You tap Jazz on the Stream Deck and walk away from the mic.

That one button has a lot to do. The player needs to keep its audio connection. The cover, title, waveform and Up Next need to agree. And when you switch cameras, the audience should see the song that’s playing, even on a scene they haven’t seen for an hour.

That’s why I built **SideCAR**. It rides alongside the player and keeps the broadcast together.

## Inside the booth

| At the controls | On the broadcast |
| --- | --- |
| Pick a playlist in **Quick Launch**. | The main MPV session stays open. The music changes without rebuilding the capture path. |
| Hit **Next**, go back or jump to a song in **Live Playlist**. | The PRIME artwork stack drops a sleeve onto the deck or lifts it away to reveal the previous one. |
| Let the playlist run. | An optional five-second crossfade blends neighboring tracks. The visuals hand off halfway through. Manual controls take priority. |
| Switch from the full-screen player to a lower third. | Both draw from the same track information, prepared artwork and playback clock. |

## What makes the switch work

**5ALIVE** prepares the current track and five neighbors in each direction. The presentation can look backward as well as forward, including on the first selection of a shuffled playlist.

**Sonic** analyzes each selected recording for its waveform and audible boundaries. The progress display follows the player through a seek, a pause or a track change.

**Playlist Composer** brings saved lists and portable M3U8 files into one searchable library. Browse folders, review links, choose tracks, build a playlist and save a new M3U8 alongside your existing lists. Discovering a folder doesn’t scan its entire music collection.

### A real library check

In an isolated V5 Studio test, discovery found **24 playlists** on a network music share. We picked one. All **641 FLAC tracks** resolved in order, with **87 distinct covers**, **641 verified Sonic profiles** and **one Quick Launch entry**. The original playlist stayed byte-for-byte unchanged. This checked preparation and launch readiness. It didn’t measure on-air audio.

## From a Strapi plugin to a Windows studio

**V4 started inside Strapi.** I needed one place to prepare a music library and serve the same track information to every OBS scene. The plugin tied the catalog to MPV, then gave each presentation a way to follow the player. That’s where 5ALIVE, Sonic and the shared artwork modules took shape.

**V5 made SideCAR a desktop application.** The Electron window is the control surface. A separate Node.js process runs the library, SQLite database, Stream Deck bridge and local event feed. MPV handles playback. Closing the window leaves the engine in the tray, so I can reopen Studio without interrupting a song. If I close MPV between shows, the next Quick Launch starts a new player.

The OBS pages still use the same local addresses. On connection, each page receives the current track state. After that, the engine pushes changes as they happen. A scene can prepare its next cover while another scene is on air.

### What changed on the same machine?

We compared the V4 and V5 engines with the same catalog, playlists, player and Electron window setup. These are short, controlled playback samples. Memory is the average working set of the interface and backend together, excluding MPV.

| Playlist | V4 memory | V5 memory | Median playlist selection, V4 → V5 |
| --- | ---: | ---: | ---: |
| Jazz Fusion | 814 MiB | 629 MiB | 93.7 → 96.9 ms |
| Progressive Ambient | 866 MiB | 624 MiB | 61.3 → 61.8 ms |

The studio used **23–28% less memory** with similar selection times. The timer ran from the controller handler to matching playback state. That leaves the physical button, audio device and OBS output outside the measurement.

## Studio and the broadcast screen

V5 now puts playback, a seekable waveform, the live queue and Quick Launch in one window. The operator can choose between four Studio finishes. The audience sees the presentation chosen for that scene.

The latest off-air check covered **nine production scenes** with Jazz Fusion and Progressive Ambient. Both selections kept the same main player. Across two recordings, 7,670 frames were checked for full blackouts. None were found. Eleven transitions were also inspected for the wrong cover flashing into view. Those samples looked clean. OBS still reported occasional rendering lag, so the next check is about individual pages.

## In the workshop

- **Hidden pages.** One connection can serve many displays. A new Studio panel distinguishes a page that received an update from one that applied the current selection. In an isolated Electron check, 24 hidden music views confirmed the new track and two replay views confirmed their connections. These reports don’t measure the final OBS image.
- **Favorite cities.** The Time of Day builder prepares matching overnight, morning, afternoon and evening backgrounds with separate lettering. In a development check, all four Time of Day layouts kept their previous artwork when replacement lettering failed. They restored the default without a reload.
- **Glass finishes.** We’re testing interchangeable tints, blur and highlights behind the text. The aim is to change the mood of a scene while the music keeps playing.

## What comes next

The working installation is Windows x64. The next milestone is a clean setup on a second machine. A broadcaster should be able to select a music folder and audio device, connect OBS, and run a first show without inheriting my studio’s settings.

**This is a project showcase.** The application, source and downloads remain private.

### Bring a real broadcast problem

I’d like to hear from people who run live shows, build OBS tools or work with desktop audio. What’s the moment in your show when you need three hands? What should one button do, and what must it leave alone?

[Share your workflow or ask about collaborating](https://github.com/scrufboy/SideCAR-MTS/issues/new)
