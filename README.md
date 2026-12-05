# Elixir — release artifacts

**Elixir is a governed recovery layer for AI agents.** Observe → Diagnose → Repair/Refuse →
Verify → Recover.

This repository contains **only published release artifacts**. There is no source code here, and
that is deliberate: what you install is the artifact Elixir packages, tests and validates — not
the working tree it was built from. Elixir is developed in a private repository.

Product site: **https://agentdoctormd.com**

## Download

Every release is one archive, one checksum file, and one manifest of measured facts. Get them
from the [Releases](../../releases) page, or:

```bash
curl -LO https://github.com/bdjones0545/elixir-releases/releases/download/v0.4.0-alpha/elixir-v0.4.0-alpha.tar.gz
curl -LO https://github.com/bdjones0545/elixir-releases/releases/download/v0.4.0-alpha/elixir-v0.4.0-alpha.tar.gz.sha256
```

## Verify before you install

Always check the checksum before extracting. Refuse to install on any mismatch.

```bash
# Linux
sha256sum -c elixir-v0.4.0-alpha.tar.gz.sha256

# macOS
shasum -a 256 -c elixir-v0.4.0-alpha.tar.gz.sha256
```

**What this does and does not prove.** SHA-256 verifies the archive's *integrity* against the
checksum you downloaded — that the file was not truncated, corrupted or altered in transit. It
does **not** by itself establish publisher identity: an attacker who could replace the archive
could replace the checksum beside it. There is no detached signature for this release. Treat the
checksum as protection against a damaged or substituted download, not as proof of origin.

## Install

```bash
tar -xzf elixir-v0.4.0-alpha.tar.gz
cd elixir-v0.4.0-alpha
npm ci
npm run bootstrap
npm run doctor
```

`npm ci` installs exactly the dependency versions pinned by the shipped lockfile. `bootstrap`
reports what this install still needs from a person and changes nothing on its own. `doctor` tells
you what is working.

**`INERT` does not mean broken.** It means working as designed and waiting on a decision only a
person can make. A fresh install issues no production authority, registers no agents and protects
none — every one of those is something an operator chooses.

Requires **Node.js ≥ 20**. No GitHub account, no repository access and no source checkout are
needed at any point.

## What is in the archive

The certified artifact, and nothing else. The packaging build runs the shipped test suite **and**
the shipped validator *inside the package* and deletes its own output if either fails, so "the
thing that was tested" and "the thing you install" are the same bytes. The archive is a verbatim
copy of that output — no files are re-selected after validation.

It contains no `.git`, no installed dependencies, no development tooling, and no deployment state
from the machine that built it.

Each release's `.manifest.json` records the measured facts: version, archive SHA-256, byte size, a
digest over the extracted tree, file count, licence, and the source commit it was built from.

## Reproducibility

Archives are built deterministically. Everything describing the *builder* rather than the
*product* is normalised away — modification times, uid/gid, user and group names, extended
attributes, macOS resource forks, and the gzip header's own timestamp. Two builds of the same
certified artifact produce the same SHA-256.

## Licence

From v0.4.0-alpha, Elixir is licensed under the [Fair Core License, Version 1.0, ALv2 Future
License](https://fcl.dev) (FCL-1.0-ALv2), © 2026 Efficiency Strength Training, LLC. Two years after a
release ships, that release is also available under Apache 2.0.

v0.2.0-alpha through v0.3.3-alpha were released under Apache-2.0 (© 2026 Bryan Jones) and stay
that way. Each archive ships its own licence text.
