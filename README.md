# ulquiorracode

[![Rust](https://img.shields.io/badge/Rust-no__std%20%7C%20zero--copy-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/ulquiorracode?tab=repositories&language=rust)
[![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://github.com/ulquiorracode?tab=repositories&language=c%23)
[![Python](https://img.shields.io/badge/Python-Tooling%20%26%20Automation-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/ulquiorracode?tab=repositories&language=python)
[![CV](https://img.shields.io/badge/CV-Live-2ea44f?style=flat-square)](https://ulquiorracode.github.io/cv/)

Systems & Software Engineer (**Rust · C# · Python**) — currently focused on building a modular `#![no_std]`, zero-copy, mechanically sympathetic Rust ecosystem from raw silicon intrinsics up to binary containers, engines, and game runtimes.

[CV / Resume](https://ulquiorracode.github.io/cv/) · [CV Source](https://github.com/ulquiorracode/cv)

> *Unused RAM may be wasted RAM — but memory bloat steals cache space and bandwidth, and adds latency.*

## Ecosystem Architecture

```mermaid
flowchart LR
    L0["L0: Silicon, Memory & Encoding<br/>silicon-kit · align-kit · odd-int<br/>narrow-ptr · pack-kit · fuse-kit · sym-kit · machine-rs"]
    L1["L1: Concurrency, Telemetry & Pipelines<br/>wire-ring · flight-kit · stitch-rs"]
    L2["L2: Storage & Formats<br/>ipatlas · statefs-rs<br/>flat-formats-rs"]
    L3["L3: Proving Ground<br/>goldsrc-rs · template-systems-rs"]

    L0 --> L1 --> L2 --> L3
```

## Projects by Layer

### Layer 0 — Silicon, Memory & Primitives
| Project | Focus |
| :--- | :--- |
| [**silicon-kit-rs**](https://github.com/ulquiorracode/silicon-kit-rs) | Pure `#![no_std]` ISA intrinsics, `CpuCaps` (x86_64 + ARM64), F16C, BMI2, CRC32C, non-temporal streaming stores |
| [**align-kit-rs**](https://github.com/ulquiorracode/align-kit-rs) | `#![no_std]` aligned memory primitives: `AlignedSlice`, `AlignedBuf` (`CacheLineBuf`, `DmaBuf`, `PageBuf`), `AlignedVec`, `CachePadded` (64B/128B), `AlignedStack` |
| [**odd-int-rs**](https://github.com/ulquiorracode/odd-int-rs) | Zero-overhead non-standard integer widths (`u24`, `u48`, etc.) with `zerocopy` support |
| [**pack-kit-rs**](https://github.com/ulquiorracode/pack-kit-rs) | `#![no_std]` structural multi-field packing (`Bounded<MAX>`, `Auto`/`Speed`/`Density`, 2-cycle delta-in-place splice, Chen-Ho DPD, Morton 2D/3D) |
| [**fuse-kit-rs**](https://github.com/ulquiorracode/fuse-kit-rs) | `#![no_std]` zero-copy algebraic $GF(2)$ 3-wise & 4-wise Binary Fuse filters and keyless `O(1)` static retrieval maps (`StaticFuseU8`/`16`/`32`) |
| [**sym-kit-rs**](https://github.com/ulquiorracode/sym-kit-rs) | `#![no_std]` arena-backed `StringInterner` and zero-copy `fuse-kit` `O(1)` `FrozenSymbolTable` |
| [**narrow-ptr-rs**](https://github.com/ulquiorracode/narrow-ptr-rs) | Compact index-based pointers for dense cache-friendly structures |
| [**machine-rs**](https://github.com/ulquiorracode/machine-rs) | Zero-cost compile-time state machines and protocol automata |

### Layer 1 — Concurrency & Pipelines
| Project | Focus |
| :--- | :--- |
| [**wire-ring-rs**](https://github.com/ulquiorracode/wire-ring-rs) | Lock-free SPSC ring buffer with zero-copy slice leasing and virtual memory mirroring |
| [**flight-kit-rs**](https://github.com/ulquiorracode/flight-kit-rs) | Zero-allocation `#![no_std]` circular flight recorder (`pack-kit` `U24` headers) and CRC32C-verified crash-dump snapshot reader |
| [**stitch-rs**](https://github.com/ulquiorracode/stitch-rs) / [**stitch-data**](https://github.com/stitch-rs/stitch-data) | Monomorphic Sewing Machine Architecture (SMA) pipelines, SIMD bit-packing, columnar telemetry & framing |

### Layer 2 — Storage, Lookup & Binary Containers
| Project | Focus |
| :--- | :--- |
| [**ipatlas**](https://github.com/ulquiorracode/ipatlas) | Zero-copy memory-mapped GeoIP & Proxy/VPN threat database compiler and branchless MLP reader |
| [**statefs-rs**](https://github.com/ulquiorracode/statefs-rs) | Hierarchical in-memory virtual filesystem and configuration kernel with transactional state trees |
| [**flat-formats-asset**](https://github.com/flat-formats-rs/flat-formats-asset) & [**flat-formats-demo**](https://github.com/flat-formats-rs/flat-formats-demo) | Cache-line & 256B GPU DMA aligned zero-copy binary formats (`QBvh4`, parallel AVX2 BC1, `O(1)` seekable Zstd replays) |

### Layer 3 — Proving Ground & Tooling
| Project | Focus |
| :--- | :--- |
| [**goldsrc-rs**](https://github.com/goldsrc-rs) | Clean-room Rust engine runtime serving as the real-world proving ground for the stack |
| [**template-systems-rs**](https://github.com/ulquiorracode/template-systems-rs) | Systems-grade Rust repository template (`no_std`, CI, supply-chain audit, Criterion harness) |

## Engineering Principles

- **Mechanical Sympathy**: Design around 64B/128B cache lines, contiguous flat layouts, zero-copy `mmap`/`zerocopy`, and zero hot-path allocations.
- **Empirical Proof Over Speculation**: Every optimization is gated by paired Criterion A/B benchmarks on realistic non-trivial inputs and bit-exact parity tests; neutral or regressive changes are reverted.
- **Clean Layer Separation**: Keep ISA intrinsics, memory alignment, framing, and domain engines strictly orthogonal so high-level logic reads as intent rather than bit-twiddling boilerplate.
- **Explicit Safety Contracts**: Isolate `unsafe` inside minimal, audited primitives with mandatory `// SAFETY:` invariants and strict fail-fast error handling.
