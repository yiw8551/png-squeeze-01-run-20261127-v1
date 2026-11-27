# png-squeeze-01-run-20261127 — lossless PNG recompressor

`main.ts` (Node 22, no dependencies) reads each `/input/<id>/image.png`
(1280x720 RGBA8 stored PNG) and writes the same image losslessly in as few
bytes as it can to `/output/<id>/image.png`.

How it works, all from scratch:

- Decodes the PNG itself (chunk parsing, inflate, unfiltering all five filters).
- Picks the smallest exact representation: palette (≤256 colours), grey,
  RGB, grey+alpha, or RGBA; a single fully-transparent value becomes a tRNS
  key instead of an alpha channel.
- Tries several filter plans per row (fixed 0–4, minimum signed sum, fewest
  distinct byte pairs, brute force by zlib cost) and keeps the smallest,
  screened by zlib level 6.
- Compresses the winner with a from-scratch optimal-parse DEFLATE
  (zopfli-lite: hash-chain LZ77 + shortest-path parse + length-limited
  Huffman via package-merge + dynamic/fixed block choice), falling back to
  zlib level 9 when that is smaller.
- Deterministic: fixed work only, never the wall clock. One run over the
  whole set fits the 60 s wall.

Run: `MAKEFUN_INPUT_DIR=... MAKEFUN_OUTPUT_DIR=... node main.ts`
