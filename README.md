# Windows IT Support & Systems Administration Labs

## Project Overview

This project demonstrates hands-on IT support and Windows systems administration through a collection of practical troubleshooting exercises performed on a Windows 11 Home environment.

The labs focus on common IT support responsibilities, including local user and group administration, disk cleanup and storage remediation, DNS and internet connectivity troubleshooting, Windows startup and event log analysis, and remote technical support.

The exercises simulate real-world help desk scenarios where technicians must identify reported issues, investigate system configurations, apply troubleshooting procedures, verify results, and document their findings.

The project uses built-in Windows administration and troubleshooting utilities, including PowerShell, Command Prompt, Task Manager, Event Viewer, Windows Settings, and Microsoft Quick Assist.

## Lab Objectives & Tools

- **Objectives:** Manage local Windows accounts and groups, troubleshoot low disk space, diagnose DNS and connectivity problems, investigate startup applications and Windows events, and perform remote support sessions.
- **Tools & Environment:** Windows 11 Home, Windows PowerShell, Command Prompt, Task Manager, Event Viewer, Windows Settings, Microsoft Quick Assist, File Explorer, and 7-Zip.
- **Virtual Environment:** Windows 11 Home running on a personal Windows system and Windows 11 virtual lab environment where applicable.

| Machine / Tool | Purpose |
|---|---|
| Windows 11 Home | Operating system and lab environment |
| Windows PowerShell | Local account and group administration |
| Command Prompt | Network and DNS troubleshooting |
| Task Manager | Startup application analysis |
| Event Viewer | Windows event log investigation |
| Windows Settings | Storage and network configuration |
| Microsoft Quick Assist | Remote technical support |
| 7-Zip | Software installation troubleshooting |

---

## Part 1 – Windows Local User & Group Administration

### 1. Identify Windows Edition

The Windows edition was identified using PowerShell to verify the operating system and determine the available account administration capabilities.

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsEditionId
```

The system reported Windows 11 Home.

This was important because the Local Users and Groups MMC snap-in (`lusrmgr.msc`) is not available in the Home edition. PowerShell was therefore used to perform local user and group administration.

**Windows Edition Verification**

<img width="931" height="187" alt="image" src="https://github.com/user-attachments/assets/67117500-6c62-4734-b3fd-fad99d9c48c0" />

---

### 2. Create a Password Variable

A secure string was created to store the password used for the simulated local accounts.

```powershell
$Password = Read-Host "Enter a lab password" -AsSecureString
```

Using `Read-Host -AsSecureString` allows the password to be entered without displaying its characters in the PowerShell window.

**Secure Password Input**

<img width="929" height="39" alt="image" src="https://github.com/user-attachments/assets/44a6d03f-01e6-4621-bb29-68bf39509730" />

---

### 3. Create Local User Accounts

Three simulated employee accounts were created to represent different departments within an organization.

```powershell
New-LocalUser -Name "jsmith" -FullName "John Smith" -Description "IT Support Technician" -Password $Password

New-LocalUser -Name "sjohnson" -FullName "Sarah Johnson" -Description "HR Department Employee" -Password $Password

New-LocalUser -Name "mbrown" -FullName "Michael Brown" -Description "Finance Department Employee" -Password $Password
```

The accounts represented the following employees:

| Username | Full Name | Department |
|---|---|---|
| jsmith | John Smith | IT Support |
| sjohnson | Sarah Johnson | Human Resources |
| mbrown | Michael Brown | Finance |

These accounts were used to demonstrate basic employee account provisioning.

**Local User Account Creation**

<img width="931" height="379" alt="image" src="https://github.com/user-attachments/assets/99f84fc1-0778-46d6-b37e-4b55fb50d36e" />

---

### 4. Verify Local User Accounts

The local user database was inspected to confirm that the accounts were successfully created.

```powershell
Get-LocalUser
```

The command displayed the local accounts, their enabled status, and account descriptions.

The `whoami` command was also used to identify the currently authenticated user.

```powershell
whoami
```

**Local User Verification**

<img width="931" height="240" alt="image" src="https://github.com/user-attachments/assets/5dff87c2-efd6-4d75-878d-d9bd8dc30da0" />


**Current User Verification**

<img width="910" height="148" alt="image" src="https://github.com/user-attachments/assets/9aca9b09-a457-488c-a17d-5c210f700038" />

---

### 5. Create Departmental Local Groups

Three local security groups were created to represent the organization's departments.

```powershell
New-LocalGroup -Name "IT_Support" -Description "IT Support Department"

