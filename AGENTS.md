# Maintainer and Agent Guide

This file governs work throughout this repository. It is written for both human
maintainers and coding agents. Bitcoin node software is security-critical: make
small, reviewable changes, preserve provenance, and prefer evidence over
assumptions.

## Project mission

Maintain a Bitcoin Knots-derived full node that:

1. follows Bitcoin Core closely for consensus correctness, security fixes,
   interoperability, and maintainability;
2. preserves the useful Knots character: full verification, operator choice,
   configurable local policy, practical wallet/node features, and carefully
   reviewed improvements that may live outside Core;
3. builds and is tested on Linux and Windows; and
4. does **not** implement or activate BIP110/RDTS.

BIP110/RDTS is outside this fork's scope. Do not import it directly, under a new
name, through a default change, or as an unnoticed dependency of another patch.
Changing that boundary requires an explicit public project decision; an agent
must never infer it from an upstream merge.

## Upstreams and trust boundaries

Use three remotes with unambiguous names:

```text
origin          this fork (push and pull)
knots-upstream  https://github.com/bitcoinknots/bitcoin.git
core-upstream   https://github.com/bitcoin/bitcoin.git
```

Set them up when absent:

```bash
git remote add knots-upstream https://github.com/bitcoinknots/bitcoin.git
git remote add core-upstream https://github.com/bitcoin/bitcoin.git
git fetch --tags knots-upstream
git fetch --tags core-upstream
```

Never force-push a shared maintenance branch. Never treat a remote branch name,
tag, commit author, or signed release as proof that a change is in scope.

The repository's initial exclusion baseline is commit
`7b009f5531b9641f3fe5456f668638c5ddd5929a` (the 29.2 Knots line in this
fork). The source tree at that point has no explicit BIP110/RDTS implementation.
This is a starting point for review, not a permanent allow-list: inspect every
later change semantically.

## Upstream synchronization workflow

Do not broadly merge the current Knots branch into the maintenance branch.
Instead, use a temporary integration branch and keep a written audit in the PR
description or commit message.

1. Fetch both upstreams and identify the last imported Core and Knots commits.
2. Review Bitcoin Core changes first. Classify each as consensus, validation,
   P2P, policy/mempool, wallet, GUI/RPC, build/dependency, test, or documentation.
3. Import applicable Core security fixes, bug fixes, and maintenance changes in
   dependency order. Prefer the original commit or a minimal conflict-resolution
   commit so `git blame` and commit attribution remain useful.
4. Compare Knots against the matching Core release branch. Consider only the
   Knots delta not already supplied by Core.
5. Exclude BIP110/RDTS commits and every prerequisite or follow-up whose only
   purpose is that proposal. For mixed commits, reconstruct the safe portion
   with attribution and explain the split.
6. Re-check defaults, chain parameters, version-bits/deployment logic, script
   validation, block acceptance, reorg behavior, assumeutxo data, checkpoints,
   mempool admission, mining templates, and peer discouragement. A feature can
   affect the excluded behavior without containing the strings `BIP110` or
   `RDTS`.
7. Run the proportional test suite and both required platform builds. Do not
   resolve a conflict by deleting a Knots behavior merely to make a merge easy.
8. Record the exact source commit IDs, deviations, excluded commits, test
   commands, and results.

Useful review commands include:

```bash
git log --left-right --cherry-pick --oneline <old>...<new>
git range-diff <old-range> <new-range>
git show --stat --summary <commit>
git diff --check
git grep -n -i -E 'bip[- ]?110|rdts|reduced.data.temporary'
```

String searches are only a first pass. Read the diff, its tests, its callers,
and its prerequisites. If a change may alter mainnet consensus and its behavior
is not already established by the tracked Bitcoin Core release, stop and request
maintainer review.

## Design priorities

Apply these in order when choices conflict:

- **Consensus safety and compatibility.** Track Bitcoin Core's established
  mainnet consensus behavior. Never disguise a consensus change as policy.
- **Independent verification.** Preserve the ability to fully validate the
  chain and payments without trusting a third party.
- **Operator sovereignty.** Keep useful local relay, mining, wallet, privacy,
  resource, and policy controls understandable and configurable. Local policy
  must not unexpectedly redefine consensus validity.
- **Security and privacy.** Minimize trust, data leakage, unsafe dependencies,
  and surprising network behavior. Defaults must be defensible for ordinary
  node operators.
- **Core compatibility.** Reuse Core APIs, data formats, tests, and architecture
  unless a documented Knots benefit justifies divergence.
- **Useful Knots enhancements.** Retain well-tested fixes and features that
  improve the node or wallet even when they are not accepted by Core.
- **Low maintenance cost.** Avoid Knots-only refactors. Send generally useful
  refactors and broadly applicable fixes to Bitcoin Core first when practical.

Do not turn policy preferences into claims of consensus protection. Document
whether each behavior is consensus, local mempool/relay policy, mining policy,
wallet behavior, or user interface.

## Change requirements

- Read the nearest documentation and tests before editing.
- Keep patches narrow; do not mix synchronization, cleanup, and new behavior.
- Add unit or functional coverage for behavior changes. A bug fix should include
  a regression test when feasible.
- Preserve user data and configuration compatibility. Call out migrations,
  reindex requirements, wallet effects, RPC changes, and default changes.
- Never use real wallets, production data directories, mainnet funds, or live
  credentials in tests.
- Preserve original copyright notices and authorship. When adapting a patch,
  retain `Author` where accurate and add `Co-authored-by`/source references as
  appropriate.
- Do not edit `COPYING` to relicense upstream work. New contributions remain
  under the repository's MIT license unless the maintainers explicitly decide
  otherwise.

Every synchronization PR should answer:

```text
Core base/imported commits:
Knots base/imported commits:
Excluded BIP110/RDTS commits or dependencies:
Consensus impact:
Policy/default impact:
Data/wallet/RPC compatibility:
Linux build and tests:
Windows build and tests:
Manual review still required:
```

## Required builds and tests

Use a clean build directory. At minimum, every release candidate and every
change touching shared C++ code must pass Linux and Windows CI.

Linux (see `doc/build-unix.md` for dependencies):

```bash
cmake -B build-linux -DBUILD_TESTS=ON
cmake --build build-linux -j2
ctest --test-dir build-linux --output-on-failure
python3 build-linux/test/functional/test_runner.py
```

Windows native, from Developer PowerShell for Visual Studio 2022 (see
`doc/build-windows-msvc.md`):

```powershell
cmake -B build-windows --preset vs2022-static
cmake --build build-windows --config Release -j 2
ctest --test-dir build-windows --build-config Release --output-on-failure
python build-windows/test/functional/test_runner.py
```

The documented MinGW/WSL cross-build in `doc/build-windows.md` is also supported
and is useful for release artifacts. For documentation-only changes, lint and
link/path checks may be sufficient; state why compilation was skipped.

Before release, also verify installation/packaging, start a fresh regtest node,
exercise RPC startup/shutdown, and compare user-visible defaults with the last
release. Reproducible release procedures and signed checksums should follow the
upstream Guix/release documentation rather than an ad-hoc binary upload.

## Documentation and attribution

Keep `README.md` accurate about this fork's scope. Do not present this fork as
official Bitcoin Core or official Bitcoin Knots. Preserve the MIT license,
upstream notices, commit history, and prominent thanks to Bitcoin Core
contributors, Bitcoin Knots contributors, and Luke Dashjr for creating and
maintaining Bitcoin Knots.
