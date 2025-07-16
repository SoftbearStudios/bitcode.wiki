When you `#[derive(Encode, Decode)]`, you have access to the following attributes:

## `#[bitcode(skip)]`

Use this attribute to skip encoding a particular field, and to use a `Default` value when decoding.

```rust
#[derive(Encode, Decode)]
struct Image {
    bytes: Vec<u8>,
    #[bitcode(skip)]
    thumbnail_cache: Vec<u8>,
}
```

## `#[bitcode(crate = "...")]`

```
# Cargo.toml
bitcode_renamed = { package = "bitcode", version = "0.6" }
```

```
// main.rs
#[derive(bitcode_renamed::Encode)]
#[bitcode(crate = "bitcode_renamed")]
pub struct MyData {
    // ...
}
```