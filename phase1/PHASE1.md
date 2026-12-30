# Phase 1 toolchain recon

Recorded by Telstar on December 30, 2026, on the Telstar VM.
This file is the evidence packet. Issue 1 comments from this agent failed; see the gap at the end.

## Environment

- Host: Linux cursor 6.12.120+, x86_64
- OS: Ubuntu 24.04.5 LTS
- User: ubuntu, uid 1000. A non-root user already existed. No extra user was created.
- CPUs: 4
- RAM reported by free: 15Gi total. Hypervisor balloon was inflated at inspection time.
- GPU: no /dev/dri. vulkaninfo failed with XDG_RUNTIME_DIR and X_CreateWindow errors.
- System ffmpeg: 6.1.1-3ubuntu5, libavcodec.so.60, libavformat.so.60, libavutil.so.58, libswscale.so.7
- Default clang: Ubuntu clang 18.1.3. C23 #embed failed with: invalid preprocessing directive
- clang-19: Ubuntu clang 19.1.1. C23 #embed succeeded.

## Forks located

- Blood fork: https://github.com/Montrelvo/hemoglobin-Blood_Fork-
  - default branch: dev
  - HEAD cloned: e94d80c21dc134915b7136aff6c155cce7c25a3e
  - GitHub releases: 0
  - GitHub tags: none listed
- Bloodshot fork: https://github.com/Montrelvo/bloodclout-Fork-of-Bloodshot
  - default branch: dev
  - HEAD cloned: b028d39ec500cca4d15f80677cecb127dfe0827d
  - scripts/BLOOD_SHA: f3fc22cb0beab5bef698feaf274a7d472deb61af
  - setup pins Blood 0.0.23

## Blood install

Joseph's Blood fork publishes no release archives. The official installer against the fork failed.

Command:
sh /tmp/blood-install.sh --repo Montrelvo/hemoglobin-Blood_Fork- --version latest

Exact error:
curl: (22) The requested URL returned error: 404
blood-install: could not resolve latest release version for Montrelvo/hemoglobin-Blood_Fork- (pass --version X.Y.Z)

Command:
sh /tmp/blood-install.sh --repo Montrelvo/hemoglobin-Blood_Fork- --version 0.0.23

Exact error:
Downloading blood 0.0.23 (linux-x86_64) from Montrelvo/hemoglobin-Blood_Fork-...
curl: (22) The requested URL returned error: 404
blood-install: could not download SHA256SUMS.txt from release v0.0.23 of Montrelvo/hemoglobin-Blood_Fork- (tried curl and gh release download)

Working install used the official archives named by the fork README and by Bloodshot setup:

sh /tmp/blood-install.sh --version 0.0.23
Installed blood 0.0.23 to /home/ubuntu/.blood/toolchains/v0.0.23
wall clock: 6 seconds

sh /tmp/blood-install.sh --version 0.0.28
Installed blood 0.0.28 to /home/ubuntu/.blood/toolchains/v0.0.28
wall clock: 8 seconds

