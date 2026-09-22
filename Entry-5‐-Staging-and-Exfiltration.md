## Lab Environment Setup
#### Use your Windows 10 VM on Proxmox. You need standard user access as champuser and access to your Kali/C2 server.

## Prerequisites
### Complete these steps before starting Task 1:

1. Download the command-line version of 7-Zip to your Windows VM
* Navigate to: **7-zip.org**
* Download the most recent x64 version
* Looks like:<img width="750" height="450" alt="image" src="https://github.com/user-attachments/assets/03e44003-7e65-4cba-836e-9bc79a68059b" />

2. Use the native Windows version of the tar command 
3. Read the documentation for PowerShell's Compress-Archive cmdlet
4. Read how to use makecab to create compressed files
5. Read how to decompress each of the compressed file types you create


***
***

## Task 1: Enumeration
#### Objective: Use LOLBins to enumerate host information. Save the output of each command to a separate file
#### Find the native Windows command to run the commands below, some are likely from the LOLBins assignment. Run each command as the champuser account. Redirect output to files in C:\temp\ (create this folder if it doesn’t exist.). Save all the commands to a script (.bat or Powershell, your choice).

1. Have a temporary directory:
````
mkdir C:\temp
````
2. 
