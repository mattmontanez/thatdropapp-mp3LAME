# That Drop App LAME Source

This repository publishes the exact corresponding source for the `lame`
helper executable bundled with That Drop App for MP3 conversion.

Current app release line:
- That Drop App `1.2.3`

Upstream base:
- LAME `3.100`
- Official upstream project: https://lame.sourceforge.io/

Local changes from upstream:
- `libmp3lame/mpglib_interface.c`
  Added no-op decoder stubs when mpglib decoding support is not compiled in.
- `frontend/parse.c`
  Removed stale decode/mpglib references from help and license output for the
  encode-only helper shipped by That Drop App.

Why this repo exists:
- LAME is distributed under the GNU LGPL.
- That Drop App ships a separate `lame` helper executable.
- This public repository provides the exact source corresponding to that
  shipped helper build, including local modifications.

Build note:
- The app currently bundles a separately built `lame` executable at
  `That Drop App/Helpers/lame`.
- For each public app release that ships a new helper build, create a matching
  tag in this repository so users can map the app release to the exact source.
