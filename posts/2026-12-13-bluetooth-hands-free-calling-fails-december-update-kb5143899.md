---
title: "December's Windows update broke Bluetooth calling, and there are now two out of band updates. Which one do you actually need?"
date: 2026-12-13
author: Mahesh
type: Known issue
description: "After the December 2026 security update KB5135566, some Windows 11 devices pair with a phone over Bluetooth but cannot make or take calls, including in Phone Link. Microsoft has now released two out of band updates, KB5143579 on 10 December and KB5143899 on 11 December. What each one does, which one fixes Bluetooth, what is still open and what to approve in Intune."
tags: [Windows 11, Intune, Vulnerability Management]
---

Patch Tuesday was only five days ago and Microsoft has already shipped two more updates for Windows 11. If you only skimmed the headlines you could be forgiven for not knowing which one to deploy, or whether you need both.

I went through the release notes for each update on Microsoft's support site to sort it out. Here is what I found, in plain terms.

<figure>
<img src="/images/2026/12/bluetooth-calling-update-chain.svg" alt="Chain of three December updates showing that only KB5143899 fixes Bluetooth hands free calling" width="760" height="300">
<figcaption>Three updates in four days. Only the last one addresses the Bluetooth calling problem.</figcaption>
</figure>

## What is broken

After installing the December security update **KB5135566**, some devices could still pair and connect to a phone over Bluetooth, but hands free calling did not work. Microsoft describes it as calls failing for apps that use the **Bluetooth Hands Free Profile**, including Microsoft Phone Link. Microsoft is clear that audio devices such as speakers and headphones are not affected.

So this is not a case of Bluetooth dying completely. The device looks connected and then the call part does not work, which is exactly the kind of thing that generates confusing support tickets.

## The two out of band updates

**KB5143579, released 10 December.** This is a security update for Windows 11 26H2, 25H2 and 24H2 Enterprise and Education. The builds are 26300.10251, 26200.10251 and 26100.10251. It fixes **CVE-2026-105519**, a flaw in Internet Information Services that could let an unauthenticated attacker bypass certain application access restrictions. The release notes say it contains the fixes from KB5135566, and they still list the Bluetooth calling problem as a known issue. So installing this one does not fix Bluetooth.

**KB5143899, released 11 December.** This is a non security update for the same versions, with builds 26300.10253, 26200.10253 and 26100.10253. Microsoft says it addresses the Bluetooth calling issue introduced by KB5135566. For Windows 11 26H1 the matching updates are KB5143578 (security) and KB5143901 (non security).

One thing I want to be honest about. The KB5143899 page says it contains fixes from KB5135566, but it does not say whether it also contains the IIS security fix from KB5143579. The page calls itself a non security update, so I would not assume it does. Do not rely on my reading or anyone else's here. Check the build and the update history on a test device, and look at the CVE entry in Microsoft's Security Update Guide to confirm which build includes the fix.

## Do you need the IIS fix?

CVE-2026-105519 is about IIS. If your Windows 11 devices do not run IIS, the risk is much lower than on a server. Many do though. Developers, testers and anyone who enabled IIS for a local app may have it switched on. If you are not sure, check whether the feature is installed on a few devices.

```powershell
Get-WindowsOptionalFeature -Online -FeatureName IIS-WebServer | Select-Object FeatureName, State
```

For devices and servers that run IIS, treat the security update as a priority. Microsoft links customer guidance from the KB5143579 page.

## What is still open

**Autodesk Desktop Connector.** The problem from Patch Tuesday is still listed as a known issue on both out of band updates. Larger cloud files can become unreadable, and Revit can report corruption. Microsoft is investigating, and enterprises can request a workaround through a support case. Microsoft's instructions say to open a case with Microsoft Support for business and ask for the workaround from internal KB5138279. The product is Windows SDK for Windows 11, the problem type is System Services Development and the subtype is Cloud Filter API.

**Older updates.** For devices that cannot yet take the new update, Microsoft says a temporary mitigation for the Bluetooth issue is available to IT administrators through Microsoft Support for business.

## One report to be aware of

On Microsoft's own Q&A site, one user reported a laptop that lost Bluetooth after KB5143579. They restored the system, and Windows then reinstalled the update and broke Bluetooth again. That is a single report and it is not a confirmed pattern. It does show how this feels from the user side, and it is a reminder that a system restore will not stop Windows Update installing the same update again unless you pause or control it.

## What I would do

1. **Check whether anyone is affected.** Ask the service desk whether they have seen calls failing in Phone Link or other Bluetooth calling since 8 December.
2. **Pilot KB5143899.** Put it on a small group first and test a Bluetooth phone call on a few models. Check Phone Link if you allow it.
3. **Check your Intune approvals.** If your quality update policy holds out of band non security updates for manual approval, KB5143899 will not install until you approve it. See [what changed in Intune Windows updates](/2026/12/10/intune-windows-updates-quality-update-approvals-deadlines-what-changed/) for how that setting works.
4. **Decide on the IIS update separately.** Treat KB5143579 as a security decision for anything running IIS, and confirm what the later build contains.
5. **Raise the Autodesk case now.** If you have design teams, do not wait for the next release.
6. **Update your own notes.** If you have already approved KB5135566 for broad deployment, add the Bluetooth issue to the release summary so the service desk knows.

## Where to look for updates

Microsoft's Windows 11 release health pages list the Bluetooth issue under known and resolved issues. I will update this post if Microsoft changes the guidance. My earlier post on December Patch Tuesday has an update note as well, and you can find it here, [December 2026 Patch Tuesday is out](/2026/12/09/december-2026-patch-tuesday-kb5135566/).

<div class="refs" markdown="1">

**References**

1. [December 11, 2026, KB5143899 (OS Builds 26300.10253, 26200.10253 and 26100.10253) Out of band](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5143899-windows-11-24h2-25h2-26h2-update)
2. [December 10, 2026, KB5143579 (OS Builds 26300.10251, 26200.10251 and 26100.10251) Out of band](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5143579-windows-11-24h2-25h2-26h2-security-update)
3. [December 10, 2026, KB5143578 (OS Build 28000.3782) Out of band](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5143578-windows-11-26h1-security-update)
4. [December 8, 2026, KB5135566 (OS Builds 26300.10248, 26200.10248 and 26100.10248)](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5135566-windows-11-24h2-25h2-26h2-security-update)
5. [Windows 11, version 26H2 known issues and notifications](https://learn.microsoft.com/en-us/windows/release-health/status-windows-11-26h2)

</div>
