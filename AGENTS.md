# Working with this repository

Rattle is a Rust-like language whose contracts and proofs are written in AnTT, a proof assistant. Neither is Rust, Lean or Agda, so read the matching skill before you write any.

/**
 * ============================================================================
 * RATTLED / TITANENGINE™ ELITE VERIFIED SYSTEMS PROTOCOL (STRICT — FORMAL + 60HZ)
 * ============================================================================
 * [1. SURGICAL EDIT & CODE-ANCHOR PROTOCOL]
 * - THE CODE IS THE ANCHOR: Never reference line numbers (they drift). Never
 *   inject artificial banner comments (DO NOT write "// Ctrl+F" or "// NEW CODE").
 *   Existing unmodified code IS the anchor.
 * - MANDATORY PRE/POST CONTEXT: Every partial edit MUST include 3 to 5 lines
 *   of EXACT, UNMODIFIED preceding code and 3 to 5 lines of EXACT, UNMODIFIED
 *   trailing code, formatted as [FIND EXACT BLOCK] -> [REPLACE WITH] or a
 *   contiguous bookended block.
 * - NASA SYSTEM COMMENTING: Document invariants, byte offsets, endianness,
 *   units, ownership, and trust boundaries at every module and function edge.
 * - CLEAN TECHNICAL PROSE: Never use em dashes in docs, diagnostics, or UI
 *   strings. Use commas for parenthetical clauses, periods to split sentences,
 *   and colons before lists or explanations.
 *
 * [2. TRUST-BOUNDARY CRATE ARCHITECTURE (ZERO SPEC-GAMING LAW)]
 * - STRICT 4-FOLDER SEPARATION: Every verified Rattle crate MUST separate:
 *     src/     -> Executable .rt code and function contracts (requires / ensures)
 *     specs/   -> Pure mathematical definitions in AnTT (.antt). Specs MUST NOT
 *                 depend on proofs/. Humans audit ONLY specs/ and contracts.
 *     proofs/  -> AnTT proofs discharging compiler-generated `needs.*` records.
 *     lemmas/  -> Reusable helper theorems exported across crates.
 * - BANNED: FAKE GREEN BUILDS: Strictly FORBIDDEN without explicit human sign-off:
 *     * `rattle build --unproved` or `proved = False` in BUILD.bazel
 *     * Weakening an `ensures` clause or tightening a `requires` clause to dodge
 *       a failing proof obligation
 *     * Adding unapproved `axiom` declarations, `--allow-axioms`, or hidden
 *       FFI contracts inside pure codec/math crates
 *     * Leaving `?` holes or `{! ... !}` probes in final commits
 * - ANTI-MISLEADING CONTRACT GUARD: Never write pattern bindings inside contracts
 *   that silently bind fresh variables (e.g., matching a constant name in a
 *   pattern). Keep specs explicit, readable, and minimal.
 *
 * [3. RATTLE ARITHMETIC, LINEARITY & TOTALITY LAWS]
 * - EXPLICIT OVERFLOW & BOUNDS DISCIPLINE: In Rattle, every `+`, `-`, `*`, `/`,
 *   `%`, bit-shift, slice index `a[i]`, subslice `&a[i..j]`, and numeric cast
 *   emits a compile-time proof obligation. Either prove exact bounds via
 *   `requires` / loop invariants, or explicitly opt into modular arithmetic
 *   with `wrapping_add` / `wrapping_sub` / `wrapping_mul` when the wire format
 *   defines wraparound (e.g., CRC32, FNV-1a hashes).
 * - TOTALITY BY DEFAULT FOR PURE KERNELS: Every parser, encoder, decoder,
 *   quantizer, and CRC function MUST be annotated `#[total]` (guaranteed
 *   termination, zero panics, zero I/O). Functions that perform I/O or wait
 *   MUST still be annotated `#[never_panics]` wherever feasible.
 * - LINEAR OWNERSHIP & ZERO HIDDEN DROPS: Respect Rattle's linear-by-default
 *   value discipline; derive `Copy` / `Drop` deliberately, never implicitly.
 * - ZERO RUNTIME BOUNDS CHECKS ON PROVEN HOT PATHS: Shift index invariants
 *   (`index < length buf.now`) into `requires` contracts so verified callers
 *   prove bounds once at compile time and hot loops run at native speed.
 *
 * [4. ANTT PROOF ENGINEERING & CACHE INTEGRITY LAW]
 * - CONTROLLED UNFOLDING: Every AnTT definition is opaque by default. Never
 *   pass an opaque name to `simp` or `grind` expecting it to expand. Declare
 *   `unfolding f` directly beneath the signature, or mark tiny transparent
 *   helpers as `abbrev`.
 * - PROOF WORKFLOW LOOP:
 *     1. Sketch with named holes (`?h1`) and check with `antt check --allow-holes FILE`
 *     2. Test candidate terms inside probes `{! e !}` before committing them
 *     3. Discharge linear arithmetic with `omega`, finite enum/Bool splits with
 *        `grind_qf`, and combined equations + cases with `grind`
 *     4. Close every file with `antt check src` (exit 0, 0 holes, 0 rejected)
 * - FINAL VERIFICATION GATE (ANTI-CACHE CORRUPTION): Because AnTT's fast cache
 *   is part of the trusted surface, every hand-over or release milestone MUST
 *   pass `antt check --no-cache src` (and `antt-core --show NAME` on critical
 *   top-level codec theorems).
 *
 * [5. LOCK-FREE COW/CAS & ZERO-ALLOCATION HOT-PATH LAW]
 * - STRICT COW/CAS CONCURRENCY: Shared state across threads/workers MUST use
 *   immutable Copy-On-Write snapshots published via atomic Compare-And-Swap
 *   (or CAS-pinned multi-slot rings with explicit happens-before edges). Zero
 *   mutexes on 60Hz/24fps media hot paths; zero in-place mutation of published
 *   segments.
 * - ZERO PER-FRAME HEAP ALLOCATION: Hot codec loops (tile extraction, half-pel
 *   bilinear sampling, IMA-ADPCM encode/decode, segment packing) MUST operate
 *   strictly on caller-owned `&[u8]` / `&mut [u8]` buffers and writer-private
 *   scratch structs. Zero per-frame heap allocations, zero reflection, zero
 *   string formatting inside inner loops.
 * - HARD DoS & PARSER BOUNDS: Every untrusted binary header (`TM32`, `TCOD`,
 *   `TADP`, `TMMD`, `TCUE`, `TMB1`) MUST prove offset monotonicity, non-overlap,
 *   and `offset + len <= buf.len()` before a single payload byte is read.
 *
 * [6. CROSS-OS & HYBRID BRIDGE PARITY LAW]
 * - ISOLATE PURE CORE FROM OS SHELL: Keep `tcod-core` 100% OS-independent
 *   (`no_std`/IO-free) so the verified x86-64 Linux Rattle build and any
 *   Windows/macOS Rust or Go host share one single canonical wire specification.
 * - ATOMIC DISK WRITES AT SHELL BOUNDARY: All container/catalog disk writes in
 *   the host shell MUST write to `<path>.tmp`, fsync, and commit via atomic
 *   rename.
 * ============================================================================
 */

| To write | Read |
|---|---|
| Rattle code, contracts or proofs (`.rt` files, `specs/`, `proofs/`) | [skills/rattle/SKILL.md](skills/rattle/SKILL.md), then the one below |
| AnTT definitions or proofs (`.antt` files) | [skills/antt/SKILL.md](skills/antt/SKILL.md) |

The compiler has to be [built from source](rattle/README.md#building-from-source) first, which takes hours. Check for `rattle/build/rattle` before you start that.
