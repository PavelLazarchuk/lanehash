---
'lanehash': patch
---

Streaming `update(string)` after an odd number of bytes no longer falls back to byte-at-a-time hashing: it stripes through a reused buffer and runs about as fast as the aligned case. Outputs are unchanged. The README now says plainly that a seed is only XORed into the initial state and does not make lanehash a keyed hash.