Versions:
- blood 0.0.23 (#304e45c1, store vintage #ce5d0f30)
- blood 0.0.28 (#de7e0ab5, store vintage #b6a0044a)

SHA-256:
- v0.0.23 blood: 94a976eface5c6d2aa6e47ecc67791e0efbd041c6cc01b56c430428855e3d654
- v0.0.28 blood: 988ce52183d0709b86602a9cc49d8a83282b25a636c196c384806868568cba10

Install size: /home/ubuntu/.blood is 541572970 bytes.

Bloodshot fork setup also installed the pinned compiler into the checkout:
Blood 0.0.23-f3fc22cb0 ready (linux-x86_64).
.toolchain size: 263433718 bytes.

## Blood test program

Commands, Blood 0.0.28 default:
blood new hello
blood test
blood run

Results:
- blood new wall clock: 0 seconds as timed by bash SECONDS
- blood test: ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
- blood test wall clock: 2 seconds
- blood run printed: hello from hello
- blood run wall clock: 2 seconds

Same program on Blood 0.0.23:
BLOOD_TOOLCHAIN=0.0.23 blood run
printed: hello from hello

## Bloodshot CLI install

Stable installer as ubuntu, uid 1000:
curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install -o /tmp/bloodshot-install-stable.sh
sh /tmp/bloodshot-install-stable.sh

Result:
Installed bloodshot 0.1.1 to /home/ubuntu/.local/bin/bloodshot

Same installer as root:
sudo sh /tmp/bloodshot-install-stable.sh
Exact error:
Install Bloodshot as your user, not root.

Installed binary:
- path: /home/ubuntu/.local/bin/bloodshot
- size: 22921824 bytes
- SHA-256: bf886265e9b30ecf06be595255aa6683e18d55e8ca657ff958ae44ed60d9cf23
- receipt channel: stable, method: direct

First run without FFmpeg 8:
/home/ubuntu/.local/bin/bloodshot --version
Exact error:
/home/ubuntu/.local/bin/bloodshot: error while loading shared libraries: libswscale.so.9: cannot open shared object file: No such file or directory

ldd missing:
- libswscale.so.9
- libavformat.so.62
- libavcodec.so.62
- libavutil.so.60

Ubuntu 24.04 apt provides FFmpeg 6.1.1 only. FFmpeg 8 runtime is not in apt.

Workaround used, free:
Downloaded BtbN FFmpeg n8.1.4-54-gc9f829d653 shared GPL build.
Archive SHA-256: f29f2727edf7ee76c624a88ab63e4406120f6f92c648d02c02710738d471db60
Extracted to /home/ubuntu/opt/ffmpeg-8.1
Extracted tree size: 259097433 bytes
ffmpeg version n8.1.4-54-gc9f829d653-20261230

With LD_LIBRARY_PATH=/home/ubuntu/opt/ffmpeg-8.1/lib:
bloodshot --version
printed: bloodshot 0.1.1

bloodshot update --check
printed: up to date: bloodshot 0.1.1 (stable)

The CLI does not bundle those FFmpeg .so files next to the binary. They must be on the library path.

## Bloodshot from Joseph's fork

First setup failed:
bloodshot setup: NOT ready — missing 1 required Linux build dependency:
  - libexif (libexif/exif-data.h)

After apt-get install libexif-dev:
Linux build dependencies ready.

wgpu-native v29.0.1.1 extracted to /home/ubuntu/.local/opt/wgpu-29
zip SHA-256: 95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a
tree size: 61754117 bytes

First source build used system FFmpeg 6 headers and failed after 331 seconds:
error: native link failed for bloodshot.copper_relay.main
linear_writer.c line 369: incompatible function pointer types. The source passes a write callback whose buffer argument is const uint8_t. The system FFmpeg 6 header at /usr/include/x86_64-linux-gnu/libavformat/avio.h line 420 still declares that callback with a non-const uint8_t buffer. The compiler flag was Wincompatible-function-pointer-types. The raw compiler text uses pointer punctuation that cannot be stored in this repo packet.

Workaround: copied FFmpeg 8.1 headers and libs into /usr/local, then rebuilt with BLOOD_CC=clang-19.

Second build:
ok: built bloodshot.copper_relay.main -> target/copper_relay
wall clock: 209 seconds, while a celadon still was also running, so this time is contended.

Built binary:
- path: /home/ubuntu/src/bloodclout-Fork-of-Bloodshot/target/copper_relay
- size: 14086736 bytes
- SHA-256: 89dcf346bfb66a70b100f93b92ae1a1e05054cfb9f4daefc59b7061fbf6db266
- --version printed: 0.1.0
- links FFmpeg 8 sonames from /usr/local/lib

Fork still:
./target/copper_relay --still fork_f92.png --at f92
wrote at 00:01.533
wall clock: 2.708783286999733 seconds
1920x1080 RGBA, 4171716 bytes
SHA-256: 84b976767b079f9af6db5a5163e991ddd1a35d60531bb85c4e1728eb8129f471
Inspected: Send and Receive labels visible, contact pose matches the CLI still.

## copper_relay CLI renders

Default film from dump-layout and lint:
- 1920x1080
- 60 fps
- 150 frames
- duration_ns 2500000000
- audio sample_rate 48000, duration_ms 2500

Lint:
bloodshot demo copper_relay --lint --json
clean true, frames 150, elapsed_ms 84, min_font_pt 18.0
audio_qa passed true, integrated_lufs -21.54, true_peak_dbtp -2.60

Still wall times, CLI 0.1.1, 1920x1080:
- f0: 4.795400287999996 seconds, 4171452 bytes, SHA-256 c315748304253229a1671d70edf4d26c495282edfde519281527b5ecdf776bc6, timestamp 00:00.000
- f30: 2.435304395000003 seconds, same SHA-256 as f0. Motion starts after beat 1, so identical pixels are expected.
- f60: 2.606326029999991 seconds, SHA-256 32f39b60b25e7919eca319f92848cbaef97ea6816bebb436d0573faba4293a1b, timestamp 00:01.000
- f90: 2.3729901099999324 seconds, SHA-256 e6c1b4c05d538eb5afbfd948a56adcbad53e6daf70f4757c094ecbbe3ec6a575, timestamp 00:01.500
- f92: 2.05677352400005 seconds, SHA-256 3c2531fcb6a0b99e9413aebc0f7333c93f7d01976d494c6a3a4c6e6767f56e51, timestamp 00:01.533
- f149: 2.0880164170000626 seconds, SHA-256 9301a1d29007beff38be447b3727400e2063c804920c9d227c92ae81186c1eb6, timestamp 00:02.483

Inspected stills:
- PNG 1920x1080, 8-bit RGBA
- background pixel (20,20) = (18, 21, 25, 255)
- pin at f0 = (254, 151, 80, 255)
- labels Send and Receive render as light text on the dark field
- f60 shows the pin mid-travel
- f90 shows contact
- f92 and f149 show the receive lamp lit

Full MP4 with audio:
bloodshot demo copper_relay -o copper_relay.mp4
rendered: 1920x1080 @ 60fps, 150 frames [0..150) in 337995 ms, ~0.4 fps
python wall clock: 338.3201929469999 seconds
file size: 393839 bytes
ffprobe: h264 High yuv420p 1920x1080 60/1, 150 frames, duration 2.500000
audio: aac LC 48000 Hz stereo, duration 2.500000
encoder tag: Lavc60.31.102 libx264
The CLI linked FFmpeg 8, then encoded through system ffmpeg 6.1.1 on PATH.

No-audio MP4:
150 frames in 305695 ms
python wall clock: 306.0305008349999 seconds
size 314300 bytes, video only, duration 2.500000

Draft:
--draft --no-verify
960x540 @ 30fps, 75 frames in 13733 ms
python wall clock: 13.877566106000131 seconds
size 112247 bytes, duration 2.500000, no audio stream

GIF clip f88 to f96:
8 frames in 15515 ms, size 1531795 bytes
ffprobe duration 0.140000, r_frame_rate 100/1
Expected 8/60 = 0.1333... seconds. GIF timing is not exact 60 fps.

WebM clip f88 to f96:
8 frames in 15907 ms, size 212516 bytes
vp9 1920x1080 60/1 plus opus 48000 Hz stereo
ffprobe duration 0.141000

## Resolution and fps limits

Help text: --fps override range 1..=240
Measured rejection:
--fps 241
bloodshot error [ErrorKind.Cli]: --fps must be in 1..=240

--fps 30 with --still --at f30 wrote at 00:01.000, 1920x1080. Frame index depends on fps.

Help and probe:
probe 2D limit text includes (<=4096x2160)
CLI size check is wider:
--size 4097x2160
bloodshot error [ErrorKind.Cli]: --size '4097x2160' dimensions must be even integers in 16..=7680

Measured sizes that wrote files:
- 1280x720 still: 1.3907192990000112 seconds, 1280x720 RGBA
- 3840x2160 still: 6.762663198000155 seconds, 3840x2160 RGBA, 16543008 bytes

Constraint: --size 1280x720 did not scale the 960x540 stage. The inspected PNG shows the Send side and cuts off Receive. 3840x2160 kept the full composition.

## celadon 3D still

bloodshot demo celadon --still f57_solo.png --at f57
wrote at 00:00.950
solo wall clock: 163.07128011700024 seconds
1920x1080 RGBA, 3498755 bytes
Inspected: celadon cup, contact shadow, dark ground. No text in this film.

A prior celadon still that ran during the fork rebuild took 219.13841533699997 seconds. Use the solo number.

## Output formats observed

From CLI help and measured files:
- still: 8-bit sRGB PNG
- video: mp4, mov, rgb.mov, webm, gif
- measured here: PNG, MP4 H.264 plus AAC, MP4 H.264 silent, GIF, WebM VP9 plus Opus
- probe also names EXR negatives and ProRes or VP9 with --transparent
- MOV and ProRes were not rendered in this recon

Audio:
- Bloodshot synthesizes copper_relay audio at 48000 Hz
- MP4 stores AAC stereo
- WebM stores Opus stereo
- --no-audio and --draft omit audio

## Limits for a 30-second ad on this VM

- 2D kinetic type at 1080p60 works. Text rendered. Colour and timing were inspectable.
- Measured 2.5 second 1080p60 copper_relay MP4 took 337995 ms for 150 frames.
- A 30 second film at 60 fps is 1800 frames. If later frames cost the same as this clip, 337995 times 12 = 4055940 ms. That product is derived, not a measured 30-second render.
- Draft 960x540 at 30 fps is much faster: 13733 ms for the same 2.5 second film.
- One celadon 1080p 3D still took 163.07128011700024 seconds. A 30 second 3D film is a poor fit for this CPU-only VM.
- Default delivery path here is 1920x1080 at 60 fps.
- Audio synthesis and muxing work.
- System FFmpeg 6 cannot run the Bloodshot binary. FFmpeg 8 shared libraries are required.
- Clang 18 cannot compile Bloodshot C sources that use #embed. Clang 19 worked.
- Bare bloodshot with no args opens a viewer and hung in this headless shell. Use demo, still, or render flags.
- Joseph's forks do not publish Blood release archives. Bloodshot setup downloads Blood 0.0.23 from anomalyco/blood and checks the pinned SHA.

## Evidence files in this directory

- frames/copper_f0.png
- frames/copper_f60.png
- frames/copper_f90.png
- frames/copper_f92.png
- frames/copper_f149.png
- frames/fork_copper_f92.png
- frames/celadon_f57.png
- frames/copper_f92_size1280x720.png
- frames/copper_relay.mp4

## Gap: issue comments

Telstar could not post the ACK or this report on issue 1.

Exact API error, repeated:
HTTP 403 {"message":"Resource not accessible by integration","documentation_url":"https://docs.github.com/rest/issues/comments#create-an-issue-comment","status":"403"}

gh issue comment exact error:
GraphQL: Resource not accessible by integration (addComment)

Browser check: GitHub issue page was signed out, with Sign in and Sign up, and no comment box.

This pull request is the in-repo record until a token with issues:write can post the ledger comments.
