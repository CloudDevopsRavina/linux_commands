🚀 LINUX BOOT PROCESS – COMPLETE DEVOPS NOTES

Experience Level: DevOps Engineer (5+ Years)

Category: Linux | AWS | DevOps | System Administration

Topics: BIOS | UEFI | GRUB | Kernel | initramfs | systemd | MBR | GPT | EC2 | AMI

📚 TABLE OF CONTENTS
What is Booting?
Computer Boot Process
Linux Boot Process
BIOS vs UEFI
MBR vs GPT
Linux Boot Components
Useful Linux Commands
AWS EC2 Boot Process
AMI Boot Mode – Default vs UEFI
Troubleshooting
Interview Questions
Key Takeaways
1. WHAT IS BOOTING?

Definition:

Booting is the process of starting a computer or server and loading its operating system into RAM (Random Access Memory).

💡 Real-World Example

When we press the Power ON button:

Power reaches the motherboard.
CPU starts executing initial instructions.
BIOS/UEFI initializes hardware.
Bootloader loads the operating system kernel.
Kernel initializes system resources.
systemd starts services.
Login screen or SSH access becomes available.
IMPORTANT: Booting means starting the computer and loading the operating system into memory.
2. COMPUTER BOOT PROCESS
BOOT PROCESS FLOW
text
POWER ON
   |
   v
CPU INITIALIZATION
   |
   v
BIOS / UEFI
   |
   v
HARDWARE INITIALIZATION
   |
   v
BOOT DEVICE SELECTION
   |
   v
BOOTLOADER
   |
   v
OPERATING SYSTEM KERNEL
   |
   v
SYSTEM SERVICES
   |
   v
LOGIN SCREEN

3. LINUX BOOT PROCESS

The Linux boot process consists of the following stages:

STEP 1: POWER ON
Motherboard receives power.
CPU begins executing initial instructions.
Hardware initialization begins.
STEP 2: BIOS / UEFI

BIOS: Basic Input/Output System.

UEFI: Unified Extensible Firmware Interface.

Responsibilities:

Initialize hardware.
Identify bootable devices.
Start the bootloader.
STEP 3: GRUB BOOTLOADER

GRUB = Grand Unified Bootloader

Responsibilities:

Locate Linux kernel.
Load kernel into memory.
Pass kernel parameters.
Start the kernel.
STEP 4: LINUX KERNEL

Kernel is the core component of Linux.

Responsibilities:

CPU management.
Memory management.
Process management.
Device driver initialization.
Filesystem support.
STEP 5: initramfs

initramfs = Initial RAM Filesystem

Responsibilities:

Load required drivers.
Detect storage devices.
Support LVM and encrypted disks.
Locate and mount the real root filesystem.
STEP 6: systemd

systemd is the initialization and service management system.

Responsibilities:

Start background services.
Initialize networking.
Manage system processes.
Handle service dependencies.
STEP 7: LOGIN / SSH ACCESS
Networking becomes operational.
SSH service starts if configured.
Required services become available.
Users can access the server.
KEY POINT: Linux is ready for normal operation after the required system initialization and services are complete.
4. BIOS vs UEFI
FEATURE	BIOS	UEFI
Full Form	Basic Input/Output System	Unified Extensible Firmware Interface
Type	Traditional	Modern
Common Partition Scheme	MBR	GPT
Bootloader	BIOS-compatible bootloader	EFI bootloader
Secure Boot	No standard native support	Supported
IMPORTANT: BIOS and UEFI are firmware interfaces. MBR and GPT are disk partitioning schemes.
5. MBR vs GPT
FEATURE	MBR	GPT
Full Form	Master Boot Record	GUID Partition Table
Type	Older	Modern
Partition Limit	4 primary partitions	Usually 128 in common implementations
Disk Size	Approximately 2 TiB with 512-byte sectors	Much larger
Backup Partition Table	No	Yes
6. LINUX BOOT COMPONENTS
COMPONENT	DESCRIPTION
BIOS	Traditional firmware
UEFI	Modern firmware
GRUB	Bootloader
Kernel	Core of Linux
initramfs	Early boot temporary filesystem
systemd	Service and initialization manager
SSH	Remote server access
7. USEFUL LINUX COMMANDS
7.1 Check Boot Mode
bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI Mode"
else
    echo "Legacy BIOS Mode"
fi


Purpose: Identifies the firmware mode used to boot Linux.

7.2 Check Disk Partitions
bash
lsblk
sudo fdisk -l


Purpose: Displays disk and partition information.

7.3 Check Boot Logs
bash
journalctl -b


