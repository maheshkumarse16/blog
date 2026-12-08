---
title: "Intune devices suddenly noncompliant after December's update? Your maximum OS version policy is probably the cause"
date: 2026-12-09
author: Mahesh
type: Fix
description: "Windows 11 build revisions now have five digits, for example 26200.10248. Any Intune compliance policy, filter, script or report that assumes the revision never goes past 9999 can mark healthy devices as noncompliant. How to find the policies that cap the OS version, raise the limit safely and check the other places that break."
tags: [Intune, Windows 11, Entra ID]
---

Here is a support call you may get this week. A user on a perfectly healthy, fully patched laptop is told they cannot reach company email or a Teams meeting because their device is not compliant. Nothing is wrong with the device. It is simply too new.

Microsoft has been warning about this in the Windows message center under the title **Prepare for five digit Windows 11 build revisions**. The November 2026 preview update, KB5132057, introduced revisions above 9999 for 26H2 and 25H2. The December security update, KB5135566, is the first security update to do it for 24H2 as well, with builds such as 26100.10248, 26200.10248 and 26300.10248. That means a lot more devices cross the line this month, including the ones that only take security updates.

## Why it breaks

An Intune compliance policy for Windows can have a **Maximum OS version** setting. Microsoft's documentation says devices on a later version than the maximum are blocked from organization resources, and the user is told to contact IT. The value is entered in the format major.minor.build.revision.

Some admins set this to stop a new Windows build getting onto devices before it has been tested. A common way to write it is to cap the build and put 9999 in the revision, for example 10.0.26200.9999, because nobody expected a revision to get that high. Microsoft gives that exact example in its message center post. A device on 10.0.26200.10248 is now greater than that maximum, so the device is blocked even though it is on the same build family.

The same assumption can hide in other places, such as device filters, scripts that compare version numbers, reports and security tools from other vendors. Microsoft says its update behavior has not changed, and you do not need to change your Windows update policies. The fix is in the places that read the version number.

## What you need

* Access to the Microsoft Intune admin center with permission to edit compliance policies and filters.
* A list of the build and revision numbers on your devices. The fastest source is the device list in Intune with the OS version column.
* Time to talk to the owners of any scripts or tools that read the Windows version.

## The steps, in order

1. **Confirm the pattern before changing anything.** In the Intune admin center, open the noncompliant devices report and look at the OS version of the devices that are failing. If they are all on a revision with five digits, such as 26100.10248, you are in the right place. If they are on four digit revisions, the cause is something else.

<span class="path">Devices > Monitor > Noncompliant devices</span>

2. **Check the device from the device itself.** Open a command prompt on one affected device and run `ver`. Microsoft's documentation uses this command to find the value for the policy. Write the full version down, for example 10.0.26200.10248.

3. **List your Windows compliance policies.** Open the compliance policies list and filter to the Windows 10 and later platform. You are looking for any policy that has a value in the **Maximum OS version** setting.

<span class="path">Devices > Compliance > Policies</span>

4. **Open each one and read the Device Properties section.** Look at **Minimum OS version**, **Maximum OS version** and **Valid operating system builds**. Note any maximum that ends in 9999, because that is the one that fails now.

5. **Decide what the maximum is for.** If it exists to hold back a build you have not tested yet, you probably still want it. If it was set years ago and nobody remembers why, remove it. If you cannot find the reason, ask whoever owns the compliance baseline before you remove anything.

6. **Raise the revision, or use a range.** Microsoft says to update the value to the highest your solution supports. The documentation says each field can be up to 65535, so a revision of 65535 gives you plenty of room. For example, change 10.0.26200.9999 to 10.0.26200.65535. If you prefer to be exact, use **Valid operating system builds** instead and define a minimum and maximum for each build family you support.

7. **Check the minimum value too.** A minimum is less likely to break, but compare it with the new numbers on your devices. A policy that says the minimum is 10.0.26100.9999 would now mean something different from what the author intended, because revisions above that exist.

8. **Look for other places that compare versions.** Check these and note any that use a fixed four digit limit.
   * Device filters used in policy and app assignments.
   * Conditional Access policies that depend on compliance. They are affected only through the compliance result, so fixing the policy fixes them.
   * Remediation and platform scripts that compare the version.
   * Reports and dashboards, including exports to other tools.
   * Security, inventory and monitoring tools from other vendors. Microsoft recommends confirming with your solution providers that they support five digit revisions.

9. **Check how your scripts compare versions.** A script that compares the version as text can decide that 10248 is smaller than 9999, because text comparison goes character by character. In PowerShell, convert both sides to a version object before comparing, for example `[version]'10.0.26200.10248' -gt [version]'10.0.26200.9999'`. This is a common mistake and easy to fix.

10. **Pilot the change.** Save the policy change to a pilot group first, or assign a copy of the policy to a small group of affected devices. Wait for the devices to sync, or trigger a sync from the Company Portal or the device in Intune.

11. **Roll it out and tell the service desk.** Once the pilot devices report compliant, apply the change to the real policy and let the service desk know. Users who were blocked can regain access after the next compliance check, which can take a little while.

## Verify it worked

* **The devices report compliant.** Open the device in Intune, go to its compliance status and check that the Maximum OS version setting now shows as compliant.
* **The noncompliant list is shrinking.** The count in the noncompliant devices report should fall back as devices check in.
* **Users can get in.** Ask one of the affected users to open Outlook or Teams, or test with a pilot account on a device with a five digit revision.
* **Scripts behave.** Run your version comparison scripts against a device on a five digit revision and check the results match what you expect.

## Roll back

If you changed a compliance policy and want to undo it, open the policy and restore the previous values from your notes. This is the reason to write down the old values in step 4. Keep a copy of the old numbers before you edit, because the policy page only shows the current values.

If you used a pilot copy of the policy, unassign it and the original policy takes over again. Remember that restoring a maximum with 9999 as the revision will block those devices again, so only roll back if you have a specific reason. A temporary, safer alternative is to keep the new, higher limit and rely on your update rings to control which builds reach devices.

## Why Microsoft chose to do this

Build revisions are just a counter, and they have been climbing for years as cumulative updates and previews kept adding to them. At some point they were always going to pass 9999. The warning gives you time to find the old assumptions, and the good news is that the fix is small, one value in a policy for most people.

If you only do one thing today, open your Windows compliance policies and search for 9999. It takes five minutes and could save you a morning of tickets.

<div class="refs" markdown="1">

**References**

1. [Windows message center on Microsoft Learn](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)
2. [Windows compliance settings in Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-security/compliance/ref-windows-settings)
3. [Microsoft support article for KB5135566, 8 December 2026](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5135566-windows-11-24h2-25h2-26h2-security-update)

</div>
