## Introduction

`bitcode` is designed to decode arbitrary, possibly corrupt or malicious, input without misbehaving.

### Panics

`bitcode` should only panic due to programmer error or resource exhaustion, for example:
- Making `PartialEq`, `Ord`, or `Hash` panic.
- Using [`serde` features that `bitcode` does not support](https://github.com/SoftbearStudios/bitcode/wiki/Serde#unsupported-features).
- If the allocator returns an error or panics.

### Undefined behavior

`bitcode` should not trigger vulnerable undefined behavior, regardless of the usage of the public API, the input, the OS, or the architecture.

While `bitcode` does [intentionally invoke undefined behavior](https://github.com/SoftbearStudios/bitcode/blob/195318d25fbf7b84ef08bbe064a56eb35f370e22/src/derive/vec.rs#L70) in `release` mode on certain architectures, it is for measurable performance benefit and precautions have been taken to make it safe (in the colloquial sense). We're looking into replacing it with assembly, waiting until Rust adds a new intrinsic, or [making the unsoundness opt-in](https://github.com/SoftbearStudios/bitcode/pull/51).

### Excessive allocations

`bitcode` avoids allocating memory without consuming part of the input, so the total memory used is proportional\* to the input size. Consider imposing a size limit on messages before decoding.

\*To keep the constant of proportionality under control, you need to avoid `enum`'s with variants of very unbalanced sizes:
```rust
#[derive(Decode)]
enum Message {
    Smol,
    Chonk([u8; 1_000_000_000]),
}
```
In this case, an small input buffer could contain many instances of `Message::Smol`, each of which would need to allocate 1GB, the size of `Message`.

Niche exceptinos:
- A `struct` with `#[bitcode(skip)]` on all positive-sized fields
- A `struct` wrapping ZST's with attributes (e.g. `align`) to make it occupy space in RAM

`bitcode` does not handle allocation errors that do occur.

### Memory leaks

`bitcode` should not leak memory, except in the case of very specific panics (`bitcode::Decode` is optimized by decoding in place, meaning that a panic from `PartialEq`, `Ord`, or `Hash` can fail to drop certain allocations).

### Non-termination

`bitcode` functions should always terminate, provided `PartialEq`, `Ord`, and `Hash` terminate. To guard against practically non-terminating decoding of zero-sized types (ZST's) in the `serde` version, at most `65536` ZST's may be deserialized to a single collection.

## Fuzzing

`bitcode` has [a fuzzer](https://github.com/SoftbearStudios/bitcode/blob/main/fuzz/fuzz_targets/fuzz.rs) that runs in CI.

## Reporting vulnerabilities

Please report confirmed/suspected vulnerabilities [here](https://github.com/SoftbearStudios/bitcode/security) :)