Purpose: Displays logs from the current boot.

7.4 Check Boot Errors
bash
journalctl -b -p err


Purpose: Displays error-level messages from the current boot.

7.5 Check System Startup Time
bash
systemd-analyze


Purpose: Displays system startup timing.

7.6 Identify Slow Services
bash
systemd-analyze blame


Purpose: Shows services ordered by startup duration.

8. AWS EC2 BOOT PROCESS

When launching an EC2 instance:

Select an AMI.
AWS provisions the virtual machine.
Root EBS volume is attached.
Virtual firmware starts.
Bootloader loads the kernel.
Linux initializes.
systemd starts services.
Networking and SSH become available when configured.
AWS BOOT FLOW
text
LAUNCH EC2
    |
    v
SELECT AMI
    |
    v
CREATE VIRTUAL MACHINE
    |
    v
ATTACH ROOT EBS VOLUME
    |
    v
BIOS / UEFI
    |
    v
GRUB BOOTLOADER
    |
    v
LINUX KERNEL
    |
    v
initramfs
    |
    v
systemd
    |
    v
START SERVICES
    |
    v
SSH ACCESS

9. AMI BOOT MODE – DEFAULT vs UEFI
OPTION 1: DEFAULT
AMI inherits the boot mode of the source instance.
Does not explicitly force UEFI.
Preserves the source boot-mode configuration.
OPTION 2: UEFI
Explicitly configures the AMI for UEFI boot.
Requires a UEFI-compatible operating system configuration.
Requires compatible bootloader and EFI boot configuration.
Requires supported target instance hardware.
COMPARISON
FEATURE	DEFAULT	UEFI
Boot Mode	Inherits source configuration	Explicitly UEFI
Firmware	Depends on source	UEFI
Disk Conversion	Not automatic	Not automatic
Bootloader Conversion	Not automatic	Not automatic
Compatibility	Depends on source	Requires UEFI-compatible setup
IMPORTANT: Changing the AMI boot mode does NOT automatically convert MBR to GPT, create an EFI System Partition, or install a UEFI-compatible bootloader.
10. TROUBLESHOOTING
SCENARIO 1: EC2 INSTANCE IS RUNNING BUT SSH IS NOT WORKING

Possible reasons:

SSH service is stopped.
Security Group is blocking SSH.
Networking is not configured.
Operating system is stuck during startup.

Commands:

bash
sudo systemctl status sshd
sudo journalctl -u sshd
ip addr

SCENARIO 2: LINUX ENTERS EMERGENCY MODE

Possible reasons:

Incorrect /etc/fstab.
Missing disk.
Incorrect UUID.
Filesystem problems.

Commands:

bash
cat /etc/fstab
lsblk -f
blkid

SCENARIO 3: EC2 INSTANCE DOES NOT BOOT AFTER AMI CREATION

Investigate:

AMI boot mode.
Bootloader compatibility.
EFI System Partition.
Root EBS volume.
Target instance type compatibility.
11. DEVOPS INTERVIEW QUESTIONS
BASIC QUESTIONS
What is booting?
Explain the Linux boot process.
What is BIOS?
What is UEFI?
What is GRUB?
What is the Linux kernel?
What is initramfs?
What is systemd?
INTERMEDIATE QUESTIONS
BIOS vs UEFI?
MBR vs GPT?
What is an EFI System Partition?
What happens after the kernel loads?
How does systemd start services?
AWS / DEVOPS QUESTIONS
Explain the EC2 boot process.
What is an AMI?
What is the role of the root EBS volume?
Default vs UEFI boot mode?
Can we directly convert Legacy BIOS to UEFI using AMI boot mode override?
Why can an EC2 instance fail to boot after AMI creation?
12. KEY TAKEAWAYS
BOOTING: Starts the machine and loads the operating system.
BIOS / UEFI: Firmware boot methods.
GRUB: Linux bootloader.
KERNEL: Manages system resources.
initramfs: Helps initialize the system before mounting the real root filesystem.
systemd: Starts and manages system services.
MBR / GPT: Disk partitioning schemes.
AWS EC2: Uses virtual hardware to boot an operating system.
AMI: Provides the operating system image and boot configuration.
🎯 NEXT TOPICS TO LEARN
Linux Filesystem Hierarchy
Linux Disk Partitioning
GRUB Configuration and Recovery
Linux Kernel and Kernel Modules
systemd and Service Management
AWS EC2 Recovery
Linux Boot Troubleshooting

📌 END OF NOTES – LINUX BOOT PROCESS

Category: Linux Administration | AWS | DevOps Engineering
