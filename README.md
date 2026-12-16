# Elixir

Elixir runs on your machine. When an AI agent fails, Elixir diagnoses the incident, checks which repairs you allow and verifies the result. If it cannot verify a repair, it reports why.

[Try a test incident](https://agentdoctormd.com/install?utm_source=github&utm_medium=readme&utm_campaign=elixir-releases) · [Download v0.4.2-alpha](https://github.com/bdjones0545/elixir-releases/releases/tag/v0.4.2-alpha) · [Compare plans](https://agentdoctormd.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=elixir-releases)

## Which plan fits?

| Plan | Protected agents | Monthly price | What you can do |
| --- | ---: | ---: | --- |
| Developer | 1 | Free | Review evidence and recover an agent manually |
| Pro | 5 | $49 | Automate recovery and review incident history |
| Team | 25 | $199 | Share monitoring and set recovery policies |
| Business | 100 | $749 | Require approvals and keep audit trails |

You supply your own model credentials and pay your provider directly. This is an alpha release. Start on an isolated machine.

## Download

This repository holds release archives, checksums and manifests. We develop Elixir in a private repository. Each download includes the license for that version.

You need Node.js 20 or later. On Linux or macOS, download the archive and its checksum together.

```bash
curl -LO https://github.com/bdjones0545/elixir-releases/releases/download/v0.4.2-alpha/elixir-v0.4.2-alpha.tar.gz
curl -LO https://github.com/bdjones0545/elixir-releases/releases/download/v0.4.2-alpha/elixir-v0.4.2-alpha.tar.gz.sha256
```

## Verify before you install

To check the Node.js requirement, archive size and checksum together, download the [matching manifest](https://github.com/bdjones0545/elixir-releases/releases/download/v0.4.2-alpha/elixir-v0.4.2-alpha.manifest.json) and use the [Elixir checker](https://github.com/bdjones0545/elixir-check). The checker is a separate Apache 2.0 tool. You can also verify the checksum with the commands below.

Always check the checksum before extracting. Refuse to install on any mismatch.

```bash
# Linux
sha256sum -c elixir-v0.4.2-alpha.tar.gz.sha256

# macOS
shasum -a 256 -c elixir-v0.4.2-alpha.tar.gz.sha256
```

**What this does and does not prove.** SHA-256 verifies the archive's *integrity* against the
checksum you downloaded — that the file was not truncated, corrupted or altered in transit. It
does **not** by itself establish publisher identity: an attacker who could replace the archive
could replace the checksum beside it. There is no detached signature for this release. Treat the
checksum as protection against a damaged or substituted download, not as proof of origin.

## Install

```bash
tar -xzf elixir-v0.4.2-alpha.tar.gz
cd elixir-v0.4.2-alpha
npm ci
npm run bootstrap
npm run doctor
```

`npm ci` installs exactly the dependency versions pinned by the shipped lockfile. `bootstrap`
reports what this install still needs from a person and changes nothing on its own. `doctor` tells
you what is working.

**`INERT` does not mean broken.** It means working as designed and waiting on a decision only a
person can make. A fresh install starts without any registered agents or production permissions. Follow the [installation guide](https://agentdoctormd.com/install) to enroll a test agent and submit a synthetic incident.

Requires **Node.js ≥ 20**. No GitHub account, no repository access and no source checkout are
needed at any point.

## What is in the archive

The packaging build runs the shipped test suite and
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
