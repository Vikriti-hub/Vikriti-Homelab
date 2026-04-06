# Vikriti-Homelab
# 🖥️ vikritlab Home Lab — Microsoft 365 & Modern Device Management

A hands-on home lab environment for practising Microsoft 365 Administration, Intune Device Management, Entra ID, and Active Directory in a hybrid setup.

---

## 🏗️ Lab Environment

| Component | Details |
|---|---|
| Hypervisor | VMware Workstation (Windows 10 host) |
| Domain Controller | Windows Server 2019 — `vikritilab.xyz` |
| Trusted Domain | `vikritlab.xyz` (matches M365 custom domain) |
| Cloud Identity | Microsoft Entra ID — `vikritlab.xyz` |
| MDM Platform | Microsoft Intune (via M365 Business Premium) |
| Azure Subscription | Pay-As-You-Go |
| Hybrid Sync | Entra ID Connect (Password Hash Sync) |

---

## 📁 Repository Structure

```
vikritlab-homelab/
├── README.md
├── EntraID-Graph/
│   ├── Get-GroupMembers.ps1          # List members of any Entra ID group
│   ├── Get-UserLicenseDetails.ps1    # Check licence assignments per user
│   ├── Get-AllDevices.ps1            # List all Entra registered/joined devices
│   └── README.md
├── Autopilot/
│   ├── Upload-HardwareHash.ps1       # Register device hardware hash to Intune
│   ├── Reset-DeviceForAutopilot.ps1  # Sysprep VM back to OOBE
│   └── README.md
├── Intune/
│   ├── Get-EnrollmentStatus.ps1      # Check device enrollment state
│   ├── Get-ComplianceStatus.ps1      # Check compliance policy results
│   └── README.md
└── ActiveDirectory/
    ├── Get-ADSyncStatus.ps1          # Check Entra Connect sync status
    └── README.md
```

---

## 🔧 Technologies & Tools

**Microsoft Cloud**
- Microsoft Entra ID (Azure AD) — Hybrid identity, Conditional Access, Dynamic Groups
- Microsoft Intune — MDM enrollment, Autopilot, Compliance Policies, Configuration Profiles
- Microsoft 365 Business Premium — Licensing, Exchange Online, SharePoint
- Windows Autopilot — Zero-touch device provisioning (User-Driven mode)
- Microsoft Graph API — PowerShell automation via `Microsoft.Graph` module

**On-Premises**
- Active Directory Domain Services (ADDS)
- Group Policy Management
- Entra ID Connect (hybrid identity sync)
- Windows Server 2019
- DNS, DHCP

**PowerShell**
- PowerShell 7.4 (required for Microsoft.Graph on Server 2019)
- Windows PowerShell 5.1
- Microsoft.Graph module
- WindowsAutopilotIntune module

---

## 🔐 Security Groups

| Group Name | Type | Membership | Purpose |
|---|---|---|---|
| `AP-Devices-All` | Device | Dynamic — `[ZTDId]` | All Autopilot registered devices |
| `AP-Users-Allowed` | User | Assigned | Users permitted to enrol via Autopilot |
| `BYOD-Devices` | Device | Dynamic — `deviceOwnership eq Personal` | Personally owned enrolled devices |
| `BYOD-Users` | User | Assigned | Users permitted to enrol personal devices |

---

## 🚀 Key Scripts

### Upload hardware hash to Autopilot
```powershell
# Run as Administrator in PowerShell 7 on the target device
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
Install-Module -Name WindowsAutopilotIntune -Force -Scope AllUsers
Install-Module -Name Microsoft.Graph.Authentication -Force -Scope AllUsers
Install-Script -Name Get-WindowsAutoPilotInfo -Force -Scope AllUsers
Get-WindowsAutoPilotInfo -Online
```

### Connect to Microsoft Graph
```powershell
# Requires PowerShell 7 on Windows Server 2019
Import-Module Microsoft.Graph
Connect-MgGraph -Scopes "User.Read.All", "Directory.Read.All", "Device.Read.All", "GroupMember.Read.All"
```

### List all members of a security group (devices)
```powershell
$group = Get-MgGroup -Filter "DisplayName eq 'AP-Devices-All'"

$members = Get-MgGroupMember -GroupId $group.Id | ForEach-Object {
    Get-MgDevice -DeviceId $_.Id -ErrorAction SilentlyContinue
} | Select-Object DisplayName, OperatingSystem, TrustType, RegistrationDateTime, OperatingSystemVersion

# View on screen
$members | Format-Table -AutoSize

# Export to CSV
$members | Export-Csv -Path "C:\GroupMembers.csv" -NoTypeInformation
```

### Get user licence details
```powershell
Get-MgUserLicenseDetail -UserId "user@vikritlab.xyz" | Select-Object SkuPartNumber, SkuId
```

### Sysprep VM back to OOBE for Autopilot testing
```powershell
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /shutdown
```

---

## 📋 Autopilot Setup Checklist

- [x] M365 Business Premium subscription active
- [x] Custom domain `vikritlab.xyz` verified in M365
- [x] Entra ID Connect configured (Password Hash Sync)
- [x] MDM auto-enrollment enabled in Entra ID
- [x] Security groups created (AP-Devices-All, BYOD-Devices)
- [x] Hardware hash uploaded to Intune
- [x] Autopilot deployment profile created (User-Driven, Entra ID Join)
- [x] Enrollment Status Page (ESP) configured
- [ ] Full end-to-end Autopilot enrollment test
- [ ] Compliance policy assigned and tested
- [ ] Configuration profiles deployed post-enrollment

---

## ⚠️ Known Lab Quirks & Fixes

**Microsoft.Graph module fails on PowerShell 5.1 (Server 2019)**
- Cause: PS 5.1 has a 4096 function limit; Microsoft.Graph exceeds it
- Fix: Install and use PowerShell 7 (`pwsh.exe`)

**Shift+F10 not working in VMware OOBE**
- Cause: VMware captures keyboard shortcuts before they reach the VM
- Fix: Use Ctrl+G to grab keyboard focus first, or complete OOBE normally and run scripts from the desktop

**BYOD device not appearing in dynamic group**
- Cause: `deviceOwnership` attribute not stamped as `Personal` on Entra Registered devices
- Fix: Manually set ownership to Personal in Entra ID > Devices > Properties

**UPN mismatch between AD and M365**
- Cause: AD domain is `vikritilab.xyz`, M365 domain is `vikritlab.xyz`
- Fix: Added `vikritlab.xyz` as trusted UPN suffix in AD; Entra Connect maps to the correct suffix

---

## 📚 Certifications & Learning

| Certification | Status |
|---|---|
| Cisco CCNA | ✅ Completed |
| Microsoft AZ-900 (Azure Fundamentals) | ✅ Completed |
| Microsoft AZ-104 (Azure Administrator) | 🔄 In Progress |
| Microsoft MD-102 (Endpoint Administrator) | 🔄 In Progress |

---

## 📬 Connect

- LinkedIn: www.linkedin.com/in/binodkshrestha
- Location: Sydney, Australia

---

*This lab is built for hands-on learning and skill development in Microsoft 365 administration and modern endpoint management.*
