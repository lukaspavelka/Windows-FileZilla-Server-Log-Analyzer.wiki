
# Welcome to the Windows FileZilla Server Log Analyzer Wiki
This tool was developed by Lukas Pavelka to provide system administrators with a clear overview of their FileZilla Server's health, security, and data usage.  
***  
  
  
📖 **Table of Contents**  
`[Installation & Setup]  `
`[Configuration Guide]  `
`[Technical Logic (How it works)]  `
`[Security Definitions]  `
`[Troubleshooting]`  
  
  
🚀 **Installation & Setup Prerequisites**   
PowerShell 5.1 or higher (standard on Windows Server 2016+).  
Administrator Privileges: Required to read the protected log folders in C:\Program Files.  
  
**First Run**  
Download the FileZillaLogAnalyzer.ps1 script.  
Open it with Notepad++ or VS Code or any text editor to set your paths.  
  
**Unblock the script if necessary:**  
PowerShell: `Unblock-File .\FileZillaLogAnalyzer.ps1`  
  
**Run the script:**  
PowerShell: `.\FileZillaLogAnalyzer.ps1`  
***
  
  
🛠️ **Configuration Guide**  
The script is designed to be "Set and Forget." You only need to modify the variables at the top:  
$logFolder: The absolute path to your logs.  
$DaysLimit: Limits the scan (e.g., 7 for a weekly report) to keep performance high.  
$IPWhitelist: Add your own office IP or local backup server IPs here. This prevents your own activity from appearing in the "Brute Force" or "Bot Scan"   reports.  
  
🧠 **Technical Logic**  
Data Transfer Calculation  
Unlike simple parsers, this script uses Session State Tracking. It looks for the 213 (Size) response from the server and "remembers" it for that specific Session ID. When a 226 (Transfer Successful) signal is received, it confirms the volume. This ensures that only actual, successful transfers are added to the "Managed Volume" total.  
  
🛡️ **Security Definitions**  
Brute Force Attempts: Any IP that triggered a 530 Login incorrect response.  
Bot Scans & Connection Errors: These are connections that were dropped immediately (ECONNABORTED) or sent non-FTP traffic (like HTTP web probes).  
Error 550: Common when client software checks for a file's existence before nahrávaním (uploading) a new version.  
  
🔍 **Troubleshooting**  
Issue: Total Managed Volume is 0 MB  
Solution: Ensure your FileZilla logs are set to "Verbose" or at least log the commands and responses. If the logs don't contain 213 status codes, the script cannot determine the file size.  
  
Issue: Permission Denied  
Solution: Ensure you are running PowerShell as Administrator. FileZilla logs are often protected by Windows NTFS permissions.  
  
**Author:** Lukas Pavelka  
**Contact:** lukas.pavelka@gmail.com  
**License:** MIT  
