🚀 Linux Boot Process – Complete DevOps Notes

Level: Intermediate / DevOps Engineer (5+ Years Experience)

Topics: Linux Boot Process | BIOS | UEFI | GRUB | Kernel | initramfs | systemd | AWS EC2 | AMI

📚 Table of Contents
1. What is Booting?
2. How Does a Computer Boot?
3. Linux Boot Process
4. BIOS vs UEFI
5. MBR vs GPT
6. Important Linux Boot Components
7. Useful Linux Commands
8. AWS EC2 Boot Process
9. AWS AMI Boot Mode
10. Real-World DevOps Scenarios
11. Interview Questions
12. Key Takeaways
1. What is Booting?

Booting is the process of starting a computer or server and loading its operating system into RAM (Random Access Memory) so that it becomes ready to use.

💡 Real-World Example

When we press the Power ON button on a laptop:

The laptop receives power.
The CPU starts executing initial instructions.
BIOS/UEFI initializes the hardware.
The bootloader finds the operating system.
The Linux/Windows kernel gets loaded into RAM.
System services start.
The login screen appears.

This entire process is called BOOTING.

AWS EC2 Example

The same process happens virtually when we launch an EC2 instance.

EC2 instance starts.
Virtual firmware initializes.
Bootloader loads.
Linux kernel starts.
systemd initializes services.
SSH becomes available when networking and SSH are ready.
2. How Does a Computer Boot?

Before understanding Linux booting, let's understand what happens when we turn ON a laptop.

Startup Flow
text
        PRESS POWER ON
              |
              v
      Power reaches motherboard
              |
              v
      CPU starts executing instructions
              |
              v
          BIOS / UEFI
              |
              v
       Hardware Initialization
              |
              v
        Find Bootable Device
              |
              v
         Bootloader Starts
              |
              v
       Operating System Kernel
              |
              v
        System Services Start
              |
              v
        LOGIN SCREEN / DESKTOP


Important: BIOS and UEFI are firmware interfaces responsible for initializing the system and starting the operating system boot process.

3. Linux Boot Process

The Linux boot process consists of several important stages.

Step 1: Power ON

When we switch ON the computer:

The motherboard receives power.
CPU begins executing initial instructions.
Hardware initialization begins.

At this point, Linux has not started yet.

Step 2: BIOS / UEFI

BIOS: Basic Input/Output System

UEFI: Unified Extensible Firmware Interface

Both are firmware interfaces responsible for:

Initializing hardware.
Performing hardware checks.
Identifying bootable devices.
Starting the bootloader.

The firmware identifies the disk containing the operating system.

Step 3: Bootloader (GRUB)

GRUB = Grand Unified Bootloader

GRUB is responsible for loading the Linux kernel.

Responsibilities
Locate the Linux kernel.
Load the kernel into memory.
Pass kernel parameters.
Start the kernel.

Common Linux bootloaders:

GRUB2
systemd-boot
Step 4: Linux Kernel

The Linux Kernel is the core component of the operating system.

Responsibilities
CPU management.
Memory management.
Process management.
Hardware management.
Device driver initialization.
Filesystem support.

The kernel takes control of the system after the bootloader starts it.

Step 5: initramfs

initramfs = Initial RAM Filesystem

It provides a temporary filesystem during the early boot process.

Responsibilities
Load required drivers.
Detect storage devices.
Support LVM and encrypted disks.
Locate and mount the actual root filesystem.

After the real root filesystem is mounted, the system transitions to normal userspace initialization.

Step 6: systemd

systemd is the initialization system used by most modern Linux distributions.

Responsibilities
Start background services.
Initialize networking.
Manage system processes.
Handle service dependencies.
Start required system targets.
Examples of Services
sshd
NetworkManager
cron
Docker
Step 7: Login / SSH Access

After system initialization:

Required services become available.
Networking becomes operational.
SSH service starts if configured.
Users can access the machine.

The Linux server is now ready to use.

Complete Linux Boot Sequence
text
       POWER ON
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
    MOUNT ROOT FILESYSTEM
           |
           v
         systemd
           |
           v
    START SYSTEM SERVICES
           |
           v
      LOGIN / SSH ACCESS

Mermaid Architecture Diagram
mermaid
flowchart TD
    A["Power ON"] --> B["BIOS / UEFI"]
    B --> C["Hardware Initialization"]
    C --> D["Find Bootable Device"]
    D --> E["GRUB Bootloader"]
    E --> F["Linux Kernel"]
    F --> G["initramfs"]
    G --> H["Mount Root Filesystem"]
    H --> I["systemd"]
    I --> J["Start System Services"]
    J --> K["Login / SSH Available"]

    style A fill:#dbeafe,stroke:#2563eb
    style K fill:#dcfce7,stroke:#16a34a

4. BIOS vs UEFI

BIOS and UEFI are two different firmware boot methods.

BIOS (Basic Input/Output System)

BIOS is the traditional firmware interface.

Characteristics
Traditional boot method.
Commonly works with MBR partitioned disks.
Uses the traditional BIOS boot process.
Does not provide standard native Secure Boot support.
UEFI (Unified Extensible Firmware Interface)

