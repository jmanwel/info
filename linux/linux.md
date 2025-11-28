# Linux Sticky Bit

In Linux, a sticky bit is a permission bit that is set on a directory that allows only the owner of the file within that directory or the root user to delete or rename the file. No other user has the needed privileges to delete the file. This is useful for shared directories.
A sticky bit is indicated by a t in the final place of the permissions. For example, for a directory with permissions drwxrwxrwt, the t at the end shows that the sticky bit is set. This is often seen on the /tmp directory, which is a world-writable directory used for temporary file storage. The sticky bit prevents users from deleting each other's files from /tmp.
```<bash>
$ ll / | grep tmp
drwxrwxrwt 9 root root 287 Jun 21 21:46 tmp
```
### Sticky Bit Use Cases
The sticky bit is a very useful permission setting in Linux, particularly for shared environments. Here are a couple of key use cases:
- Shared Directories: In environments where multiple users need to read and write to a shared directory, the sticky bit can be used to prevent users from deleting or renaming files owned by other users. This is particularly common in /tmp directory, which is used by multiple users and processes for temporary storage. Setting the sticky bit on /tmp ensures that one user can't delete another user's temporary files.
- Public Directories: Directories like /var/tmp where users or processes store temporary files but may need them to persist across reboots also often have the sticky bit set. This prevents users from removing others' files but also allows for longer term storage than /tmp.
- Protective Measure in Web Servers: In a web server scenario, where a specific directory is used to upload and store the files, the sticky bit can prevent users from deleting or renaming the files owned by others.

### How Does Sticky Bit Work
The sticky bit is one of the special permissions in a Linux/UNIX system, the other two being the Set User ID (SUID) and Set Group ID (SGID). It was originally introduced in early UNIX systems for a slightly different purpose (to keep commonly used programs in memory), but today, especially in Linux systems, its use is primarily for handling permissions in shared directories.
On a technical level, when the sticky bit permission is set on a directory, the filesystem checks for additional conditions before a file deletion operation can occur. A in-depth look at the process:

- The Linux kernel represents file permissions and metadata in a data structure called an inode. Each file or directory has a corresponding inode that stores information about it, including ownership and permissions.

![Sitcky bit](sticky_bit.png)

- When a user tries to delete or rename a file, the system checks the inode of the parent directory to see if the sticky bit is set. If the sticky bit is not set, the standard permissions apply.

- If the sticky bit is set, the kernel enforces additional restrictions:

The usermust be the owner ofthe file, or
The usermust be the owner ofthe directory containing the file, or
The usermust have write permissions tothe file itself, or
The usermust be the superuser (root).

- If none of these conditions is met, the kernel disallows the deletion or renaming of the file, thereby providing an additional layer of security and control over file manipulation in shared directories.

### How to Set Sticky Bit
To set a sticky bit, you use the chmod command with the t option. For example:
```<bash>
$ chmod +t /path/to/directory
```
And to remove a sticky bit, you would use:
```<bash>
$ chmod -t /path/to/directory
```
You can also set or remove the sticky bit using numeric permissions. The number 1 in the thousandths place indicates the sticky bit:
```<bash>
$ chmod 1755 /path/to/directory  # sets the sticky bit
$ chmod 0755 /path/to/directory  # removes the sticky bit
```
"t" vs "T"
In terms of the sticky bit in Linux, the difference between "t" and "T" comes down to the execute permissions on the directory or file where the sticky bit is set.
- t: If the sticky bit is set (1) and the execute permission bit is also set (1), a lowercase t will be displayed at the end of the permissions.
```<bash>
$ mkdir example_dir
$ chmod 1777 example_dir/
$ ls -ld example_dir/
drwxrwxrwt 2 txu txu 6 Jun 21 21:58 example_dir/
```
- T: If the sticky bit is set (1) but the execute permission bit is not set (0), an uppercase T will be displayed at the end of the permissions.
```<bash>
$ mkdir example_dir
$ chmod 1666 example_dir/
$ ls -ld example_dir/
drw-rw-rwT 2 txu txu 6 Jun 21 21:58 example_dir/
```

## KERNEL MANAGEMENT:
**Lsmod** => list kernel modules
**Modprobe -r {{ module_name }}** => delete a kernel module
**Modproble {{ module_name }}** =>  insert  kernel module.
**Lsblk** => list, partition and ocupation.

MANAGING DEVICES:
**Lsusb** => list usb devices
**Usb-devices** => list usb devices (verbose)
**Lspci** => list pci devices
**Dmesg** => list kernel buffer, messages produced by devices drivers

STARTING CICLE:
**Mbr**: master boot record (512 bytes), contains el booting manager and has access to tables and partitions.
**GRUB**: Standar, Great unified bootloader.
**Initrd**: kernel diminuto. Loads the necessary modules for detected hw.
**Kernel**: Above the kernel, run all applications
**Init**: first script loaded over kernel (start all other programs). Su ID = 1.


## IP TABLES
Basic Concepts:

