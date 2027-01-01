<p align="center">
  <img src="assets/branding/crust-logo-transparent 1163x387.png" alt="Crust logo" width="420">
</p>

# Crust Progress

I'm building Crust, an experimental native systems language with C-style syntax
and `.cru` source files. The goal is a general-purpose language that works well
with existing C, C++, Rust, C#, Java, JavaScript and Python libraries.

This is the public development journal: what works, what has been checked, and
what still needs work. **Windows x64 is the supported target.** Implementation
and detailed technical design remain private during development, and no
compiler download is available yet.

**Explore:** [Progress journal](PROGRESS.md) · [Roadmap](ROADMAP.md) ·
[Measurements and limits](MEASUREMENTS.md)

## What works today

Verified on Windows x64 for selected subsets:

- **Native programs and libraries:** ahead-of-time compilation by default, with
  optional JIT execution.
- **C, C++, Rust and C# interoperability** in both directions, including
  records and owned resources.
- **Java, JavaScript and Python interoperability** in both directions for
  scalars and spans, ahead-of-time only.
- **TypeScript declarations** for JavaScript-hosted libraries, verified on
  Windows x64.
- **Modern language features:** type inference for generic calls, generic
  methods, overloading, closures, borrowed data in user types, interface
  objects, user-defined destructors, compile-time constants, C-compatible
  data layouts, conditional expressions, tuples, for-each loops, checked
  string formatting, hygienic macros and async file and TCP operations.
- **Windows Hypervisor Platform access** for running small virtual machines
  from Crust programs.
- **Owned data and reusable libraries:** records, generics, collections, UTF-8
  text, formatting, JSON, files, clocks, TCP, hash maps, UDP, processes,
  environment access and HTTP.
- **Developer tools:** structured errors, automatic fixes, declaration search,
  random-input tests, benchmarks, profiles and lint warnings.
- **SQL:** embedded SQLite, compile-time checked queries, Crust scalar,
  aggregate and table functions called from SQLite and from a live local
  PostgreSQL server, and a PostgreSQL client checked against a local stand-in.
- **A local package registry** with exact versions.
- **Concurrency:** threads, shared ownership, atomics, locks, channels and
  native callbacks.
- **Processing libraries:** filtering, phase discrimination and error-correcting
  codes.
- **Developer tools:** a formatter, a language server with hover, references,
  rename and member completion, and editor integration.

<p align="center">
  <img src="assets/progress/crust-native-interfaces.svg" alt="Selected interfaces verified on Windows x64. Crust calls C, C++, Rust and C#, and each calls Crust, including records and owned resources. Java, JavaScript and Python call Crust and are called by it for scalars and spans, ahead-of-time. TypeScript declarations for JavaScript-hosted libraries are verified. SQL connects to Crust only, in both directions." width="720">
</p>

These results cover limited subsets and environments. They do not establish
unrestricted library compatibility or a finished language.

## Latest checked progress

**December 31, 2026:** Crust can now prove that selected functions cannot stop on
an error such as an overflow or a bad index. The compiler can also write down why
it accepted a program, and a small separate program checks those reasons, including
that nothing is used after it is gone. Native code is trusted rather than checked,
and running out of memory is not covered. Some records also take less memory. All
are checked on Windows x64 with the affected tests; a full test run has not been
completed.

**December 31, 2026:** Fixed a crash that could happen when a program started a
thread with a large amount of data. Some programs with large arrays or records
also build much faster. Both are checked on Windows x64 with the affected tests.

**December 30, 2026:** Crust now helps people and coding agents find and fix
mistakes sooner. Checks report several syntax errors at once and can apply safe
fixes. Functions can declare which outside services they use. Tests can use
in-memory files and a fixed clock, or try random inputs and shrink a failure to
a smaller case. Benchmark, profile and lint commands were added. All are checked
on Windows x64 with the affected tests; a full test run has not been completed.
See the [progress journal](PROGRESS.md) for dated milestones.

## What's next

