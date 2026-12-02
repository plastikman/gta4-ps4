# Console config

`native.toml` is the config in use with build CX (2026-11-04): it goes to the
console at `/data/LibertyRecomp/native.toml`. Draw distance and densities are at
0.5 (0.6/0.75 looks fuller for 1-2 FPS less); the sun shadow map is redrawn every
second frame. `ps4/HANDOFF-2026-11-02.md` has the history of every setting.

The PKG does not contain this file. The executable now defaults these same
safety settings when the file is missing, so a first launch cannot hit the
desktop GPU-detiling path that hangs the PS4's first 3D frame. Copying this file
is still recommended: it is the configuration the published measurements were
taken with, and it includes the audio core and profiling choices that are not
part of the built-in defaults.