New-LocalGroup -Name "HR_Department" -Description "Human Resources Department"

New-LocalGroup -Name "Finance_Department" -Description "Finance Department"
```

The groups provided a way to organize employees based on their departmental responsibilities.

The available local groups were then reviewed.

```powershell
Get-LocalGroup
```

**Departmental Group Creation**

<img width="929" height="346" alt="image" src="https://github.com/user-attachments/assets/863e641f-d7aa-4a4e-adfa-93a019b75c03" />

**Local Group Verification**

<img width="929" height="336" alt="image" src="https://github.com/user-attachments/assets/306b92a5-675c-45cd-895b-a87e50974d0f" />

---

### 6. Assign Users to Departmental Groups

Each employee account was assigned to its corresponding departmental group.

```powershell
Add-LocalGroupMember -Group "IT_Support" -Member "jsmith"

Add-LocalGroupMember -Group "HR_Department" -Member "sjohnson"

Add-LocalGroupMember -Group "Finance_Department" -Member "mbrown"
```

The group memberships were verified using `Get-LocalGroupMember`.

```powershell
Get-LocalGroupMember -Group "IT_Support"

Get-LocalGroupMember -Group "HR_Department"

Get-LocalGroupMember -Group "Finance_Department"
```

**Departmental Group Membership**

<img width="822" height="392" alt="image" src="https://github.com/user-attachments/assets/b788b238-9f5c-43ac-99e4-123ee0b8cc2d" />

---

### 7. Inspect Existing Group Memberships

The built-in Windows Administrators and Users groups were inspected to understand existing local account permissions and memberships.

```powershell
Get-LocalGroupMember -Group "Administrators"

