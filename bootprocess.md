🚀 LINUX BOOT PROCESS – COMPLETE DEVOPS NOTES

Experience Level: DevOps Engineer – 5+ Years

Category: Linux Administration | System Administration | AWS | DevOps

Topics Covered: Linux Boot Process, BIOS, UEFI, GRUB, Kernel, initramfs, systemd, MBR, GPT, AWS EC2 and AMI Boot Mode.

📚 TABLE OF CONTENTS
What is Booting?
How Does a Computer Boot?
Linux Boot Process – Step by Step
BIOS vs UEFI
MBR vs GPT
Important Linux Boot Components
Useful Linux Commands
AWS EC2 Boot Process
AWS AMI Boot Mode – Default vs UEFI
Real-World DevOps Troubleshooting
DevOps Interview Questions
Key Takeaways
1. WHAT IS BOOTING?

Booting is the process of starting a computer or server and loading its operating system into RAM (Random Access Memory) so that it becomes ready to use.

💡 REAL-WORLD EXAMPLE

When we press the POWER ON button on a laptop:

The laptop receives power.
The CPU starts executing initial instructions.
BIOS/UEFI initializes the hardware.
The Bootloader finds the operating system.
The Linux/Windows Kernel gets loaded into RAM.
System Services start.
The Login Screen appears.

This entire process is called BOOTING.

HOW DOES THIS WORK IN AWS EC2?

The same fundamental process happens virtually when we launch an EC2 instance.

EC2 Instance: Virtual server starts.
BIOS/UEFI: Virtual firmware initializes.
Bootloader: Loads the operating system kernel.
Linux Kernel: Initializes the operating system.
systemd: Starts required services.
SSH: Becomes available when networking and SSH are ready.
2. HOW DOES A COMPUTER BOOT?

Before understanding Linux booting, let's understand what happens internally when we turn ON a laptop.

COMPUTER STARTUP FLOW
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


IMPORTANT: BIOS and UEFI are firmware interfaces responsible for initializing the system and starting the operating system boot process.

3. LINUX BOOT PROCESS – STEP BY STEP

The Linux boot process consists of 7 important stages.

STEP 1: POWER ON

When we switch ON the computer:

The Motherboard receives power.
The CPU begins executing initial instructions.
Hardware initialization begins.

At this point, Linux has NOT started yet.

STEP 2: BIOS / UEFI

BIOS: Basic Input/Output System.

UEFI: Unified Extensible Firmware Interface.

Both are firmware interfaces responsible for:

Initializing hardware.
Performing hardware checks.
Identifying bootable devices.
Starting the bootloader.

Key Point: Firmware identifies the device from which the operating system should boot.

STEP 3: BOOTLOADER (GRUB)

GRUB = Grand Unified Bootloader

GRUB is responsible for loading the Linux Kernel.

RESPONSIBILITIES
Locate the Linux Kernel.
Load the Kernel into memory.
Pass Kernel parameters.
Start the Kernel.

Common Linux Bootloaders:

GRUB2
systemd-boot
STEP 4: LINUX KERNEL

The Linux Kernel is the CORE component of the operating system.

RESPONSIBILITIES
CPU Management.
Memory Management.
Process Management.
Hardware Management.
Device Driver Initialization.
Filesystem Support.

Key Point: The Kernel takes control of the system after the bootloader starts it.

STEP 5: initramfs

initramfs = Initial RAM Filesystem

It provides a temporary filesystem during the early boot process.

RESPONSIBILITIES
Load required drivers.
Detect storage devices.
Support LVM and encrypted disks.
Locate and mount the actual root filesystem.

Key Point: initramfs helps Linux access and mount the real root filesystem.

STEP 6: systemd

systemd is the initialization system used by most modern Linux distributions.

RESPONSIBILITIES
Start background services.
Initialize networking.
Manage system processes.
Handle service dependencies.
Start required system targets.
EXAMPLES OF SERVICES
sshd
NetworkManager
cron
docker
STEP 7: LOGIN / SSH ACCESS

After system initialization:

Required services become available.
Networking becomes operational.
SSH service starts if configured.
Users can access the machine.

The Linux server is NOW READY TO USE!

COMPLETE LINUX BOOT SEQUENCE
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

MERMAID BOOT PROCESS DIAGRAM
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

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style K fill:#dcfce7,stroke:#16a34a,color:#000

4. BIOS vs UEFI

BIOS and UEFI are two different firmware boot methods.

BIOS – BASIC INPUT/OUTPUT SYSTEM

BIOS is the traditional firmware interface.

CHARACTERISTICS
Traditional boot method.
Commonly works with MBR partitioned disks.
Uses the traditional BIOS boot process.
Does not provide standard native Secure Boot support.
UEFI – UNIFIED EXTENSIBLE FIRMWARE INTERFACE

UEFI is the modern firmware interface.

