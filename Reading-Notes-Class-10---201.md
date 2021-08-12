Harrison Evans
8/6/21

By, Rick Vanover 2013
How to: Get started with Veeam backup free edition,

What makes Veeam so great? 

Veeam is helpful when you need to update a VM. Users frequently take a VeeamZIP backup before making any changes to a VM, such as before applying updates or patches. You need to archive a VM. It’s simple to create a deduplicated and compressed copy of a VM before removing it from your virtual infrastructure.You need to copy a VM to a remote host or test lab. VeeamZIP encapsulates VM configuration settings so you can easily transfer and run a VM in a different location.

VeeamZIP is also very efficient, the processing engine is fast and optimization includes parallel processing of virtual disks. Thus filtering out empty blocks and more.

Powerful and flexible restores,
Full quote, 
“Veeam Backup Free Edition supports several data recovery scenarios, beginning with recovery of a VM file and going all the way to restoring an entire VM. The list includes:

Restoring VM files (.vmdk, .vmx and others for VMware; .vhd, .vhdx, .xml and others for Hyper-V). Veeam Backup Free restores VM files directly from deduplicated, compressed backups without having to extract the VM from the backup.

Restoring an entire VM. You can restore an entire VM to the same location or to a new location.

Restoring VM disks (VMware). If a VM disk becomes corrupted by an OS failure or some other cause, you can simply restore the affected VM disk and connect it to the original or recovered VM.

Restoring guest OS files. You can restore guest OS files for Windows FAT and NTFS file systems, and also ReFS with OS-level deduplication when running Windows Server 2012. Moreover, a special wizard and a virtual helper appliance provide support for 17 additional file systems. In all cases, Veeam Backup Free Edition is able to restore the guest files without having to extract the entire virtual disk image from the backup.”

Also has a quick migration via VMware. Quick Migration lets you migrate live VMs between hosts or datastores without requiring clusters, shared storage or advanced functionality that is not available in lower-level hypervisor editions. Quick Migration works well even in environments with slow or high latency connections that prevent VMware vMotion and Hyper-V Live Migration from working!

Addition V7 Features:

Native tape support: Regardless of the fact that tapes are often considered an evil, they can be a necessary evil because many data centers continue to actively use them for archived or offsite backups. And this is understandable – tapes are portable, and long-term storage is inexpensive.

Advanced support for VMware vCloud director. v7 implements enhanced backup and recovery support for VMware vCloud Director (vCD). The metadata and attributes specific to vCD VMs are backed up, and you can restore VMs and vApps directly back to the original vCD location or to a new vCD location. And to ensure visibility, the vCD infrastructure is conveniently displayed in the management tree of the Veeam Backup Free Edition console.

Veeam Explorer for Microsoft SharePoint, Veeam Explorer for Microsoft Sharepoint is a fee tool build right into the Veeam Backup Free Edition, making it easy for you to: Search for individual items inside backups of sharepoint VM’s. Recover items quickly and without agents. Send restored items as email attachments to specific users.

Veeam Explorer for Microsoft Exchange. Veeam Explorer for microsoft exchange is analogous to Veeam Explorer for Microsoft SharePoint, in that it provides quick and easy restore of items from backups of Microsoft Exchange VMs. You can search for individual Exchange items (emails, notes, tasks and so on), save mailbox items as .msg files and send recovered items as attachments via email.

Parallel processing of virtual disks within VM’s. Veeam Backup Free Edition v7 can simultaneously handle several virtual disks inside one VM. This improves VeeamZIP performance, especially for VMs with several large virtual disks. By working faster, VeeamZIP reduces the amount of time snapshots exist, which in turn reduces the time it takes to merge a snapshot with a VM after backup completes. As a bonus, this also reduces the workload on storage resources. Love this.

Ignoring empty blocks, detects that if empty won't back it up!

Hardware-accelerated compression. A new default compression algorithm in v7 lets VeeamZIP take into account available CPU resources on a backup server, enabling a “smarter” compression algorithm using SSE extensions. This significantly reduces the workload on backup proxies, and, as a result, reduces server usage up to 10 times compared to the previous default compression level. Many users have already informed us about the significant VeeamZIP performance improvements they’re seeing that are due to higher CPU availability.

We use VM's a-lot, having more then one way to back them up is always smart. we are curious folk, so having a safety net is always nice!

https://docs.google.com/document/d/1MhGV9-WmH4a4iBdhF1UvA57HOSq0dNV4CEWrjXQmb6w/edit?usp=sharing 