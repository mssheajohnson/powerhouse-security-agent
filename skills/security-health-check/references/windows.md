# Windows

Run these in PowerShell. They only read. Menu words can change a little between versions, so if a path isn't there, search for the word in Settings.

| Check | Command | By eye |
|---|---|---|
| 1. Version | `Get-ComputerInfo -Property OsName, OSDisplayVersion, OsBuildNumber` | Settings > System > About |
| 1. Recent updates | `Get-HotFix \| Sort-Object InstalledOn -Descending \| Select-Object -First 5` | Settings > Windows Update |
| 2. Which antivirus | `Get-CimInstance -Namespace root/SecurityCenter2 -ClassName AntiVirusProduct \| Select-Object displayName` | Windows Security > Virus & threat protection |
| 2. Built-in antivirus | `Get-MpComputerStatus \| Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureAge` | Same page |
| 3. Firewall | `Get-NetFirewallProfile -PolicyStore ActiveStore \| Select-Object Name, Enabled` | Windows Security > Firewall & network protection |
| 4. Encryption | Use by eye. The command usually needs administrator rights | Settings > Privacy & security > Device encryption. On Pro, search for "Manage BitLocker" |
| 5. Backup | Use by eye | Settings > Accounts > Windows backup, and ask about any backup drive or cloud backup |
| 6. Free space | `Get-Volume \| Where-Object DriveLetter \| Select-Object DriveLetter, Size, SizeRemaining` | Settings > System > Storage |
| 7. Screen lock | Use by eye | Settings > Accounts > Sign-in options |
| 8. Account | `Get-LocalGroupMember -SID S-1-5-32-544` lists the administrators, and `whoami` shows who is signed in | Settings > Accounts > Your info |

## Reading the results

- **Windows 10:** regular support ended on October 14, 2025. A PC enrolled in Extended Security Updates still gets security updates for a limited time. Check whether it's enrolled, and check Microsoft's "end of support" page for today's dates, before you call it unprotected.
- **Signature age** is in days. Up to about 3 is normal. A computer that's been off for a while catches up by itself.
- **No device encryption setting?** Some computers can't use it. System Information, opened as administrator, says why beside "Device Encryption Support".
- **The recovery key** is usually kept in the Microsoft account the owner signed in with. Have them check that they can find it at aka.ms/myrecoverykey, signed in to that account. If someone else set up the computer, it may be in that person's account. They don't read it to you.
- **OneDrive** is a sync, so a file deleted in one place can disappear in the other. Good to have, and better beside a second copy.
