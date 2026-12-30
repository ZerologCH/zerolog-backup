# Known limitations

## Today

- Only internal previews exist. There is no public installer or production release.
- The implementation is private. External reviewers cannot yet reproduce the internal tests from this repository.
- The repository format may change. Keep independent copies of all data.
- The Proxmox tests used one disposable node. Live migration, high availability, Ceph and guest performance under production load remain open.
- Windows preview users reported difficulty removing folders from plans. Whole-device recovery and backup verification performance are still under evaluation.
- There has been no external security review.

## By design

These limits remain when the planned work is finished.

- Each Proxmox VE node needs a package. "Agentless" only means that no agent runs inside the guest.
- Root on a node is enough to read the VMs that run there, to stop new backups, and to falsify them. The goal is that existing backups can neither be read nor destroyed that way. This is not proven yet.
- Losing all recovery keys means losing the data. There is no back door.
- A worker sees the data that it is backing up. Older restore points have to stay unreadable for it.
- Automatic scans and restore tests need a key that is online. Whoever takes over the host with that key can read backups. Both are therefore off by default.
- The operator of the storage sees sizes, times, and how disks change, in spite of the encryption.
- If storage loses or withholds the newest restore point, only somebody who knows a later state notices it.
- No scanner proves that a backup is free of malware. "No findings" refers to the signatures of a certain date. Encrypted guest disks cannot be scanned.
- After a live migration, a stop and start of the VM, a rollback, or hibernation, the next backup will read the whole VM and store only new data. A reboot inside the guest does not cause this. The lab confirmed fallback after stop/start and rollback. Other transitions still need testing.
- An isolation is confirmed only for the node on which it was set. After a live migration it counts as "not verified" until it has been applied and measured again.
- Isolating a VM stops further spread. It does not undo what happened before.
- A restore from which malware was removed keeps a residual risk. Restoring an older point without findings is the better choice.
- Single records cannot be deleted from immutable backups. They disappear when the restore point expires or its key is destroyed. After a restore, later deletions have to be repeated.
- If you connect a node to a hosted console, its operator sees names, versions, plans, times, sizes, the share of changed data, results, and the network address of the node. Somebody who takes over that console sees the same and can cancel or delay backups. The goal is that they can neither delete backups nor read them. The internal prototype has yet to prove these limits independently.
- A backup on the same physical storage as the VM is no backup. The software can warn about it, but it cannot always detect it.