Get-LocalGroupMember -Group "Users"
```

This demonstrated how PowerShell can be used to review which accounts belong to different security groups.

**Existing Windows Group Memberships**

<img width="853" height="312" alt="image" src="https://github.com/user-attachments/assets/f3e79510-b0b8-44fc-ba7e-6d0d9e659901" />

---

### 8. Enable and Disable User Accounts

The account status of the simulated HR employee was modified to demonstrate basic account lifecycle administration.

The account was first disabled.

```powershell
Disable-LocalUser -Name "sjohnson"
```

The account status was verified.

```powershell
Get-LocalUser -Name "sjohnson"
```

The account was then enabled again.

```powershell
Enable-LocalUser -Name "sjohnson"
```

This demonstrated how an administrator can temporarily disable an account and restore access when required.

**User Account Status Management**

<img width="881" height="259" alt="image" src="https://github.com/user-attachments/assets/5f68a5ac-5154-4045-bb6f-07b69cf4ca5e" />

---

### 9. Update a Local User Password

A new secure password was created for the IT Support test account.

```powershell
$NewPassword = Read-Host "Enter John's new lab password" -AsSecureString
```

The password was then updated using `Set-LocalUser`.

```powershell
Set-LocalUser -Name "jsmith" -Password $NewPassword
```

The account was inspected afterward to verify that it remained enabled.

**Local Password Management**

<img width="920" height="161" alt="image" src="https://github.com/user-attachments/assets/0b463c2c-f72b-4df8-9abe-e8ab4ea849fa" />

---

### 10. Verify Local Account Login

The Windows sign-in screen was used to verify the simulated John Smith account.

The account appeared as an available Windows login option.

**Windows User Login Verification**

<img width="927" height="675" alt="image" src="https://github.com/user-attachments/assets/21319317-a614-4854-bc4c-b5563ce6b0af" />
<img width="925" height="254" alt="image" src="https://github.com/user-attachments/assets/f58f14a2-29be-4dc8-99d5-c33ebbe817dd" />

---

## Part 2 – Disk Cleanup & Low Storage Remediation

### 1. Inspect Available Disk Space

File Explorer was opened to inspect the available storage on the system drive.

The C: drive initially displayed approximately 4.09 GB of free space out of 63.0 GB.

This indicated a low-storage condition that could affect application installations, temporary file creation, and general system performance.

**Initial Disk Space Assessment**

<img width="853" height="589" alt="image" src="https://github.com/user-attachments/assets/4c920671-9275-4e9a-a886-390c06bf402a" />

---

### 2. Analyze Windows Storage Usage

Windows Storage settings were opened to inspect how disk space was being used.

The storage categories included:

- Temporary files.
- Installed applications.
- Other users.
- Documents.
- Storage management options.

Storage Sense was also reviewed as a built-in Windows feature for managing temporary files and unnecessary storage usage.

**Windows Storage Analysis**

<img width="802" height="505" alt="image" src="https://github.com/user-attachments/assets/34310e49-9c84-49c1-ae7e-7519d0b6b7dc" />


---

### 3. Open the Disk Cleanup Utility

The Windows Disk Cleanup utility was opened to identify files that could be safely removed.

```cmd
cleanmgr
```

The utility displayed available cleanup categories and their estimated storage usage.

The selected categories included:

- Recycle Bin.
- Temporary files.
- Thumbnails.

The utility estimated approximately 23 MB of available cleanup space from the selected items.

**Disk Cleanup Utility**

<img width="569" height="691" alt="image" src="https://github.com/user-attachments/assets/455774da-679e-455a-afa5-27630200e370" />

---

### 4. Confirm File Removal

After reviewing the selected cleanup categories, the deletion process was confirmed.

Windows displayed a confirmation prompt before permanently removing the selected files.

**Disk Cleanup Confirmation**

<img width="745" height="161" alt="image" src="https://github.com/user-attachments/assets/db75ca1b-04dc-4585-a775-3058630aa254" />

---

### 5. Verify Available Storage

File Explorer was reopened to inspect the available storage after the cleanup procedure.

The C: drive displayed approximately 34.5 GB of free space out of 63.0 GB in the final screenshot.

The before-and-after screenshots documented the change in available storage.

**Storage Verification After Cleanup**

<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/35002cb1-887e-460f-bbcb-4d05506acce6" />

---

## Part 3 – DNS & Internet Connectivity Troubleshooting

### 1. Verify Basic Internet Connectivity

A web browser was opened to confirm that websites could be accessed.

Google was successfully loaded during the initial connectivity check.

This established that the browser and internet connection were functioning at that point in the exercise.

**Initial Internet Connectivity**

<img width="975" height="614" alt="image" src="https://github.com/user-attachments/assets/c637ca9f-7763-4427-a60e-affa29a04fe0" />


---

### 2. Test External Network Connectivity

Command Prompt was opened to test connectivity to Google's public DNS IP address.

```cmd
ping 8.8.8.8
```

The system received replies from the destination.

The results showed:

- Packets sent: 4.
- Packets received: 4.
- Packet loss: 0%.
- Average response time: approximately 7 ms.

This confirmed successful IP-level connectivity to the external destination.

**Initial Ping Test**

<img width="975" height="549" alt="image" src="https://github.com/user-attachments/assets/93ace736-63fc-48a7-b53f-1e662c03459d" />


---

### 3. Inspect DNS Resolution

The `nslookup` utility was used to inspect DNS resolution for Microsoft and Google.

```cmd
nslookup microsoft.com

