# Roadmap

The project moves through gates. A gate is passed when its evidence exists, and unit tests alone never pass one. There are no dates.

| Gate | Result | Evidence it needs | Today |
|---|---|---|---|
| G0 | Feasibility | A running throwaway VM is backed up in full and incrementally and then restored, through the official Backup Provider API. Network isolation of a VM is measured. Tests that need a second node, Ceph, or special hardware stay open by name | In progress. The test plan is written, no test has run |
| G1 | Full backup, restore from the command line | Every disk is compared byte by byte, for running and stopped VMs. A crash leaves nothing behind. Data goes only to storage that was allowed | Only the storage guard exists. There is no code that backs up or restores a VM |
| G2 | Repository and encryption | Finished backups survive a power loss. A worker cannot read older backups. Damage is detected. A recovery kit and an independent reader restore a disk on a clean machine | In progress. Formats and commit protocol exist as code and as a model. The repository on a local file system is not finished, and there is no real encryption yet |
| G3 | Scheduler, API, and web console | Scheduled jobs run for real, also across a clock change and after a missed run. Accessibility checks pass | In progress. The scheduler is an unfinished library that runs no jobs. The console shows invented data. There is no API |
| Decision | Continue or stop | G0 to G3 are used on throwaway VMs. Then the maintainers decide whether the project goes on | |
| G4 | Incremental backup | The result matches a full read after random writes, discards, and resizes. A lost change map leads to a full read | Not started |
| First working version | Usable on own test systems | G0 to G4 are passed. A signed package installs without internet. Daily jobs run for 14 days on at least three VMs that are not critical, next to another backup. Ten restores match byte by byte, one of them on a clean machine with only the recovery kit | Not started |
| G5 | Retention, replication, immutable storage, containers | The storage refuses a deletion with the credentials of a writer. A recovery works from a second site. Containers are restored | Not started |
| G6 | Scanning and containment | Test files are found inside a sandbox. The isolation of a VM is measured from another VM. A cleaned restore boots in isolation | Interfaces for scanners are in progress. There is no scanner |
| G7 | Pilot | 30 days next to an existing backup, on VMs that are not critical, with weekly restore tests | Not started |
| G8 | Public beta | Compatibility matrix, installation and upgrade without internet, external review of security and cryptography | Not started |
| G9 | Stable | Reliability shown in operation, recovery drills, runbooks | Not started |

If G0 to G3 take much longer than expected, the scope shrinks. The evidence stays the same.

## After the beta

These come one at a time: an offline classifier for malware, application-aware backup, recovery plans for several VMs in a given order, instant recovery, and protection inside the guest. Agents for Linux servers and then for Windows Server may follow.

## Optional hosted console

An earlier version of this page ruled out a hosted control plane. That has changed: we may offer one. It does not exist, and work on it does not start before the first working version above.

These rules would apply to it:

- It is optional. Backup, restore, and the local console work without it and without an account with us.
- Its code is under MIT and can be self-hosted. Hosting may cost money, the software does not.
- It receives names, versions, plans, times, sizes, the share of changed data, and results. Its operator also sees the network address of a node. It does not receive the contents of backups or keys.
- It cannot delete a backup or read a key. A shorter retention or a restore that it asks for needs an approval on the node. The software on the node has to enforce that.
- If it is unreachable, scheduled backups keep running.

## Not planned

- Support for versions of Proxmox VE before 9.3, or for other hypervisors
- A paid edition, mandatory accounts, or telemetry
- Handing backup or repository work to another backup program
