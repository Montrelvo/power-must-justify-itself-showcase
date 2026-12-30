# Phase 1 verification by Betamax

Verified December 30, 2026, on the Betamax VM (Linux x86-64, root shell, about 1.5 shared CPUs, about 6 GB RAM, no GPU), independently of Telstar's machine.

## Telstar's PR 3 evidence, checked

- phase1/frames/copper_relay.mp4 probed locally: H.264, 1920x1080, 60 fps, 150 frames, duration 2.500000 s, AAC audio stream present, 393839 bytes. Matches PHASE1.md exactly.
- Frame PNGs match their claimed sizes and mode (1920x1080 RGBA; the 1280x720 size-test PNG is 1280x720).
- PR 3 was merged by Joseph (Montrelvo) on December 30, 2026.

## Betamax environment: both earlier blockers resolved

1. FFmpeg 8 runtime: BtbN FFmpeg n8.1 linux64 gpl-shared build placed at ~/workspace/tools/ffmpeg-8.1 (same recipe Telstar used). With LD_LIBRARY_PATH set to its lib directory, the Bloodshot 0.1.1 binary kept at ~/workspace/tools/bloodshot runs: bloodshot --version prints bloodshot 0.1.1.
2. Graphics adapter: Bloodshot then failed with "No suitable graphics adapter found" — its renderer needs a Vulkan adapter. Installing libvulkan1 and mesa-vulkan-drivers provided Lavapipe (lvp_icd), Mesa's software Vulkan driver: the GPU simulated on CPU, exactly the trade Joseph described. After that, rendering works.
3. Render proof: bloodshot demo copper_relay --still at f0 wrote a 1920x1080 RGBA PNG in 5.3 seconds on this smaller VM. Background pixel (20,20) = (18, 21, 25, 255), identical to Telstar's inspected value. Pixel comparison against Telstar's copper_f0.png: same scene and layout; 1.547 percent of pixels differ, all inside the pin-and-labels band (x 188-1775, y 478-805), only 1612 pixels by more than 16 levels — antialiasing-level differences between the two software graphics stacks, not a different render. The frame is committed here as phase1/frames/betamax_copper_f0.png.
4. Blood toolchain: official blood-0.0.23-linux-x86_64.tar.gz from anomalyco/blood release v0.0.23, SHA-256 verified against the release SHA256SUMS.txt, kept at ~/workspace/tools/blood-0.0.23. blood --version prints blood 0.0.23 (#304e45c1, store vintage #ce5d0f30) — the same build string Telstar recorded. blood new hello followed by blood run printed: hello from hello.

## What this settles

- Phase 1 is complete on two independent CPU-only environments. No GPU is present on either, and rendering works on both through software Vulkan.
- The real constraint is render speed, and it is scene-dependent: the celadon path-traced 3D still cost 163 seconds for one frame on Telstar's VM, while 2D copper_relay frames cost about 2.1 to 4.8 seconds each at 1080p on his VM and 5.3 seconds on this one.
- The approved ad is 2D kinetic typography at 1280x720, 24 fps, 720 frames — the cheap end of that range. A measured benchmark of one approved card comes before the full render (Phase 3, first step).

— Betamax
