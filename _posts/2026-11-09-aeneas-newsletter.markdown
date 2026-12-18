---
layout: post
title:  "Aeneas-news: November 2026"
date:   2026-11-09 12:00:00 +0100
categories: newsletter
---
## Newsletters are back!

The last issue of this newsletter went out in July 2025, fifteen issues later we're back!

The projects have greatly accelerated over the last year and a half.

![Lines of code at the end of each month for Charon and for Aeneas, split into its OCaml translator and its Lean library]({{ "/assets/newsletter/2026-11/lines-of-code.svg" | relative_url }})

During this period, Aeneas went from 365 to 885 merged pull requests and from 98 to 220 closed issues, and Charon from 530 to 1,040 merged pull requests and from 182 to 401 closed issues.

![Cumulative issues closed and pull requests merged for Aeneas and Charon]({{ "/assets/newsletter/2026-11/issues-and-prs.svg" | relative_url }})

During that period, Aeneas has established itself as a cornerstone of Rust verification. Some project highlights:
- Microsoft's Rust cryptography in [SymCrypt](https://www.microsoft.com/en-us/research/blog/verifying-rust-cryptography-in-symcrypt-from-standards-to-code/), 
- The Signal protocol and its Rust implementation ([Signal Shot](https://leodemoura.github.io/blog/2026-4-20-signal-shot-the-platform-is-ready/)),
- A new Lean kernel written in Rust [con-ron](https://leodemoura.github.io/blog/2026-10-15-lean-now-ships-with-verified-kernels/). 

And Charon has transformed from being a specialized tool for the needs of Aeneas to a robust and
general MIR extractor fit for use across the ecosystem. Its main new use is the
[Soteria](https://dl.acm.org/doi/10.1145/3808306) tool (currently closed-source), which was built on
top of Charon and rivalizes with Kani and Miri in performance and correctness.

This issue covers everything since the last one, from July 2025 to the first week
of November 2026. From now on we will aim for monthly updates.

## Highlights

### Aeneas
* **Iterators.** Iterators are now supported in Aeneas. In particular we now have: `Iterator`, `IntoIterator`, `DoubleEndedIterator`, `FromIterator`/`collect`, `Sum`, `Product` and `Extend`, with iterators over slices, arrays, `Vec`s, ranges, `ChunksExact` and `str::Chars`, and the `Map`, `Enumerate`, `Take`, `Rev`, `Zip` and `StepBy` adapters. `for` loops over these now translate and can be verified end to end (@sonmarcho, @R1kM);
* **`#decompose`.** A new command splits a large generated function into auxiliary definitions, chosen by patterns such as a range of `let`s or a branch of a `match`, and proves an equation relating the original function to the pieces, so that each can be verified separately (@sonmarcho, [#911](https://github.com/AeneasVerif/aeneas/pull/911));
* **Much more general symbolic execution.** Joins and loops were reworked: nested borrows in function signatures and loops, and mutable borrows inside shared borrows, are now supported. Loops are extracted as a `loop` combinator over a separate loop-body definition (@sonmarcho);
* **More of Rust.** preliminary support of `dyn` trait objects, function pointers, closures and the `Fn*` traits, stateful globals, `'static` references, loops in constants and, in a preliminary form, higher-ranked trait bounds are now supported (@sonmarcho);
* **`progress` is now `step`.** Specifications can be written as Hoare triples `f x ⦃ y => post ⦄`, preconditions can be discharged with `grind`, and post-conditions can be inferred (@sonmarcho, @andricicezar, @R1kM, @mpenciak);
* **Faster, and easier to install.** Translation now runs in parallel by default, and prebuilt releases of Aeneas, including a precompiled Lean library, are published on GitHub (@sonmarcho, @joshlf, @Nadrieril);
* **Lean module system.** The Lean library now uses the Lean module system (@oliver-butterley), and the Lean toolchain went from v4.19.0 to v4.36.0-rc2.

### Charon
* **Can extract the standard library.** In June 2026 Charon reached a milestone: it can now [translate the entire Rust standard library](https://github.com/AeneasVerif/charon/issues/863) (`core`, `alloc` and `std`) in polymorphic mode without errors, with only `async` code still unsupported;
* **Performance.** Charon has become dramatically faster over the past year, and its performance is now [benchmarked on every commit](https://aeneasverif.github.io/charon/bench/) (@Nadrieril, @N1ark);
* **Trait objects.** `dyn Trait` is no longer opaque: vtables are represented as explicit structs and values (@Nadrieril, @ssyram, @N1ark);
* **Monomorphisation** was overhauled and integrated into [our rustc frontend](https://aeneasverif.github.io/charon/manual/internals/frontend.html) to guarantee that normalization and resolution matches rustc (@Nadrieril);
* **Constants.** Constants and statics have been reworked from the ground up to support optional evaluation, correct sharing, and track important details like provenance and uninitialized bytes (@Nadrieril, @N1ark);
* **Drops.** Charon can translate the complete information needed to track drops in polymorphic code: it's attached to the Destruct trait, and the logic for each type declaration is reified into a generated trait impl for the ADT (@Nadrieril, @ssyram);
* **MiniRust translation.** Charon can translate its output to MiniRust, making it possible to use Charon to evaluate the MIR of a program.
* **Miri Evaluation.** Soteria runs on the whole Miri test suite, which validates that Charon's translation is correct and complete, and was the motivation for many enhancements.
* **Charon is now in beta.** Charon has reached sufficient coverage and robustness that we deem it widely usable. Documentation is in progress, and it is still evolving rapidly however. Work is ongoing to clarify the semantics of its output language; as that settles so will the AST, and we could then envision a 1.0 release. (@Nadrieril, @N1ark).

## Detailed breakdown:

### Charon

**Translation coverage**
* We added support for GATs, all built-in traits, thread locals, inline assembly, non-Rust function-pointer ABIs, pattern types, `TypeId`, `extern` items, and more.
* Closures, function items and function pointers now get generated `Fn*` impls (@Nadrieril);
* Unsized types are fully supported, with pointer metadata and coercions made explicit (@ssyram, @N1ark);
* @Nadrieril added a translation from Charon's output to MiniRust.

**Traits, generics and monomorphisation**
* Monomorphisation now runs through the rustc frontend instead of after translation; this guarantees we match rustc (@Nadrieril, @Sam-Ni);
* Trait associated items were reworked: methods and associated items are identified by ids rather than names, method signatures live in the trait declaration, and we no longer have dummy `FunDecl`s for method definitions (@Nadrieril);
* We added `--remove-adt-clauses` and `--remove-unused-clauses` simplification passes;
* Vtables are now represented as explicit structs and values: every dyn-compatible trait generates a vtable struct, every impl a value of that struct. Pointer metadata is tracked explicitly when a borrow is taken. (@Nadrieril, @ssyram, @N1ark).

**Lifetimes**
* We now represent higher-ranked trait proofs, even though we mostly don't infer their arguments yet.
* Inferred outlives are represented explicitly, even inside binders.
* We unified region and type outlives to simplify reasoning about outlives.
* Instead of erased lifetimes we use body-existential lifetimes inside bodies, with best-effort unification to have them flow through e.g. trait proofs.
* We've made progress on representing tricky lifetime inheritance such as inline constants inside closures being able to use closure inferred lifetimes.

**Drops**
* We have complete drop glue information in polymorphic mode!
* Drop glue is represented as a method on `Destruct` that every ADT implements, and we retrieve that logic from rustc.
* We generate these impls for built-in types like arrays/slices as well.
* Drop elaboration can be turned on or off.
* `Destruct` can optionally be added to every generic parameter so that tracking what drop glue code gets run works exactly like for a normal trait. 
* This can all be combined: passing `--precise-drops --desugar-drops` removes any need to special case drops: they are desugared to a normal method call, passed via trait clauses and with explicit impls just like any other trait.

**Constants**
* Constants have three modes: `value` mode evaluates them to a structured value; `initializer` mode (the default) keeps their definition as an initializer function; and `bytes` evaluated them to a list of bytes (including uninit and provenance tracking), following MiniRust's representation.
* Constants were reworked in depth: places can include globals, all allocations get a global item, we infer types for anonymous globals, we support `TypeId`, function pointers, unsized types, vtables, and more, and the logic was factored out into a new `rustc_const_uneval` helper crate.
* We support arbitrary pointers to globals: e.g. referencing a subfield of a static value is correctly recognized.

**Layouts**
* Layouts now record both what is guaranteed by the Rust Reference and (for monomorphic types) what rustc chose for this run. We use a small constraint language to express constraints on a layout.
* The computed layout guarantees are tested with a layout fuzzer.

**Targets**
* Target and layout information includes more information, as needed to match Miri's precision in finding UB: `repr` options, scalar alignment, union padding and some linker magic.
* Charon supports multi-target translation (`--targets`), which translates the crate once for every target and merges the resulting files into one. The result looks just like the normal output of charon, with target-independent items merged into one and target-dependent items duplicated and target-conditional logic inserted where needed.

**Control flow and bodies**
* Control-flow reconstruction was reworked and now includes an alternative algorithm that guarantees no code duplication based on the "Beyond Relooper" standard algorithm.
* Promoted MIR is used by default, and elaborated/optimized MIR is supported.
* We now keep full unwinding information.
* Most transformation passes were made optional; the default translation is now minimally different from the received MIR.

**Choosing what to translate**
* Charon gained many new ways to select the entrypoints from which to start translation: `--start-from=<pattern>`, `--start-from-if-exists=<pattern>`, `--start-from-attribute=<attr>` and `--start-from-pub`;
* Per-crate configuration moved from `Charon.toml` into `[package.metadata.charon]` in `Cargo.toml` (@oliver-butterley).

**Usability**
* CLI options and defaults were reworked, and wrong options are no longer silently accepted;
* There are new commands `charon version`, `charon toolchain-version` and `charon print-sysroot`;
* Fixed a long-term bug where crates in the same workspace would get incorrectly cached by cargo and not translated (@youknowone);
* Charon now uses a custom sysroot with MIR for all bodies by default now, following Miri. This allows translating all std functions.

**AST, output and Charon-ML**
* The AST was cleaned up to have more idiomatic names and better documentation.
* Hash-consing was added and significantly reduced memory usage and speed. Serialization cleverly
  reuses that deduplication, also making output files much smaller.
* The `postcard` format is available as an alternative to the `json` output when serialization performance is needed. Both Rust and OCaml backends support it.
* `charon-ml` now has a pretty-printer that exactly matches the Rust one.
* `charon-ml` also got some speed improvements.

**Infrastructure, docs and community**
* We used to share a lot of the rustc code with the `hax` project. As our needs diverged, the frontend of `hax` was forked and copied into Charon, then incrementally reworked to match Charon's needs.
* Prebuilt binaries are published daily via GitHub releases (@joshlf, @Nadrieril, @erickt, @abentkamp);
* We now run Charon weekly on the rustc test-suite to find crashes early.
* Charon is benchmarked on every commit on two projects, which we use to keep performance in check.
* `charon-lib` builds on stable Rust;
* Charon is now considered robust enough for wide use, and was labeled "in beta". It is still evolving rapidly.
* Many, many bugfixes and other improvements.

### Aeneas

**Symbolic execution and translation**
* @sonmarcho significantly reworked the translation and in particular the joins
  for control-flow branching and loops. Aeneas also now has support for nested (shared) borrows.
* @sonmarcho added support for function pointers and closures, and basic support for `dyn`
  traits
* `static` regions are now supported
* Loops are extracted as a `loop` combinator over separate loop-body definitions, with
  option `-loops-to-rec` to keep the old recursive functions (@sonmarcho);
* Aeneas leverages Charon's multi-target extraction to extract a model that is valid
  for several compilation targets
* Promoted constants are now inlined in the pure micro-passes instead of in LLBC;

**Extraction and tooling**
* Translation runs in parallel by default, with a progress bar and timing diagnostics, and
  the interpreter is significantly faster (@sonmarcho); we're still working on improving
  the performance of the translation, and welcome any issues pointing at inefficiencies
* Name generation and escaping of Lean keywords were improved (@sonmarcho,
  @oliver-butterley);
* Many more CLI options allow tweaking the generated Lean (e.g.,
  `-max-heartbeats`, `-max-recdepth`, etc.)
  (@mpenciak, @sonmarcho)
* Option `-emit-json` allows generating a json file that contains information about
  the extracted crate
* Generated comments are now docstrings, including the Rust visibility
  (@oliver-butterley);
* `#[verify::test]` lets Rust unit tests be translated and checked (@sonmarcho);
* @Nadrieril reworked the internal representation of trait methods and default methods.

**Lean tactics and proofs**
* `progress` was renamed to `step`;
  it is now possible to use syntax `step* n` to control the number of steps performed
  by `step*`;
  the name inference for the variables introduced by `step` has been improved
  (@sonmarcho, @mpenciak)
* Specifications can be written using a special notation `e ⦃ x => P ⦄` (@sonmarcho,
  @andricicezar);
* `step` discharges preconditions with `grind` and the grind state is threaded for
  performance (@R1kM, @sonmarcho);
* @mpenciak added post-condition inference and a new `do` elaborator;
* `mvcgen` specs can now be derived from `@[step]` theorems (@abentkamp)
* we added support for diverging functions (@jeprinz)
* we're adding support for effectful operations such as raw pointers and concurrency;
  as a first step, we now use a monad based on interaction trees (@jeprinz)
* @sonmarcho added the `#decompose` command

**Standard library models**
* Many more models for the Rust standard library, including for iterators and iterator
  transformers, and various fixes
* Models are declared in OCaml directly: the Lena models are annotated with `@[rust_*]`
  attributes in Lean, from which we automatically generate the corresponding
  mapping (@sonmarcho); we intend to add support for `.toml` file in the future

**Lean, releases and documentation**
* We do our best to keep our dependency on Lean up to date.
  The Lean toolchain went from v4.19.0 to v4.36.0-rc2.
* The Lean library migrated to the Lean module system (@oliver-butterley);
* Prebuilt releases are published on GitHub for Linux and macOS, including a precompiled
  Lean library (@joshlf, @Nadrieril, @jswrenn);
* There is a documentation landing page and issue templates (@oliver-butterley), a PR
  template, and skill files for AI agents (@sonmarcho);
* `dune-project` now specifies its dependencies (@LebedevRI), and OCaml 5.2 and 5.3 are
  supported (@msprotz); plus regular Charon updates and release and nix fixes (@Nadrieril,
  @N1ark).
