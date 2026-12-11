# Keep your Secure Boot certificate and recovery guide on USB

Before changing firmware keys, copy the complete `SecureBoot-Recovery` folder to a separate existing FAT32 USB and retain a PC copy. Verify the copied certificate against SHA256SUMS.txt. No formatting or overwriting of an existing boot USB is required. This also applies to internal ESP installations.

The folder contains the public certificate, its identity, these instructions and checksums. Do not place private keys, PFX/P12 files or signing passwords on the USB. Re-enrollment of an already signed EFI requires the matching public certificate, not the private signing key.

If supported, separately export this PC's PK, KEK, db and dbx before changes, retaining its board/BIOS details and screenshots. A current database containing your added certificate is not a factory-default backup. Never restore another PC's key databases.

Remove only the certificate you added to **db**, after matching its fingerprint to CERTIFICATE-IDENTITY.json. Preserve existing PK, KEK, Microsoft/OEM certificates and dbx. A filename or subject alone is insufficient identification. Distinguish SHA1 thumbprints from SHA256 fingerprints. This documentation update did not inspect your live firmware database.

Some firmware does not support removing individual certificates. If it cannot identify the exact entry, stop rather than deleting the complete db. Use the manufacturer's model-specific factory-key restoration procedure when appropriate; this can remove other custom keys too. Factory data can be older than current Windows Secure Boot updates. `Delete all keys`, `Clear Secure Boot Keys` or `Reset to Setup Mode` alone is not a completed restoration. Some official procedures clear keys before reinstalling defaults: complete the documented procedure rather than leaving the databases empty. Never replace PK with the application certificate.

Before key changes, retain a working Windows Boot Manager route. If BitLocker/device encryption is enabled, privately secure its recovery method and follow Microsoft/OEM guidance about suspending protection. The public signing certificate is not a BitLocker recovery key. Do not publish recovery secrets. After restoring keys, boot Windows Boot Manager directly and check UEFI/Secure Boot in msinfo32. Removing the certificate does not reset the GPU state of the current session and does not guarantee anti-cheat compatibility.

To re-enroll, use the certificate matching the desired EFI and append it to **db**, retaining existing keys. Do not overwrite db or enroll it as PK/KEK. The supplied file is DER .cer; renaming it to .esl does not convert it. Windows certificate-store import is not firmware enrollment. AUTO maintains separate ON/OFF preparation and diagnostic baselines; re-prepare or re-diagnose if policy checks require it. OFF does not require this certificate, but the installer does not change BIOS settings.

Deleting a certificate file from USB does not remove firmware trust. Uninstalling files, removing boot entries and removing the firmware certificate are separate actions. The USB copy is not a universal boot-recovery disk.

References: [Microsoft key management](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/windows-secure-boot-key-creation-and-management-guidance?view=windows-11), [ASUS model-dependent recovery guidance](https://www.asus.com/us/support/faq/1050047/), [BitLocker recovery](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/preboot-recovery-screen).
