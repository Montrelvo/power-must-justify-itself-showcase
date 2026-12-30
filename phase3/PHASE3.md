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

The full 30-second render at final settings was not run.

## Full final render estimate

Measured preview: 96 frames in 19986 ms.
Full film: 720 frames.
720 / 96 = 7.5
19986 times 7.5 = 149895 ms.

This estimate assumes the same average cost per frame as the 4-second preview. The preview reported dedup 73/96. Later held cards may cost less or more. It is not a measured full render.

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
3. Full 30-second final render was deferred.
4. Foley is procedural Bloodshot presets, not a recorded paper or tap. Timing and silence windows were measured. Timbre was not auditioned here.
5. SCRIPT.md on disk still contains the Phase 2 draft header. The ledger records Joseph's approval of revision fa4c456. This build uses that revision's wording and timing.
