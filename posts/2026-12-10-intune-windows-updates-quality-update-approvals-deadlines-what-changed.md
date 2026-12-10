---
title: "Does the Intune Windows updates page look different? Here is what really changed and the settings to check before the next Patch Tuesday"
date: 2026-12-10
author: Mahesh
type: What's new
description: "If the Windows updates area in the Intune admin center feels different, it is probably one of several recent changes. Quality update policies now approve by update type, new update rings default to a one day deadline, driver reporting shows device status and maintenance windows have a proper home. What each change does, where to find it and what to review."
tags: [Intune, Windows 11, Vulnerability Management]
---

A few of you asked me the same thing this week. Has the Windows updates page in Intune changed? It feels different, some options have moved and there are settings nobody remembers creating.

I went through Microsoft's Intune What's new page, the In development page and the Windows IT Pro post from Ignite to find out. I could not find a Microsoft page that announces a redesign of the Windows updates page itself. What I did find is a set of real changes to how Windows updates are approved, scheduled and reported, and together they change what you see and what happens on your devices. If your page looks different, a staged rollout is the most likely reason, because Microsoft often changes the admin center before it posts about it.

Here is what is documented, and what I would review before the next Patch Tuesday.

## Quality update policies now approve by update type

This is the biggest practical change. A quality update policy lets you choose automatic or manual approval for each type of update, instead of treating every update the same way. The types are monthly security updates, monthly non security updates, out of band security updates and out of band non security updates.

A sensible starting point is to approve security updates automatically and keep the optional preview updates on manual review. The same policy experience also covers .NET Framework updates and Quick Machine Recovery fixes, so you can make those decisions in one place.

The path I followed is Devices, then Windows, then Manage updates, then Windows updates, then Quality updates, then Create. The create page has sections for approval settings, automatic update deployment settings and Quick Machine Recovery updates. Menu labels can differ slightly during a rollout, so go by the section names.

**Hotpatch.** Under the automatic update deployment settings there is an allow toggle for applying supported security updates without a restart. If you are on hotpatch, check it is set the way you intend, because I have seen hotpatch cause real trouble when it is switched on by default. See my post on the [hotpatch Print Spooler failure](/2026/11/29/hotpatch-kb5132043-print-spooler-fails-without-forcepoint/) if you want the background.

## New rings default to a one day deadline

Microsoft says the default quality update deadline in the Windows Update client policy and in Intune update rings is now **one day**. Autopatch also warns you when you create or edit a ring with settings that could leave devices behind.

That is a good default for security, but it is also a change in behavior. Devices that used to wait several days will now be forced to install and restart much sooner. If you build new rings, look at the deadline and grace period before you assign them, especially for shift workers, shared devices and anyone who leaves a laptop closed overnight.

I would also open your existing rings and write down what they use today. The new default applies to new rings, so your older ones will not change unless you edit them, and it is useful to know which is which.

## Driver update reporting shows device status

Intune and Microsoft Graph now show driver update status per device, with each driver marked as offered, installed, failed or on hold, along with the policy and ring context. This is genuinely useful when a device behaves badly after an update and you want to know whether a driver was involved, without going into separate troubleshooting.

## Maintenance windows have their own place

Maintenance windows for operating system and driver updates arrived in the 2611 service release, in the week of 16 November. They live under Devices, Manage devices, Maintenance windows, and you create a profile with a start time, duration and repeat schedule. They are aimed at kiosks and critical devices rather than normal laptops. I covered this in detail in [Maintenance windows finally come to Intune](/2026/12/09/intune-maintenance-windows-autopatch-client-broker-retirement/).

## Autopatch reports give more guidance

Also in the week of 16 November, Windows Autopatch reports added more data and remediation guidance, including guardrails for configuration problems. Microsoft does not give the exact location or a required action, so treat it as something to open and look at rather than something to configure.

## What Microsoft says is coming

The In development page says Autopatch will soon let you approve, auto approve, reject and schedule quality updates by type, using the same approval infrastructure as driver updates. Microsoft says this replaces the current expedite mechanism, which only deploys the latest security update and does not let you pick specific releases or apply different schedules. No date is given, only "soon".

Two more items from the Ignite post are worth knowing about. An OS reliability report, showing stop error trends and affected devices next to quality update history, is in private preview. App updates through Enterprise App Management are also in private preview.

## What I would review this week

* Open your quality update policies and check the approval setting for each update type.
* Check the hotpatch toggle in every policy that has it.
* List your update rings and their deadlines, and decide whether any new ring should keep the one day default.
* Look at the driver status report for any device that has had problems since the last update.
* If you manage kiosks or critical devices, plan a pilot for maintenance windows.
* Tell your service desk that update behavior can change, so they are not surprised by earlier restarts.

## One more thing

If your Windows updates page looks different from what I described, I would love to know exactly what you see. Screenshots help, and I will update this post if Microsoft documents a redesign.

<div class="refs" markdown="1">

**References**

1. [What's new in Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/intune/whats-new/)
2. [In development for Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/intune/whats-new/in-development)
3. [Rethinking Windows management for modern IT on the Windows IT Pro Blog](https://techcommunity.microsoft.com/blog/Windows-ITPro-blog/rethinking-windows-management-for-modern-it/4572664)

</div>
