---
title: "Hotpatch devices failing to start with 0xC0000428? Microsoft pushed an emergency fix on 14 December"
date: 2026-12-16
author: Mahesh
type: Known issue
description: "Microsoft released out of band hotpatch KB5144098 for Windows 11 and KB5143994 for Windows Server 2025 after some enterprise devices failed to start with error 0xC0000428 following the December 2026 hotpatch update. What happened, who is affected, how to check your devices and the two older hotpatch issues that are still open."
tags: [Windows 11, Intune]
---

If you run hotpatch, there is one December update you may have missed because it landed on a Monday with very little noise. Microsoft released an emergency out of band hotpatch on 14 December to fix a startup failure on enterprise devices.

I read the Windows message center entry and the release notes for each December hotpatch to pull together what is confirmed. Here it is in plain terms.

<figure>
<img src="/images/2026/12/hotpatch-december-2026-timeline.svg" alt="Timeline of the four December 2026 Windows 11 hotpatches and what each one does" width="760" height="300">
<figcaption>The four December hotpatches. KB5144098 is the one that fixes the startup failure.</figcaption>
</figure>

## What Microsoft says happened

After installing the December 2026 Windows hotpatch update, a limited number of enterprise devices **failed to start and showed error 0xC0000428**. Microsoft explains that this happens when a device restarts and Windows **cannot verify the signatures of certain hotpatched drivers** that load during startup.

Two details matter for your risk assessment.

* Microsoft found it **internally**. It was observed only on a limited number of enterprise devices inside Microsoft's own environment, and Microsoft says there are no reports of it outside that environment.
* The fix is a **proactive measure**, which is why Windows installs it automatically.

So this is not a case of customers calling in with boot loops. It is Microsoft catching a problem that would have shown up on restart and sending the fix before it spread.

## The fix

Microsoft released a non security cumulative hotpatch for enterprise devices enrolled in hotpatching.

* **Windows 11 26H2, 25H2 and 24H2:** hotpatch **KB5144098**
* **Windows Server 2025:** hotpatch **KB5143994**

It installs **automatically**, only on devices enrolled in hotpatching, and **without a restart**. The message center entry is dated 14 December at 14:00 Pacific.

## Which December hotpatches are involved

Microsoft's note says "the December 2026 Windows hotpatch update" and does not list KB numbers. For reference, these are the Windows 11 hotpatch updates released in December.

* **KB5135659**, 8 December. The Patch Tuesday hotpatch, builds 26300.10185, 26200.10185 and 26100.10185.
* **KB5143587**, 10 December. An out of band security hotpatch that includes the fixes from KB5135659 and addresses CVE-2026-105519, an IIS flaw.
* **KB5143900**, 11 December. A non security out of band hotpatch that fixes Bluetooth hands free calling lost after the December security update.

Some news sites list all three as affected. Microsoft's own note does not, so I would not repeat that as fact. Treat it as a question to check against the message center entry for your devices.

## What Microsoft has not said

I could not find these on the Microsoft pages I could open.

* Build numbers for the fix.
* Whether Windows 11 26H1 is covered.
* Any recovery steps for a device that is **already stuck** on 0xC0000428. The entry only points to the KB articles for guidance.

If you have a device that will not start, do not guess at a recovery method from a forum. Open a Microsoft Support case and quote the message center entry.

## How to check your devices

1. Open the Intune admin center and go to **Devices**, then **Windows updates**, then **Quality updates**.
2. Find the policy that enables hotpatching and confirm which groups receive it.
3. On a hotpatch enrolled test device, open **Settings**, **Windows Update**, **Update history**.
4. Look for KB5144098 on Windows 11 or KB5143994 on Server 2025. On a Windows 11 device, the setting **Enable hotpatching when available** under Configured update policies shows whether it is enrolled.
5. Compare the build on the device with the build in the release notes. Dashboards can lag, so trust the device first.

The hotpatch needs the baseline update installed first. For Windows 11 the release notes list baseline KB5127648. If a device never took the baseline, it is not on the hotpatch track and the fix does not apply to it.

## Two issues that are still open

Microsoft's December hotpatch notes list two problems that this update does **not** fix.

* **Office apps crash or fail to install** with an msi.dll error, mostly 32 bit apps including Outlook. The documented workaround is for an IT admin to set the registry value **HotPatchTableSize** to **2000** under the Memory Management key, then restart. A permanent fix is planned.
* **Autodesk Desktop Connector files may become unreadable** when a cloud file is updated to a larger version. Enterprises can request a mitigation through a Microsoft Support case. Microsoft is still investigating.

A third item, Print Spooler failures with Forcepoint DLP Endpoint Agent, comes from the November hotpatch KB5132043, which I covered in [this earlier post](/2026/11/29/hotpatch-kb5132043-print-spooler-fails-without-forcepoint/). Microsoft suggests installing the standard November update KB5132061 instead or applying the Forcepoint fix.

## What I would do

* Confirm the fix arrived on a few hotpatch devices before you worry about the rest.
* Do not restart a device just to test this. The update needs no restart, and the failure only shows after one.
* Keep a pilot ring on hotpatch and watch it for a few days before widening.
* If you use the registry workaround for Outlook, test it first. It needs a restart.

I will update this post when Microsoft publishes build numbers or recovery steps.

<div class="refs" markdown="1">

**References**

1. [Windows message center](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)
2. [December 8, 2026: Hotpatch KB5135659](https://support.microsoft.com/kb/5135659)
3. [December 10, 2026: Hotpatch KB5143587 Out of band](https://support.microsoft.com/help/5143587)
4. [December 11, 2026: Hotpatch KB5143900 Out of band](https://support.microsoft.com/help/5143900)

</div>
