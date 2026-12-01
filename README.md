# JS8Call Plus

JS8Call Plus is JS8Call-improved 3.0.3 with a better decoder: js8core-plus.
JS8Call Plus looks and works like JS8Call. Only the decoder is different.

JS8Call Plus is not the official JS8Call and is not supported by the
JS8Call-improved team.

JS8Call Plus was created by Carson VA3OSO va3oso.dx@gmail.com

## Why

On live JS8 traffic, js8core-plus decodes 17.0% more transmissions than
JS8Call-improved 3.0.3.

Live test, public KiwiSDR receivers on 7.078 MHz, frames decoded from
2026-11-22 22:16 UTC to 2026-11-25 16:30 UTC:

| Speed  | JS8Call-improved 3.0.3 (bug fixed) | JS8Call Plus | More   |
|--------|--------------------------:|-------------:|-------:|
| Normal | 12,581                    | 14,634       | +16.3% |
| Fast   | 1,767                     | 2,133        | +20.7% |
| Turbo  | 189                       | 210          | +11.1% |
| Slow   | 158                       | 219          | +38.6% |
| All    | 14,695                    | 17,196       | +17.0% |

The JS8Call-improved 3.0.3 column has the JS8Call-improved team's fix for a JS8Call-improved 3.0.3 bug that
misses stations overlapping a stronger one. The fix is in their
development code, not in a release yet.

Live scoreboard: https://va3oso.ca/js8core/livetest/

## Costs

JS8Call-improved 3.0.3 uses very little of the processor to decode.
JS8Call Plus uses more, but it is still a small share.

Measured 2026-12-01 with JS8Call Plus 1.0.2's decoder, on one core of an
AMD Ryzen 9 5900X. **CPU use** is the share of one core used during each
transmit period. **Decode time** is how long one period takes to decode.

| Band                 | Speed         | 3.0.3 CPU use | Plus CPU use | 3.0.3 decode time | Plus decode time |
|----------------------|---------------|--------------:|-------------:|------------------:|-----------------:|
| Crowded, 60 stations | Normal (15 s) | 2.0%          | 40.0%        | 0.30 s            | 6.01 s           |
| Crowded, 37 stations | Fast (10 s)   | 2.6%          | 33.9%        | 0.26 s            | 3.39 s           |
| Crowded, 19 stations | Turbo (6 s)   | 2.4%          | 27.4%        | 0.14 s            | 1.64 s           |
| Crowded, 60 stations | Slow (30 s)   | 2.7%          | 18.5%        | 0.81 s            | 5.54 s           |
| 4 stations           | Normal (15 s) | 0.36%         | 2.3%         | 0.05 s            | 0.35 s           |
| Noise only           | Normal (15 s) | 0.13%         | 1.5%         | 0.02 s            | 0.22 s           |

The busiest case, a crowded Normal band, uses 40% of one core. On this
12-core processor, that is about 2% of the whole processor.

Most of the extra work is JS8Call Plus trying your own callsign and the
stations you heard in the last 10 minutes. These figures are with a full
list of 17 callsigns.

Raspberry Pi 3, crowded Normal band: 60.9 s to decode a 15 s period
with callsign hints, 12.9 s without.

Not measured yet: Deep Decoding with callsigns and older PCs.

## What's different from JS8Call-improved 3.0.3

- The js8core-plus decoder.
- Settings > General > Behavior > Enable Deep Decoding: finds about 2%
  more messages, with more errors, and takes twice as long to decode.
  Off unless ticked.
- Its own settings folder, so it doesn't change JS8Call's settings or
  Message Inbox. Both can be installed side by side.
- Your status message sends VERSION JS8CALL-PLUS 1.0.2.

## Download

From the Releases page:

- Windows: JS8Call-Plus-1.0.2-installer.exe
- Mac, Apple Silicon (M1 and later) and Intel: .dmg
- Linux PC and Raspberry Pi (64-bit Raspberry Pi OS): AppImage

The Mac files are signed and notarized by Apple, so they open normally.

The Windows file is not signed. Windows shows "Windows protected your
PC": click More info, then Run anyway.

## User guide

JS8Call Plus works like JS8Call, so JS8Call's user guide applies:
https://js8call-improved.github.io/JS8Call-improved/d6/d14/md_docs_2user__guide_2JS8Call__User__Guide.html

## Credits

- Based on JS8Call-improved 3.0.3 by the JS8Call-improved team: Chris AC9KH,
  Allan W6BAZ, Wyatt KJ4CTD, Joe K0OG, Andreas DJ3EI, Rob K4RWR,
  Jordan KN4CRD. https://github.com/JS8Call-improved/JS8Call-improved
- JS8Call was created by Jordan Sherer, KN4CRD.
- js8core-plus decoder: Kelly-Shane Fuller, Carson VA3OSO, MIT licence.
  Based on JS8Core by the JS8Call-improved team.
- JS8Call is a derivative of WSJT-X (K1JT and the WSJT-X team). It is not
  supported by or endorsed by the WSJT-X development group.

## Licence

GPLv3, the same as JS8Call. See LICENSE. All copyrights remain with
their original holders.
