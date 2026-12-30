# ulquiorracode

Systems Rust engineer building a modular `#![no_std]`, zero-copy, mechanically sympathetic ecosystem — from raw silicon intrinsics and aligned memory primitives up to binary containers, engines, and game runtimes.

[CV / Resume](https://ulquiorracode.github.io/cv/) · [CV Source](https://github.com/ulquiorracode/cv)

## Ecosystem Architecture

```mermaid
flowchart BT
    subgraph L0["Layer 0 — Silicon, Memory & Primitives"]
        sk["silicon-kit (ISA / SIMD / CpuCaps)"]
        ak["align-kit (AlignedBuf / CachePadded)"]
        oi["odd-int (non-standard integers)"]
        np["narrow-ptr (compact pointers)"]
        mr["machine-rs (compile-time FSM)"]
    end

    subgraph L1["Layer 1 — Concurrency & Pipelines"]
        wr["wire-ring (lock-free SPSC)"]
        st["stitch-rs / stitch-data (SMA & columnar)"]
    end

    subgraph L2["Layer 2 — Engines & Binary Containers"]
        ip["ipatlas (GeoIP / Threat DB)"]
        sf["statefs-rs (in-memory VFS / config)"]
        ff["flat-formats-rs (asset & demo DMA)"]
    end

    subgraph L3["Layer 3 — Proving Ground & Templates"]
        gs["goldsrc-rs (Rust engine runtime)"]
        tp["template-systems-rs"]
    end

    ak -.-> sk
    ak --> wr
    ak --> st
    ak --> ff
    sk --> st
    sk --> ip
    sk --> ff
    oi --> np
    np --> st
    np --> ip
    np --> ff
    st --> ip
    sf --> gs
    ff --> gs
```

## Projects by Layer

### Layer 0 — Silicon, Memory & Primitives
| Project | Focus |
| :--- | :--- |
| [**silicon-kit-rs**](https://github.com/ulquiorracode/silicon-kit-rs) | Pure `#![no_std]` ISA intrinsics, `CpuCaps` (x86_64 + ARM64), F16C, BMI2, CRC32C, non-temporal streaming stores |
| [**align-kit-rs**](https://github.com/ulquiorracode/align-kit-rs) | `#![no_std]` aligned memory primitives: `AlignedSlice`, `AlignedBuf` (`CacheLineBuf`, `DmaBuf`, `PageBuf`), `AlignedVec`, `CachePadded` (64B/128B), `AlignedStack` |
| [**odd-int-rs**](https://github.com/ulquiorracode/odd-int-rs) | Zero-overhead non-standard integer widths (`u24`, `u48`, etc.) with `zerocopy` support |
| [**narrow-ptr-rs**](https://github.com/ulquiorracode/narrow-ptr-rs) | Compact index-based pointers for dense cache-friendly structures |
| [**machine-rs**](https://github.com/ulquiorracode/machine-rs) | Zero-cost compile-time state machines and protocol automata |

### Layer 1 — Concurrency & Pipelines
| Project | Focus |
| :--- | :--- |
| [**wire-ring-rs**](https://github.com/ulquiorracode/wire-ring-rs) | Lock-free SPSC ring buffer with zero-copy slice leasing and virtual memory mirroring |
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
