# Development status

30 December 2026 · [Roadmap](ROADMAP.md) · [Known limitations](KNOWN-LIMITATIONS.md)

The builds described here are private. No public release is available. The first working version still needs the recovery and reliability evidence listed in the roadmap.

## What we tested

- **Windows.** Preview 2 went through an upgrade, file backup and restore, cancellation, a disconnected destination and a locked file. The installer is unsigned. Preview 3 builds successfully. Its complete desktop workflow still needs testing.
- **Console.** Pairing tests have used a Windows test client. The desktop controls and remote schedule management need separate end-to-end checks.
- **Proxmox VE 9.3.** On 29 December, nine scenarios passed on a disposable, nested host. We restored both the full and incremental states of a running Debian guest. Tests included a database under write load with and without a guest agent, multiple disks and EFI, interrupted writes, a full destination and fallback to a full read after a stop/start or rollback.
- **Storage.** The project has encryption test vectors, a local repository implementation and tests for interrupted writes. Simulated failures cannot establish what happens when physical storage loses power.
- **Scanning.** The offline prototype has been tested with synthetic rules. Its detection rate on real malware remains unverified.

## Next checks

Reproduce the Windows folder removal issue, measure backup and verification separately, and test the revised desktop workflow. For Proxmox, the remaining work includes network isolation, broader recovery drills and independent recovery on a clean machine. The roadmap tracks each requirement separately.