CHARACTERISTICS
Modern boot method.
Commonly works with GPT partitioned disks.
Uses an EFI System Partition (ESP).
Supports Secure Boot.
Loads EFI bootloader applications.
BIOS vs UEFI COMPARISON
FEATURE	BIOS	UEFI
Full Form	Basic Input/Output System	Unified Extensible Firmware Interface
Type	Traditional Firmware	Modern Firmware
Partition Scheme	Commonly MBR	Commonly GPT
Bootloader	Traditional BIOS Boot Process	EFI Bootloader
EFI Partition	Not Required	Required for normal UEFI disk boot
Secure Boot	No Standard Native Support	Supported
IMPORTANT: BIOS and UEFI are firmware interfaces, whereas MBR and GPT are disk partitioning schemes. They are related but are NOT the same thing.
5. MBR vs GPT

MBR and GPT are partitioning schemes used to organize storage devices.

MBR – MASTER BOOT RECORD
Older partitioning scheme.
Commonly used with Legacy BIOS.
Supports disks up to approximately 2 TiB with standard 512-byte logical sectors.
Supports up to 4 primary partitions.
GPT – GUID PARTITION TABLE
Modern partitioning scheme.
Commonly used with UEFI.
Supports very large disks.
Supports many partitions.
Maintains backup partition metadata.
MBR vs GPT COMPARISON
FEATURE	MBR	GPT
Full Form	Master Boot Record	GUID Partition Table
Architecture	Older	Modern
Firmware Pairing	Legacy BIOS	UEFI
Partition Limit	4 Primary Partitions	Usually 128
Disk Size	Approximately 2 TiB	Much Larger
Backup Partition Table	No	Yes
WHAT IS EFI SYSTEM PARTITION (ESP)?

The EFI System Partition is a special partition used by UEFI firmware.

It contains the EFI bootloader files.

EXAMPLE DISK STRUCTURE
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
 |---- LINUX ROOT PARTITION
 |
 |---- OTHER PARTITIONS


Remember: UEFI firmware normally loads an EFI executable from the EFI System Partition to start the operating system.

6. IMPORTANT LINUX BOOT COMPONENTS
COMPONENT	PURPOSE
BIOS	Traditional Firmware
UEFI	Modern Firmware
GRUB	Linux Bootloader
Kernel	Core Component of Linux
initramfs	Temporary Filesystem During Early Boot
systemd	Initialization and Service Manager
SSH	Remote Server Access
ESP	Partition Containing UEFI Bootloader Files
7. USEFUL LINUX COMMANDS

These commands are useful for DevOps engineers when troubleshooting Linux servers.

7.1 CHECK BOOT MODE

Check whether Linux booted using UEFI or Legacy BIOS.

bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI Mode"
else
    echo "Legacy BIOS Mode"
fi


PURPOSE: Identifies the firmware mode used to boot Linux.

7.2 CHECK DISKS AND PARTITIONS
bash
lsblk


PURPOSE: Displays available disks, partitions and mount points.

bash
sudo fdisk -l


PURPOSE: Displays disk partition information.

7.3 CHECK FILESYSTEM INFORMATION
bash
lsblk -f


PURPOSE: Displays filesystem type, UUID and mount points.

7.4 CHECK DISK USAGE
bash
df -h


PURPOSE: Displays filesystem disk usage in human-readable format.

7.5 CHECK GRUB CONFIGURATION
bash
sudo cat /etc/default/grub


PURPOSE: Displays the main GRUB configuration settings.

7.6 CHECK BOOT LOGS
bash
journalctl -b


PURPOSE: Displays logs from the current boot.

bash
journalctl -b -p err


PURPOSE: Displays error-level logs from the current boot.

7.7 CHECK KERNEL MESSAGES
bash
dmesg


PURPOSE: Displays kernel ring buffer messages.

7.8 CHECK SYSTEM STARTUP TIME
bash
systemd-analyze


PURPOSE: Displays startup timing information.

7.9 IDENTIFY SLOW STARTING SERVICES
bash
systemd-analyze blame


PURPOSE: Displays services ordered by startup duration.

7.10 CHECK RUNNING SERVICES
bash
systemctl --type=service --state=running


PURPOSE: Displays running systemd services.

8. AWS EC2 BOOT PROCESS

Now let's understand how Linux booting works in AWS.

WHEN LAUNCHING AN EC2 INSTANCE
Select an AMI.
AWS provisions the virtual machine.
AWS attaches the Root EBS Volume.
Virtual firmware starts.
Firmware finds the bootloader.
Bootloader loads the operating system kernel.
Linux initializes.
systemd starts services.
Networking and SSH become available when configured.
You connect to the EC2 instance.
AWS BOOT ARCHITECTURE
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

IMPORTANT AWS COMPONENTS
AWS COMPONENT	PURPOSE
AMI	Template containing OS and boot-related configuration
EC2	Virtual Server
EBS	Persistent Block Storage
Root Volume	Contains Operating System and Boot Files
Instance Type	Defines Virtual Hardware Resources
Boot Mode	Defines Firmware Boot Mode
EC2 Status Checks	Help identify infrastructure and instance-level problems
9. AWS AMI BOOT MODE – DEFAULT vs UEFI

When creating an EC2 AMI, AWS provides a Boot Mode Override option.

The two options we are discussing are:

OPTION 1: DEFAULT
The AMI inherits the boot mode of the source instance.
AWS does not force a different boot mode.
Useful when you want to preserve the source boot configuration.
EXAMPLE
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

OPTION 2: UEFI
Explicitly configures the AMI for UEFI boot.
The operating system must have a UEFI-compatible bootloader.
The disk must contain the necessary UEFI boot configuration.
The target EC2 instance type must support UEFI.
EXAMPLE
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

IMPORTANT: Changing the AMI boot mode does NOT automatically convert MBR to GPT, create an EFI System Partition, or install a UEFI-compatible bootloader.
DEFAULT vs UEFI COMPARISON
FEATURE	DEFAULT	UEFI
Boot Mode	Inherits Source Configuration	Explicitly UEFI
Firmware	Depends on Source	UEFI
Disk Conversion	No Automatic Conversion	No Automatic Conversion
Bootloader Conversion	No Automatic Conversion	No Automatic Conversion
OS Compatibility	Depends on Source	Requires UEFI-Compatible Setup
10. REAL-WORLD DEVOPS TROUBLESHOOTING

As a DevOps Engineer, understanding the boot process is important when troubleshooting production servers.

SCENARIO 1: EC2 INSTANCE IS RUNNING BUT SSH IS NOT WORKING
POSSIBLE REASONS
SSH service is stopped.
Networking is not configured.
Security Group does not allow SSH.
Operating system is stuck during startup.
Firewall is blocking connections.
USEFUL COMMANDS
bash
sudo systemctl status sshd
sudo journalctl -u sshd
ip addr

SCENARIO 2: EC2 INSTANCE IS STUCK DURING BOOT
INVESTIGATE
Bootloader problems.
Kernel errors.
Root filesystem mounting failures.
initramfs problems.
USEFUL COMMANDS
bash
journalctl -b -p err
dmesg

SCENARIO 3: LINUX ENTERS EMERGENCY MODE
POSSIBLE REASONS
Incorrect /etc/fstab entries.
Missing disk.
Incorrect UUID.
Filesystem corruption.
USEFUL COMMANDS
bash
cat /etc/fstab
lsblk -f
blkid

SCENARIO 4: LINUX TAKES TOO LONG TO BOOT

Investigate slow services.

bash
systemd-analyze
systemd-analyze blame

SCENARIO 5: AMI CREATED SUCCESSFULLY BUT INSTANCE DOES NOT BOOT
INVESTIGATE
AMI boot mode.
Source instance boot configuration.
EFI System Partition.
Bootloader compatibility.
Root EBS volume.
Target instance type compatibility.
IMPORTANT: Successful AMI creation does not guarantee that every instance launched from that AMI will boot successfully.
11. IMPORTANT DEVOPS INTERVIEW QUESTIONS
BASIC QUESTIONS
What is booting?
Explain the Linux boot process.
What is BIOS?
What is UEFI?
What is GRUB?
What is the Linux Kernel?
What is initramfs?
What is systemd?
INTERMEDIATE QUESTIONS
What is the difference between BIOS and UEFI?
What is the difference between MBR and GPT?
What is an EFI System Partition?
What happens after the Linux Kernel loads?
What is the role of initramfs?
How does systemd start services?
How do you check whether Linux booted in UEFI mode?
AWS / DEVOPS QUESTIONS
Explain the EC2 boot process.
What is an AMI?
What is the role of the Root EBS Volume?
What is the difference between Default and UEFI boot mode in AMI creation?
Can we directly change Legacy BIOS to UEFI by changing the AMI boot mode?
Why might an EC2 instance fail to boot after creating an AMI?
What is the difference between EC2 instance state and EC2 status checks?
How would you troubleshoot an EC2 instance that is running but inaccessible through SSH?
12. KEY TAKEAWAYS

As a DevOps Engineer, remember the following:

BOOTING: Starting the machine and loading its operating system.
BIOS / UEFI: Firmware boot methods.
GRUB: Linux bootloader.
LINUX KERNEL: Manages system resources.
initramfs: Helps initialize the system before mounting the real root filesystem.
systemd: Initializes Linux userspace and starts services.
MBR / GPT: Disk partitioning schemes.
UEFI: Normally uses an EFI System Partition.
AWS EC2: Follows essentially the same Linux boot process using virtual hardware.
AMI BOOT MODE: Must be compatible with the OS boot configuration.
🎯 NEXT TOPICS TO LEARN
Linux Filesystem Hierarchy
Linux Disk Partitioning
MBR vs GPT – Practical Lab
Linux Mounting and /etc/fstab
GRUB Configuration and Recovery
Linux Kernel and Kernel Modules
systemd and Service Management
AWS EC2 Recovery and Troubleshooting
FINAL LEARNING GOAL

As a DevOps Engineer with 5+ Years of Experience, you should be able to:

Explain the complete Linux boot process.
Understand BIOS and UEFI.
Understand GRUB, Kernel, initramfs and systemd.
Identify which stage of the boot process is failing.
Troubleshoot Linux startup problems.
Understand AWS EC2 and AMI boot configuration.

📌 END OF NOTES – LINUX BOOT PROCESS

Category: Linux Administration | AWS | DevOps Engineering
