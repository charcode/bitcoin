# Knots 29.4 upstream synchronization audit

Date: 2026-08-15

This audit records the first synchronization of this fork after
`7b009f5531b9641f3fe5456f668638c5ddd5929a`. The objective was to import the
Bitcoin Core and Bitcoin Knots maintenance work available on the official
`29.x-knots` branch while excluding BIP110/RDTS and changes coupled to it.

## Source points

| Role | Commit | Description |
| --- | --- | --- |
| Fork baseline | `7b009f5531b9641f3fe5456f668638c5ddd5929a` | Local 29.2 Knots baseline |
| Bitcoin Core 29.x | `3fc0865963a38b871e9f7d94e6151c4953563516` | Core 29.4 finalization as merged by Knots |
| Knots reviewed tip | `2d531eaf4b0801278b3e928cf9df3b3852001d0a` | Official `29.x-knots` at review time |
| Last bulk-imported Knots step | `a3c8cb51abef03099b087ef15002e0769a10c558` | `rwconf_policy-29.3+knots` merge |

The official tip contained 441 first-parent steps and 1,685 total reachable
commits after the baseline. Many are merge/rebuild ancestry rather than 1,685
independent changes to the final source tree.

## Included changes

The sanitized tree includes 426 of the 427 first-parent steps from the baseline
through `a3c8cb51ab`, excluding only the early RDTS service-bit merge
`c4e8a4fca4`. It then imports these later, independently reviewed changes:

- `343d8f3c83` — rendered SVG icon support;
- `ce5c4a70a9` — copyright-year update;
- `a753965276` — OCR Bitcoin bundled font update;
- `085b3cd56d` — updated Knots branding; and
- `fe4df879cc` — exclude historical release notes from release tarballs.

The safe portions of mixed documentation commit `ad947e12a2` were reconstructed
without its BIP110 entry. The maintenance line uses the distinct development
suffix `.knots20260508.nobip110` and is not marked as a release build.

To reproduce the exact bulk list after fetching `knots-upstream`:

```bash
git log --first-parent --reverse --format='%H %s' \
  7b009f5531b9641f3fe5456f668638c5ddd5929a..a3c8cb51abef03099b087ef15002e0769a10c558
```

Omit `c4e8a4fca4a3831f917bcc4f9ace9b60ad63f808` from that output. The command
is preferred to a copied list because it preserves exact, locally inspectable
commit objects and merge ancestry.

### Notable imported Core maintenance

- Bitcoin Core 29.3 and 29.4 backports and release finalization;
- wallet-directory deletion and follow-up fixes;
- the CVE-2025-46598 fix series;
- corrected lifetime of precomputed transaction data (CVE-2024-52911);
- validation, reindex, chainstate, block-file, and database correctness fixes;
- P2P v2, Tor, I2P, SOCKS5, RPC binding, shutdown, and connection fixes;
- wallet migration, descriptor, external-signer, coin-selection, backup, and
  database fixes;
- LevelDB, libsecp256k1, Boost, Qt, MinGW, Guix, and CI maintenance; and
- expanded unit and functional regression coverage.

### Notable imported or refreshed Knots work

- configurable mempool, datacarrier, dust, RBF, TRUC, script-size, sigop, and
  mining policies, kept distinct from consensus validity;
- Knots RPCs and compatibility behavior, wallet utilities, coin control,
  mempool statistics, block view, network watch, and GUI controls;
- Tor pairing/private-instance support, per-network proxy behavior, network
  diagnostics, notifications, and RPC authentication improvements;
- wallet import/export, PSBT, Codex32, message-signing, fee-management, and
  external-signer features;
- resource controls for memory, I/O priority, pruning during initialization,
  script threads, database file sizing, and automatic reindexing; and
- accumulated bug fixes and tests from Core pull requests and Knots-maintained
  branches.

These categories summarize the sanitized tree delta. Use the first-parent log
above and `git show <commit>` for the authoritative per-change list.

## Explicitly excluded or deferred changes

| Commit | Disposition | Reason |
| --- | --- | --- |
| `c4e8a4fca4` | Excluded | Advertises the RDTS service bit. |
| `b2ecf238f3` | Excluded | Combined BIP110/RDTS consensus, deployment, network, policy, UI, build, and test stack. |
| `42895f40de` | Excluded | Rejects Taproot miniscript descriptors specifically under reduced-data rules. |
| `1004263958` | Excluded | Seed generator requires `NODE_REDUCED_DATA`; generated seeds are therefore RDTS-filtered. |
| `99543eb23a` | Excluded | Repairs chainstate inherited from RDTS-invalid blocks. |
| `ad947e12a2` | Split | Safe Knots BIP documentation was reconstructed; its BIP110 entry was omitted. |
| `1d1bb71449` | Replaced | Official version metadata identifies the BIP110-enabled release; this fork uses its own suffix. |
| `36e4f738b7` | Deferred | Deletes release-note fragments as part of the coupled upstream release finalization. |
| `40c268945f` | Excluded | Official 29.4 release notes describe the BIP110-enabled release. |
| `2d531eaf4b` | Deferred | Generated manpages, completions, and example configuration contain RDTS options; regenerate from this fork before release. |

The combined RDTS merge also contains small generic-looking prerequisites such
as consensus-option plumbing and clickable warning links. They were excluded
because their inclusion and test coverage are coupled to that consensus stack.
They may be proposed later as independent patches with independent motivation.

## Resulting tree audit

The post-sanitization keyword scan found no BIP110/RDTS implementation,
configuration, service bit, test, or documentation. Hits for `rdtsc` in
`src/random.*` are the unrelated CPU timestamp-counter instruction.

Relative to the baseline, the sanitized source changes 263 files with roughly
5,100 insertions and 1,938 deletions before adding this audit and the fork README.

## Verification

Linux x86-64, Ubuntu 24.04 under WSL2:

- configured with GCC 13.3, GUI/ZMQ/BDB/bench disabled, descriptor wallet and
  tests enabled;
- daemon, CLI, wallet and transaction utilities, and `test_bitcoin` built;
- all 143 CTest targets passed; and
- 13 targeted functional variants passed across initialization, pruning,
  reindex, chain tie-breaking, mempool/datacarrier policy, P2P v1/v2, RPC bind,
  descriptor wallet sending, and wallet startup.

Two functional variants were skipped: wallet migration needed previous-release
binaries, and the legacy-wallet send variant needed Berkeley DB.

Windows x86-64 cross-build, Ubuntu 24.04 Docker with MinGW-w64 13 POSIX:

- the depends toolchain built with Qt, QR, ZMQ, BDB, UPnP, and USDT disabled;
- CMake configured the Windows target with descriptor wallet and tests; and
- `bitcoind.exe`, `bitcoin-cli.exe`, `bitcoin-tx.exe`, `bitcoin-util.exe`,
  `bitcoin-wallet.exe`, and `test_bitcoin.exe` built successfully as PE x86-64
  binaries.

Windows runtime tests and the GUI were not exercised in this pass. Native
Visual Studio and full Windows GUI CI remain required before a release.
