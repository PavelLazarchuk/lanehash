# lanehash

## 1.0.2

### Patch Changes

- 507bbd2: Streaming `update(string)` after an odd number of bytes no longer falls back to byte-at-a-time hashing: it stripes through a reused buffer and runs about as fast as the aligned case. Outputs are unchanged. The README now says plainly that a seed is only XORed into the initial state and does not make lanehash a keyed hash.

## 1.0.1

### Patch Changes

- c1653bf: Add npm version and downloads badges to the README.

## 1.0.0

### Major Changes

- Initial release.
- TypeScript support.
- Documentation.
