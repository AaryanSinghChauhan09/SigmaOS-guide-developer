# SigmaOS-guide-developer

Line-based `key = value` / `key: value` configuration parser with comment
support and deterministic `BTreeMap` output — the parsing core behind
SigmaOS developer-guide tooling (ABI spec / syscall reference configs).

> **Note:** despite the "guide" name this component is a Rust library +
> CLI, not a documentation site. See `src/lib.rs` for the parser API.

- **Category:** Documentation tooling
- **Language:** Rust

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

## See Also

- [COMPONENT.toml](COMPONENT.toml) — component contract
- [STATUS.md](STATUS.md) — working status and agent rules
- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector
