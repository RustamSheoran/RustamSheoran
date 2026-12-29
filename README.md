# Hi, I'm Rustam Sheoran 👋

**C/C++ · Linux · Performance Engineering · Competitive Programmer**

[Portfolio](https://portfolio.rustamsheoran.in/) · [Email](mailto:rustam98137@gmail.com) · [LinkedIn](https://www.linkedin.com/in/rustamsheoran/) · [Codeforces](https://codeforces.com/profile/adarak) · [LeetCode](https://leetcode.com/u/RustamSheoran/)

I build low-level systems from the ground up, focusing on systems programming, Linux internals, computer architecture, and performance engineering.

---

## 🏆 Competitive Programming & Achievements

- **LeetCode:** Guardian · All-Time High **2,605** (Top **0.1%** globally) · Best Finish **Rank 1** (Weekly Contest) · [RustamSheoran](https://leetcode.com/u/RustamSheoran/)
- **Codeforces:** Candidate Master · Peak **1,955** (Top **2%** of active users) · Best Finish **Rank 65** (Div. 2) · [adarak](https://codeforces.com/profile/adarak)
- **Problem Solving:** **1,400+** problems solved across Codeforces (700+), LeetCode (600+), and other online judges

---

## 🚀 Projects

### [hugepage-arena-allocator: C++20 HugeTLB Memory Allocator](https://github.com/RustamSheoran/hugepage-arena-allocator)
Deterministic C++20 memory allocator library for Linux x86-64 backed by explicit 2 MiB HugeTLB pages (`MAP_HUGETLB`), built for predictable latency and zero steady-state syscalls.

- **HugeTLB & TLB Impact:** Cut 4 MiB pointer-chase latency **2.14×** (`45.7 → 21.4 ns/hop`) with **42.8× fewer dTLB misses**, measured via `perf stat` on Linux, by backing a move-only RAII `mmap` arena with 2 MiB HugeTLB pages instead of 4 KiB pages.
- **Bump Allocator:** `O(1)` `MonotonicArena` at **1.6 median cycles/op** vs. 8.5 for `std::pmr::monotonic_buffer_resource` (1,000-op batch averages, Intel i5-4430).
- **Fixed-Block Pool & Verification:** Intrusive `uint32_t`-index pool costing **6.6 median cycles/op** (pointer API) vs. 22.7 for `malloc/free`, with `-fno-exceptions`-safe error handling and **29 tests passing** under ASan/UBSan.

**Stack:** `C++20` · `Linux HugeTLB (mmap)` · `perf stat` · `RDTSCP` · `ASan/UBSan` · `CMake`

---

### [RESP-CPP: Redis-Compatible KV Server](https://github.com/RustamSheoran/RESP-CPP)
Single-threaded, non-blocking Redis-compatible key-value server (`PING`/`SET`/`GET`/`DEL`) written in C++17 using Linux `epoll` and POSIX sockets.
📖 [**Architecture Blog (Medium)**](https://medium.com/@rustam98137/i-was-bored-and-had-free-time-so-i-built-redis-from-scratch-957a17b697c5)

- **Event Reactor & Zero-Copy Parsing:** Uses `epoll` (`epoll_create1`, `epoll_ctl`, `epoll_wait`) with a dual-mode RESP/inline parser, zero-copy `std::string_view` argument extraction, and dynamic `EPOLLOUT` write backpressure.
- **Valkey Benchmarks:** Sustained **~113K req/s** over 500s runs against Valkey 9.1.2 under CPU pinning (`taskset`, Intel i5-4430), within **2.7%** of Valkey, matching median latency (**p50: 0.223 ms vs. 0.215 ms**).
- **Hardening:** Resolved `EMFILE` connection spin via a reserve FD, shielded against `SIGPIPE`, disabled Nagle's algorithm (`TCP_NODELAY`) to avoid delayed-ACK stalls, enforced bounded frames and **10 MB** buffer caps, and added idle connection sweeps; **100% clean** under ASan/UBSan.

**Stack:** `C++17` · `Linux epoll` · `POSIX Sockets` · `TCP` · `RESP Protocol` · `ASan/UBSan`

---

### [simd: AArch64 NEON Dot Product](https://github.com/RustamSheoran/simd)
Hand-written AArch64 NEON signed 32-bit dot product in raw ELF assembly (`.s`, no intrinsics), benchmarked against `-O3` C++.
📖 [**Technical Blog (Medium)**](https://medium.com/@rustam98137/assembly-isnt-hard-the-concepts-behind-it-are-773e28604187)

- **Hand-Optimized Assembly:** 32-element unrolled loop with **eight independent 64-bit accumulators** (`smlal`/`smlal2` widening multiply-accumulate), a 4-element cleanup loop, and a scalar tail (`smaddl`) with **no stack frame or spills**.
- **Benchmarks:** **1.46–1.81× faster** than `-O3` C++ on Apple M4 (**median 1.70×**) and **parity on M1 Pro** across 1,000,003-element arrays, with correctness verified before timing.
- **Cross-Platform Verification:** Cross-compiled with the AArch64 GNU toolchain and validated under **QEMU user mode** with **scripted remote GDB** vector-register inspection.

**Stack:** `AArch64 Assembly` · `ARM NEON SIMD` · `C++20` · `QEMU` · `GDB` · `GNU Cross-Toolchain`

---

## 🧰 Technical Skills

- **Languages:** `C++ (C++17, C++20)` · `C` · `Python` · `SQL` · `AArch64 (ARM64) & x86 Assembly` *(Familiar: Rust, Lua, TypeScript)*
- **Systems:** `Linux` · `Virtual Memory` · `Memory Allocators` · `mmap` · `HugeTLB` · `POSIX Sockets` · `TCP/IP` · `epoll` · `Non-Blocking I/O`
- **Architecture:** `ARM NEON` · `SIMD` · `Computer Architecture` · `Performance Profiling` · `Benchmarking`
- **Tools & Sanitizers:** `Git` · `CMake` · `GNU Toolchain` · `perf` · `RDTSCP` · `QEMU` · `GDB` · `Valkey Benchmark` · `ASan` · `UBSan`
- **CS & Math:** `Data Structures & Algorithms` · `Discrete Mathematics` · `Probability Theory & Random Processes` · `Number Theory & Algebra`
- **Familiar:** `High-Performance Computing (HPC)` · `Machine Learning (Linear Regression)` · `Deep Learning` · `Reinforcement Learning` · `RLVR` · `RLAIF` · `DPO`

---

## ✍️ Writing

- [**I Was Bored and Had Free Time, So I Built Redis From Scratch**](https://medium.com/@rustam98137/i-was-bored-and-had-free-time-so-i-built-redis-from-scratch-957a17b697c5): File descriptors, POSIX sockets, TCP/UDP, `epoll`, non-blocking I/O, RESP parsing, backpressure, and C10K.
- [**Assembly Isn't Hard. The Concepts Behind It Are.**](https://medium.com/@rustam98137/assembly-isnt-hard-the-concepts-behind-it-are-773e28604187): CPU caches, cache lines, DRAM banks/channels, pipelining, ILP, out-of-order execution, and branch prediction.

---

## 📫 Contact

- **Portfolio:** [portfolio.rustamsheoran.in](https://portfolio.rustamsheoran.in/)
- **Email:** [rustam98137@gmail.com](mailto:rustam98137@gmail.com)
- **LinkedIn:** [linkedin.com/in/rustamsheoran](https://www.linkedin.com/in/rustamsheoran/)
- **Codeforces:** [adarak](https://codeforces.com/profile/adarak)
- **LeetCode:** [leetcode.com/u/RustamSheoran](https://leetcode.com/u/RustamSheoran/)
