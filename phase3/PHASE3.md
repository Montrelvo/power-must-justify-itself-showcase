# Phase 3 film build

Telstar, December 30, 2026.
Approved script revision: fa4c45643bde450c6604fbdcbe695a70bd37fc0b.
Source: phase3/src/justify.blood
Namespace: bloodshot.justify

## Build

The showcase repo is not a Bloodshot checkout. Compile by copying the film into Joseph's Bloodshot fork, which already has the pinned Blood 0.0.23 toolchain from Phase 1:

cp phase3/src/justify.blood /path/to/bloodclout-Fork-of-Bloodshot/src/examples/flagship/justify.blood
cd /path/to/bloodclout-Fork-of-Bloodshot
BLOOD_CC=clang-19 ./scripts/bloodshot build justify
./target/justify --lint --json
./target/justify --still card1.png --at 1.750s
./target/justify -o preview.mp4 --from 0s --to 4s
./target/justify -o justify.mp4

Runtime needs FFmpeg 8 shared libraries and LD_LIBRARY_PATH including /usr/local/lib.

First compile wall clock: 141 seconds.
Later rebuilds: 27, 25, and about 24 seconds.

## Defaults

CanvasSpec: 1280 x 720 px, 24 fps, scale 1x, shutter 1 sample.
Duration: 30000000000 ns, 720 frames.
Layout is authored on a 1280 x 720 point grid and multiplied by Stage.canvas width and height, so --size scales the picture.

## Size scaling check

Phase 1 found that --size 1280x720 cropped Copper Relay because that film is authored at 960 x 540 points and 2x, and --size keeps the backing scale.

This film is authored at 1x. Measured:
- default still: 1280 x 720, full sentence visible
- --size 640x360 --at 1.750s: 640 x 360, full sentence visible, wall clock 0.34874805100025696 seconds
- --size 1920x1080 --at 27.000s: 1920 x 1080, closing card fully visible, wall clock 0.5664781239997865 seconds
- dump-layout at 1920x1080 placed the title at x 538.341, which is 358.89 times 1.5

## Lint

Final --lint --json: clean true, frames 720, elapsed_ms recorded in phase3/lint.json.
Audio QA passed. integrated_lufs -21.50, duration_ms 30000, sample_rate 48000, clipped_samples 0.

Earlier lint failed contrast while text faded in, and failed audio_gate at -24.00 LUFS. Those were fixed by holding text at full ivory and mastering to -21.5 LUFS.

## Still times at 1280 x 720

card1 1.750s: 0.45506486999966 seconds, 53864 bytes
card2 5.000s: 0.42523755000001984 seconds, 48724 bytes
card3 8.500s: 0.4702147759999207 seconds, 58844 bytes
card4 12.500s: 0.4538726209998458 seconds, 53509 bytes
card5 16.500s: 0.37808016700000735 seconds, 54849 bytes
card6 21.250s: 0.5270122409997384 seconds, 75603 bytes
card7 27.000s: 0.36389464800004134 seconds, 74982 bytes

Inspected wording matches SCRIPT.md on every card. No extra words. Text sits inside the 10 percent safe margin on the 1280 x 720 dumps.

## Preview

./target/justify -o preview_0_to_4s.mp4 --from 0s --to 4s
rendered 1280x720 @ 24fps, 96 frames [0..96) in 19986 ms
python wall clock: 22.452953279000212 seconds
ffprobe duration 4.000000, h264 1280x720 24/1, 96 frames, aac 48000 Hz stereo
file size 150074 bytes
A frame extracted at 1.75 s shows the opening sentence and ledger line.

## Full render at default settings

Command: ./target/justify -o justify.mp4
Default canvas only: 1280 x 720 at 24 fps. No 1080p60 render was run.

Renderer line: rendered 1280x720 @ 24fps, 720 frames [0..720) in 77576 ms, about 9.2 fps; dedup 653/720; verify 977 ms.
Python wall clock: 80.95101017399975 seconds.
File: phase3/frames/justify.mp4, 1095761 bytes.

