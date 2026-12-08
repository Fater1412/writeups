# TryHackMe – Tomghost
### Penetration Testing Walkthrough

Platform: TryHackMe  
Room: Tomghost  
Difficulty: Easy  
Objective: Identify vulnerabilities,gain initial access,escalate privileges,and obtain root access.



## Step 1: Scanning the Target Machine

I started by connecting to the TryHackMe network and deploying the Tomghost machine. Once the machine was running, I noted its IP address.

The first thing I did was scan the target using Nmap to identify open ports and running services.

**Command:**
```bash
nmap -sC -sV 10.48.152.219
```

Here:
- `-sC` runs commonly used default scripts.
- `-sV` tries to identify the versions of services running on open ports.

The scan revealed two important open ports:

- **Port 22:** SSH
- **Port 8009:** Apache JServ Protocol (AJP)

Port 22 indicated that SSH access might be possible if valid credentials were discovered. Port 8009 was particularly interesting because AJP is used by Apache Tomcat, and certain versions are vulnerable to a file-reading vulnerability known as Ghostcat.

This gave me a direction for further investigation.

## Step 2: Investigating the Ghostcat Vulnerability

After identifying port 8009, I researched the AJP service and came across a vulnerability called **Ghostcat (CVE-2020-1938)**.

Ghostcat is a vulnerability in Apache Tomcat's AJP connector. Under certain configurations, an attacker can use it to access files from the server that should not normally be publicly accessible.

I used this vulnerability to investigate files on the target machine.

One of the important files to look for was:

```text
/WEB-INF/web.xml
```

This file is useful because it contains configuration information about a Java web application.

By exploiting the vulnerability, I was able to read files from the server and gather information that helped me move forward.

The important takeaway here was that an exposed service can sometimes reveal sensitive information even without directly providing access to the machine.

## Step 3: Getting Initial Access

After investigating the exposed service and the information available on the server, I obtained credentials that allowed me to access the machine.

I used SSH to connect to the target.

**Command:**
```bash
ssh skyfuck@10.48.152.219
```

After entering the password, I successfully logged in as the user `skyfuck`.

This gave me my first shell on the target machine.

At this point, I had initial access, but I was not yet the administrator (root). I needed to investigate the machine further to find a way to increase my privileges.

## Step 4: Exploring Files and Finding Interesting Information

Once logged in, I started looking around the user's home directory.

I used basic Linux commands:

```bash
whoami
pwd
ls -la
```

These commands helped me understand:
- Which user I was logged in as.
- My current working directory.
- Which files were available, including hidden files.

During this investigation, I came across two interesting files related to GPG encryption.

One contained encrypted information, while the other was a private key.

The files were important because they suggested that sensitive information had been encrypted rather than stored in plain text.

I decided to investigate whether I could recover the password needed to access them.

## Step 5: Cracking the GPG Passphrase

I had an encrypted file and a private GPG key, but I needed the passphrase associated with the key.

To do this, I used **John the Ripper**, a password-cracking tool.

First, I converted the private key into a format that John could understand using `gpg2john`.

**Command:**
```bash
gpg2john tryhackme.asc > hash.txt
```

Next, I used John with the commonly used `rockyou.txt` wordlist.

**Command:**
```bash
john hash.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

John checked possible passwords against the extracted hash.

Eventually, it recovered the passphrase.

This was an important step because I could now use the private key to decrypt the encrypted file.

## Step 6: Decrypting the Encrypted File

With the recovered passphrase, I imported the private key into GPG.

**Command:**
```bash
gpg --import tryhackme.asc
```

I then decrypted the encrypted file.

**Command:**
```bash
gpg --decrypt credential.pgp
```

GPG requested the passphrase, which I had recovered in the previous step.

After entering it, I was able to decrypt the file and retrieve another set of credentials.

These credentials belonged to the user `merlin`.

This showed how one exposed or poorly protected credential can potentially lead to access to another user account.

## Step 7: Switching to the Merlin User

Now that I had the credentials for Merlin, I used SSH to log in with the new account.

**Command:**
```bash
ssh merlin@10.48.152.219
```

After successfully logging in, I checked my current privileges.

```bash
whoami
```

The output confirmed that I was logged in as `merlin`.

However, I still did not have root access. The next objective was to find a privilege escalation opportunity.

## Step 8: Privilege Escalation

Privilege escalation means finding a way to move from a lower-privileged account to a more powerful account, such as root.

I started by checking which commands the current user could execute with elevated privileges.

**Command:**
```bash
sudo -l
```

The output showed that Merlin could execute the `zip` command with sudo privileges without needing the root password.

This was interesting because the `zip` utility is normally used for compressing files, but certain features can be abused to execute other commands.

I searched for a way to exploit this behaviour and found a suitable technique documented on GTFOBins.

GTFOBins is a resource that documents how legitimate Linux binaries can sometimes be misused to gain elevated access.

## Step 9: Exploiting ZIP to Get Root Access

Since the `zip` command could be executed with sudo privileges, I used the privilege escalation technique documented on GTFOBins.

The technique uses ZIP's ability to execute a command during an operation.

**Command:**
```bash
TF=$(mktemp -u)
sudo zip $TF /etc/hosts -T -TT 'sh #'
```

This caused a shell to be executed with elevated privileges.

I then checked my current user:

```bash
whoami
```

The output was:

```text
root
```

This confirmed that I had successfully escalated my privileges and obtained root access to the machine.

The final objective was achieved.

---

## Conclusion

The Tomghost room was a good exercise in understanding how different vulnerabilities and misconfigurations can be connected to compromise a machine.

Throughout this challenge, I worked with Nmap, investigated an exposed AJP service, explored the Ghostcat vulnerability, used SSH to gain access, cracked a GPG passphrase using John the Ripper, decrypted an encrypted file, and finally exploited a misconfigured sudo permission to obtain root access.

The most interesting part for me was that gaining initial access was only one part of the challenge. I had to investigate the machine, understand the files I discovered, recover credentials, and identify a privilege escalation method.

### Tools and Concepts Used

- **Nmap:** Port scanning and service detection.
- **Ghostcat (CVE-2020-1938):** Exploiting an Apache Tomcat AJP vulnerability.
- **SSH:** Connecting to the target machine remotely.
- **GPG:** Importing private keys and decrypting files.
- **John the Ripper:** Recovering a GPG passphrase.
- **GTFOBins:** Finding ways to exploit misconfigured Linux binaries.
- **Linux commands:** Navigating the system and checking permissions.

**Key Learning:** This room helped me understand the importance of enumeration, credential security, exposed services, and Linux privilege escalation during a penetration test.