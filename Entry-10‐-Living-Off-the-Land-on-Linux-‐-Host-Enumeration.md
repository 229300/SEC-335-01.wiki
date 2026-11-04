# Assignment: Living Off the Land on Linux - Host Enumeration
## Learning Objectives
#### After completing this assignment, you will be able to:

1. Identify native Linux binaries and utilities usable for host enumeration (the Linux equivalents of LOLBins)
2. Execute enumeration commands on a Linux host and redirect their output to files
3. Interpret command output and explain what each data field reveals to an attacker
4. Document additional LOLBin-style commands in a structured research format
5. Compress collected data using multiple Linux-native compression tools
6. Record a repeatable enumeration workflow in a shell script
## Background
## Enumeration
#### Enumeration is the phase where an attacker maps out a compromised host. Before doing anything else, you need to know what is on the target: running processes, open sockets, user accounts, group memberships, firewall rules, and system configuration. This information tells you what is worth stealing and how to move laterally or escalate privileges - if that is the goal.
## Living Off the Land on Linux
#### Attackers use Living Off the Land binaries on Linux because the tools they need already exist on every Linux system. id, ps, ss, ip, uname, and the contents of /etc and /proc are part of normal system administration activity. Running them does not trigger antivirus or EDR the way uploading a custom enumeration script would. The attacker's shell itself, usually bash (or sh), is the primary LOLBin: it can read files, redirect output, and chain commands without ever writing a new executable to disk.

#### On Windows, LOLBins are documented in the LOLBAS project. On Linux (https://gtfobins.org/), the same concept applies to coreutils, procps, util-linux, and other preinstalled packages, plus interpretation abuse of standard interpreters.

### MITRE ATT&CK Reference:

* [T1033 - System Owner/User Discovery](https://attack.mitre.org/techniques/T1033/)
* [T1082 - System Information Discovery](https://attack.mitre.org/techniques/T1082/)
* [T1087 - Account Discovery](https://attack.mitre.org/techniques/T1087/)
* [T1049 - System Network Connections Discovery](https://attack.mitre.org/techniques/T1049/)
* [T1016 - System Network Configuration Discovery](https://attack.mitre.org/techniques/T1016/)
* [T1059.004 - Command and Scripting Interpreter: Unix Shell](https://attack.mitre.org/techniques/T1059/004/)

***

### Task 1: Enumeration
#### Objective: Use Linux LOLBins to enumerate host information. Save the output of each command to a separate file.

#### Find the native Linux command to run each item below; some are likely tools you have already used in earlier labs. Run each command as your standard lab user. Redirect output to files in `/tmp/enumeration/` (create this folder if it doesn't exist). Save all the commands to a shell script (bash).


| # | Commands | Description |
|---|---|---|
| 1 | id | Current user, groups, and privileges |
| 2 | ps aux | Running processes |
| 3 | sudo ss -tupna | Open network sockets and connections |
| 4 | systemctl list-units --type=service --state=running | Running services |
| 5 | cat /etc/passwd | All local user accounts |
| 6 | cat /etc/group | All local groups |
| 7 | members sudo | Users in the Administrators group |
| 8 | ip a | Network configuration (IP, gateway, DNS) |
| 9 | sudo firewall-cmd --list-all | Firewall policies |
| 10 | ip neigh show | ARP table |
| 11 | sudo smbstatus | SMB sessions |
| 12 | uname -a | System information |

***

1. The exact command you ran
* `id`
2. A screenshot of YOUR output (not copied from this document or the internet). It can be partial output.
<img width="744" height="126" alt="image" src="https://github.com/user-attachments/assets/74e00f4e-f1c4-4fa9-a210-9d75d04953ea" />

3. A paragraph explaining what the output reveals to an attacker, referencing specific fields from your actual output (hostname, IP addresses, usernames, group memberships, listening ports, etc.)
* The `id` output reveal the username daniel and the hostname kali, telling an attacker the account to target and that the machine is a Kali Linux penetration-testing host. The uid=1001(daniel) and groups=1001(daniel),27(sudo),100(users) fields show this is a non-default account with sudo rights, so compromising it would lead directly to root access via its password or a misconfigured sudo rule.
4. The MITRE ATT&CK technique ID
* 