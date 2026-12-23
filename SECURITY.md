# Security

## Supported versions

None. There is no release and no public code. Do not use this project to protect real data.

## Report a vulnerability

Use the form for private reports on GitHub: [report a vulnerability](https://github.com/ZerologCH/zerolog-backup/security/advisories/new). Only the maintainers can read what you write there.

If you have no GitHub account, write to the contact in [security.txt](https://zerolog.ch/.well-known/security.txt) and name this repository in the subject.

Reports about the design count too, for example a flaw in what the documents here promise. Describe the steps and what an attacker gains. Remove host names, addresses, keys, and customer data first.

There is no promised response time yet.

## What counts as a vulnerability

These are the most serious cases:

- An attacker with full access to a node, a worker, or the management server can read, change, or delete existing backups.
- A backup that is damaged, incomplete, or replaced is reported as good.
- A disk image, a repository, or an archive that an attacker controls leads to code execution or leaves the sandbox of the scanner.
- Keys or credentials appear in logs, process arguments, crash dumps, or diagnostics.
- The software writes to storage that the operator did not allow.

Two cases are not vulnerabilities of this project. An attacker with root on a Proxmox VE node can read the VMs that run there, stop new backups, and falsify them, and no backup software on that node can prevent it. If the operator has turned on automatic scans or restore tests, the host that holds the key for them can read backups.

## External review

There has been none. The encryption design and the implementation need one before a public beta. Without it, releases stay labeled "Experimental, not for sole use".
