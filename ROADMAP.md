# ZeroLog Backup roadmap

Updated 30 December 2026. [Test results and limits](STATUS.md) describe internal builds. There is no public release. Keep your existing backups.

## Windows desktop

Preview 2 backs up selected files and folders. Preview 3 has an internal installer. Testing continues on exclusions, network interruptions and connection to the management console.

### Priorities from preview testing

1. **Make the app feel at home on Windows.** Rework the window frame and navigation across setup, backup, restore and settings. Make backup and restore easy to reach without browser-style tabs. Keep the active plan, last result and next action visible. Check keyboard navigation, resizing and display scaling at 100% and 150%.
2. **Remove a folder from a plan.** Testers reported that they could add a folder but could not remove it. Put “Remove from plan” beside each added folder. Verify that the change survives a restart and that the next backup skips the folder. Leave the original files and earlier restore points intact.
3. **Speed up backup and verification.** One SSD-to-SSD test reached about 150 MB/s while both drives reported at most 7% activity. We have yet to establish the bottleneck. Measure full backups, incremental runs and verification separately on the same hardware, using both large files and many small ones. Compare time spent reading, hashing, compressing, encrypting and writing. Report bytes read and stored separately, then restore and compare the files before accepting a speed improvement.

### Whole-device recovery

Whole-device backup takes priority over new cloud destinations, hosted productivity suites and database integrations. First test the Windows service and Volume Shadow Copy Service (VSS) with open files. Then prove that a complete machine can be restored to an empty disk and booted. A full backup of selected folders covers only those folders.

## Management console

The internal prototype covers device pairing and reporting. Next, verify pairing and disconnect in the desktop app, reconnection after an outage, and alerts for missing reports. Check reporting from both user sessions and background services.

Remote management will require multi-factor authentication. Test creating, editing, disabling and removing schedules, including what happens when the device is offline. Removing a schedule must preserve existing backups. The console will also show which VMs on each Proxmox host have a recent, verified restore point.

## Proxmox VE and recovery milestones

Work on Windows and the console runs in parallel. Each milestone below requires its own evidence. A successful lab run alone does not qualify a release.

| Gate | Result | Evidence it needs | Today |
|---|---|---|---|
| G0 | Feasibility | A running throwaway VM is backed up in full and incrementally and then restored, through the official Backup Provider API. Network isolation of a VM is measured. Tests that need a second node, Ceph, or special hardware stay open by name | Full and incremental backup and restore tested on a disposable Proxmox VE 9.3 node. Network isolation still needs independent verification. |
| G1 | Full backup, restore from the command line | Every disk is compared byte by byte, for running and stopped VMs. A crash leaves nothing behind. Data goes only to storage that was allowed | Tested restores of a Debian guest with two disks and EFI. Interrupted writes and a full destination were exercised. Broader disk comparisons and crash recovery tests remain open. |
| G2 | Repository and encryption | Finished backups survive a power loss. A worker cannot read older backups. Damage is detected. A recovery kit and an independent reader restore a disk on a clean machine | Encryption, format test vectors and a local repository implementation exist. Physical power loss and independent recovery on a clean machine remain open. |
| G3 | Scheduler, API, and web console | Scheduled jobs run for real, also across a clock change and after a missed run. Accessibility checks pass | A scheduler library and an internal console with device reporting exist. End-to-end scheduling and accessibility checks remain open. |
| Decision | Continue or stop | G0 to G3 are used on throwaway VMs. Then the maintainers decide whether the project goes on | |
| G4 | Incremental backup | The result matches a full read after random writes, discards, and resizes. A lost change map leads to a full read | Tested changes on a running guest and fallback to a full read after stop/start and snapshot rollback. Randomized discard and resize coverage remains open. |
| First working version | Usable on own test systems | G0 to G4 are passed. A signed package installs without internet. Daily jobs run for 14 days on at least three VMs that are not critical, next to another backup. Ten restores match byte by byte, one of them on a clean machine with only the recovery kit | Not started |
| G5 | Retention, replication, immutable storage, containers | The storage refuses a deletion with the credentials of a writer. A recovery works from a second site. Containers are restored | Retention work is under way. Second-site recovery, storage enforcement and container restore still need evidence. |
| G6 | Scanning and containment | Test files are found inside a sandbox. The isolation of a VM is measured from another VM. A cleaned restore boots in isolation | An offline scanner prototype distinguishes structural warnings from synthetic test hits. Detection accuracy and the complete isolated restore workflow remain unverified. |
| G7 | Pilot | 30 days next to an existing backup, on VMs that are not critical, with weekly restore tests | Not started |
| G8 | Public beta | Compatibility matrix, installation and upgrade without internet, external review of security and cryptography | Not started |
| G9 | Stable | Reliability shown in operation, recovery drills, runbooks | Not started |

If G0 to G3 take much longer than expected, the scope shrinks. The evidence stays the same.

## Optional hosting

The plan is to offer the console under MIT for self-hosting. An optional hosted service may cost money. Local backup, restore and scheduling must keep working without an account or a connection to that service.

A connected console receives device names, versions, plans, timestamps, sizes, change rates and results. Its operator can see the node’s network address. Backup contents and keys stay outside the service. Nodes must prevent remote deletion of stored backups and require local approval for shorter retention or a restore.

## Later work

- Evaluate additional hypervisors after the Proxmox workflow has passed its recovery tests.
- Explore application-aware backups, ordered recovery of multiple VMs, instant recovery and guest protection.
- Evaluate an offline classifier independently for detection and false alarms before relying on its results.

## Out of scope

- Proxmox VE versions before 9.3
- A paid software edition, mandatory accounts or telemetry
- Delegating backup or repository operations to another backup program
