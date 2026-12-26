# OSAS LIVE 2.0 — Preview validation report

Date: 2026-12-26
Target player: VLC
Target device: Windows PC
Target audience/location: Nigeria
Status: PREVIEW ONLY — do not replace the current main playlist until the user tests it in VLC from their Nigerian internet connection.

## Scope
The existing main playlist was fetched from `osasbenny/myportfolio/osas-live/playlist.m3u`.
It contained 485 channel entries and 35 radio entries across 21 group-title categories. It had no dedicated Kids/Cartoons group. It did contain one Kids Movie Club entry under Movies, plus a Family Movie Club entry.

## Manifest checks
The following HLS master manifests returned valid-looking #EXTM3U / #EXT-X stream manifests from the remote validation environment:
- TRACE Naija
- TRACE Urban International
- WildEarth
- Xumo Free Kids TV
- Baby Shark TV
- BBC Earth (Xumo feed)
- NatureVision
- Love Nature (Xumo feed)
- Stingray Naturescape
- Hallmark Movies & More
- Gravitas Movies
- Stash TV
- Barney & Friends
- All Babies Channel
- Toon Goggles
- DOCUMENTARY+
- Stingray Hit List

Child media playlists were also fetched for several Xumo Kids/Movie feeds and WildEarth. The media segments themselves were not decoded or played by VLC; the remote fetch service could not retrieve binary .ts segment files. Therefore this is manifest-level validation, not end-to-end playback certification.

## Important regional limitation
The Xumo/FAST entries may be subject to country licensing or IP-based restrictions. The validation environment's apparent region is not the user's Nigerian ISP, so successful manifest retrieval does not prove playback in Nigeria. This must be tested on the user's Windows PC.

## Deliberate exclusions
- TRACE URLs that did not return a manifest were not included.
- No Nat Geo / Nat Geo Wild official free direct stream was confirmed. Do not substitute unauthorized pay-TV restreams.
- Pluto TV Kids Movie Club was not included because the observed redirect generated a US-region playback session; it is not confirmed available in Nigeria.
- Existing 485-entry playlist was not overwritten. Preview is isolated on branch `osas-live-v2-preview`.

## VLC acceptance test
1. Open VLC.
2. Select Media > Open Network Stream.
3. Paste the preview M3U URL supplied in the handoff.
4. Open View > Playlist.
5. Test at least one channel from each group, especially TRACE Naija, Toon Goggles, Hallmark Movies & More, WildEarth and BBC Earth.
6. Report which channels play, fail, or show a region/authorization error.
7. Only after Nigeria-side acceptance should the preview be promoted to the stable `main` playlist URL.

## VLC note
If streams stutter, try Tools > Preferences > Input/Codecs and increase Network caching to 1500–3000 ms. This can reduce buffering but cannot fix a dead or geo-blocked stream.
