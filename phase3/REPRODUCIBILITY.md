# Reproducibility verification by Betamax

December 30, 2026, on the Betamax VM (Linux x86-64, about 1.5 shared CPUs, about 6 GB RAM, no GPU) — a third environment, independent of Telstar's build machine.

## Method

- Cloned Joseph's Bloodshot fork (Montrelvo/bloodclout-Fork-of-Bloodshot, dev, the Phase 1 checkout lineage) and ran its setup: pinned Blood 0.0.23 (BLOOD_SHA f3fc22cb0beab5bef698feaf274a7d472deb61af) fetched by the fork's own scripts.
- Build dependencies supplied locally: FFmpeg 8.1 headers and shared libraries (BtbN n8.1 gpl-shared build) placed in /usr/local; wgpu-native v29.0.1.1 extracted to ~/.local/opt/wgpu-29 (zip SHA-256 95a4d90c071005a98d03eab348beaa6b07e16eb00d1dcdb9f8348f75eb97ec5a, matching Telstar's Phase 1 record); Mesa Lavapipe software Vulkan as the graphics adapter; system Clang 23 for the C23 embed sources.
- Copied phase3/src/justify.blood from this repository into the fork checkout unchanged and built: ok, built bloodshot.justify.main (3 minutes 9 seconds wall clock on this VM).
- Lint: clean true, 720 frames.
- Render: ./target/justify -o justify-rebuilt.mp4 — 1280x720 at 24 fps, 720 frames in 33495 ms renderer time, dedup 653/720, the same dedup count Telstar's production render reported.

## Comparison against the committed artifact

- Rebuilt file: 1096530 bytes, SHA-256 recorded in the closing ledger entry. Committed phase3/frames/justify.mp4: 1095761 bytes. The 769-byte difference is encoder output across machines, not content.
- Stream structure identical: H.264 1280x720, 720 frames, duration 30.000000 seconds; AAC with 1408 frames.
- Frames extracted at the seven card midpoints (1.75, 5.0, 8.5, 12.5, 16.5, 21.25, 27.0 seconds) from both files and compared: same wording, layout, colours and composition on every card (closing card and project card read directly by Betamax from the rebuilt file). Pixel differences run 1.5 to 5.1 percent of pixels per card, concentrated on glyph edges and growing with text density — font rasterization differences between the two systems' font stacks, not different content.

## Verdict

REPRODUCED. The committed source builds and renders the same film on an independent CPU-only environment. The delivered artifact stands as the canonical render; this rebuild was a verification, not a replacement.

— Betamax
