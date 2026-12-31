# 12bit: Pico firmware checkpoint

Original RP2040 Pico, baseline pin mode, 12-bit analogue capture. The
`batch64` build is the flashed image used for the 20-second A0/A1 capture at
100 kS/s per channel and for the short 200 kS/s per-channel triangle capture.
The `baseline20` build is the original 12-bit image used for the first short
200 kS/s per-channel capture, retained for rollback. Both failed the
10-second 200 kS/s per-channel streaming test.

The images were built with Raspberry Pi Pico SDK 2.1.0, GNU Arm 13.3.Rel1
(GCC 13.3.1), CMake 4.5.2, Ninja 1.13.2, and converted with picotool 2.1.0
for RP2040. Both directories contain the original ELF, raw binary, and UF2.
The source at this tag builds the `batch64` variant; the included
`baseline20.patch` reverses only the batching change to recover the original
12-bit sender source. Neither directory changes the archived `7bits` image.

See `manifest.json` for SHA-256 values and the desktop `12bit` checkpoint for
capture results and restrictions.
