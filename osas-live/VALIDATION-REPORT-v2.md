# OSAS LIVE 2.0 — Full master preview validation report

Date: 2026-12-26
Target player: VLC on Windows PC
Target region: Nigeria
Branch: `osas-live-v2-preview`
Status: PREVIEW ONLY. The stable main playlist has not been changed.

## What was corrected

The earlier preview was incomplete: it contained only 17 entries and was not a replacement for the user's existing master playlist. This revision now starts with the complete existing `osas-live/playlist.m3u` and preserves its entries, then adds 13 unique channels.

- Existing master entries: 485 total, including 35 radio entries.
- New unique entries added: 13.
- Revised preview total: 498 entries, including the original 35 radio entries.
- Existing main playlist: unchanged.

## Added categories

- Music: Stingray Hit List (1)
- Movies & Family: Hallmark Movies & More, Gravitas Movies, Stash TV (3)
- Kids & Cartoons: Xumo Free Kids TV, Baby Shark TV, Barney & Friends, All Babies Channel, Toon Goggles (5)
- Wildlife & Nature: BBC Earth (Xumo feed), NatureVision, Love Nature (3)
- Documentaries: DOCUMENTARY+ (1)

Two candidates from the earlier 17-entry draft were not re-added because the master already contained the same WildEarth and Stingray Naturescape entries.

## TRACE repair status

- TRACE Urban International now points to the alternate Samsung/Amagi distribution URL: `https://lightning-traceurban-samsungau.amagi.tv/playlist.m3u8`. Its HLS master manifest returned valid stream variants during remote inspection.
- TRACE Naija remains on the existing TRACE Plus URL: `https://channels.trace.plus/Traceprod/NAIJA_hd/index.m3u8`. Its endpoint returned a rolling HLS media playlist during remote inspection.
- Neither TRACE stream has been played in VLC from the user's Nigerian ISP. Therefore neither is certified as working in Nigeria. If TRACE Naija still fails, it needs a tested alternate authorized feed; do not claim the manifest response fixed playback.

## Validation limits

Remote inspection confirmed HLS manifest responses for the new candidate entries and the alternate TRACE Urban feed. This does not prove that:
- the media segments can be fetched and decoded by VLC;
- the services permit playback from Nigeria;
- the channels will remain available;
- every listed channel is a continuous live feed rather than scheduled/looped programming.

The Xumo/FAST feeds may be region restricted. No Nat Geo / Nat Geo Wild official free direct stream was confirmed, so no unauthorized pay-TV restream was added. Pluto TV Kids Movie Club was excluded because the observed session was region dependent.

## VLC test

1. Open VLC on the Windows PC.
2. Select Media > Open Network Stream.
3. Paste the preview M3U URL.
4. Open View > Playlist.
5. Test TRACE Naija, TRACE Urban International, Xumo Free Kids TV, Toon Goggles, Hallmark Movies & More, BBC Earth (Xumo feed), NatureVision and DOCUMENTARY+.
6. For each, note whether it plays, buffers indefinitely, or reports an access/authorization error.

If a stream buffers, try Tools > Preferences > Input/Codecs and set Network caching to 1500–3000 ms. This can reduce buffering but cannot fix a dead or geo-blocked stream.

## Promotion rule

Do not overwrite the stable main playlist until the user confirms playback from Nigeria. Once accepted, promote this complete 498-entry preview to the existing stable playlist path.
