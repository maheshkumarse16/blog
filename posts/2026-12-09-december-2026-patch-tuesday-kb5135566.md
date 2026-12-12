---
title: "December 2026 Patch Tuesday is out. KB5135566 fixes the boot failures and the Word printing bug, so what is left to check?"
date: 2026-12-09
author: Mahesh
type: What's new
description: "The last security update of 2026 is KB5135566 for Windows 11 24H2, 25H2 and 26H2, with KB5135564 for 26H1. It fixes the PxHlpa64.sys startup failures and the Word zero size image printing bug, changes the Copilot key and brings five digit build numbers. What is in it, what is still open and what to check before you push it."
tags: [Windows 11, Vulnerability Management, Intune, Microsoft 365, Copilot]
---

The last Patch Tuesday of the year landed on 8 December, and for once the headline is that a lot of November's mess gets fixed. Two of the problems people kept asking me about, devices that would not start and Word documents that would not print, are both in the release notes this time.

It is not a free pass though. There is one new thing that can break compliance reports, one change to PowerShell remoting and known issues for anyone running Autodesk or using Bluetooth calling. Here is the short version of what you need to know before you approve it.

**Update, 13 December.** Microsoft has since added a Bluetooth known issue to this update. Some devices pair with a phone but cannot make or take hands free calls, including in Phone Link. Two out of band updates followed, KB5143579 on 10 December for an IIS security flaw and KB5143899 on 11 December, which fixes the Bluetooth problem. I have written up which one you need in [December's Windows update broke Bluetooth calling](/2026/12/13/bluetooth-hands-free-calling-fails-december-update-kb5143899/).

## What was released

* **KB5135566** is the cumulative security update for Windows 11 versions 24H2, 25H2 and 26H2. The builds are 26100.10248, 26200.10248 and 26300.10248.
* **KB5135564** is the update for Windows 11 version 26H1, build 28000.3779.
* It also carries the non security changes from the November preview update, **KB5132057**.
* Microsoft says there will be **no non security preview update in the second half of December**, so this is the last one until January.

If you were waiting for a clean month to move a pilot ring forward, this is a reasonable candidate. Still, read the next sections first.

## What it fixes

**Startup failures with PxHlpa64.sys.** Some devices failed to start when virtualization based security was on and the PxHlpa64.sys driver was version 3.1.16 or older. Microsoft lists this as fixed. If you had devices stuck at startup after an earlier update, this is the update to test them against.

**Word documents that fail to print.** Printing failed for Word documents that contain images with a zero height or zero width. That is fixed in this release. I wrote about the problem and the workaround when it first appeared, and you can remove the workaround once this update is on your devices. See [Word documents fail to print because of zero size images](/2026/11/29/november-update-word-printing-fails-zero-size-images/).

**SQL Server linked servers.** Linked server connections no longer stay open after queries finish, which was quietly eating connections on busy servers.

**Secure Boot.** Microsoft improved the device targeting data used to deliver the newer Secure Boot certificates automatically, and fixed a case where devices with incomplete manufacturer information were skipped. Devices without the newer certificates can still start and still get updates, so this is not an emergency, but keep an eye on it during the transition.

## What changes

**The Copilot key now opens Microsoft 365 Copilot** for new users, instead of opening Settings. If you have keyboards with the key in your estate, expect a few questions. It is worth reading my post on [what Copilot needs on an endpoint](/2026/11/12/microsoft-copilot-requirements-endpoint-checklist/) so the answer to "why does it ask me to sign in" is ready.

**PowerShell is stricter on constrained remoting endpoints.** Microsoft tightened security for endpoints that use Just Enough Administration and application control. Some commands that reuse a session may now fail with a nested pipeline error. The workaround from the release notes is to collect the output of the first command before running the next, or to use a separate session. If you have admin scripts or support tools that run through JEA endpoints, test them before the broad ring gets the update.

**Build numbers now have five digits.** This is the one most likely to catch you out, so I gave it its own post. Compliance policies that cap the OS version at a four digit revision can mark devices as noncompliant. See [Intune devices suddenly noncompliant after December's update](/2026/12/09/intune-noncompliant-five-digit-build-revisions-maximum-os-version/).

## The one known issue

**Autodesk Desktop Connector.** When a cloud file is replaced by a larger version, the synced copy can end up partly unreadable, and apps such as Revit show corruption errors. Microsoft is still investigating. Enterprise devices can ask Microsoft Support for business for a mitigation. If you have design teams on Autodesk, hold them back from the first ring and raise the request before you roll out.

## Prerequisites that trip people up

* **Servicing stack.** All versions need servicing stack 26100.9971 or later. The update includes KB5135565, but check the device has the base level first with `DISM /Online /Get-Packages`.
* **26H2** needs an update released on or after 22 September 2026 installed first.
* **24H2 and 25H2** need an update released on or after 10 June 2025 installed first.
* **Deployment media.** If you build installation media, include boot.stl from the Windows\Boot\EFI folder. Without it, devices can fail to boot from the media with error 0xc0430001.

## Other things landing this month

* The Exchange Server team released December updates and, separately, an emergency mitigation for an actively exploited Outlook on the web flaw. If you run Exchange on premises, read [Exchange SE zero day, no patch yet](/2026/12/09/exchange-se-owa-zero-day-cve-2026-145693-no-patch-yet-mitigation/) today.
* Microsoft's NTLM signing change moves toward its second phase in May 2027. The audit work is worth starting now, and I have written it up in [NTLM signing by default](/2026/12/09/ntlm-signing-by-default-audit-unsigned-connections-kb5135557/).

## What I would do this week

* Put the update in your pilot ring today and watch the first two days of tickets.
* Check compliance policies for any maximum OS version with a revision of 9999.
* Hold back Autodesk users until you have the mitigation.
* Test Bluetooth calling on a few device models, and plan for KB5143899.
* Test admin scripts that run through constrained PowerShell endpoints.
* Remove any printing workaround for Word after the update is confirmed on the affected devices.

<div class="refs" markdown="1">

**References**

1. [Microsoft support article for KB5135566, 8 December 2026](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5135566-windows-11-24h2-25h2-26h2-security-update)
2. [Microsoft support article for KB5135564, 8 December 2026](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5135564-windows-11-26h1-security-update)
3. [Windows message center on Microsoft Learn](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)

</div>
