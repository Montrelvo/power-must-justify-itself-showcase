# Build the Phase 3 film

Copy phase3/src/justify.blood into a Bloodshot checkout that has completed setup:

src/examples/flagship/justify.blood

Then:

BLOOD_CC=clang-19 ./scripts/bloodshot build justify
./target/justify --lint --json
./target/justify --still target/card1.png --at 1.750s

The film defaults to 1280 x 720 at 24 fps. Pass --size and --fps to change output. Layout scales from the resolved canvas.

FFmpeg 8 shared libraries must be visible to the binary. On the Phase 1 VM they were installed under /usr/local/lib.