1. iptables Basics:
iptables is a user-space utility program that configures the IP packet filter rules of the Linux kernel firewall, implemented as different Netfilter modules.
2. Chains:
Three built-in chains: INPUT, OUTPUT, and FORWARD.
- INPUT Chain: Deals with packets coming into the system.
- OUTPUT Chain: Deals with packets generated by the system.
- FORWARD Chain: Deals with packets routed through the system.

### Basic Examples:

```<bash>
$ sudo iptables -L # Display Current Rules:
$sudo iptables -A INPUT-p tcp - dport 22-j ACCEPT # Appends a rule to the INPUT chain allowing incoming TCP traffic on port 22 (SSH).
$sudo iptables -A INPUT-m conntrack - ctstate ESTABLISHED,RELATED -j ACCEPT # Allows incoming traffic related to established connections.
$sudo iptables -A INPUT-j DROP # Drops all other incoming traffic.
```

### Advanced Concepts:

```<bash>
$ sudo iptables -N WEB_TRAFFIC # Creates a custom chain named WEB_TRAFFIC.
$sudo iptables -A INPUT-j LOG - log-prefix "Dropped: " # Logs dropped packets with a prefix "Dropped: ".
$ sudo iptables -t nat -A PREROUTING-p tcp - dport 80-j REDIRECT- to-port 8080 # Forwards incoming traffic on port 80 to port 8080.
$sudo iptables -A INPUT-m conntrack - ctstate NEW -p tcp - dport 80-j ACCEPT # Allows incoming traffic on port 80 only if it is part of a new connection.
```

###  More Advanced Examples:

```<bash>
$sudo iptables -A INPUT-p tcp - dport 3000:4000-j ACCEPT # Allows incoming traffic on ports 3000 to 4000.
$sudo iptables -A INPUT-s 192.168.1.100-j ACCEPT # Allows incoming traffic only from the IP address 192.168.1.100.

$ sudo iptables -A INPUT -p tcp - dport 22-m state- stateNEW -m recent - set
$ sudo iptables -A INPUT -p tcp -dport 22-m state -state NEW-m recent -update-seconds 60-hitcount 4-j DROP 
# Limits SSH connections to 4 per minute.

$ sudo iptables -t nat -A POSTROUTING-o eth0 -j MASQUERADE # Enables NAT for outbound traffic.
$sudo iptables -A INPUT-p tcp - dport 8080-j REJECT # Rejects incoming traffic on port 8080.
$sudo iptables -A INPUT-m geoip - src-cc RU -j DROP # Blocks traffic from Russia using the geoip module.
```

### Managing iptables Rules:
```<bash>
$ sudo sh -c 'iptables-save > /etc/iptables/rules.v4' # Saves current rules to the specified file.
$ sudo iptables-restore < /etc/iptables/rules.v4 # Restores rules from the saved file.
$sudo iptables -F # Flushes all rules, allowing all traffic.
$sudo iptables -L INPUT # Lists the rules in the INPUT chain.
$sudo iptables -D INPUT-p tcp - dport 22-j ACCEPT #Deletes a specific rule, e.g., allowing SSH.
```

### Best Practices:
- Exercise caution to avoid locking yourself out.
- Document rules and changes for reference.
- Regularly review and update rules based on system requirements.
Remember to test rules in a safe environment before applying them to a production system. 
Always consider the specific needs of your setup when creating firewall rules.

## DMSEG - UNAME

### Kernel Ring Buffer
The kernel ring buffer is a data structure that records messages related to the kernel's operation. It is a special kind of buffer with a constant size, so as an outcome while receiving new messages automatically deletes the older ones.

### dmesg (diagnostic message)
dmesgcommand displays kernel-related messages on Unix-like systems. It is used to control the kernel ring buffer. The contents of that ring buffer can be seen at any time using the dmesg command, and its contents are also saved to /var/log/dmesg file.
```<bash>
>> dmesg | less
[ 0.000000] Linux version 5.4.0-131-generic (buildd@lcy02-amd64-108) (gcc version 9.4.0 (Ubuntu 9.4.0-1ubuntu1~20.04.1)) #147-Ubuntu SMP Fri Oct 14 17:07:22 UTC 2022 (Ubuntu 5.4.0-131.147-generic 5.4.210)
[ 0.000000] Command line: BOOT_IMAGE=/boot/vmlinuz-5.4.0-131-generic root=LABEL=cloudimg-rootfs ro console=tty1 console=ttyS0
[ 0.000000] KERNEL supported cpus:
[ 0.000000] Intel GenuineIntel
[ 0.000000] AMD AuthenticAMD
[ 0.000000] Hygon HygonGenuine
[ 0.000000] Centaur CentaurHauls
[ 0.000000] zhaoxin Shanghai 
[ 0.000000] x86/fpu: Supporting XSAVE feature 0x001: 'x87 floating point registers'
[ 0.000000] x86/fpu: Supporting XSAVE feature 0x002: 'SSE registers'
[ 0.000000] x86/fpu: Supporting XSAVE feature 0x004: 'AVX registers'
....
....

>> dmesg -h
Options:
 -f, --facility <list>       restrict output to defined facilities
 -k, --kernel                display kernel messages
 -l, --level <list>          restrict output to defined levels
 -S, --syslog                force to use syslog(2) rather than /dev/kmsg
 -u, --userspace             display userspace messages
 -w, --follow                wait for new messages
 -T, --ctime                 show human-readable timestamp (may be inaccurate!)

```
Supports logs from the following facilities:
- kern — kernel messages
- user — random user-level messages
- mail — mail system
- daemon — system daemons
- auth — security/authorization messages
- syslog — messages generated internally by syslogd
- lpr — line printer subsystem
- news — network news subsystem


