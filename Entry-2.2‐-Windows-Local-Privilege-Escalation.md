## Task 1: WinPEAS Enumeration
### Objective: Download, verify, and execute WinPEAS on the target system.

### Steps:

* Download the WinPEAS PowerShell script from the official GitHub repository
1. Exclude the directory so Windows Defender ignores it
<img width="1193" height="779" alt="image" src="https://github.com/user-attachments/assets/a0f074b1-3f36-4826-96f8-6b5ad5ff5bd4" />

Looks like: <img width="812" height="476" alt="image" src="https://github.com/user-attachments/assets/4b55d641-3e5a-4bd3-90a2-6ed0587dd357" />

* Open a non-elevated Powershell prompt which is your “champuser” account
* Change to the directory of the WinPeas Powershell script file.
````
cd C:\Users\champuser\winpeas
````

**Run the following command to download the WinPEAS PowerShell script directly from the official GitHub repository:**
````
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/carlospolop/PEASS-ng/master/winPEAS/winPEASps1/winPEAS.ps1" -OutFile "winPEAS.ps1"
````

* Verify the file hash before execution
````
Get-FileHash winPEAS.ps1
````

Looks like:
<img width="1187" height="311" alt="image" src="https://github.com/user-attachments/assets/2c8d0b2c-1180-4e0a-a7bf-f8674dcedaca" />


* Set the PowerShell execution policy so it bypasses the Current User. Do not enable global “Unrestricted” policies. Using “Bypass” is a technique used by threat actors to run scripts quickly.
````
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser -Force
````

* Perform the step above before running the script below.
* Run WinPEAS and capture the output
````
.\winPEAS.ps1 | Tee-Object -FilePath "winpeas_output_daniels.txt"
````

##### This version of the command runs the script live to take my screenshots, then pipe it to a file using Tee-Object, which allows me to see the results live while saving them.


**Funny text during test:**
<img width="1190" height="783" alt="image" src="https://github.com/user-attachments/assets/6ea793df-1188-4c3c-99b1-7b529c6251e5" />


Image of test start and color code: 
<img width="1418" height="1608" alt="image" src="https://github.com/user-attachments/assets/1489b968-4ba1-46dc-8b57-2526eebde0ad" />


Questions to Answer:
* What hash algorithm does WinPEAS use for verification? What is the file hash?
1. WinPEAS uses SHA256 for its verification
* What does the RED/YELLOW/GREEN color coding indicate?

The colors indicate: 
<img width="803" height="149" alt="image" src="https://github.com/user-attachments/assets/324b09c2-03c0-4e50-8d28-7aba801934b4" />

* How long did the full scan take? What factors affect scan duration?
1. It took about 8-10 minutes to get to this screen, then it wouldn't move for hours:
<img width="1410" height="908" alt="image" src="https://github.com/user-attachments/assets/cee3a437-aeca-4a49-82ce-e96df6b93eac" />

## Task 2: Setup Vulnerable VM
### Objective: Setup insecure settings on Windows 10 VM that allow local privilege escalation

