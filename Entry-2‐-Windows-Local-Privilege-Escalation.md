# Learning Objectives
## After completing this assignment, you will be able to:

* Run WinPEAS to enumerate a Windows 10 system for misconfigurations
* Interpret WinPEAS output to identify privilege escalation vectors
* Analyze common Windows privilege escalation paths
* Understand remediation strategies for identified vulnerabilities
* Exploit local privilege escalation vulnerabilities

***

**WinPEAS (Windows Privilege Escalation Awesome Scripts) is an open-source auditing tool that automates the process of identifying privilege escalation paths on Windows systems. It checks for:**

* Kernel vulnerabilities
* Misconfigured services
* Unquoted service paths
* Insecure file/folder permissions
* Stored credentials
* AlwaysInstallElevated registry settings
* Scheduled tasks
* Insecure GUI applications
* And more

***

## Lab Environment Setup
### Using Windows 10 VM on Proxmox


### We'll be working extensively within the command prompt in this class.
<img width="625" height="303" alt="{8BDC7F75-143D-4A05-B36E-9738E396841A}" src="https://github.com/user-attachments/assets/eca79d63-93c9-4f69-a7f4-4bd17749cbab" />

## Run these commands as Administrator on your Windows 10 VM from the command prompt.




***

## Task 1: WinPEAS Enumeration
### Objective: Download, verify, and execute WinPEAS on the target system.

### Steps:

1. **Open an non-elevated Powershell prompt which is your “champuser” account**
* Run Powershell as an Administrator
2. **Download the WinPEAS PowerShell script from the official GitHub repository**
* The PowerShell version lives at winPEAS/winPEASps1/winPEAS.ps1. 
* Make a folder (directory), change into said folder, and pull the raw file:
````
mkdir $HOME\winpeas -Force; cd $HOME\winpeas
````

* Looks like:
<img width="676" height="244" alt="image" src="https://github.com/user-attachments/assets/ee026734-0c48-4862-88ce-224b8f4f7c53" />

* Command to Pull the Raw file:
````
curl.exe -L -o winPEAS.ps1 https://raw.githubusercontent.com/peass-ng/PEASS-ng/master/winPEAS/winPEASps1/winPEAS.ps1
````

* Looks like:

3. **Change to the directory of the WinPeas Powershell script file.**
4. **Verify the file hash before execution**
5. **Set the PowerShell execution policy so it bypasses the Current User. Do not enable global “Unrestricted” policies. Using “Bypass” is a technique used by threat actors to run scripts quickly.**
6. **Perform the step above before running the script below.**
7. **Run WinPEAS and capture the output**

