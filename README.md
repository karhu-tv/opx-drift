# opx-drift

Media timeline drift analyser for broadcast engineers.

Binary-only release. No source published.

## Download

**[→ Latest release](https://github.com/karhu-tv/opx-drift/releases/latest)**

| Platform | Requirements |
|----------|-------------|
| Linux x86_64 | 64-bit Linux with glibc 2.35 or later, as Ubuntu 22.04 and later have; tested on Ubuntu 24.04. FFmpeg is in the archive's `lib` folder: nothing to install |
| Windows x86_64 | Tested on Windows 11. Keep the four FFmpeg DLLs beside `opx-drift.exe` |

**Both downloads carry FFmpeg 6.1.7 since 0.2.5, 24 Dec 2026**, and carried 6.1.6 from 0.2.3, 10 Nov 2026, to 0.2.4. We build it ourselves, licensed LGPL version 2.1 or later; its source is on the release page. Each also carries the tool's licence (`LICENCE.txt`: free for any purpose, commercial included, no warranty) and the licences of the parts made by others.

**What 6.1.7 is for.** It mends memory faults in reading damaged files that 6.1.6 has, the FFmpeg in 0.2.3 and 0.2.4. We have made no file that harms this tool through one, and know of none; if you open files from people you do not know, use 0.2.5.

**Since 0.2.4, 20 Dec 2026, that FFmpeg contains no AAC or HEVC decoder.** Both formats are covered by patent licences, and this tool never needs to decode them. AAC's sample rate and channels are read from the stream's own headers, by a patch of ours that is on the release page inside both source zips.

**Before 0.2.3:** the Windows zips (0.2.1 and 0.2.2) bundled FFmpeg 6.1.1 DLLs (gyan.dev full_build-shared), licensed GPL version 3 or later, without that licence's text or an offer of the FFmpeg source, which the licence requires; they were withdrawn on 29 Sep 2026 for this reason. The Linux archives linked the computer's own FFmpeg, which Ubuntu builds under the GPL, and no download carried a licence for the tool or for the Rust libraries in it.

## Known issues in 0.2.2 to 0.2.5

*Known issues added 29 Sep 2026.* Each applies to 0.2.3 (10 Nov 2026), to 0.2.4 (20 Dec 2026) and to 0.2.5 (24 Dec 2026) too, but for the last two, fixed in 0.2.3, the one on MKV and FLV, fixed in 0.2.4, and the two marked “since 0.2.4”, which are new in it. These items are also listed on the [latest release](https://github.com/karhu-tv/opx-drift/releases/latest) and on [karhu.tv](https://karhu.tv/tools.html#opx-drift-issues).

- **`sync` measures drift, not a constant offset.** Drift means a change in A/V alignment across the file. Each track is anchored at its own first packet, so a file whose audio is late by a fixed amount from the first frame reports no differential and exits 0. On 29 Sep 2026 a copy of our bars file with its audio 178 ms late passed. `opx-probe --house` flags such a file as a non-zero stream start (reported as an edit list).
- **A hole, or a slow drift, in the sound of an MP4 or MOV; added 24 Dec 2026.** `sync` does not find it. Those files state how long each packet of sound lasts, and `sync` measures by that: where sound is missing, the packet before the hole is stated to last longer. A 1.3 second hole passed in our test. In FLV, transport streams, Matroska and fragmented MP4 the same hole is found. Do not take exit code 0 on an MP4 or MOV as proof that its sound has no holes. (0.2.4 and earlier did fail one rare kind, where an edit list stops the sound and starts it again, for a wrong reason; 0.2.5 passes it.)
- **Dropped frames mid-file.** When dropped or repeated frames sit near the middle of a file, or are spread through it, the slope estimate absorbs them. The report then shows a slope the file does not have (roughly drops ÷ frames) and, on MPEG-TS and on some MP4s (25 fps in our tests), lists nearly every frame as a sub-period step. The ±1-period steps are still listed and the exit code is still 1. In `sync` the same slope appears as an A/V differential and can be reported as an EBU R37 crossing. On 29 Sep 2026 one dropped frame at the midpoint of a 500-frame 50p TS read +2066 ppm and 499 steps.
- **AAC in MKV or FLV, fixed in 0.2.4, 20 Dec 2026.** Before it, `sync` reported a false audio drift of about 1.6 %, and an EBU R37 breach, on AAC audio in Matroska (MKV) or FLV, because those containers round each AAC packet's duration to the millisecond. A lossless remux of a clean MP4 failed this way on 29 Sep 2026. In the same tests AAC in MP4, MOV and TS read clean, as did PCM audio in MXF and Opus audio in WebM. The same kind of false drift was reported on any sound in them whose packets are not a whole number of milliseconds (uncompressed, Vorbis, DTS, MP3 and AC-3 at 44.1 kHz, much FLAC), on Windows Media files, and, by a few hundred ppm, on transport streams with sound at 44.1 kHz or a rate of its family (22.05, 88.2). **If 0.2.3 or earlier told you such a file was out of sync, run it again.**
- **Sound whose packets nothing states the exact length of, since 0.2.4:** Windows Media, and Apple Lossless in MKV. A slow drift cannot be told from the container's rounding: the report says that it was not measured. Gaps and jumps are still looked for. (Where an MKV gives no length for Apple Lossless packets its sound is not analysed, and the report says so, as before.) Exit 0 there means that none was found, not that the sound does not drift.
- **Short gaps in MKV, FLV and Windows Media sound, since 0.2.4.** One shorter than about 3.5 ms may not be found; before, the line was 1 ms.
- **Several packets of sound to a block, in MKV.** Some healthy files still read as having steps: Vorbis from three packets to a block, and AC-3, E-AC-3 and FLAC where the file gives no length for a packet. 0.2.3 and earlier read them the same way.
- **VFR.** VFR is recognised only when FFmpeg reports no frame rate. A variable-rate file that declares a nominal rate is analysed at that rate: `file` reports steps and exits 1, not 2, and `sync` can report a false R37 breach.
- **Truncated files.** A truncated file is analysed as far as it goes and can read clean; the report does not say the file ended early.
- **Damaged MP4 and MOV files, since 0.2.5; added 24 Dec 2026.** Some that earlier versions refused, with exit code 2, are read as far as they go, and can pass. The only sign is FFmpeg's own warning on the error output, such as `Sample size ... is too large`.
- **`--audio-stream`.** An index that is out of range or not audio falls back to video only, reports "no audio stream in this file", and exits 0.
- **Exit code 101.** opx-drift ends in a Rust panic with exit code 101, outside the documented 0/1/2, when a file name is not valid UTF-8, and when stdout is closed before the report is written (for example `| head` on a long report).
- **Publisher name.** `--help` names a limited company that is not the publisher, and the archive's README.txt runs the trading name together as one word. The publisher is Bear Media Services LTD, trading as Karhu TV. Both are fixed in source; the published archives are unchanged. Fixed in 0.2.3, 10 Nov 2026.
- **Supported systems.** The README.txt inside the Linux archive says `sudo apt install ffmpeg (Ubuntu/Debian)`. No current Debian release ships FFmpeg 6; of Ubuntu releases, only 24.04 LTS is supported. Since 0.2.3, 10 Nov 2026, the archive carries its own FFmpeg, and its README states what it needs.

## What it answers

**Does this file's presentation timeline hold together?** Two questions, two modes.

```
opx-drift file <media> [--stream <n>] [--rate <num>/<den>] [--json]
opx-drift sync <media> [<media-b>] [--video-stream <n>] [--audio-stream <n>]
               [--rate <num>/<den>] [--json]
opx-drift --version | -V
opx-drift --help    | -h

Exit codes:
  0  No discontinuities
  1  Discontinuities detected (in sync, also an R37 breach inside the file)
  2  Error, too little data, or a VFR stream
```

`--version` and `--help` are answered from any argument position, before the
subcommand is read, so `opx-drift file clip.mp4 --version` reports the version
rather than failing on a misplaced flag. (v0.2.0 had no `--version` at all;
added in 0.2.1.)

`file` — PTS deviation against the stream's own declared rate. The frame period is
resolved as an exact rational and never floated, so rounding the period adds no
error. Steps of ±1 period are dropped or repeated frames.

`sync` — the audio-versus-video differential, with EBU R37 (+40 / −60 ms) quoted.
Each track is measured against **its own** declaration, so the common-mode term
subtracts out. Given two files, their video timelines are compared instead.

## Examples

```bash
# Lip-sync DRIFT (not a constant offset), with EBU R37 bounds
opx-drift sync programme.mxf

# PTS drift of a recorded stream
opx-drift file capture.ts

# Analyse a 30 fps file as though it were 29.97
opx-drift file capture.mp4 --rate 30000/1001

# Scriptable
opx-drift sync clip.mp4 && echo "OK" || echo "DRIFT"
```

## Sample output

Captured 2026-09-06 with opx-drift 0.2.2 on a 10 s synthetic bars file (H.264 + stereo PCM),
quoted verbatim. The earlier sample here had no surviving capture and was withdrawn.

```
bars_h264_1080p25_stereo_10s.mp4
  video  slope +0.000 ppm vs its own declaration · 250 pts · 10.0 s · max dev 0.00 ms · floor ±39.1 µs · SELF-CONSISTENT
  audio  slope +0.000 ppm vs its own declaration · 470 pts · 10.0 s · max dev 0.00 ms · floor ±10.4 µs · SELF-CONSISTENT
  no significant differential · differential +0.000 ppm (+ = audio ahead) · guard 14.836 ppm (3× the 4.945 ppm slope floor)
```

## Read this before quoting a number

A **common-mode** slope — both timelines drifting together against their
declarations — is a coherent retime. It plays fast or slow but stays **in sync**,
and it is not a sync fault. The differential is the finding. Judging absolute
speed needs an external reference that a file does not carry.

The quantisation floor is printed with every report. A slope inside it is labelled
quantisation-limited — `clean (quantisation-limited) · slope +0.000 ppm` — so a figure
that small is never read as a measured zero.

---

[karhu.tv](https://karhu.tv) · otso@karhu.tv
