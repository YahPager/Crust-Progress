# Crust Roadmap

This roadmap describes the initial direction. Status applies only to the
stated result; planned milestones are not completed features or release-date
promises.

| Milestone | Intended result | Status |
|---|---|---|
| Developer toolchain foundation | Check required native tools and run a mixed C/C++/Rust native-toolchain smoke test | Verified, limited to the Windows development environment |
| Native compiler | Compile and run Crust programs and projects on Windows x64 | Core Windows subset verified; Linux support withdrawn |
| Optional JIT execution | Execute checked Crust programs and tests through an opt-in native JIT path | Selected Windows x64 execution, interface and lifecycle checks verified; AOT remains the default |
| C, C++, Rust and C# interoperability | Call selected library interfaces and expose Crust functions to each language | Selected interfaces verified on Windows in all eight call directions |
| Java, JavaScript and Python interoperability | The same two-way interface checks as the other languages | Selected scalar and span checks verified on Windows x64, ahead-of-time only |
| TypeScript interoperability | Typed declarations for Crust libraries used from TypeScript | Declarations for JavaScript-hosted libraries verified on Windows x64 |
| SQL databases | Database access from Crust, compile-time checked queries and Crust functions callable from SQL | Verified on Windows x64 for embedded SQLite, including Crust scalar, aggregate and table functions called from SQL, Crust functions called from a live local PostgreSQL server, and a PostgreSQL client against a local stand-in |
| Checked resources | Demonstrate records, ownership, errors and cleanup | Selected checks verified on Windows x64 with unoptimized and optimized output |
| SDR: The Works v3 application proof | Exercise a bounded offline P25 Phase 2 framing slice | Selected synthetic framing verified on Windows x64; full receiver and host compatibility remain unverified |
| Broader SDR: The Works v3 | Build a separate application with features implemented in Crust wherever practical and minimal third-party dependencies | In progress on Windows. Offline synthetic reception, no-hardware Airspy checks and prepared playback consumption have passed. Intelligibility and live hardware remain unverified |
| SDR: The Works v1 | Rebuild the unreleased v1 receiver fresh in Crust, with one third-party library (the voice decoder) and operating-system interfaces for hardware and audio | In progress on Windows x64. Signal processing and error correction verified offline on synthetic signals. Live test stages L0–L3 completed; L2 has now passed its scored run, with 12.5% of 562 call attempts failed and no lost samples. Three receivers have recorded calls at the same time. Listing fire and EMS tone-outs is built and tested; using it live is next. The start of some short transmissions may still be cut off. Further checks come from everyday listening |
| Private prerelease | Verify the compiler and application proof in a clean Windows environment | Planned |

The interoperability and resource results are limited to selected synthetic
interfaces and checks in the documented Windows environment. Earlier Fedora
results remain historical; Linux support was withdrawn on October 31, 2026.
Framing remains verified on Windows. A
Crust-native P25 decoder, voice and security correctness, live hardware,
full receiver behavior, host compatibility, clean-environment packaging, and
broader language and platform coverage remain unverified. Published
[comparisons across languages](README.md#measured-comparisons-across-languages)
cover named workloads and show both strengths and remaining gaps. They do not
establish a general language-wide speed or memory advantage.

## General-purpose language growth

Direction agreed October 28, 2026. Crust is intended for eventual public use
across native systems applications. The roadmap now separates language maturity
from the needs of any one application. Establishing this roadmap adds no new
compiler or library behavior.

| Area | Intended result | Status |
| --- | --- | --- |
| Composable application data | Owned records, methods, variants and optional values | Selected subset verified on Windows x64 |
| Reusable abstractions | Generic algorithms and data types with static constraints | Selected subset verified on Windows x64 in AOT/JIT with unoptimized and optimized output |
| Reusable libraries | Library/dependency workflows and useful standard facilities | Selected subset verified on Windows x64 |
| Expressive core language | Type inference for generic calls, generic methods, overloading, closures, borrowed data in user types, interface objects, destructors, compile-time constants and C-compatible layouts | Selected subset verified on Windows x64 in AOT/JIT with unoptimized and optimized output |
| Everyday conveniences | Shorthand assignment and increment operators, conditional expressions, tuples, for-each loops and checked string formatting | Verified on Windows x64 in AOT/JIT with unoptimized and optimized output |
| Macros and async I/O | Hygienic declarative macros and asynchronous functions | Macros, async core, file I/O and TCP verified on Windows x64 in AOT and JIT, with unoptimized and optimized output |
| Tooling and platforms | Richer editor support, debugging, additional operating systems and processors, a package registry and incremental builds | Editor hover, references, rename and member completion verified. A local exact-version package registry verified on Windows x64. Incremental unoptimized rebuilds verified on Windows x64, including reuse of unchanged C and C++ objects. A debugger step-and-inspect of one Windows x64 fixture verified. Other operating systems remain planned |
| Developer feedback | Structured errors, automatic fixes, declaration search, declared outside access, random-input tests, benchmarks, profiles and lint warnings | Selected subset verified on Windows x64 |
| Checkable proofs | Prove that selected functions cannot stop on an error, with a small separate checker; automatic data layout | Selected subset verified on Windows x64 |
| Generated conversions | JSON and command-line code generated from data declarations | Planned |
| Web pages | Crust programs in the browser through WebAssembly | Planned |
| Compiler robustness and stability | Continuous fuzzing, a versioned language specification and a compatibility policy | Interpreter checkpoint verified on Windows x64 for an accepted subset. Specification and broader checks remain planned |
| Windows host projects | Separate explicit host-target locks and build outputs | Windows x64 verified; Linux support removed |
| General-purpose standard library | Collections, UTF-8 text, formatting, bounded JSON, files, clocks and synchronous TCP | Selected Windows subset verified, including hash maps, a JSON document, UDP, processes, environment access and HTTP |
| Virtualization | Windows Hypervisor Platform access from Crust programs | Selected Windows scope verified |
| Concurrency | Safe threads, communication and native integration | Selected Windows scope verified |
| Processing libraries | Selected reusable numerical and protocol components | Selected components verified on Windows x64; performance campaigns planned |
| General usability | Developer tools, documentation and independent CLI, network-service and streaming demonstrations | Verified on Windows x64 |
| Measured optimization | Improve demonstrated compiler, runtime and library bottlenecks | Planned; preserve correctness and safety checks |
| Independent performance validation | On this same machine, for both AOT and JIT: suite-wide runtime within 12% of each test's fastest qualifying competitor on average (geometric mean), and no test clearly slower than the slowest required competitor, in two separate campaigns | In progress; not yet met. Repeated local results determine acceptance, with other-machine results shown separately as references |

The separate SDRTW v3 application is in progress on Windows. Crust's
general-purpose work remains independent of that receiver. Readiness for
general-purpose public use will also need evidence from independent programs.
The existing public-readiness review remains a separate decision; this roadmap
does not select a license, announce a release date, publish implementation or
binaries, or establish a completion percentage.

The first application proof changed from BTW recorded audio to the bounded
SDR: The Works v3 framing slice. Earlier progress entries retain the previous
direction as a historical record. Broader v3 features are underway. Live
hardware and a finished receiver remain future work.

## Status definitions

- **Planned:** agreed direction; no implementation or verification claim.
- **Implemented:** code exists; acceptance verification remains incomplete.
- **Verified:** the stated checks passed in a documented environment, with
  limitations recorded in the progress journal.

Public updates will focus on verified milestones and reviewed demonstrations.
There is no public compiler or binary release at this stage.

[Project introduction](README.md) | [Progress journal](PROGRESS.md)