UEFI is the modern firmware interface.

Characteristics
Modern boot method.
Commonly works with GPT partitioned disks.
Uses an EFI System Partition (ESP).
Supports Secure Boot.
Loads EFI bootloader applications.
BIOS vs UEFI Comparison
Feature	BIOS	UEFI
Full Form	Basic Input/Output System	Unified Extensible Firmware Interface
Type	Traditional Firmware	Modern Firmware
Partition Scheme	Commonly MBR	Commonly GPT
Bootloader	Traditional BIOS Boot Process	EFI Bootloader
EFI Partition	Not Required	Required for normal UEFI disk boot
Secure Boot	No Standard Native Support	Supported
Disk Size	MBR commonly limited to 2 TiB	GPT supports much larger disks
Important: BIOS and UEFI are firmware interfaces, whereas MBR and GPT are disk partitioning schemes. They are related but are NOT the same thing.
5. MBR vs GPT

MBR and GPT are partitioning schemes used to organize storage devices.

MBR (Master Boot Record)
Older partitioning scheme.
Commonly used with Legacy BIOS.
Supports disks up to approximately 2 TiB with standard 512-byte logical sectors.
Supports up to four primary partitions.
GPT (GUID Partition Table)
Modern partitioning scheme.
Commonly used with UEFI.
Supports very large disks.
Supports many partitions.
Maintains backup partition metadata.
MBR vs GPT Comparison
Feature	MBR	GPT
Full Form	Master Boot Record	GUID Partition Table
Architecture	Older	Modern
Common Firmware Pairing	Legacy BIOS	UEFI
Partition Limit	4 Primary Partitions	Usually 128 in common implementations
Disk Size	Approximately 2 TiB with 512-byte sectors	Much Larger
Backup Partition Table	No	Yes
EFI System Partition (ESP)

The EFI System Partition is a special partition used by UEFI firmware.

It contains bootloader files.

Example Disk Structure
text
DISK
 |
 |---- EFI SYSTEM PARTITION
 |          |
 |          |---- EFI/
 |                 |
 |                 |---- ubuntu/
 |                         |
 |                         |---- grubx64.efi
 |
 |---- Linux Root Partition
 |
 |---- Other Partitions

6. Important Linux Boot Components
Component	Purpose
BIOS	Traditional Firmware
UEFI	Modern Firmware
GRUB	Linux Bootloader
Kernel	Core Component of Linux
initramfs	Temporary Filesystem During Early Boot
systemd	Initialization and Service Manager
SSH	Remote Server Access
ESP	Partition Containing UEFI Bootloader Files
7. Useful Linux Commands

These commands are useful for DevOps engineers when troubleshooting Linux servers.

7.1 Check Boot Mode

Check whether Linux booted using UEFI or Legacy BIOS.

bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI Mode"
else
    echo "Legacy BIOS Mode"
fi

7.2 Check Disks and Partitions
bash
lsblk


Purpose: Displays available disks, partitions and mount points.

bash
sudo fdisk -l


Purpose: Displays disk partition information.

7.3 Check Filesystem Information
bash
lsblk -f


Purpose: Displays filesystem type, UUID and mount points.

7.4 Check Disk Usage
bash
df -h


Purpose: Displays filesystem disk usage in human-readable format.

7.5 Check GRUB Configuration
bash
sudo cat /etc/default/grub


Purpose: Displays the main GRUB configuration settings.

7.6 Check Boot Logs
bash
journalctl -b


Purpose: Displays logs from the current boot.

bash
journalctl -b -p err


Purpose: Displays error-level logs from the current boot.

7.7 Check Kernel Messages
bash
dmesg


Purpose: Displays kernel ring buffer messages.

7.8 Check System Startup Time
bash
systemd-analyze


Purpose: Displays startup timing information.

7.9 Identify Slow Starting Services
bash
systemd-analyze blame


Purpose: Displays services ordered by startup duration.

7.10 Check Running Services
bash
systemctl --type=service --state=running


Purpose: Displays running systemd services.

8. AWS EC2 Boot Process

Now let's understand how Linux booting works in AWS.

When launching an EC2 instance:
Select an AMI.
AWS provisions the virtual machine.
AWS attaches the root EBS volume.
Virtual firmware starts.
Firmware finds the bootloader.
Bootloader loads the operating system kernel.
Linux initializes.
systemd starts services.
Networking and SSH become available when configured.
You connect to the EC2 instance.
AWS Boot Architecture
text
                 AWS CLOUD
                     |
                     v
             LAUNCH EC2 INSTANCE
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
             START OS SERVICES
                     |
                     v
               SSH AVAILABLE

Important AWS Components
AWS Component	Purpose
AMI	Template containing OS and boot-related configuration
EC2	Virtual Server
EBS	Persistent Block Storage
Root Volume	Contains Operating System and Boot Files
Instance Type	Defines Virtual Hardware Resources
Boot Mode	Defines Firmware Boot Mode
EC2 Status Checks	Help identify infrastructure and instance-level problems
9. AWS AMI Boot Mode – Default vs UEFI

