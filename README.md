# polyseed-mirror

Mirror of [`polyseed`](https://github.com/monero-oxide/monero-wallet-util/tree/main/polyseed),
monero-oxide's Rust implementation of
[Polyseed](https://github.com/tevador/polyseed).

`polyseed` on crates.io is a placeholder. This crate publishes the source from
`monero-wallet-util` at
[`011f90d7`](https://github.com/monero-oxide/monero-wallet-util/tree/011f90d73f79bd96cc29f524e3a55d2cf9a5d7b1/polyseed)
so that crates depending on it can be published. `src/` is unchanged. The
manifest adds zeroize's `alloc` feature, which the crate needs to build
without `std`, and states the MSRV the source needs, 1.80. Use the
monero-oxide crate once it is available.

## Usage

The library keeps the name `polyseed`.

```toml
[dependencies]
polyseed = { package = "polyseed-mirror", version = "0.1.0" }
```

This library is usable under no-std when the `std` feature (on by default) is
disabled.

### Cargo Features

- `std` (on by default): Enables `std` (and with it, more efficient internal
  implementations).

## License

MIT, as upstream. See [LICENSE](LICENSE).
