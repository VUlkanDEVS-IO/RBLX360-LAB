<div align="center">
  <img src="assets/branding/banner.svg" alt="RBLX360 LAB" width="100%">
  <h1>RBLX360 LAB</h1>
  <h3>Android Client Research · Xbox 360 XEX Feasibility</h3>
  <p>Independent open-source research into the architecture of the official Roblox Android client and the feasibility of native Xbox 360 experiments.</p>
  <p><strong>Project concept credit: DARKZZ</strong></p>
  <img src="https://img.shields.io/badge/status-research%20scaffold-orange" alt="Research scaffold">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License">
  <img src="https://img.shields.io/badge/target-Xbox%20360-107C10" alt="Xbox 360">
</div>

---

## What is this?

RBLX360 LAB is a public research workspace. It starts with documentation, APK/ELF inspection plans, compatibility experiments, test specifications, and feasibility studies.

The long-term research question is whether selected client-side functionality can be independently reimplemented for the Xbox 360 environment, with a native XEX as a possible experimental deliverable.

> **Reality check:** An Android APK cannot be converted directly into an Xbox 360 XEX. Android ARM32/ARM64 binaries are not Xbox 360 PowerPC executables. A real port would require substantial independent reimplementation of platform services, graphics, input, audio, networking, and other interfaces. This repository does not claim to contain a working Roblox port.

## Project principles

- **Research first:** document evidence, versions, hashes, and reproducible findings.
- **No fake progress:** prototypes and TODOs are labelled honestly.
- **Clean-room boundaries:** do not publish proprietary Roblox source, extracted copyrighted assets, credentials, tokens, or private server data.
- **Respect platform security:** no stolen keys, console security bypass instructions, or circumvention tooling.
- **Open collaboration:** issues, design discussions, tests, and reviewed contributions.
- **Credit:** preserve the requested DARKZZ credit in project-facing materials.

## Research status

| Area | Status |
|---|---|
| APK / XAPK inventory | Planned |
| ELF and ABI inspection | Planned |
| ARM32 / ARM64 dependency mapping | Planned |
| JNI / Android API mapping | Planned |
| Graphics backend feasibility | Research |
| Xbox 360 PowerPC / XEX feasibility | Research |
| Input and audio abstraction | Planned |
| Native runtime | Not implemented |
| Roblox compatibility | Not implemented |

## Repository map

```text
docs/          Architecture, Android, graphics, PowerPC and feasibility notes
research/      Evidence-based APK, ELF, JNI and dependency investigations
tools/         Independent inspection utilities (planned)
runtime/       Future portable interfaces and experiments
xbox360/       Xbox 360-specific experiments and XEX packaging notes
tests/         Reproducible tests and fixtures (no proprietary assets)
assets/        Original project branding and diagrams
.github/       Issue templates and documentation CI
```

## Getting started

1. Read [the feasibility overview](docs/feasibility/overview.md).
2. Review [architecture notes](docs/architecture/overview.md).
3. Check the [roadmap](ROADMAP.md).
4. Open an issue before starting a large implementation.
5. Submit only original code, documentation, and legally redistributable test material.

No Roblox APK is included. Obtain software only through official distribution channels and comply with applicable terms and laws.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Research reports should include the exact app version and package splits examined, device/OS and ABI, tool versions and commands, local SHA-256 hashes (never upload proprietary binaries), sanitized logs, findings separated from hypotheses, and reproduction steps.

## Legal notice

RBLX360 LAB is an independent, unofficial research project. It is not affiliated with, endorsed by, or sponsored by Roblox Corporation or Microsoft. Roblox and related marks belong to their respective owners. This repository does not distribute the Roblox application, game content, proprietary assets, or platform keys.

The MIT license applies only to original code and documentation contributed here; it does not grant rights to third-party trademarks, software, or content. See [LICENSE](LICENSE).

## Credits

- **DARKZZ** — project concept credit requested by the project owner.
- Open-source contributors — see [CREDITS.md](CREDITS.md).

---
<div align="center"><sub>RBLX360 LAB · Research, evidence, and honest engineering.</sub></div>