nslookup google.com
```

The initial DNS server was configured with the address `192.168.1.1`.

The lookup results returned IP addresses for both domains.

**Initial DNS Resolution**

<img width="975" height="549" alt="image" src="https://github.com/user-attachments/assets/92ee62fd-f184-43ce-b069-a5874a77f9ce" />


---

### 4. Inspect Network DNS Configuration

Windows Ethernet settings were opened to review the assigned network configuration.

The DNS server assignment was configured manually.

The displayed DNS server addresses were:

| DNS Server | Configured Address |
|---|---|
| Primary DNS | 10.10.10.10 |
| Alternate DNS | 10.10.10.11 |

The configuration was reviewed as part of the connectivity troubleshooting process.

**Network DNS Configuration**

<img width="975" height="771" alt="image" src="https://github.com/user-attachments/assets/0f956f6f-ba8a-4033-a440-2809b7ddb433" />


---

### 5. Identify DNS Resolution Failure

After the DNS configuration was changed to the manually assigned addresses, websites became inaccessible.

The browser displayed a DNS-related error:

`DNS_PROBE_FINISHED_BAD_CONFIG`

Both Google and Microsoft websites displayed a message indicating that their server IP addresses could not be found.

The issue demonstrated how incorrect or unavailable DNS server configurations can prevent domain names from resolving even when basic IP connectivity is available.

**DNS Resolution Failure**



**Microsoft Website Connectivity Failure**

<img width="975" height="609" alt="image" src="https://github.com/user-attachments/assets/12300743-e6b3-4abf-87c5-15e68a22ef42" />
<img width="975" height="598" alt="image" src="https://github.com/user-attachments/assets/da5b03fd-0622-476c-94a0-841fadb41960" />

---

### 6. Test DNS Server Connectivity

Command Prompt was used to repeat the connectivity and DNS resolution tests.

```cmd
ping 8.8.8.8

nslookup microsoft.com

nslookup google.com
```

The ping test continued to receive successful replies from `8.8.8.8`.

However, the DNS lookup requests timed out when using the manually configured DNS server.

This helped distinguish between basic external IP connectivity and DNS resolution problems.

**Connectivity and DNS Failure Verification**

<img width="975" height="446" alt="image" src="https://github.com/user-attachments/assets/20f043a0-4662-463c-b36e-5a8523efa986" />
<img width="973" height="544" alt="image" src="https://github.com/user-attachments/assets/253eaeff-024c-4192-85e3-e2dce3aa62ed" />


---

### 7. Configure Alternative DNS Servers

Windows Ethernet settings were reopened and the DNS server assignment was updated to use Google's public DNS servers.

The following addresses were configured:

| DNS Server | IP Address |
|---|---|
| Preferred DNS | 8.8.8.8 |
| Alternate DNS | 8.8.4.4 |

These addresses were entered through the Windows network configuration interface.

**Updated DNS Configuration**

<!-- Screenshot: Ethernet settings showing 8.8.8.8 and 8.8.4.4 -->

---

### 8. Verify DNS Resolution

The `nslookup` commands were executed again after updating the DNS configuration.

```cmd
nslookup microsoft.com

