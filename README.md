<p align="center">
  <img src="assets/branding/crust-logo-transparent 1163x387.png" alt="Crust logo" width="420">
</p>

# Crust Progress

I'm building Crust, an experimental native systems language with C-style syntax
and `.cru` source files. The goal is a general-purpose language that works well
with existing C, C++, Rust and C# libraries.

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
- **C, C++, Rust and C# interoperability** in both directions.
- **Modern language features:** type inference for generic calls, generic
  methods, overloading, closures, borrowed data in user types, interface
  objects, user-defined destructors, compile-time constants, C-compatible
  data layouts, conditional expressions, tuples, for-each loops and checked
  string formatting.
- **Windows Hypervisor Platform access** for running small virtual machines
  from Crust programs.
- **Owned data and reusable libraries:** records, generics, collections, UTF-8
  text, formatting, JSON, files, clocks and TCP.
- **Concurrency:** threads, shared ownership, atomics, locks, channels and
  native callbacks.
- **Processing libraries:** filtering, phase discrimination and error-correcting
  codes.
- **Developer tools:** a formatter, a language server and editor integration.

<p align="center">
  <img src="assets/progress/crust-native-interfaces.svg" alt="Selected interfaces verified on Windows x64: Crust calls C, C++, Rust and C#, and each calls Crust. Java, JavaScript, Python and SQL are planned." width="720">
</p>

These results cover limited subsets and environments. They do not establish
unrestricted library compatibility or a finished language.

## Latest checked progress

**December 17, 2026:** Everyday conveniences (shorthand operators, conditional
expressions, tuples, for-each loops and checked string formatting) verified on
Windows x64.
See the [progress journal](PROGRESS.md) for dated milestones.

## What's next

Next come declarative macros and async I/O, a broader standard library with
SQL database access and compile-time checked queries, richer tooling, more
platforms, and Java, JavaScript and Python interoperability.
Performance work resumes after these features land. Live radio hardware has
not started, and a public release remains a separate later step. See the [roadmap](ROADMAP.md). No
release date is announced.

## SDR: The Works v3

A separate radio application being built with Crust on Windows x64. Offline
checks with synthetic inputs have passed. Live hardware, a complete receiver
and field voice or security correctness remain unverified. Crust's
general-purpose development stays independent of the receiver.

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
