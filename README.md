# Bitcoin Knots — Core-aligned, without BIP110

https://bitcoinknots.org

This is an independent fork of Bitcoin Knots. Its purpose is to preserve the
useful Knots node and wallet while following Bitcoin Core closely and excluding
BIP110/RDTS. It is not an official release of either Bitcoin Knots or Bitcoin
Core.

## What is Bitcoin Knots?

Bitcoin Knots connects to the Bitcoin peer-to-peer network to download and fully
validate blocks and transactions. It also includes a wallet and graphical user
interface, which can be optionally built.

The official project describes Knots as a Bitcoin Core derivative containing
improvements that are backported from, proposed for, or maintained outside
Core's main tree. Its published feature set includes bug fixes, advanced node
and wallet features, and configurable local policy. See the official
[Bitcoin Knots website](https://bitcoinknots.org/), its
[detailed feature contrast](https://bitcoinknots.org/files/29.x/29.4.knots20260508/bitcoin-29.4.knots20260508.desc.html),
and this repository's [documentation](doc/README.md).

## Maintenance objectives

This fork is guided by the following objectives:

- **Validate independently.** A node should verify the chain and incoming
  payments itself, minimizing reliance on third parties.
- **Keep operators in control.** Preserve useful, understandable configuration
  of local mempool, relay, mining, wallet, privacy, and resource policy. Clearly
  distinguish local policy from Bitcoin consensus.
- **Stay close to Bitcoin Core.** Regularly import applicable Core security,
  correctness, interoperability, and maintenance work to reduce unnecessary
  divergence.
- **Preserve useful Knots improvements.** Retain carefully reviewed fixes and
  features that benefit node operators even when they are not in Core.
- **Exclude BIP110/RDTS.** This fork does not implement or activate that proposed
  consensus change. Imports from current Knots upstream are reviewed commit by
  commit so unrelated improvements can be retained without pulling it in.
- **Prefer reviewable engineering.** Avoid fork-only refactors, keep provenance,
  require tests for behavioral changes, and treat consensus-adjacent code as
  security-critical.
- **Support Linux and Windows.** Both are required build and test targets, not
  best-effort ports.

These objectives draw from Knots' own development guidance: most general work
should happen in Core first, while Knots can carry useful features outside
Core; tests and independent review are essential; and unnecessary Knots-only
refactoring is discouraged. The detailed maintainer workflow, including the
BIP110 exclusion review, is in [AGENTS.md](AGENTS.md). The exact commits,
exclusions, and test evidence for the current 29.4 synchronization are recorded
in the [upstream synchronization audit](doc/upstream-sync-2026-08-15.md).

## Building

The build uses CMake. Consult the platform guides for dependencies and all
supported options.

Linux:

```bash
cmake -B build
cmake --build build -j2
ctest --test-dir build --output-on-failure
```

See [Unix build notes](doc/build-unix.md).

Windows (Developer PowerShell for Visual Studio 2022):

```powershell
cmake -B build --preset vs2022-static
cmake --build build --config Release -j 2
ctest --test-dir build --build-config Release --output-on-failure
```

See the [native MSVC guide](doc/build-windows-msvc.md) or the
[MinGW/WSL cross-build guide](doc/build-windows.md). CI exercises native Windows
and Linux/cross-platform configurations; releases should not be made unless the
required jobs pass.

## Downloadable builds

The [Downloadable builds workflow](https://github.com/charcode/bitcoin/actions/workflows/build-artifacts.yml)
produces Linux x86-64 and Windows x86-64 archives containing the node, command
line tools, wallet support, and Qt GUI. Download the latest successful dated
build directly:

- [Windows x86-64 ZIP](https://github.com/charcode/bitcoin/releases/latest/download/bitcoin-knots-windows-x86_64.zip)
- [Linux x86-64 tar.gz](https://github.com/charcode/bitcoin/releases/latest/download/bitcoin-knots-linux-x86_64.tar.gz)
- [SHA256 checksums](https://github.com/charcode/bitcoin/releases/latest/download/SHA256SUMS-latest)

Archive names include the build version and platform, for example
`bitcoin-knots-2026.08.16.001-windows-x86_64.zip`. Builds from ordinary branch
runs are available as GitHub Actions artifacts for 30 days. Dated `v*` tags are
also attached to the corresponding [GitHub Release](https://github.com/charcode/bitcoin/releases),
with the stable links above redirected to the newest successful tagged build.

These automated artifacts are unsigned development builds, not official
Bitcoin Core or Bitcoin Knots releases. Check the included `BUILDINFO.txt` and
SHA256 checksum before testing them, and do not replace a production node or
wallet until the relevant release validation has passed.

## License

This software is released under the MIT License. See [COPYING](COPYING). Keep
the copyright and permission notice with copies or substantial portions of the
software, and preserve applicable notices in third-party components.

## Acknowledgements

This project stands on the work of Bitcoin Core and Bitcoin Knots contributors.
In particular, sincere thanks to **Luke Dashjr** for creating Bitcoin Knots and
for the many years of engineering, review, release work, and maintenance that
made this codebase possible. Forking a project does not diminish the authorship
or effort recorded in its history; we intend to preserve both.

## Development process

Development generally takes place as part of [Bitcoin Core](https://github.com/bitcoin/bitcoin), and is merged into
Knots for each release.

Even if your pull request to Core is closed, or if your feature is not
suitable for Core (eg, because it builds on a feature not supported in Core;
relies on centralised services; etc), it may still be eligible for inclusion
in Bitcoin Knots. In this case, a pull request may be opened on the
[Knots GitHub](https://github.com/bitcoinknots/bitcoin) for review and consideration.
When accepted, you are expected to maintain the submitted branch in your own
repository, and it will be automatically merged into new releases of Knots.

Changes to this fork must also follow [AGENTS.md](AGENTS.md), especially its
Core/Knots synchronization procedure and BIP110/RDTS exclusion boundary.

## Testing

Testing and code review is the bottleneck for development; we get more pull
requests than we can review and test on short notice. Please be patient and help out by testing
other people's pull requests, and remember this is a security-critical project where any mistake might cost people
lots of money.

### Automated Testing

Developers are strongly encouraged to write [unit tests](src/test/README.md) for new code, and to
submit new unit tests for old code. Unit tests can be compiled and run
(assuming they weren't disabled during the generation of the build system) with: `ctest`. Further details on running
and extending unit tests can be found in [/src/test/README.md](/src/test/README.md).

There are also [regression and integration tests](/test), written
in Python.
These tests can be run (if the [test dependencies](/test) are installed) with: `build/test/functional/test_runner.py`
(assuming `build` is your build directory).

The CI (Continuous Integration) systems make sure that every pull request is built for Windows, Linux, and macOS,
and that unit/sanity tests are run automatically.

### Manual quality assurance (QA) testing

Changes should be tested by somebody other than the developer who wrote the
code. This is especially important for large or high-risk changes. It is useful
to add a test plan to the pull request description if testing the changes is
not straightforward.

## Translations

Changes to translations as well as new translations can be submitted to
[Bitcoin Core's Transifex page](https://explore.transifex.com/bitcoin/bitcoin/).

Translations are periodically pulled from Transifex and merged into the git repository. See the
[translation process](doc/translation_process.md) for details on how this works.

**Important**: We do not accept translation changes as GitHub pull requests because the next
pull from Transifex would automatically overwrite them again.
