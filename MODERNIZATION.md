# cooViewer fork — change log & maintenance notes

This is a **downstream fork** of [MacPaw/universal-detector](https://github.com/MacPaw/universal-detector),
vendored by [cooViewer](https://github.com/shunnag/cooViewer) (via XADMaster, for archive-filename
charset detection). It carries a small, surgical set of fixes on top of upstream until (and if)
they are accepted upstream. **All credit belongs to the original authors** — MacPaw for the
Objective-C wrapper and the Mozilla project for the vendored `universalchardet` — this fork only
stands on their work.

## Guiding principles

Same discipline as the XADMaster fork: surgical, one-concern commits; portability preserved; no
rewrites; every change marked inline with `// [cooViewer]` and recorded below; correctness first.
Each change is written to rebase cleanly onto future upstream.

## License

The Objective-C wrapper (`UniversalDetector.*`, `WrappedUniversalDetector.*`) and the top-level
`LICENSE` are **LGPL 2.1**. The vendored `universalchardet/` subtree is Mozilla code under the
**MPL 1.1 / GPL 2.0 / LGPL 2.1 tri-license**; its per-file license blocks are preserved unchanged.
Modifications are noted inline (`// [cooViewer]`) and dated in the table below, satisfying the
"state changes" obligation of both licenses. The library remains dynamically linked by cooViewer
(embedded framework) and this fork's source is public.

## Base

- Forked from upstream commit `4eb832d999628edcd3d134e46bd35357c8c99a85` (`1.1-6-g4eb832d`).

## How to resync with upstream

1. `git remote add upstream https://github.com/MacPaw/universal-detector.git` (once).
2. `git fetch upstream` then `git rebase upstream/master`.
3. Drop any commit whose fix has landed upstream; update the "Base" line.
4. Rebuild cooViewer's frameworks (`rm -rf Frameworks` then build) and run its test suite;
   update the submodule pin in the parent repo.

## Verification

Built and exercised through cooViewer's frameworks and via an AddressSanitizer + UBSan fuzzing
campaign that drives archive parsing (which invokes charset detection on entry names). The change
below eliminates the UBSan enum-range findings without altering detection results (cooViewer's
XCTest suite and the detector's own behavior are unchanged).

## Changes (newest last)

| # | Date | File(s) | Category | Change | Upstream |
|---|------|---------|----------|--------|----------|
| 1 | 2026-08-17 | `universalchardet/nsCodingStateMachine.h` | hardening | The coding state machines store intermediate state numbers (0..N) into an `nsSMState` variable, but `nsSMState` was a 3-value `enum` (`eStart`/`eError`/`eItsMe`); loading an unnamed value is undefined behavior in C++ (`-fsanitize=enum` / UBSan). Keep the three terminal states as named constants (anonymous `enum`) but typedef `nsSMState` to a plain `PRUint32`, so every state value is valid. Detection behavior is unchanged. | upstreamable |
| 2 | 2026-08-17 | `universalchardet/nsEscSM.cpp` | security (CWE-125) | `ISO2022JPSMModel` uses 10 byte classes (`classFactor` is 10 and `ISO2022JP_cls` assigns classes up to 9), but `ISO2022JPCharLenTable` had only 8 entries, so `nsCodingStateMachine::NextState`'s `charLenTable[byteCls]` read 1-2 `PRUint32` past the end for class 8/9 (global-buffer-overflow, reached through gzip filename charset detection). Size the table to the class count, like the CN (9) and HZ (6) models. Found by ASan fuzzing. | upstreamable |