Planned language work includes generated JSON and command-line code, and web
pages through WebAssembly. Neither has started. The performance target is still
open. Longer live-radio runs continue, and a public release remains a separate later step. See the
[roadmap](ROADMAP.md). No release date is announced.

## SDR: The Works v3

A separate radio application being built with Crust on Windows x64. Offline
checks with synthetic inputs have passed. Live hardware, a complete receiver
and field voice or security correctness remain unverified. Crust's
general-purpose development stays independent of the receiver.

## SDR: The Works v1

The unreleased v1 receiver is being rebuilt from scratch in Crust on Windows x64,
using v3 as the behavioral reference. Its signal processing and error correction
are written in Crust and verified offline on synthetic signals. It now runs on
live radio hardware: on December 25, 2026 it held steady digital control-channel
reception for 85 minutes while following and recording calls. On December 31, 2026
it completed its four live test stages (L0–L3). L3 passed on its second run:
4 hours with one receiver, no lost samples, and 4 of 281 call attempts failed. L2
then passed a scored run of the same length: no lost samples, and 70 of 562 call
attempts failed (12.5%, against a limit of 15%).

Also on December 31, 2026, three receivers sharing one radio recorded three calls at
the same time: two dispatches, while the third receiver took other calls. That
13-minute session kept 55 recordings with no lost samples. A crash when starting more
than one receiver was fixed the same day, and recordings now carry the calling radio's
ID when it arrives late. Heavy work on the same PC can still cost samples, and the
start of some short transmissions appears to be cut off. Further checks come from
everyday listening rather than more long test runs.

After the L2 run, a bug behind 37 of its 70 failed attempts was fixed: the receiver
could wait on a channel it had not tuned. An optional 5-second stay after each call
was added, as a scanner has. An hour on a Phase 1 site and an hour on a Phase 2 site
then showed no lost samples and no tune without a signal, and the dispatch calls
checked were recorded whole, with their tones. The newest feature lists the fire and
EMS tone-outs heard in calls and lets users name them; the app ships with no names.
In a 4.5-hour live run it listed 50 of 51 pages. The build with a fix for the missed
one then ran live for 1.6 hours on another Phase 2 site: it listed 6 pages, all matching
their recordings, with no lost samples. That run did not show whether the fix saves a
page like the missed one. Playing a page now continues into the dispatcher's voice when
a system sends the two separately; this is tested on recordings, not yet used live.

Since January 1, 2027 the receiver also decodes P25 and DMR voice in Crust. Until then
that was its one Rust library, [BLIP25](https://github.com/OpenBLIP25/blip25-vocoder)
(MIT); the Crust decoder is a port of it. In tests every sample matched BLIP25's, on its
own speech samples and on made frames, clean and damaged. It takes about 20% longer than
the Rust version: roughly 10 microseconds for each 20-millisecond frame. It has run live
on one P25 Phase 2 site, where calls sounded normal. Later that day it also
ran on a Phase 1 site and on a Phase 2 site from another radio maker, and dispatch tones
were found on both. DMR voice has not been heard live with it yet.

An optional gain control now brings quiet talkers up and loud ones down on the speaker
and when a recording is played in the app. Saved recordings keep the original sound: in a
test, they were the same byte for byte with it on or off. It has been heard live on one
Phase 2 site.

## Measured comparisons across languages

The published benchmark results are mixed. Several workloads remain behind C.
They do not establish a general language-wide speed or memory advantage. See
[Measurements](MEASUREMENTS.md) and the separate
[AOT/JIT comparison](JIT-COMPARISON.md).

## Follow the development

Star this repository to keep it handy, follow
[YahPager](https://github.com/YahPager), and visit the
[progress journal](PROGRESS.md) for dated updates.

| If you want to know… | Start here |
| --- | --- |
| What was verified, and when? | [Progress journal](PROGRESS.md) |
| What's planned and what's still open? | [Roadmap](ROADMAP.md) |
| How did the measured runs compare? | [Measurements and limits](MEASUREMENTS.md) |
| What changed with optional JIT execution? | [AOT/JIT comparison](JIT-COMPARISON.md) |

Source, detailed specifications, internal development records and binaries
remain private.
