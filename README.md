<h1 align="center">Nakivo Backup And Replication 11 - VM Backup and Recovery Suite for Windows 10/11</h1>

<p align="center"><i>Nakivo Backup And Replication 11 is a data protection platform from NAKIVO that backs up VMware and Hyper-V virtual machines without installing agents inside each guest. It is built for IT administrators and small to mid-sized businesses who need to keep virtual workloads recoverable without assembling a stack of separate tools.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Nakivo Backup And Replication 11 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://riverfluxeast57.github.io/nakivo-backup-and-replication-11/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nakivo Backup And Replication 11

Nakivo Backup And Replication 11 is a backup and disaster recovery product for virtualized environments, published by NAKIVO. It stands apart from hypervisor-native snapshot tools because it adds scheduling, deduplication, verification, and offsite copies on top of snapshots, and it stands apart from heavyweight enterprise suites because it installs as a single Windows application with a browser-based interface. The program runs on Windows 10 and Windows 11 and talks to vSphere and Hyper-V hosts over the network rather than through software installed on every protected machine.

It was built for the everyday reality of a small IT team: a handful of hosts, a growing pile of VMs, and a business that expects last night's data to be restorable this morning. On a Windows workstation or server it sits alongside management consoles and monitoring agents, using local disks, NAS shares, and cloud buckets as repositories. Backups land as compressed, deduplicated files that the application catalogs itself, so you do not manage them by hand in File Explorer.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) or Windows Server 2016 | Windows 11 or Windows Server 2019/2022 |
| CPU | 2 cores | 4 or more cores |
| RAM | 4 GB | 8 GB or more |
| Network | 1 Gbps link to hosts and repositories | 10 Gbps for large backup windows |
| Storage | 20 GB for installation plus repository space | Dedicated volume or NAS sized to your retention policy |
| Product-specific | Supported VMware vSphere or Microsoft Hyper-V host | Hyper-V host with Cluster Shared Volumes for live migration |

## What It Does

* Captures image-level backups of entire VMware and Hyper-V virtual machines without installing anything inside the guest OS.
* Schedules backup jobs to run nightly, weekly, or on a custom calendar and emails a result report after each run.
* Deduplicates and compresses backup data so repeated full backups consume far less repository space than raw copies.
* Verifies completed backups by booting them in an isolated environment and confirming the guest operating system starts.
* Restores a full VM, a single virtual disk, or individual files from inside a backup without extracting the whole image.
* Replicates backups to a second site, a NAS share, or cloud object storage such as Amazon S3, Azure Blob, or Wasabi.
* Maintains immutable backup copies and role-based access so ransomware or a stray admin account cannot silently delete recovery points.

## Why It's Useful

The hardest part of virtual machine backup is usually not taking the backup, it is trusting it. A snapshot alone lives on the same storage as the VM it protects, so a failed array or a deleted datastore takes the "backup" with it. Nakivo Backup And Replication 11 moves copies off that storage on a schedule and then proves they boot, which turns a hopeful snapshot into something you can actually restore during an outage.

Small environments feel this most. A two-person IT department cannot babysit a backup console all day, so a job that runs unattended, reports by email, and flags a failed verification is worth more than a dashboard full of knobs. When a finance share gets encrypted or a developer deletes a VM by mistake, the difference between a four-hour restore and a four-day rebuild is whether last night's image was finished, verified, and stored somewhere the attacker could not reach.

Cloud copies matter for the same reason. Sending a weekly full to object storage gives you an offsite copy without buying a second rack, and immutability settings mean a compromised admin credential cannot wipe the recovery points before you notice. For a business that has outgrown copying VMs to a USB drive but does not want a full enterprise data protection platform, this is the middle ground.

## Getting Started

1. Run the Nakivo Backup And Replication 11 installer on a Windows 10 or Windows 11 machine that can reach your hosts, then open the web interface at the local address the installer prints.
2. Complete the initial setup wizard and create an administrator password when prompted.
3. Open Configuration > Inventory and add your VMware vCenter or standalone ESXi host, or your Hyper-V server, using credentials with backup rights.
4. Go to Configuration > Repositories and add a backup repository, either a folder on a dedicated disk or a NAS share, and confirm it shows as green.
5. Create a backup job, select a few test VMs, set a daily schedule, and run it once manually.
6. Open the job's report, then use Recovery > Full VM Recovery on the new restore point to confirm the backup actually boots before you trust it with production data.

## Common Tasks

**Back up a set of VMs on a nightly schedule.** Open Jobs > Create and choose VMware or Hyper-V backup, tick the VMs you want, point the job at your repository, and set the schedule to daily at an hour outside your maintenance window. Enable the email report so the result lands in your inbox each morning.

**Recover a single file from last night's backup.** Go to Recovery > Granular Recovery, pick the VM and restore point, and browse the file system inside the image. Select the file or folder and restore it to its original location or download it to your workstation.

**Send backups to cloud storage.** Open Configuration > Repositories, add an Amazon S3, Azure Blob, or S3-compatible bucket, and create a backup copy job that targets it. Set the copy job to run after the primary backup and enable immutability if the provider supports object lock.

**Test that a backup is restorable.** Use Recovery > Full VM Recovery and choose the option to verify rather than overwrite, or run a SureBackup-style verification job on the restore point. The guest boots in an isolated network, the job reports success or failure, and nothing in production is touched.

## FAQ

### Can Nakivo Backup And Replication 11 protect physical Windows servers as well as VMs?

Yes. Agent-based backups cover physical Windows and Linux machines, and the same repositories and schedules used for virtual machines apply to them.

### Does it work with free ESXi hosts?

It requires paid VMware vSphere editions with the backup APIs enabled. Free ESXi does not expose the necessary APIs, so those hosts cannot be added as inventory.

### Where does the backup data actually live?

Backups are stored in repositories you define, which can be a local folder, a NAS share over NFS or SMB, or cloud object storage. The application keeps its own catalog and manages retention inside those locations.

### Can two people administer it without sharing one login?

Yes. Configuration > Users lets you create separate accounts with viewer, operator, or administrator roles, and each action is recorded in the audit log.

## Notes

Nakivo Backup And Replication 11 is a commercial product of NAKIVO Inc. VMware, Hyper-V, Amazon S3, Azure, and Wasabi are trademarks of their respective owners. Feature availability and licensing depend on the edition you purchase.