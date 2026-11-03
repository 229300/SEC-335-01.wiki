# Linux Privilege Escalation Lab: Vulnerability, Discovery & Exploitation Guide
#### Objective: A guided lab for SEC-335. You start as an ordinary Linux user and work through seven real misconfigurations, learning the operating-system concepts behind each one. Every command in this guide is explained.

***

## Phase 0 - Foothold & Enumeration
#### linpeas.sh, manual enumeration commands, lab artifacts vs stock OS
<img width="838" height="210" alt="image" src="https://github.com/user-attachments/assets/67e22c5c-2420-4eda-8f7c-dbf59190e9a1" />

* #### A threat actor starts with what every attacker has after `credential theft` or phishing: `an unprivileged shell`. The first move is `enumeration` - mapping what is `misconfigured, unusual, or writable`. That is your Phase 0: find the seven deployed vectors before exploiting any of them.

***

### Connect and Confirm
<img width="831" height="180" alt="image" src="https://github.com/user-attachments/assets/eacb433e-cfa0-4df7-af4c-a25d11b47b59" />

Steps:
1. On Kali VM in a Fresh Terminal:
* Commands:
```
ssh -p 10001 bthomas@192.168.3.205
```

```
id; sudo -l
```


