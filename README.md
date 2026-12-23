# ZeroLog Backup

> **This software protects nothing yet.** It cannot create a backup and it cannot restore one. There is no release. Keep the backup you have.

ZeroLog Backup is meant to become a self-hosted backup and recovery tool for Proxmox VE, with a backend in Rust and a web console in TypeScript. It is free, and all code of the project will be under MIT.

This repository contains documents only. The code is written in a private repository and will be published here once its first parts are merged and reviewed. The project may also stop after its first gates, the roadmap says when that is decided.

- [STATUS.md](STATUS.md) says what exists today and what does not.
- [ROADMAP.md](ROADMAP.md) lists the steps up to a stable version and the evidence each one needs.
- [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) also covers what the finished design cannot do.

## Goals

- Full and incremental backups of Proxmox VE guests without an agent inside the guest. Each node needs a package.
- Encrypted and deduplicated repositories in a documented format. A standalone command-line tool can read them without the management server.
- Restore of a whole VM or of a single disk.
- Scheduled restore tests, with the date of the last success next to each VM.
- A malware scan of restore points on an isolated host. It never changes a backup.

Proxmox VE 9.3 is the oldest version it will support. It has to work without internet access. A paid edition, a mandatory account, telemetry, and a license server are not planned. A hosted console may be offered later. It would be optional and may cost money. The [roadmap](ROADMAP.md) says what it could and could not do.

## Taking part

Questions about the design and reports about backups of Proxmox VE that went wrong are useful now. [CONTRIBUTING.md](CONTRIBUTING.md) says how. Report security problems as described in [SECURITY.md](SECURITY.md).

## License and names

The contents of this repository are licensed under [MIT](LICENSE). The ZeroLog name and logo are not covered by that license.

Proxmox® is a registered trademark of Proxmox Server Solutions GmbH. This project is not affiliated with, endorsed by, or supported by that company. The name is used only to say which platform the software is for.