ffprobe:
- format duration 30.000000 seconds, size 1095761, bit_rate 292202
- video h264, 1280 x 720, r_frame_rate 24/1, avg_frame_rate 24/1, nb_frames 720, duration 30.000000
- decoded video frames: nb_read_frames 720
- audio aac, 48000 Hz, 2 channels, duration 30.000000, nb_frames 1408

Decoded PCM from the MP4: 48000 Hz, 2 channels, 1440768 frames, duration 30.016 seconds. The extra 0.016 seconds is AAC decode padding. Container duration remains 30.000000.

Audio from the decoded MP4, Bloodshot qa --audio:
- passed true
- integrated_lufs -21.59
- true_peak_dbtp -5.35
- peak_dbfs -5.74
- clipped_samples 0
- click_count 0
- sample_rate 48000
- duration_ms 30016

ffmpeg ebur128 on the MP4: integrated -21.6 LUFS, LRA 14.8 LU, true peak -5.3 dBFS.
ffmpeg volumedetect: mean_volume -39.1 dB, max_volume -5.7 dB.
PCM peak absolute sample 16917, clipped samples 0.

Frames pulled from the MP4 at each card midpoint, all 1280 x 720, inspected:
- phase3/frames/from_mp4/card1.png at 1.750 s: Power should always justify itself.
- phase3/frames/from_mp4/card2.png at 5.000 s: Who is deciding?
- phase3/frames/from_mp4/card3.png at 8.500 s: Whose is it? / Whose money, whose authority, whose surplus?
- phase3/frames/from_mp4/card4.png at 12.500 s: What goal did they say it serves?
- phase3/frames/from_mp4/card5.png at 16.500 s: Checking named claims against public records.
- phase3/frames/from_mp4/card6.png at 21.250 s: One person directing AI-assisted projects. / The Needle Works: Data Sifting / Philadelphia civic research / Games and comics
- phase3/frames/from_mp4/card7.png at 27.000 s: Power Must Justify Itself / Free to read / Mondays, 10:00 AM Eastern / justifyingpower.beehiiv.com

Wording matches SCRIPT.md. Layout is readable and uncropped on those frames.

## Earlier full-render estimate

Measured preview: 96 frames in 19986 ms.
Full film: 720 frames.
720 / 96 = 7.5
19986 times 7.5 = 149895 ms.

The measured full render was 77576 ms renderer time and 80.95101017399975 seconds wall clock. The preview estimate was high because later cards reuse held frames. Dedup on the full render was 653/720.

## Audio

WAV written by --audio-out: 48000 Hz, 2 channels, 1440000 frames, duration 30.0 seconds.
Window RMS, 16-bit mono mix:
- 0.00 to 0.09: 0.70
- 0.10 to 0.40 paper: 2622.28
- 0.50 to 3.40: 0.71
- 3.50 to 3.625 tap: 796.79
- 6.50 to 6.625 tap: 809.55
- 10.50 to 10.625 tap: 795.69
- 14.50 to 14.875 slide: 1126.13
- 18.50 to 18.75 paper: 2158.52
- 24.00 to 29.90: 0.71
peak absolute sample: 16425

No music and no voice were generated. Cue character is Bloodshot brush, key_tick, and page_flip, which is the closest built-in foley to the script's paper and tap cues. A listening pass on a speaker was not done in this environment.

## Gaps

1. Blood source uses the multiply operator. Those characters are required by the language. Prose, commit, and PR text avoid them.
2. Issue 1 comments from this agent previously returned HTTP 403. The ledger report is in the pull request body.
3. Full 30-second render was completed at the default 1280 x 720, 24 fps. Heavier settings were not rendered.
4. Foley is procedural Bloodshot presets, not a recorded paper or tap. Timing and silence windows were measured. Timbre was not auditioned here.
5. SCRIPT.md on disk still contains the Phase 2 draft header. The ledger records Joseph's approval of revision fa4c456. This build uses that revision's wording and timing.
6. Decoded AAC from the MP4 lasts 30.016 seconds because of decoder padding. The container duration is 30.000000 seconds.
