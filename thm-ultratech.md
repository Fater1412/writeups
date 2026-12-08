# TryHackMe – UltraTech

Platform: TryHackMe  
Room: UltraTech  
Difficulty: Medium  
Focus: Network Enumeration, Web Application Testing, Command Injection, Credential Cracking and Privilege Escalation


About this room: 
UltraTech is a TryHackMe machine designed to simulate a penetration-testing engagement. We are given the target machine's IP address and are expected to discover vulnerabilities ourselves.

The interesting part of this room is that a seemingly simple web application eventually leads to access to the underlying Linux machine.

During this challenge, I explored open ports, investigated a website and its API, discovered a command injection vulnerability, recovered credentials from a database, and finally investigated Docker permissions to obtain root access.

## Step 1: Scanning the Target Using Nmap

I started by deploying the machine on TryHackMe and noting its IP address.

The first step was to identify which ports were open and what services were running on them.

I used Nmap:

```bash
nmap -sC -sV -p- 10.48.134.206
```

Here:
- `-sC` runs default scripts.
- `-sV` identifies service versions.
- `-p-` scans all TCP ports instead of just common ports.

The scan revealed four important open ports:

| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 8081 | Node.js / Express |
| 31331 | Apache HTTP |

I found this interesting because there were two different web services running on the same machine.

I decided to investigate both of them instead of focusing only on the standard HTTP port.

## Step 2: Investigating Port 8081

I first opened the service running on port 8081 in my browser.

```text
http://10.48.134.206:8081
```

The page did not look like a normal website. It appeared to be an API service.

An API allows different applications to communicate with each other and exchange information.

The Nmap results had already indicated that this service was running Node.js with the Express framework.

I wanted to understand what endpoints were available and whether the service was being used by the main website.

At this point, I did not find anything particularly useful from simply opening the page, so I decided to investigate the other web service.

## Step 3: Exploring the Website on Port 31331

Next, I opened the website running on port 31331.

```text
http://10.48.134.206:31331
```

This displayed the UltraTech website.

I started exploring the available pages and looking for hidden directories or files.

For this, I used Gobuster.

```bash
gobuster dir -u http://10.48.134.206:31331 \
-w /usr/share/wordlists/dirb/common.txt
```

Gobuster is a directory enumeration tool. It checks a website against a wordlist to discover pages and directories that may not be linked directly on the homepage.

During enumeration, I found interesting resources, including `robots.txt`.

## Step 4: Checking robots.txt and the Sitemap

I opened the robots.txt file:

```bash
curl http://10.48.134.206:31331/robots.txt
```

The file revealed a reference to another file:

```text
/utech_sitemap.txt
```

I opened that as well:

```bash
curl http://10.48.134.206:31331/utech_sitemap.txt
```

A sitemap is generally used to tell search engines which pages exist on a website.

However, it can also reveal pages that are not immediately visible during normal browsing.

While exploring the discovered pages, I came across:

```text
/partners.html
```

This page contained a login form.

This was interesting because it provided another possible entry point into the application.

## Step 5: Investigating the Login Page and API

After finding the login page, I started investigating how it communicated with the backend.

I noticed that the website used the API running on port 8081.

I also explored the JavaScript files used by the website. In particular, the API-related JavaScript file helped me understand how the frontend communicated with the backend.

This was an important step because the frontend and backend were running on different ports.

I learned that simply looking at what a website displays is not always enough. Sometimes, inspecting its JavaScript files and network requests can reveal how the application actually works.

I focused on the `/ping` endpoint.

The purpose of this endpoint was to perform a ping operation using an IP address supplied by the user.

A ping request normally checks whether another machine is reachable over a network.

However, if an application directly passes user input into a system command without properly validating it, it can become vulnerable to command injection.

## Step 6: Testing for Command Injection

Command injection happens when an application takes user input and uses it as part of an operating system command without properly sanitizing it.

For example, an application might execute a command similar to:

```bash
ping <USER_INPUT>
```

If the input is not handled correctly, an attacker may be able to make the system execute additional commands.

I investigated the `/ping` endpoint to understand how it handled user input.

I used curl to interact with the API:

```bash
curl "http://10.48.134.206:8081/ping?ip=127.0.0.1"
```

The request sent an IP address to the endpoint.

While testing the endpoint in the TryHackMe environment, I discovered that the application did not properly validate the supplied input.

This meant that the input could potentially be used to execute additional operating system commands.

The vulnerability was particularly serious because the API was running directly on the target machine.

