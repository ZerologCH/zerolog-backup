# Known limitations

## Today

- Nothing is protected. The software cannot create, verify, or restore a backup.
- There is no release, no package, and no installation guide.
- The code is not public yet, so nobody outside of the project can check what these documents say about it.
- The repository format is not fixed. Data written by a development version may become unreadable with the next change.
- No design decision has been tested on a real Proxmox VE system.
- The first test environment will have one node. Live migration, high availability, Ceph, and the effect on the speed of a guest under real load cannot be tested there. Those tests stay open and do not count as passed.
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
- After a live migration, a stop and start of the VM, a rollback, or hibernation, the next backup will read the whole VM and store only new data. A reboot inside the guest does not cause this. None of it has been tested yet.
- An isolation is confirmed only for the node on which it was set. After a live migration it counts as "not verified" until it has been applied and measured again.
- Isolating a VM stops further spread. It does not undo what happened before.
- A restore from which malware was removed keeps a residual risk. Restoring an older point without findings is the better choice.
- Single records cannot be deleted from immutable backups. They disappear when the restore point expires or its key is destroyed. After a restore, later deletions have to be repeated.
- If you connect a node to a hosted console, its operator sees names, versions, plans, times, sizes, the share of changed data, results, and the network address of the node. Somebody who takes over that console sees the same and can cancel or delay backups. The goal is that they can neither delete backups nor read them. The console does not exist yet, so this is not proven.
- A backup on the same physical storage as the VM is no backup. The software can warn about it, but it cannot always detect it.
