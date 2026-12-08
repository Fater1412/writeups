# TryHackMe – Enumeration
### Hands-on Enumeration Walkthrough

Platform: TryHackMe  
Room: Enumeration  
Difficulty: Easy  
Focus: Linux and Windows post-exploitation enumeration

---

Basic about the room:

Enumeration is one of the most important steps in cybersecurity and penetration testing. Once we gain access to a machine, we usually know very little about its internal environment.

The purpose of enumeration is to gather as much useful information as possible about the target system. This includes its operating system, users, running services, network connections, open ports, and other potentially sensitive information.

In this room, I explored both Linux and Windows systems and learned how to use their built-in commands to gather information.

## Step 1: Understanding the Environment

The first thing I did was start the TryHackMe machine and access the provided environment.

Unlike basic network scanning, this room focuses mainly on **post-exploitation enumeration**.

This means that we assume we already have some level of access to the target machine and now want to understand its internal environment.

For Windows, I started PowerShell using:

```powershell
powershell.exe
```

PowerShell provides a command-line environment where we can execute commands and gather information about the system.

## Step 2: Linux System Enumeration

I started by exploring the Linux machine.

The first thing I wanted to identify was the operating system and its version.

**Command:**

```bash
cat /etc/*-release
```

This displays information about the Linux distribution installed on the machine.

Knowing the operating system is useful because different Linux distributions may have different configurations, installed packages, and security settings.

Next, I checked which user accounts had logged into the system.

**Command:**

```bash
last
```

This displays a history of recent logins, including usernames and login information.

It can help identify which users have previously accessed the machine.

I also checked my current username:

```bash
whoami
```

This tells us which account is currently executing commands.

## Step 3: Checking Network Connections on Linux

After gathering basic system information, I moved on to network enumeration.

I wanted to identify which ports were listening for incoming connections and which services were running.

**Command:**

```bash
sudo netstat -atpn
```

Here:

- `-a` displays all connections and listening ports.
- `-t` displays TCP connections.
- `-p` displays the process associated with a connection.
- `-n` displays addresses and port numbers numerically.

This command is useful because it gives us an idea of which services are active on the machine.

For example, an SSH service listening on port 22 would indicate that remote SSH connections are possible.

I also explored running processes.

**Command:**

```bash
ps axf
```

This displays currently running processes in a tree-like format.

While examining the output, I looked for an unusual background script whose name started with `THM`.

This demonstrated that running processes can sometimes reveal useful information that would not be visible through a normal network scan.

## Step 4: Windows System Enumeration

After completing the Linux section, I moved on to the Windows environment.

The first thing I wanted to understand was the operating system installed on the machine.

**Command:**

```cmd
systeminfo
```

This command displays detailed information about the Windows system, including:

- Operating system name
- OS version and build number
- System manufacturer
- System architecture
- Installed hotfixes
- System boot information

One particularly useful detail is the list of installed hotfixes.

Hotfixes are updates released by Microsoft to fix bugs and security vulnerabilities.

Checking installed updates can help identify whether a system might be missing important security patches.

## Step 5: Enumerating Windows Users and Groups

Next, I explored the user accounts and groups configured on the Windows machine.

**Command:**

```cmd
whoami
```

This displays the username of the currently logged-in account.

To list the user accounts on the machine, I used:

```cmd
net user
```

This displays the available local user accounts.

I also checked the groups configured on the system.

```cmd
net localgroup
```

Groups are important because they determine what permissions different users have.

For example, membership in the Administrators group provides significantly more privileges than a standard user account.

This information can be useful when investigating potential privilege escalation opportunities.

## Step 6: Windows Network Enumeration

I then moved on to checking network connections on the Windows machine.

**Command:**

```cmd
netstat -n
```

This displays active network connections and listening ports using numerical addresses.

I also explored:

```cmd
arp -a
```

ARP stands for Address Resolution Protocol.

It helps map IP addresses to MAC addresses on a local network.

The ARP table can reveal other devices that the machine has recently communicated with.

This information can be useful when trying to understand the network surrounding a compromised system.

## Step 7: Checking Running Services and Processes

Another important part of enumeration is understanding which applications and services are running.

On Windows, I used:

```cmd
tasklist
```

