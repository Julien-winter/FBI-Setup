# FBI-Setup

**Original Creator:** coby69 (Coby) for APPLECHEATS.CC  
**Maintained by:** Julien-winter

This code is released under the GNU General Public License (GPL).
See http://www.gnu.org/licenses/gpl-3.0.txt for more information.

The purpose of this program is to help the user setup the FBI Client by doing all the things that you used to have do yourself, automatically.

## Changes & Bug Fixes

### v1.2.2

**Added**
- **Local network access ("Apps on your device") is granted automatically** (check 29): writes the Chromium policy `LocalNetworkAccessAllowedForUrls` for **`https://dash.cheatloverz.store` and `https://fbi.foundation`** into every installed Chromium browser - Google Chrome, Microsoft Edge, Brave, Opera / Opera GX, Vivaldi and Chromium. This is the permission the browser shows as "Apps on your device" (localized, e.g. German "Apps auf dem Gerät" / local network access). Detection uses the permission id, not the translated name, so it works in every browser language and for every profile; already-set policies are recognized and never re-added. The written values are recorded and removed by `Undo-FBI-Setup.ps1`
- **Dashboard certificate fix** (check 32): detects "Your connection is not private" / an untrusted TLS chain for both dashboards (missing root or antivirus/proxy SSL inspection) and, on approval, installs the locally presented certificate chain into the machine stores (intermediates -> CA, anchor -> ROOT) and enables `SSLErrorOverrideAllowedForOrigins` / `CertificateTransparencyEnforcementDisabledForUrls` for the installed browsers. Only an untrusted issuer is auto-repaired; date/hostname/usage errors are reported, never trusted away. Added certificates are removed again by the undo script
- **TPM software hardening** (check 15): when the TPM is enabled and BitLocker is off, the check offers `Disable-TpmAutoProvisioning` + `Clear-Tpm` (silent). BitLocker is never disabled automatically, and the TPM is not touched when the BitLocker state cannot be read. The BIOS disable stays the recommended fix and is still shown
- **Store / Xbox repair** (check 30): detects a missing or broken Microsoft Store / Xbox / Game Bar package and offers a silent repair - re-registers the packages, clears `SoftwareDistribution`, restarts the update services and resets the network stack (`netsh winsock reset`, `netsh int ip reset`, IPv4/IPv6 reset, DNS flush). Only the Store is required (a missing optional Xbox app on Windows 10 no longer triggers it), and failed re-registrations are reported instead of a false success
- **Crash history** (check 31): reads the last bugcheck events and writes the WinRE repair steps for `CRITICAL_PROCESS_DIED (0xEF)` (`sfc /scannow /offbootdir=C:\ /offwindir=C:\Windows`, `DISM /Image:C:\ /Cleanup-Image /RestoreHealth`, `chkdsk /f`) to the log - log only, no console output
- **Chrome download blocking disabled**: check 7 now writes `DownloadRestrictions=0` together with `SafeBrowsingProtectionLevel=0`, so Chrome no longer blocks the loader download

**Changed**
- **The activation watermark actually disappears**: `NotificationDisabled=1` plus `Manual=1` are written in the 64-bit registry view (also from the x86 build), `PaintDesktopVersion=0` is set, and Explorer is restarted automatically so the watermark is gone without waiting for a reboot. An already-hidden watermark is recognized and not re-applied
- **No more pause after the HWID line**: activation no longer enumerates all `SoftwareLicensingProduct` instances (the WQL-filtered query runs first, the full enumeration is only a fallback). Activation, Store and crash-history queries are prefetched in the background at startup
- **Browser message**: only the installed browsers that actually need the policy are named (Opera GX is shown as such) - the dashboard URLs are no longer printed in the dialogs
- **Check range 1-32**: `--skip` / `--only` and the help text cover 29 (Browser Permission), 30 (Store/Xbox), 31 (Crash History) and 32 (Site Certificate)

