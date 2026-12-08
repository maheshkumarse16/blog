---
title: "Maintenance windows finally come to Intune, and Microsoft is retiring the Autopatch Client Broker. What to do about each"
date: 2026-12-09
author: Mahesh
type: What's new
description: "Three Windows management changes from the last two weeks. Maintenance windows now have a proper Intune experience for kiosks and critical devices, the Windows Autopatch Client Broker is being retired with an optional removal in Intune, and Autopatch has a new .NET Framework updates report. What each one does, who needs it and whether you need to act."
tags: [Intune, Windows 11, Vulnerability Management]
---

Between the big Patch Tuesday headlines, Microsoft's Windows message center quietly posted a few changes that matter if you manage devices with Intune and Windows Autopatch. None of them is dramatic, but one is genuinely useful, one needs a decision and one is just nice to have. Here is what each means.

## Maintenance windows now have an Intune experience

Maintenance windows are a native Windows 11 feature that limits when update actions can start to hours you choose. They were already configurable through Group Policy earlier in the year, and on 30 November Microsoft announced an improved configuration experience in Intune.

The idea is simple. A device should not start update actions outside the window, and it should do the high priority update actions inside it. That sounds small, but think about what it means for a device that must not restart at a bad time.

**Who it is for.** Microsoft is clear that this is aimed at userless and critical use devices, such as kiosks, and medical or manufacturing equipment. For devices with ordinary users, Microsoft points to the default Windows Update experience with compliance deadlines. Do not try to use maintenance windows to manage a normal laptop fleet.

**What you need.** Windows 11 version 24H2 or later with the February 2026 or later security update installed. The Group Policy settings have been available since the January 2026 non security update.

**What it covers.** Monthly security updates, including hotpatch, .NET, Microsoft Defender, driver and firmware updates and feature updates, when they come through Windows Update. Microsoft says app updates are planned for the future and are not available yet.

**Where it is in Intune.** The Microsoft post puts it at Devices, Manage devices, Maintenance windows in the Intune admin center. You can pick a one time window for devices without a regular offline schedule, or a repeating window for fixed offline times such as a kiosk that is shut overnight.

<span class="path">Intune admin center > Devices > Manage devices > Maintenance windows</span>

A few behaviors from the post are worth knowing.

* **Selective configuration.** You choose which update actions run only inside the window. Other actions, such as downloads, follow the device defaults or other policies.
* **Time protection.** An action already in progress is allowed to finish even if it runs past the end of the window, and restarts are not started close to the end. Microsoft's example is no restart attempts after 5:30 AM for a window that ends at 6 AM.
* **Users can still act.** Maintenance windows control automatic scheduling only. A user who chooses to install or restart is not blocked.

Questions I would test before relying on it. What happens when a device is off during a one time window and misses it, and how does the window interact with an update ring that already has a short deadline? The Microsoft post does not answer those, and other readers asked the same in the comments. Try both on a pilot device first.

## The Windows Autopatch Client Broker is being retired

On 4 December Microsoft announced the retirement of the **Windows Autopatch Client Broker**. This was an on demand agent for Autopatch devices with two jobs, a device readiness check plugin that reported issues that could affect updates, and log collection when a support request was created.

The important line is that **no action is required to keep Windows Autopatch working**. Microsoft's documentation page says it does not give retirement dates and points to a support article, KB5138362, for the timeline and removal instructions. It also warns that the portal steps may look different from what you see on screen during the retirement.

Removal is optional. If you want to remove the broker yourself, Microsoft's documented route in Intune is to open the broker management page and remove it from a group.

<span class="path">Intune admin center > Tenant administration > Tenant management > Windows Autopatch > Manage client broker > ... > Remove and Uninstall</span>

If you installed the broker manually with PowerShell, the same page includes an uninstall script in its manual uninstall section.

My advice is to read KB5138362 first, remove it from a test group if you want to see the effect, and leave everything else alone until Microsoft's dates are clear. If you have tickets asking why a new agent or service showed up on devices, this is likely the explanation.

## A new .NET Framework updates report in Autopatch

On 1 December Microsoft added a **Windows Autopatch .NET Framework updates report**, a per device view of how .NET Framework updates are being deployed. This one is purely helpful. If you have ever had to answer "are all our servers and desktops on the latest .NET Framework update", the report gives a straighter answer than a custom script.

It is worth a look this month, because December's security updates include .NET Framework fixes and Microsoft's own guidance for Exchange servers says to install the .NET update alongside the Windows one.

## Also worth knowing

* **A hotpatch fix for Windows Server 2025.** On 25 November Microsoft released an out of band hotpatch, KB5138318, for a stop error 0x139 that could crash some servers using Router Advertisement with time limited IPv6 routes. If you saw unexplained server restarts after the November updates, check this one.
* **Windows Server 2028 public preview.** Available through the Windows Server Insider Program since 25 November.
* **Monthly Windows news roundup.** Microsoft publishes a "Windows news you can use" post each month. The November one went out on 2 December, and it is a quick way to catch anything you missed.

## What to do this week

* If you manage kiosks or critical devices, read the maintenance windows post and plan a pilot.
* If you use Autopatch, read KB5138362 and decide whether to remove the Client Broker. You do not have to.
* Open the new .NET Framework report and see whether anything is behind.
* If you run Windows Server 2025 with hotpatch, check whether KB5138318 applies to you.

<div class="refs" markdown="1">

**References**

1. [Maintenance windows for cloud managed systems on the Windows IT Pro Blog](https://techcommunity.microsoft.com/blog/windows-itpro-blog/maintenance-windows-for-cloud-managed-systems/4508203)
2. [Windows Autopatch Client Broker on Microsoft Learn](https://learn.microsoft.com/en-us/windows/deployment/windows-autopatch/deploy/windows-autopatch-client-broker)
3. [Windows message center on Microsoft Learn](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)
4. [Enforce update compliance with maintenance windows on Microsoft Learn](https://learn.microsoft.com/en-us/windows/deployment/update/enforce-update-compliance-maintenance-windows)

</div>
