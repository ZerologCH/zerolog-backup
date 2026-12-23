# Status

As of 23 December 2026.

- Current gate: G0, feasibility. No gate has been passed.
- Usable for real backups: no
- Tests on a real Proxmox VE system: none so far

The code named below is not public yet.

## Written, tested only in isolation

- The formats of the repository as a Rust library: chunks, manifests, keys, and the signed list of trusted signers. The tests use a stand-in for the cryptography.
- A model of the commit protocol. A program searches the possible orders of events for one that loses data.
- A guard that refuses to write to any storage the operator has not allowed. It has only seen test directories.
- Components of the web console, with invented data.
- A test plan for the Backup Provider API of Proxmox VE. None of its tests has run.

## In progress, not finished or not reviewed

- A signed mark that lets a recovery detect when storage hands out an outdated list of trusted signers
- A repository on a local file system, with tests that stop it at every step of a write
- The scheduler as a library
- Interfaces for malware scanners. There is no scanner behind them.
- The screens of the web console, still with invented data

## Missing before the first backup of a test VM

1. The test VM with Proxmox VE, and the first tests of the Backup Provider API in it
2. Real encryption with an established library, and published test vectors
3. The part that runs on the Proxmox VE node and reads the disks of a VM
4. A restore that is compared with the original byte by byte