#### Filter logs by facilities:
```<bash>
>> dmesg -f syslog | less 
[ 10.250252] systemd-journald[355]: Received client request to flush runtime journal.
```
- emerg — system is unusable
- alert — action must be taken immediately
- crit — critical conditions
- err — error conditions
- warn — warning conditions
- notice — normal but significant condition
- info — informational
- debug — debug-level messages

### Filter logs by labels:

#### filter by log level:
```<bash>
>> dmesg -l warn
-----------------------------------------------------------------------------
[ 5.731996] platform eisa.0: EISA: Cannot allocate resource for mainboard
[ 5.741485] platform eisa.0: Cannot allocate resource for EISA slot 1
[ 5.749957] platform eisa.0: Cannot allocate resource for EISA slot 2
[ 5.758032] platform eisa.0: Cannot allocate resource for EISA slot 3
[ 5.766090] platform eisa.0: Cannot allocate resource for EISA slot 4
[ 5.774110] platform eisa.0: Cannot allocate resource for EISA slot 5
[ 5.782202] platform eisa.0: Cannot allocate resource for EISA slot 6
[ 5.790189] platform eisa.0: Cannot allocate resource for EISA slot 7
[ 5.798505] platform eisa.0: Cannot allocate resource for EISA slot 8
[ 97.074307] kauditd_printk_skb: 18 callbacks suppressed
[ 768.502491] clocksource: timekeeping watchdog on CPU0: Marking clocksource 'tsc' as unstable because the skew is too large:
[ 768.502492] clocksource: 'kvm-clock' wd_now: b61df70527 wd_last: b5ff72e7d3 mask: ffffffffffffffff
[ 768.502493] clocksource: 'tsc' cs_now: 1915e3e8a70 cs_last: 190f92c9366 mask: ffffffffffffffff
```

#### Filter using “grep”
```<bash>
>> dmesg | grep -i memory
-----------------------------------------------------------------------------
[ 0.016691] check: Scanning 1 areas for low memory corruption
[ 0.017233] ACPI: Reserving FACP table memory at [mem 0x7ffe1e29-0x7ffe1f1c]
[ 0.017234] ACPI: Reserving DSDT table memory at [mem 0x7ffe0040-0x7ffe1e28]
[ 0.017235] ACPI: Reserving FACS table memory at [mem 0x7ffe0000-0x7ffe003f]
[ 0.017236] ACPI: Reserving APIC table memory at [mem 0x7ffe1f1d-0x7ffe1f94]
[ 0.017237] ACPI: Reserving MCFG table memory at [mem 0x7ffe1f95-0x7ffe1fd0]
[ 0.017238] ACPI: Reserving WAET table memory at [mem 0x7ffe1fd1-0x7ffe1ff8]
```

### Uname
Uname is a Linux command-line utility that displays basic system information.
```<bash>
>> uname
Linux
```
#### Important options:
```<bash>
>> uname --help

 -a, --all print all information
 -s, --kernel-name print the kernel name
 -n, --nodename print the network node hostname
 -r, --kernel-release print the kernel release
 -v, --kernel-version print the kernel version
 -m, --machine print the machine hardware name
 -p, --processor print the processor type (non-portable)
 -i, --hardware-platform print the hardware platform (non-portable)
 -o, --operating-system print the operating system
 --version output version information and exit

>> uname -s
Linux

>> uname -n
node01

>> uname -r
5.4.0-131-generic

>> uname -v
#147-Ubuntu SMP Fri Oct 14 17:07:22 UTC 2022

>> uname -m
x86_64

>> uname -p
x86_64

>> uname -i
x86_64

>> uname -o
GNU/Linux

>> uname -a
Linux controlplane 5.4.0-131-generic #147-Ubuntu SMP Fri Oct 14 17:07:22 UTC 2022 x86_64 x86_64 x86_64 GNU/Linux
```

1. **id: UID, GID y groups**
2. **uname -a && cat /etc/os-release**: complete kernel fingerprint and distribution.
3. **cat /etc/passwd | cut -d: -f1**: Local account list.
4. **last | head -5**: Last login: who is connected and from where.
5. **ps aux --sort -pcpu | head**: Process ordered by cpu consumption.
6. **ss -tuna**: TCP/UDP open ports and active connections.
7. **ip -brief addr && ip route**
8. **find / -perm 4000 -type f 2>/dev/null**: Posible privilege escalation.
9. **grep -Ri "pass\(word\)\?|secret" /etc /home/$USER 2>/dev/null | head**: Finds text-plain passwords.
10. **printenv | sort**: Print environment variables.