When creating an EC2 AMI, AWS provides a Boot Mode Override option.

The two options we are discussing are:

Option 1: Default
The AMI inherits the boot mode of the source instance.
AWS does not force a different boot mode.
Useful when you want to preserve the source boot configuration.
Example
text
SOURCE EC2 INSTANCE
        |
        | Boot Mode = Legacy BIOS
        |
        v
   CREATE AMI (DEFAULT)
        |
        v
AMI INHERITS LEGACY BIOS
        |
        v
LAUNCH NEW EC2 INSTANCE
        |
        v
   LEGACY BIOS BOOT

Option 2: UEFI
Explicitly configures the AMI for UEFI boot.
The operating system must have a UEFI-compatible bootloader.
The disk must contain the necessary UEFI boot configuration.
The target EC2 instance type must support UEFI.
Example
text
SOURCE EC2 INSTANCE
        |
        | Boot Mode = Legacy BIOS
        |
        v
   CREATE AMI (UEFI)
        |
        v
AMI CONFIGURED FOR UEFI
        |
        v
LAUNCH NEW EC2 INSTANCE
        |
        v
    UEFI BOOT ATTEMPT

Important: Changing the AMI boot mode does NOT automatically convert MBR to GPT, create an EFI System Partition, or install a UEFI-compatible bootloader.
Default vs UEFI Comparison
Feature	Default	UEFI
Boot Mode	Inherits Source Configuration	Explicitly UEFI
Firmware	Depends on Source	UEFI
Disk Conversion	No Automatic Conversion	No Automatic Conversion
Bootloader Conversion	No Automatic Conversion	No Automatic Conversion
OS Compatibility	Depends on Source	Requires UEFI-Compatible Setup
10. Real-World DevOps Scenarios

As a DevOps engineer, understanding the boot process is important when troubleshooting production servers.

Scenario 1: EC2 Instance Is Running but SSH Is Not Working

Possible Reasons:

SSH service is stopped.
Networking is not configured.
Security Group does not allow SSH.
Operating system is stuck during startup.
Firewall is blocking connections.

Useful Commands:

bash
sudo systemctl status sshd

bash
sudo journalctl -u sshd

bash
ip addr

Scenario 2: EC2 Instance Is Stuck During Boot

Investigate:

Bootloader problems.
Kernel errors.
Root filesystem mounting failures.
initramfs problems.

Useful Commands:

bash
journalctl -b -p err

bash
dmesg

Scenario 3: Linux Enters Emergency Mode

Possible Reasons:

Incorrect /etc/fstab entries.
Missing disk.
Incorrect UUID.
Filesystem corruption.

Useful Commands:

bash
cat /etc/fstab

bash
lsblk -f

bash
blkid

Scenario 4: Linux Takes Too Long to Boot

Investigate slow services.

bash
systemd-analyze

bash
systemd-analyze blame

Scenario 5: AMI Created Successfully but Instance Does Not Boot

Investigate:

AMI boot mode.
Source instance boot configuration.
EFI System Partition.
Bootloader compatibility.
Root EBS volume.
Target instance type compatibility.
Important: Successful AMI creation does not guarantee that every instance launched from that AMI will boot successfully.
11. Important Interview Questions
Basic Questions
What is booting?
Explain the Linux boot process.
What is BIOS?
What is UEFI?
What is GRUB?
What is the Linux kernel?
What is initramfs?
What is systemd?
Intermediate Questions
What is the difference between BIOS and UEFI?
What is the difference between MBR and GPT?
What is an EFI System Partition?
What happens after the Linux kernel loads?
What is the role of initramfs?
How does systemd start services?
How do you check whether Linux booted in UEFI mode?
AWS / DevOps Questions
Explain the EC2 boot process.
What is an AMI?
What is the role of the root EBS volume?
What is the difference between Default and UEFI boot mode in AMI creation?
Can we directly change Legacy BIOS to UEFI by changing the AMI boot mode?
Why might an EC2 instance fail to boot after creating an AMI?
What is the difference between EC2 instance state and EC2 status checks?
How would you troubleshoot an EC2 instance that is running but inaccessible through SSH?
12. Key Takeaways

As a DevOps engineer, remember the following:

Booting means starting the machine and loading its operating system.
BIOS and UEFI are firmware boot methods.
GRUB is a Linux bootloader.
Linux Kernel manages system resources.
initramfs helps initialize the system before mounting the real root filesystem.
systemd initializes Linux userspace and starts services.
MBR and GPT are disk partitioning schemes.
UEFI normally uses an EFI System Partition.
AWS EC2 follows essentially the same Linux boot process using virtual hardware.
AMI Boot Mode must be compatible with the OS boot configuration.
🎯 Next Topics to Learn
Linux Filesystem Hierarchy
Linux Disk Partitioning
MBR vs GPT – Practical Lab
Linux Mounting and /etc/fstab
GRUB Configuration and Recovery
Linux Kernel and Kernel Modules
systemd and Service Management
AWS EC2 Recovery and Troubleshooting

Author's Learning Notes: Linux & DevOps Engineering

End of Notes – Linux Boot Process
