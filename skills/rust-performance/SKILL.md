---
name: rust-performance
description: Investigate or improve the performance of Rust code. Use when asked to make something faster, reduce latency, CPU or memory use, profile, find a bottleneck, or debug a slow or stalled Tokio application.
---

# Performance

Measure before you change code for performance. Do not guess at the cause of a slowdown: find it in the measurement, say what the measurement showed, and measure again after the change so the improvement is shown, not assumed.

## Prefer dial9

Measure with [dial9](https://github.com/dial9-rs/dial9) when you can. It records CPU and memory profiles, Tokio events and your own events into one trace, for async and non-async programs alike.

- dial9 is a dependency of the project, with build flags and setup code in the `main` of the binary being measured. For a library, that binary is an example or benchmark that runs the code under study, and dial9 is a dev-dependency. Before adding it, tell the user that and ask whether it is OK. Recommend keeping it afterwards for later measurements.
- Follow the [dial9 README](https://github.com/dial9-rs/dial9/blob/main/README.md) for setup, features, build flags and analysis; do not improvise them.
- Once the project depends on `dial9`, run `cargo agents sync` to install the skills dial9 ships for analyzing its traces, and use them.

## When dial9 does not fit

- CPU profiles are Linux only. On macOS or Windows dial9 still records Tokio events and allocations; for CPU time use [samply](https://github.com/mstange/samply), which runs on all three, or Instruments on macOS.
- dial9 records a running program. For a single function that is quicker to time on its own than through an example, write a benchmark with `criterion` or `divan`, following the project's existing benchmarks if it has any, and run it under samply or `perf` to see where the time goes.
- When the user does not want the dependency, use samply, `perf` or a benchmark the same way.

## Enable the size lints

Enable the Clippy lints that flag oversized types and stack use, such as the ones below and any others you know of, in `Cargo.toml` (or `[workspace.lints]`). List the ones that are on by default too, so they stay on whatever the project sets for `clippy::perf`. Do not enable rustc's `variant_size_differences`: it compares variants only by ratio and flags small enums too.

```toml
[lints.clippy]
large_enum_variant = "warn"
result_large_err = "warn"
large_const_arrays = "warn"
large_futures = "warn"
large_types_passed_by_value = "warn"
large_stack_arrays = "warn"
large_stack_frames = "warn"
```

- Lower the thresholds in `clippy.toml` for latency-sensitive code. The keys are listed in [Clippy's lint configuration](https://doc.rust-lang.org/clippy/lint_configuration.html).
- `large_types_passed_by_value` skips exported functions unless `avoid-breaking-exported-api = false` is set, which affects other lints too.
- Fix the warnings in the code the task touches; these fixes need no trace. Do not fix the rest as part of the task: report how many remain and where.
- Boxing adds an allocation. When the large variant is the common one on a hot path, measure before boxing it.
- When a lint is wrong for a type, use `#[expect(lint, reason = "...")]` on that item.
