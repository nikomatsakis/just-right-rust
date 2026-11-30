---
name: rust-performance
description: Investigate or improve the performance of Rust code. Use when asked to make something faster, reduce latency, CPU or memory use, profile, find a bottleneck, or debug a slow or stalled Tokio application.
---

# Performance

Measure with [dial9](https://github.com/dial9-rs/dial9) before you change code for performance. dial9 records Tokio, operating system and application events, CPU and memory profiles into a trace you can analyze afterwards.

- Do not guess at the cause of a slowdown. Record a trace, find the cause in it, and say what the trace showed.
- Add `dial9` to the project to record traces. Follow the [dial9 README](https://github.com/dial9-rs/dial9/blob/main/README.md) for setup, features, build flags and analysis; do not improvise them.
- Once the project depends on `dial9`, run `cargo agents sync` to install the skills dial9 ships for analyzing its traces, and use them.
- After the change, record again and compare, so the claimed improvement is shown, not assumed.

## Enable the size lints

Enable the rustc and Clippy lints that flag oversized types and stack use, such as the ones below and any others you know of, in `Cargo.toml` (or `[workspace.lints]`). List the Clippy ones that are on by default too, so they stay on whatever the project sets for `clippy::perf`.

```toml
[lints.rust]
variant_size_differences = "warn"

[lints.clippy]
large_enum_variant = "warn"
result_large_err = "warn"
large_const_arrays = "warn"
large_futures = "warn"
large_types_passed_by_value = "warn"
large_stack_arrays = "warn"
large_stack_frames = "warn"
```

- Lower the thresholds in `clippy.toml` for latency-sensitive code.
- `large_types_passed_by_value` skips exported functions unless `avoid-breaking-exported-api = false` is set, which affects other lints too.
- Fix the warnings; these fixes need no trace. Boxing adds an allocation, though: when the large variant is the common one on a hot path, measure before boxing it.
- When a lint is wrong for a type, use `#[expect(lint, reason = "...")]` on that item.
