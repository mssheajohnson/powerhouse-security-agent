# Mac

Run these in Terminal. They only read. Menu words can change a little between versions, so if a path isn't there, search for the word in System Settings.

| Check | Command | By eye |
|---|---|---|
| 1. Version | `sw_vers` | Apple menu > About This Mac |
| 1. Updates | Use by eye | System Settings > General > Software Update |
| 2. Virus protection | `spctl --status` and `csrutil status` show the built-in protections | System Settings > Privacy & Security. Ask about any other antivirus |
| 3. Firewall | `/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate` | System Settings > Network > Firewall |
| 4. Encryption | `fdesetup status` | System Settings > Privacy & Security > FileVault |
| 5. Backup | `tmutil latestbackup` | System Settings > General > Time Machine, and ask about any cloud backup |
| 6. Free space | `df -h /System/Volumes/Data` | System Settings > General > Storage |
| 7. Screen lock | Use by eye | System Settings > Lock Screen |
| 8. Account | `id -Gn` includes "admin" for an administrator | System Settings > Users & Groups |

## Reading the results

- **`tmutil` with an error** usually means the backup drive isn't plugged in, or the app has no permission to look. That's "couldn't check", not "no backup". Look by eye.
- **Firewall off** is common on a Mac at home. It matters more on public wifi. Say so.
- **FileVault:** newer Macs already encrypt the drive. FileVault adds the need for the owner's password to unlock it. When they turn it on, they choose how to get back in: their iCloud account, or a recovery key kept somewhere other than the Mac.
- **iCloud Drive** is a sync, so a file deleted in one place can disappear in the other. Good to have, and better beside a second copy.