**Fixed**
- **Watermark stayed on x86**: HKLM writes and the undo exports used the redirected 32-bit view (`WOW6432Node`), which SPP/Explorer never read - all HKLM writes/reads now use `KEY_WOW64_64KEY` and `reg export /reg:64`
- **TPM clear could run on a locked drive**: the BitLocker state is now tri-state (on/off/unknown); an unknown state skips the clear instead of assuming it is off
- **Local network access asked again every run**: the policy check covers HKLM + HKCU and verifies the value after writing before reporting success
- **Store/Xbox repair reported success unconditionally**: package re-registration errors are counted and reported as WARN, services are stopped without a prompt, and the repair progress is printed
- **Undo precision**: `delvalue` removes HKLM values only and only while the data still matches the dashboard URL; added certificates are removed by thumbprint
- **x86 browser detection**: the 64-bit Program Files tree is checked via `ProgramW6432` / `\\?\` so 64-bit browser installs are found from the x86 build as well

- **AV updater false positive**: SecurityCenter2 rows are filtered by `productState` — only a live (ON) product counts; stale registrations such as "Avast Update Helper" are logged as info instead of failing the check. The uninstall scan also uses the 64-bit view
- **TPM "State unknown" fixed**: `Get-Tpm` is queried first (admin, fast); the old WMI query only runs as a fallback
- **VM detection**: SMBIOS Type 1/2, a real Hyper-V `VirtualMachineId` and the virtual disk device id are used instead of key existence; a Hyper-V host with the hypervisor running is reported as "Hyper-V host, not a VM", and the product list now covers VMware7,1, Oracle VM, GCE, Nutanix and OpenStack
- **Riot Vanguard**: the complete registered `UninstallString` (including `--quiet`) is executed and the result verified; no more stuck GUI or false "manual uninstall needed" (manual removal is a WARN now)
- **Time Sync**: waits until the service is RUNNING, retries with `/rediscover`, and only changes the NTP peer after approval with a registry backup + undo marker
- **Security Mitigations**: `Locked` markers are written after the BCD change, bcdedit uses `{current}` and captures the error text (blocked = WARN instead of FAIL), DISM pending states are handled, and an unreadable feature state is reported as `unverified`

- **Console stays maximized**: the restore/minimize/resize buttons are removed and a watchdog re-maximizes the window if it is restored - this also works when the tool is hosted by Windows Terminal, so support screenshots always show the complete check list
**Note:** the shop promo popup stays removed - no `shop.uchiha.us` or `cheatloverz.store` purchase links are shown.

### v1.2.1

**Added**
- **Full re-sync with CL-Setup v1.2.4**: every check, fix and improvement of the maintained CL-Setup line - single-instance lock, bounded command runner (no more hung tools), service-state and Chrome Safe Browsing policy fixes, HWID/VM/Activation checks, DMA state read directly via `NtQuerySystemInformation`, AMD SVM BIOS hints, Winver knows 26H1/26H2, hardening of all registry writes, undo chain (per-key backups + `applied-changes.log`), end summary with every WARN/FAIL by name, JSON export, and all console/log cleanups
- **Kick warning on flagged network adapters**: every adapter classified as VPN/virtual gets an orange ` (can cause game kicks)` suffix on its console line (also in the summary/JSON)
- **Undo scripts**: `Undo-FBI-Setup.ps1`/`.bat` revert everything the tool changed (backups in `%TEMP%\FBI-Setup\Backup` taken before every registry write)
- **Activation watermark can be hidden**: for the non-licensed states (not activated, grace, notification mode) the check now offers `Hide the activation watermark (cosmetic - does not activate Windows)` as a pending change - it sets `NotificationDisabled=1` (SoftwareProtectionPlatform\Activation) plus `PaintDesktopVersion=0` and needs a restart to take effect. Both keys are exported to the undo backup first and reverted by `Undo-FBI-Setup.ps1`. The license state itself is never touched (still no key installation, still read-only status reporting)

**Changed**
- **Winver 26H2 is reported as "(not supported)"** (still WARN); 25H2 and unknown future builds keep the 50/50 wording
- **Win10/Win11 22H2 is no longer a 50/50**: builds 19045 and 22621 are reported as supported (the trouble list is empty now) - the 50/50 verdict starts with 25H2 (26200)
- **Loopback no longer listed**: `Loopback Pseudo-Interface 1` (Windows' own 127.0.0.1 interface) is hidden from the adapter list and no longer counted

**Fixed**
- **Secure Boot "state unreadable" on UEFI systems**: when the `SecureBoot\State` registry key is missing (machines installed in legacy mode and later switched to UEFI, some OEM images) the check no longer gives up with `[-] UEFI boot detected but the Secure-Boot state could not be read` - it now reads the `SecureBoot` UEFI firmware variable directly (with `SeSystemEnvironmentPrivilege` enabled) and, if that fails too, asks PowerShell `Confirm-SecureBootUEFI`. Firmware that exposes no Secure-Boot variable at all is reported as OK (`Not supported by firmware`); the used source is written to the log

**Removed**
- **The shop promo box is completely gone**: no MessageBox after the apply dialog, no `settings.ini` opt-out (nothing to opt out of anymore) - this build never shows `shop.uchiha.us` / `cheatloverz.store`

### v1.2.0

- Ported all improvements from CL-Setup
- Added async VCRedist installation (non-blocking thread)
- Added additional checks: GameBar, Modified OS detection, TPM status, Core Isolation (HVCI), DMA Protection
- Improved Winver check with Windows 11 23H2 / 24H2 support
- Improved Windows Defender check (service-based instead of registry)
- Better error handling with detailed error codes
- Improved build settings: C++20, static linking, admin rights
- Updated title loop animation with FBI branding
- Various bug fixes and stability improvements

## Build

Open `FBI Setup.sln` in Visual Studio 2022 and build for Release|x64 or Release|x86.
