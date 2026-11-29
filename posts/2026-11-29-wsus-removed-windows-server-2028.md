---
title: "WSUS is not dead yet, but Windows Server 2028 will not let you build a new one. Here is what that means for you"
date: 2026-11-29
author: Mahesh
type: What's new
description: "Microsoft has confirmed that Windows Server 2028 removes the WSUS server role. WSUS keeps working and stays supported on Windows Server 2025 and earlier, but the clock on your patching design has started. What changed, what did not, who should worry, and what I would do about it now."
tags: [Windows 11, Intune, ConfigMgr, Vulnerability Management]
---

The headlines this weekend say Microsoft is discontinuing WSUS. That is not quite what happened, and the difference matters if you still run it.

What Microsoft has actually done is update its list of features removed from Windows Server. Under **Windows Server 2028 (Preview)**, the entry now reads that "Windows Server 2028 removes the WSUS server role." WSUS has been on borrowed time since it was deprecated in September 2024, but this is the first time Microsoft has put a version number against its removal.

So WSUS is not switched off. You just will not be able to build a new WSUS server on the next version of Windows Server.

## What Microsoft said, exactly

The wording on the Microsoft Learn page is worth reading in full, because it answers most of the questions people are asking.

> Windows Server 2028 removes the WSUS server role. This change applies only to Windows Server 2028 and doesn't change WSUS availability or support in earlier Windows Server releases. WSUS remains available and supported in earlier Windows Server releases, including Windows Server 2025, for the duration of each release's support lifecycle. You can continue to use WSUS on those releases to manage updates for supported Windows client and Windows Server releases, which includes updates to Windows Server 2028.

In plain terms, that means four things.

* **Your existing WSUS servers keep working.** Nothing changes for them today.
* **Support follows the host operating system.** A WSUS server on Windows Server 2025 is supported for as long as Windows Server 2025 is.
* **WSUS on 2025 can still patch 2028.** If you deploy Windows Server 2028 when it ships, an existing WSUS server can still deliver its updates.
* **There is no new end date for WSUS itself.** Microsoft has not announced one.

## How we got here

| When | What happened |
|---|---|
| 2005 | WSUS ships, building on the older Software Update Services |
| September 2024 | Microsoft deprecates WSUS. No new features, but it keeps working and keeps receiving updates. Microsoft recommends moving to cloud tools |
| April 2025 | Microsoft postpones the planned end of driver synchronisation in WSUS |
| November 2026 | Windows Server 2028 is shown at Ignite, and the removed features list confirms the WSUS role is gone from it |

When Microsoft deprecated it in 2024, the recommended direction was Windows Autopatch and Intune for clients, and Azure Update Manager for servers. That has not changed.

## Who should actually worry

* **Estates where clients still point at WSUS.** If your Windows 11 devices still get updates from WSUS through Group Policy, this is your nudge to finish the move to Intune update rings or Windows Autopatch. If old WSUS GPOs keep fighting your Intune rings during that move, I wrote up [how to make Windows ignore them](/2026/11/09/intune-ignore-windows-update-group-policies/).
* **Configuration Manager shops.** The software update point in ConfigMgr sits on top of the WSUS role. Microsoft said in 2024 that ConfigMgr was not affected by the deprecation, and that is still true on today's server versions. What Microsoft has not said yet is how ConfigMgr software updates will work if the site system runs on Windows Server 2028. Until it does, keep your software update points on Windows Server 2025 or earlier, and do not plan an in place upgrade of a software update point to 2028.
* **Disconnected and air gapped networks.** This is the group with no clear answer yet. Microsoft's entry says it "recognizes the need to manage updates in disconnected and highly controlled environments" and will share more as the work progresses. It points organisations that want to see previews of disconnected server patching to the Windows Server TAP team. If this is you, keep an offline WSUS on Windows Server 2025 for now and get on that conversation early.
* **Server patching.** For on premises and other cloud servers, Microsoft's direction is Azure Update Manager, usually through Azure Arc. If WSUS is still the only thing patching your servers, start testing that path before your WSUS hosts approach the end of their own support.

## What I would do now

* **Find out who still uses WSUS.** On a sample of devices, check whether Group Policy still points them at a WSUS server.

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate' -ErrorAction SilentlyContinue |
    Select-Object WUServer, WUStatusServer
Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -ErrorAction SilentlyContinue |
    Select-Object UseWUServer
```

  A value of `1` for `UseWUServer` with a server address means the device takes updates from WSUS. Run the same check as an Intune Remediations detection script if you want the answer across the fleet.

* **Write down every WSUS server and its host OS.** Their support dates are now the real deadline for your patching design.
* **Do not build new WSUS servers on anything you plan to upgrade to 2028.** If you need a new one before you migrate, build it on Windows Server 2025.
* **Move clients first.** Client devices are the easiest win. Intune update rings, feature update policies and Autopatch cover almost everything WSUS did for Windows 11.
* **Pilot Azure Update Manager for a small set of servers.** Learn how assessment, maintenance windows and reporting work before you have to rely on it.
* **Watch for the disconnected update story.** It will decide what air gapped networks do next, and it is the piece Microsoft still has to deliver.

## The other removals in Windows Server 2028

WSUS is not the only thing going. The same list also removes the WINS server role, DirectAccess, PPTP and L2TP remote access, SMBv1, VBScript, the WMIC command line tool, legacy BIOS support, MultiPoint Services, Shielded VMs, the AT service and `at.exe`, and the .NET Framework 3.5 optional component. If you have old scripts that still call WMIC or VBScript, now is a good time to find them.

One caution. Windows Server 2028 is still in preview, and Microsoft notes that preview plans can change before release. I would still plan as if the WSUS removal is final, because everything since 2024 has pointed the same way.

<div class="refs" markdown="1">

**References**

1. [Microsoft Learn on features removed or no longer developed in Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server)
2. [Microsoft Windows IT Pro Blog on the WSUS deprecation](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-server-update-services-wsus-deprecation/4250436)
3. [Microsoft Windows IT Pro Blog on continuing WSUS support for driver synchronisation](https://techcommunity.microsoft.com/blog/windows-itpro-blog/continuing-wsus-support-for-driver-synchronization/4401042)

</div>
