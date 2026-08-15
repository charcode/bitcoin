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

Two functional variants were skipped in this initial lane: wallet migration
needed previous-release binaries, and the legacy-wallet send variant needed
Berkeley DB. Both gaps were covered by the later legacy-wallet lane below.

Linux x86-64 legacy-wallet lane, Ubuntu 24.04 under WSL2:

- a fresh checkout of `0ccedb69df` built the repository-pinned Berkeley DB
  4.8.30, SQLite 3.46.1, Boost 1.81, and libevent 2.1.13 through `depends`;
- CMake enabled both Berkeley DB legacy wallets and SQLite descriptor wallets,
  and all 143 CTest targets passed;
- all required historical Bitcoin Core binaries from v0.14.3 through v28.0
  were downloaded and checksum-verified by `get_previous_releases.py`;
- the previously skipped backwards-compatibility, inactive-HD-chain, and
  wallet-upgrade legacy tests passed against those releases; and
- 53 of the 54 registered `--legacy-wallet` functional variants passed after
  isolated reruns. The remaining `interface_bitcoin_cli.py` failure is not a
  wallet test: its wall-clock measurement was approximately 55 ms short of a
  five-second assertion while the implementation correctly used a monotonic
  clock. This was reproducible under WSL clock adjustment and does not exercise
  Berkeley DB.

Windows x86-64 cross-build, Ubuntu 24.04 Docker with MinGW-w64 13 POSIX:

- the depends toolchain built with Qt, QR, ZMQ, BDB, UPnP, and USDT disabled;
- CMake configured the Windows target with descriptor wallet and tests; and
- `bitcoind.exe`, `bitcoin-cli.exe`, `bitcoin-tx.exe`, `bitcoin-util.exe`,
  `bitcoin-wallet.exe`, and `test_bitcoin.exe` built successfully as PE x86-64
  binaries.

Native Windows x86-64, Windows 11:

- Visual Studio Build Tools 2022 17.14.26, MSVC 19.44.35222, CMake 3.31.6,
  Windows SDK 10.0.26100, and the `vs2022-static`/`x64-windows-static` vcpkg
  preset configured Qt 5.15.15, QR support, SQLite descriptor wallets, and
  Berkeley DB 4.8.30 legacy wallets;
- the complete Release build produced the node, CLI and wallet utilities,
  `bitcoin-qt.exe`, `test_bitcoin.exe`, and `test_bitcoin-qt.exe`;
- this build found and fixed a native-only GUI build defect: the OCR font rule
  used Unix `mv`; it now uses the cross-platform `cmake -E rename`;
- the native CTest run had 141 passes, one expected compiler test skip, and two
  environment-specific failures. Every Berkeley DB and wallet unit suite
  passed. `fs_tests/create_directories` requires the Windows symbolic-link
  privilege, which was unavailable in this session. `test_bitcoin-qt` passed
  using its default isolated `minimal` Qt platform. With CTest's forced real
  `windows` platform, every GUI test group passed except the wallet PSBT copy
  assertion after the automation desktop repeatedly rejected `OpenClipboard`;
- a native `wallet_basic.py --legacy-wallet --timeout-factor=2` functional run
  passed, including mining, send RPCs, import behavior, reindex, transaction
  retrieval, and zero-confirmation change behavior;
- a clean-datadir `bitcoind.exe` runtime test created a non-descriptor wallet,
  confirmed `format: bdb`, generated a block, stopped cleanly, then restarted,
  explicitly reloaded the wallet, and confirmed its persisted transaction and
  chain height; and
- a separate clean-datadir `bitcoin-qt.exe` smoke test loaded the real Windows
  Qt plugin, became regtest RPC-ready, and shut down with exit code 0. An
  earlier attempt encountered a transient LevelDB file-replacement lock in a
  different fresh datadir; the retry did not reproduce it.

The native build and runtime requirements are therefore covered. Release CI
should still run with Windows Developer Mode (or equivalent symlink privilege)
and an interactive desktop so the two environment-constrained CTest cases can
be required rather than qualified.
