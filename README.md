# SideCAR MTS
**Music transport for live broadcasters** · V5 Studio · Windows · Electron · MPV · OBS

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

## Where the project is heading

V4 paired Strapi with MPV. V5 brings the studio controls and library into an Electron desktop app, with MPV still running as a separate player. We're exploring whether an embedded player could put everything in one window while preserving the same control and audio routing.

**This is a project showcase.** The application, source and downloads remain private.

### Bring a real broadcast problem

I’d like to hear from people who run live shows, build OBS tools or work with desktop audio. What’s the moment in your show when you need three hands? What should one button do, and what must it leave alone?

[Share your workflow or ask about collaborating](https://github.com/scrufboy/SideCAR-MTS/issues/new)