This displays the processes currently running on the system.

I also explored the output of:

```cmd
netstat -nob
```

This provides information about network connections along with the executable associated with them. Administrative privileges may be required to see all the information.

By comparing running processes with active network connections, we can identify which applications are communicating over the network.

This is useful because an unexpected service or connection might indicate something worth investigating further.

## Step 8: DNS Enumeration

After exploring the operating systems, I moved on to additional network-related enumeration.

DNS stands for Domain Name System. It translates domain names into IP addresses.

One interesting technique covered in this room was a DNS zone transfer.

A zone transfer allows DNS records to be copied from a DNS server. If the server is incorrectly configured to allow unrestricted transfers, an attacker may be able to retrieve information about the domain.

I used the `dig` command to investigate this.

**Command:**

```bash
dig -t AXFR redteam.thm @10.10.100.178
```

Here:

- `dig` is a DNS lookup utility.
- `-t AXFR` requests a full DNS zone transfer.
- `redteam.thm` is the domain being investigated.
- `@10.10.100.178` specifies the DNS server.

The output can contain DNS records associated with the domain.

This demonstrated how an incorrectly configured DNS server can expose information about an internal network.

## Step 9: SMB Enumeration

I also explored SMB enumeration.

SMB stands for Server Message Block. It is a protocol commonly used by Windows systems for sharing files, folders, and other resources over a network.

I used the following Windows command:

```cmd
net share
```

This displays the shared folders and resources configured on the machine.

During enumeration, I looked for a share with a name starting with `THM`.

Shared folders are important from a security perspective because incorrect permissions can allow users to access information they should not normally be able to see.

For example, a company might accidentally expose confidential documents through a shared folder with weak access controls.

## Step 10: SNMP Enumeration

The final important concept I explored was SNMP enumeration.

SNMP stands for Simple Network Management Protocol. It is used to monitor and manage network devices and systems.

If SNMP is configured poorly, it can expose useful information about the target.

In this room, I worked with a tool called **SNMPcheck**.

The tool can gather information such as:

- System hostname
- Operating system information
- Network details
- System uptime
- Domain information
- Configured location and contact details

I used the following command:

```bash
./snmpcheck-1.9.rb 10.10.100.178 -c public
```

Here:

- The IP address identifies the target.
- `-c public` specifies the SNMP community string.

The community string acts somewhat like a password for SNMP access. Unfortunately, commonly used values such as `public` can sometimes be left unchanged.

The output helped me understand how much information an improperly secured SNMP service can reveal.

## Step 11: Exploring Additional Enumeration Tools

The room also introduced some additional tools that can be useful during Windows enumeration.

One of them was **Seatbelt**, which belongs to the GhostPack collection.

Seatbelt is a Windows enumeration tool written in C#. It can collect information about the system, installed applications, security settings, and other configuration details.

I also learned about **PsLoggedOn**, a utility from Microsoft's Sysinternals Suite.

It can be used to identify users who are currently logged in to a system.

These tools provide additional information beyond what we can gather using basic Windows commands.

## Conclusion

This room helped me understand that gaining access to a machine is only the beginning of a penetration test.

Once access is obtained, it is important to understand the system, its users, network configuration, running services, and possible security weaknesses.

I practised enumeration on both Linux and Windows systems and explored additional techniques involving DNS, SMB, and SNMP.

The biggest takeaway for me was that a lot of useful information can be gathered using simple built-in commands, without immediately relying on advanced tools.

### Tools and Commands Used

| Tool / Command | Purpose |
|---|---|
| `cat` | Identify Linux distribution |
| `last` | Check previous logins |
| `whoami` | Identify current user |
| `netstat` | Inspect network connections |
| `ps` | Inspect running processes |
| `systeminfo` | Gather Windows system details |
| `net user` | List Windows users |
| `net localgroup` | List Windows groups |
| `arp` | Inspect ARP table |
| `dig` | DNS enumeration |
| `net share` | List Windows shares |
| `SNMPcheck` | Gather SNMP information |
| `PsLoggedOn` | Identify logged-in users |

**Key Learning:** Enumeration is not just about finding open ports. It is about building a complete picture of a system so that potential security weaknesses and paths for further investigation become easier to identify.