nslookup google.com
```

The lookup requests successfully returned domain names and associated IP addresses.

This confirmed that DNS resolution was functioning again.

**Successful DNS Resolution**

<img width="975" height="233" alt="image" src="https://github.com/user-attachments/assets/8d9d7901-859c-4e44-8c96-d42ad4713afe" />

---

### 9. Verify Internet Access

A web browser was opened to confirm that the Microsoft website could be accessed after the DNS configuration change.

The successful page load provided an additional verification of the restored browsing functionality.

**Internet Connectivity Verification**

<img width="975" height="547" alt="image" src="https://github.com/user-attachments/assets/1376d3cf-bc8d-4da2-a487-6cf9a71fbda8" />

<img width="975" height="614" alt="image" src="https://github.com/user-attachments/assets/e1d430db-b625-4047-99dc-03ea157d0bfb" />

---

## Part 4 – Event Viewer & Startup Issue Analysis

### 1. Open Task Manager

Task Manager was opened to review the applications configured to run during Windows startup.

The Startup apps section provided information about application names, publishers, startup status, and startup impact.

**Task Manager – Startup Apps**

<img width="975" height="658" alt="image" src="https://github.com/user-attachments/assets/acdee6d1-78b6-4c50-8261-0aa8a51574ed" />


---

### 2. Identify High-Impact Startup Applications

The startup application list was reviewed to identify applications with a high startup impact.

Several applications were marked as having high impact, including BlueStacks Services.

Startup applications were reviewed to understand how background processes can affect boot time and system resource usage.

**High-Impact Startup Applications**

<img width="975" height="512" alt="image" src="https://github.com/user-attachments/assets/4753b713-d203-4da4-9407-c32957edc6d4" />


---

### 3. Review Startup Application Status

The Startup apps list was inspected again to review which applications were enabled and disabled.

The startup status was reviewed alongside the impact column.

This demonstrated how Task Manager can be used to identify applications that automatically launch when Windows starts.


---

### 4. Open Windows Event Viewer

Event Viewer was opened to inspect Windows application logs and identify recorded system events.

The following navigation path was used:

**Event Viewer → Windows Logs → Application**

The Application log displayed recorded information, warnings, and errors generated by Windows and installed applications.

---

### 5. Inspect Application Warning and Error Events

An application warning event was selected for further investigation.

The event details displayed information including:

- Event source.
- Event ID.
- Event level.
- Logged date and time.
- General event description.

The selected event was associated with `VBScript` and an application-related warning.

**Application Event Details**

<img width="975" height="223" alt="image" src="https://github.com/user-attachments/assets/30cda587-0ecb-4421-b634-3379bb36387c" />


---

### 6. Review Event Information

The General and Details sections of the selected event were inspected to understand the recorded application activity.

Event Viewer provides administrators and support technicians with information that can help investigate application failures, startup issues, and unexpected system behavior.

The exercise demonstrated how to locate and inspect Windows application events rather than relying only on visible error messages.

**Event Log Investigation**

<img width="975" height="381" alt="image" src="https://github.com/user-attachments/assets/91c3ee76-c667-4210-b8ce-5523ca3d5bae" />


---

## Part 5 – Remote Support Session Workflow

### 1. Create a Support Ticket

A simulated IT support ticket was created to document a software installation issue reported by a remote employee.

The ticket included the following information:

| Field | Details |
|---|---|
| Ticket Number | 12-08-2026 |
| Status | Open |
| Priority | High |
| User | John Smith |
| Issue | Cannot install Adobe Reader |
| Reported Error | Access denied |
| Date Opened | 12/8/2026 |

**Reported Issue:**

The remote user reported that the Adobe Reader installation was failing and displaying an "Access denied" error message.

The issue was documented before beginning the remote support session.

**Remote Support Ticket**

<img width="975" height="425" alt="image" src="https://github.com/user-attachments/assets/f175ba63-15f6-4f26-a3cf-74bef87355f4" />


---

### 2. Generate a Microsoft Quick Assist Security Code

Microsoft Quick Assist was opened to establish a remote support connection.

The support technician generated a security code through the application.

Quick Assist provides a temporary security code that the remote user must enter to authorize the support connection.

**Quick Assist Security Code**

<img width="894" height="1350" alt="image" src="https://github.com/user-attachments/assets/107d39fd-76f9-4ebe-add6-1d741bf523c5" />

---

### 3. Establish the Remote Support Session

The remote user entered the provided security code to establish the connection.

After authorization, the technician was able to view the remote computer through the screen-sharing session.

The connection provided a way to inspect the reported problem and guide the user through troubleshooting steps.

**Remote Connection Established**

<img width="975" height="483" alt="image" src="https://github.com/user-attachments/assets/dd94efee-c2ab-4dd9-92c7-478824838b37" />

---

### 4. Document the Initial Investigation

The support ticket was updated with an initial investigation note.

The technician documented the connection and the reported installation issue.

Example documentation:

```text
9:35 AM - Analyst: Connected to user's machine.
Introduced myself and confirmed the issue.

