# Elixir

> **AgentDoctorMD Elixir** — self-hosted recovery + read-only fleet monitoring for AI agents.
> This repository publishes signed-off release archives, checksums and manifests; Elixir is
> developed in a private repository. Licence: Fair Core License (FCL-1.0-ALv2) — source-available,
> converting to Apache-2.0 two years after each release. The [checker](https://github.com/bdjones0545/elixir-check) is Apache-2.0.

Elixir v0.6.0 adds a [read-only fleet console](#monitor-workforcio-and-hermes) for Workforcio and Hermes. Check gateway status, review scheduled jobs and open an agent’s recent alerts from your own machine.

When an agent fails, Elixir’s recovery tools diagnose the incident, check which repairs you allow and verify the result. Fleet mode cannot approve changes or run repairs.

[Try a test incident](https://agentdoctormd.com/install?utm_source=github&utm_medium=readme&utm_campaign=elixir-releases) · [Download v0.6.0](https://github.com/bdjones0545/elixir-releases/releases/tag/v0.6.0) · [Compare plans](https://agentdoctormd.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=elixir-releases)

## Which plan fits?

| Plan | Protected agents | Monthly price | What you can do |
| --- | ---: | ---: | --- |
| Developer | 1 | Free | Review evidence and recover an agent manually |
| Pro | 5 | $49 | Automate recovery and review incident history |
| Team | 25 | $199 | Share monitoring and set recovery policies |
| Business | 100 | $749 | Require approvals and keep audit trails |

You supply your own model credentials and pay your provider directly. Elixir v0.6.0 is a prerelease. Start on an isolated machine.

## Download

This repository holds release archives, checksums and manifests. We develop Elixir in a private repository. Each download includes the license for that version.

You need Node.js 20 or later. On Linux or macOS, download the archive and its checksum together.

```bash
curl -fSLO https://github.com/bdjones0545/elixir-releases/releases/download/v0.6.0/elixir-v0.6.0.tar.gz
curl -fSLO https://github.com/bdjones0545/elixir-releases/releases/download/v0.6.0/elixir-v0.6.0.tar.gz.sha256
```

## Verify before you install

Check the archive before extracting it. Stop if verification fails.

```bash
# Linux
sha256sum -c elixir-v0.6.0.tar.gz.sha256

# macOS
shasum -a 256 -c elixir-v0.6.0.tar.gz.sha256
```

The optional [Elixir checker](https://github.com/bdjones0545/elixir-check) compares the archive name, file size and SHA-256 digest with the release manifest. It also checks your Node.js version. The checker runs locally and has its own Apache 2.0 license.

```bash
curl -fSLO https://github.com/bdjones0545/elixir-releases/releases/download/v0.6.0/elixir-v0.6.0.manifest.json
npx --yes elixir-check@0.1.1 elixir-v0.6.0.tar.gz elixir-v0.6.0.manifest.json
```

A matching checksum confirms that the download agrees with the published digest. Anyone who could replace both files could also change the digest. This release has no detached signature to establish publisher identity.

## Install

```bash
tar -xzf elixir-v0.6.0.tar.gz
cd elixir-v0.6.0
npm ci
npm run bootstrap
npm run doctor
```

`npm ci` installs exactly the dependency versions pinned by the shipped lockfile. `bootstrap`
reports what this install still needs from a person and changes nothing on its own. `doctor` tells
you what is working.

`INERT` means Elixir is waiting for a decision from you. A fresh install starts without registered agents or production permissions. To explore a sample incident, run `npm run console -- --demo` and open [practice mode](http://127.0.0.1:8791) on the same computer. Use fictional data. Press Ctrl+C to stop the demo.

## Monitor Workforcio and Hermes

Use a Mac or Linux computer with Python 3.9 or later and OpenSSH. You need an existing noninteractive SSH login to a Linux host running Workforcio and Hermes. Check `docs/console.md` in the archive for the host, profile and Supervisor requirements.

Run these commands from the extracted directory after `npm ci`. Setup lists the agents it finds before you save each host. The second command checks the fleet once. The third starts the local console.

```bash
npm run console -- --fleet --setup
npm run console -- --fleet --check
npm run console -- --fleet
```

Open [the fleet console](http://127.0.0.1:8792) on the same computer. Select an agent to see its scheduled jobs and recent alerts. Workforcio’s online and offline labels reflect the last saved roster. They cannot confirm message delivery.

[Follow the installation guide](https://agentdoctormd.com/install?utm_source=github&utm_medium=readme&utm_campaign=elixir-releases) to enroll a test agent. [Compare plans](https://agentdoctormd.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=elixir-releases) for automatic recovery, team policies and audit trails.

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
