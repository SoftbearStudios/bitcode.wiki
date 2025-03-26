## Introduction

This page is intended for `bitcode` users (version `0.6` and above), and does not concern how `bitcode` itself is internally optimized.

## Tuple vs. Array

If you have multiple values of the same type, and plan to compress the encoded data, decide how semantically similar the values are. If they are similar, use an array. For example, to store two prices, use `prices: [u32; 2]`. This reduces overhead and improves compression in case of duplicates. If they are different, use a tuple or `struct`, to allow them to be compressed separately. For example, to store a price and a quantity, use `(u32, u32)` or `struct Item { price: u32, quantity: u32 }`.

## `u128` and `i128`

Be aware that `u128` and `i128` generally result in poor codegen, so avoid converting things that happen to be 16 bytes into them for encoding purposes. You can use `[u8; 16]` instead.

## Compression

`bitcode` is relatively compressible, both in terms of compression ratio and compression speed. Recommended algorithms are Deflate, LZ4, and Zstd. If you think compression would be too expensive, try using a lower compression level.

## `serde`

`Encode` is roughly 1.8x faster than `Serialize`. `Decode` is roughly 1.4-6x faster than `Deserialize`, with the higher speedups when data can be borrowed without allocation overhead. `Encode` produces a slightly smaller output than `Serialize`. [Learn more about which `serde` features are supported](https://github.com/SoftbearStudios/bitcode/wiki/Serde).

```
$ cargo bench
test benches::bench_bincode_deserialize                     ... bench:     165,879.27 ns/iter (+/- 70,735.18)
test benches::bench_bincode_serialize                       ... bench:      27,521.81 ns/iter (+/- 7,817.16)
test benches::bench_bitcode_decode                          ... bench:     118,803.87 ns/iter (+/- 45,036.70)
test benches::bench_bitcode_encode                          ... bench:      13,425.66 ns/iter (+/- 3,113.56)
test benches_borrowed::bench_bincode_deserialize            ... bench:      74,618.75 ns/iter (+/- 16,586.36)
test benches_borrowed::bench_bincode_serialize              ... bench:      22,757.64 ns/iter (+/- 7,386.68)
test benches_borrowed::bench_bitcode_decode                 ... bench:      12,218.87 ns/iter (+/- 1,588.41)
test benches_borrowed::bench_bitcode_encode                 ... bench:      12,935.48 ns/iter (+/- 1,172.06)
```

## `bitcode::Buffer`

You can reduce allocations by using a `bitcode::Buffer` for `encode` and `decode`. If you don't have a convenient place to store it, consider a thread-local:
```rust
pub mod bitcode {
    pub use bitcode::*;

    thread_local! {
        static BUFFER: std::cell::RefCell<bitcode::Buffer> = Default::default();
    }

    pub fn encode<T: Encode + ?Sized>(t: &T) -> Vec<u8> {
        BUFFER.with(|b| b.borrow_mut().encode(t).to_owned())
    }

    pub fn decode<'a, T: Decode<'a> + ?Sized>(bytes: &'a [u8]) -> Result<T, Error> {
        BUFFER.with(|b| b.borrow_mut().decode(bytes))
    }
}
```

## Cyclic data structures

Cyclic data structures are not currently supported by `bitcode::{encode, decode}`. You can try either `bitcode@0.5` or `bitcode::{serialize, deserialize}`.

## Overhead

`bitcode` has high CPU overhead relative to other formats. If you only encode a single `struct`, you [may be disappointed by the performance](https://www.normansoven.com/post/bitcode-deserialize-is-slower-than-rmp-serde-and-bincode-133-serde). However, as the number and complexity of things being encoded grows, [`bitcode` may become the faster option](https://github.com/djkoloski/rust_serialization_benchmark).