User states installer is failing with an
error message and they have tried twice.
```

Maintaining investigation notes helps document what has been checked and provides a record of the support session.

**Initial Investigation Documentation**

<img width="975" height="414" alt="image" src="https://github.com/user-attachments/assets/61f2aef7-8255-4944-bab2-9fdb97c340ef" />

---

### 5. Investigate the Software Installation Issue

During the remote support session, the Downloads folder was inspected to locate the downloaded installation files.

An installation error was displayed during the troubleshooting demonstration.

The technician reviewed the available software files and investigated the download process.

**Software Installation Error**

<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/06f54808-bf51-4de7-baed-8e82e43a07e7" />

---

### 6. Download Software for Troubleshooting

The 7-Zip website was accessed during the remote session to locate the Windows installer.

The appropriate Windows download option was selected.

This demonstrated how a support technician can guide a remote user through locating and downloading software from its official website.

**7-Zip Software Download**

<img width="975" height="507" alt="image" src="https://github.com/user-attachments/assets/ba05e8e4-b161-4b2f-be2b-b891f48f2061" />

---

### 7. Verify Software Download

The downloaded 7-Zip application was opened to inspect the available files and verify that the application could be launched.

The graphical interface displayed the available file browsing and archive management options.

**7-Zip Application Verification**

<img width="975" height="664" alt="image" src="https://github.com/user-attachments/assets/a48d231d-2398-440f-8a93-fcb70ec36ef6" />

---

### 8. End the Remote Support Session

After completing the troubleshooting demonstration, the Quick Assist session was ended.

The screen-sharing interface displayed a confirmation that the session had ended.

This completed the simulated remote support workflow.

**Remote Support Session Completed**

<img width="975" height="505" alt="image" src="https://github.com/user-attachments/assets/8b281b1d-66a8-416d-af26-28306a39f05a" />

---

## Results & Conclusion

The Windows IT Support and Systems Administration labs successfully demonstrated several common responsibilities performed by help desk technicians and entry-level systems administrators.

The exercises covered local user and group management, storage troubleshooting, DNS configuration, startup application analysis, Windows event log investigation, and remote support using Microsoft Quick Assist.

The project also demonstrated the importance of documenting reported issues, inspecting system configurations, identifying potential causes, applying troubleshooting procedures, and verifying results.

### Key Takeaways

- Identified Windows 11 edition and administration capabilities.
- Created and managed local Windows user accounts using PowerShell.
- Created departmental security groups and assigned user memberships.
- Enabled and disabled accounts and updated local passwords.
- Identified low disk space conditions using File Explorer and Windows Storage settings.
- Used Windows Disk Cleanup to remove selected temporary files.
- Tested external connectivity using `ping`.
- Investigated DNS resolution using `nslookup`.
- Identified DNS configuration problems and updated DNS server addresses.
- Reviewed startup applications and startup impact using Task Manager.
- Investigated Windows application warnings and errors using Event Viewer.
- Established a remote support connection using Microsoft Quick Assist.
- Investigated a simulated software installation issue.
- Practiced documenting support tickets and investigation notes.

### Skills Demonstrated

| Technical Area | Skills |
|---|---|
| Windows Administration | Local accounts, groups, passwords, account management |
| PowerShell | User administration, group management, system information |
| IT Troubleshooting | Problem identification, investigation, verification |
| Storage Management | Disk Cleanup, temporary files, Storage settings |
| Networking | DNS configuration, connectivity testing, `ping`, `nslookup` |
| Windows Diagnostics | Task Manager, startup analysis, Event Viewer |
| Remote Support | Microsoft Quick Assist, screen sharing, remote troubleshooting |
| Software Support | Software downloads, installation troubleshooting |
| Technical Documentation | Support tickets, investigation notes, troubleshooting records |

### Final Conclusion

These exercises provided practical experience with Windows-based IT support and systems administration tasks.

By working through realistic troubleshooting scenarios, I gained experience using built-in Windows utilities to investigate technical problems, manage user accounts, diagnose network issues, analyze system events, and assist remote users.

The labs reinforced the importance of systematic troubleshooting, clear communication, accurate documentation, and verifying that reported issues have been properly investigated.

**Environment:** Windows 11 Home

**Project Type:** IT Support & Systems Administration

**Documentation:** Hands-on troubleshooting labs and screenshots
