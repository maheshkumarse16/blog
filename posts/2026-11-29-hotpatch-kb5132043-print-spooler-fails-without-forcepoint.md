---
title: "Print Spooler dead after the November hotpatch, and you do not even run Forcepoint? Remove KB5132043 with Intune"
date: 2026-11-29
author: Mahesh
type: Workaround
description: "Microsoft has confirmed that the November 2026 Windows 11 hotpatch, KB5132043, stops the Print Spooler on devices running Forcepoint DLP. I have seen the same failure on devices with no Forcepoint software at all, and removing the hotpatch fixed it every time. How to confirm it, and free Intune detection and remediation scripts to remove the hotpatch safely."
tags: [Windows 11, Intune, Vulnerability Management]
---

If you use hotpatch on Windows 11, the November hotpatch may have already cost your service desk a day. Users cannot print. The Print option is greyed out, every printer shows **Not connected**, even Microsoft Print to PDF, and the **Print Spooler** service is stopped. Start it, and it falls over again.

Microsoft has confirmed this one, but with a condition. Its service alert **WI1562175** says that devices running the **Forcepoint DLP Endpoint Agent** might experience printing issues after the November hotpatch, **KB5132043**, because "the Print Spooler service fails to start". Affected users "might find that the print option is greyed out or encounter errors when selecting a printer."

Here is the part that matters. **I have seen exactly the same failure on devices that have no Forcepoint software installed.** Same hotpatch, same dead spooler, same greyed out Print button. So if you have ruled this out because you do not run Forcepoint, rule it back in. And on every one of those devices, **removing the hotpatch brought the spooler back.**

## What we know so far

| | |
|---|---|
| Update | KB5132043, the November 2026 hotpatch, released 10 November |
| Builds | 26100.9911 (24H2), 26200.9911 (25H2) and 26300.9911 (26H2) |
| Confirmed by Microsoft | Print Spooler fails to start on devices with Forcepoint DLP Endpoint Agent, tracked as WI1562175 |
| Also seen | The same failure on devices without Forcepoint |
| Fix | Not available at the time of writing |
| What worked | Removing the hotpatch package and restarting |

Microsoft's KB page for the hotpatch also lists a separate known issue. Office apps and other apps that load the 32 bit Windows Installer DLL can crash or fail to install, with errors similar to `0xC0000099`. Microsoft gives a registry workaround for that one, setting `HotPatchTableSize` to a larger value. You will see it suggested for the printing problem too. **It did not fix the Print Spooler failure for me**, and it has not been a reliable fix for many of the other problems people blame on this hotpatch either. Do not lose a day on it. Removing the hotpatch is what actually brought printing back.

## Get my scripts

I have published the scripts I use for this on GitHub, free to use.

* [Intune Remediations detection script](https://github.com/maheshkumarse16/blog/blob/main/scripts/intune-hotpatch-kb5132043/detect.ps1)
* [Intune Remediations remediation script](https://github.com/maheshkumarse16/blog/blob/main/scripts/intune-hotpatch-kb5132043/remediate.ps1)
* [Single file version for a platform script or a manual run](https://github.com/maheshkumarse16/blog/blob/main/scripts/intune-hotpatch-kb5132043/Uninstall-Hotpatch-KB5132043.ps1)

They are built to be careful rather than clever.

* They look for the hotpatch package by name, `Package_for_HotpatchFix_9911`, or by KB number, and remove it with DISM through PowerShell.
* They only remove it when **exactly one** matching package is found. If they find none or several, they list what they found and change nothing.
* They skip any device that already has a restart pending, so you do not stack changes on top of each other.
* They **never force a restart** and they do not trigger an update scan. You stay in control of when users restart.
* The detection output includes the build and the Print Spooler status, so the Intune report tells you which devices were actually broken.

Read them before you run them, and pilot them first, like any script from the internet.

## The steps, in order

1. **Confirm the symptom.** On an affected device, check that the spooler is stopped and see what the System event log says about it.

```powershell
Get-Service Spooler | Select-Object Status, StartType
Get-WinEvent -FilterHashtable @{ LogName = 'System'; ProviderName = 'Service Control Manager'; StartTime = (Get-Date).AddDays(-2) } |
    Where-Object Message -match 'Print Spooler' |
    Select-Object TimeCreated, Id, Message -First 10
```

2. **Confirm the hotpatch is the common factor.** Check the build revision and whether the hotpatch package is installed. A UBR of `9911` means the device is on the November hotpatch.

```powershell
(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion').UBR
Get-WindowsPackage -Online |
    Where-Object { $_.PackageState -eq 'Installed' -and $_.PackageName -match 'HotpatchFix_9911|KB5132043' } |
    Select-Object PackageName, PackageState
```

3. **Check for Forcepoint, so you know which case you are in.** This reads the installed programs list, which is much faster than querying installed products through WMI.

```powershell
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*',
                 'HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
    Where-Object DisplayName -like '*Forcepoint*' |
    Select-Object DisplayName, DisplayVersion
```

   If Forcepoint is installed, you match Microsoft's confirmed case, and Forcepoint has published its own temporary workaround in its support portal. If it is not, you are in the same position I was, and the steps below still apply.

4. **Give the user a short term fix.** Starting the service can get one urgent print job out. Expect it to stop again.

```powershell
Start-Service Spooler
```

5. **Stop the hotpatch coming back to more devices.** Before you remove anything, make sure hotpatch is not being offered to devices that do not have it yet. In Intune, check the Windows quality update policies, including any default hotpatch policy you did not create yourself, and stop hotpatch for the affected groups until Microsoft confirms a fix.

<span class="path">Devices > Windows updates > Quality updates</span>

6. **Create the remediation in Intune.** Upload the detection and remediation scripts as a new remediation.

<span class="path">Devices > Scripts and remediations > Remediations > Create</span>

   Set **Run this script using the logged on credentials** to **No**, so it runs as SYSTEM. Set **Run script in 64 bit PowerShell** to **Yes**. Leave **Enforce script signature check** set to **No** unless you sign the scripts yourself.

7. **Assign it to a pilot group first.** Pick a handful of affected devices and a schedule such as hourly for the pilot. Use the single file script as a one off platform script instead if you prefer, with the same settings.

8. **Restart the pilot devices.** The scripts do not force a restart, and the package is not fully removed until the device restarts. Tell users first, or use your normal restart process.

9. **Check the pilot.** After the restart, the detection script should report the hotpatch as not present, with the spooler running. Print a test page to a real printer and to Microsoft Print to PDF.

10. **Widen the assignment.** Once the pilot is clean, assign the remediation to every device that reports the hotpatch, and keep an eye on the detection output in the Remediations report.

11. **Get the security fixes back.** Removing the hotpatch also removes that month's security fixes. Plan how those devices get them, either through the standard November cumulative update, KB5132061, or through the December security update on 8 December, once you have tested it on a device that had this problem.

## Verify it worked

* **Package gone.** The detection script reports that the hotpatch package is not present.
* **Spooler running.** The Print Spooler shows **Running** after a restart, and it stays running after a second restart.
* **Printing works.** The Print option is available in apps, printers show as ready, and both a physical printer and Microsoft Print to PDF print a test page.
* **Patching plan in place.** Each remediated device has a route to the November or December security fixes.

## Roll back

The scripts only remove one package, so there is little to undo. If you need to stop the remediation, unassign it in Intune. Devices that have already been fixed stay fixed. Once Microsoft confirms a fix for the spooler failure, test it on a pilot group and allow hotpatch again for those devices before you widen it.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Remediation reports more than one matching package | An unexpected package name matched | Read the listed package names and remove the right one by hand |
| Detection says a restart is pending and skips the device | A restart from another update is already queued | Restart the device, then let the remediation run again |
| Spooler still fails after the hotpatch is gone | A different cause, often a print driver or a third party print agent | Check the System event log and test with only Microsoft Print to PDF installed |
| Office or other apps crash with `0xC0000099` after the hotpatch | The separate msi.dll known issue on the same hotpatch | Microsoft's workaround is to back up the registry, set `HotPatchTableSize` to 2000 under `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management`, and restart. It is aimed at the msi.dll crash only, and in my experience it did not fix the spooler or many other hotpatch issues. If it does not help, remove the hotpatch |
| Someone already set `HotPatchTableSize` and printing still fails | The registry change does not fix the spooler failure | Leave the value as it is or remove it, and remove the hotpatch with the scripts above |
| The hotpatch returns on the next cycle | Hotpatch is still allowed for that group | Check the quality update policies again, including any default policy |

Microsoft has confirmed the Forcepoint case, but in my experience the condition is wider than that. If your spooler is dying on hotpatch devices, do not wait for Forcepoint to show up in the investigation. Check for the hotpatch, remove it on a pilot group, and see if printing comes back.

<div class="refs" markdown="1">

**References**

1. [Microsoft support article for hotpatch KB5132043, November 2026](https://support.microsoft.com/help/5132043)
2. [Microsoft support article for KB5132061, the November 2026 security update](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132061-windows-11-24h2-25h2-26h2-security-update)
3. [Microsoft Windows release health](https://learn.microsoft.com/en-us/windows/release-health/)

</div>
