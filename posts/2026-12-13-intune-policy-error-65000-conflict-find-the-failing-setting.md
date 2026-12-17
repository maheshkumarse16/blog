---
title: "Intune policy stuck on Error 65000 or Conflict? Here is how to find the one setting that is actually failing"
date: 2026-12-13
author: Mahesh
type: How to
description: "Error 65000, Conflict and 0x87D1FDE8 Remediation failed are among the most searched Intune problems. Microsoft calls 65000 a general error, so the real cause is in the device log. How to read the status, use per setting status, find conflicting policies, check the Windows MDM event log, collect diagnostics from the admin center and fix the setting."
tags: [Intune, Windows 11, Entra ID]
---

You assign a policy, wait, and the report says **Error 65000**. Or it says **Conflict** and does not tell you with what. Or the Windows device shows 0x87D1FDE8 and a short phrase, Remediation failed, which sounds serious and explains nothing.

These are some of the most searched Intune problems, and for good reason. The status in the admin center tells you that something failed, not what. I went through Microsoft's own documentation on policy status, error codes and diagnostics to put together a process that works every time, from the report down to the one setting that is wrong.

<figure>
<img src="/images/2026/12/intune-policy-errors-one-method.svg" alt="Error 65000, Conflict and 0x87D1FDE8 all lead to the same method of finding the failing setting" width="760" height="300">
<figcaption>Different codes, one method. Find the setting that failed and read the device log.</figcaption>
</figure>

## What the statuses mean

Microsoft defines the profile statuses like this.

* **Succeeded.** The policy was applied.
* **Error.** The policy failed to apply, and the message usually carries an error code.
* **Conflict.** Two settings are applied to the same device and Intune cannot sort out the conflict. Microsoft says an administrator should review. The page for troubleshooting also describes it as an existing setting on the device that Intune cannot override, or two policies that set the same setting to different values.
* **Pending.** The device has not checked in with Intune yet, or it received the policy and has not reported back.
* **Not applicable.** The device cannot receive the policy, for example because the setting is for a different platform or version.

## What about 65000?

This is the important one to understand. On Microsoft's own Q&A site, a Microsoft support engineer describes 65000 as **a general error**. It is not a specific cause. Treat it as a flag that a setting failed on the device, and go to the device to find out why. That is why the same code appears for such different things, such as a device encryption setting, an attack surface reduction policy and an account setting.

In one thread, the engineer pointed to a different, more specific code in the device log. It was 0xc0000063, which usually means the referenced account does not exist. That happened when a policy tried to rename the built in Administrator account. The lesson is that the real error is in the log, and it can be completely different from what you first assume.

## What about 0x87D1FDE8?

Microsoft's list of common errors defines it as **Remediation failed**. Two nearby codes are worth knowing because they show up together.

* **0x87D1FDEE** is Not applicable because it lost in conflict resolution.
* **0x87D1FDE9** is Not applicable for this device.

Microsoft's page does not give a fix for any of these. So the same method applies. Find the setting that failed, then find out why on the device.

## What you need

* Access to the Intune admin center with permission to view devices, reports and policies.
* One affected device that you can sign in to, with local administrator rights.
* The name of the policy that shows the error.

## The steps, in order

1. **Check the basics first.** In the Intune admin center, open Troubleshooting and support, then Troubleshoot, and select the user. Look at the device. Microsoft says the Managed column should show MDM, the Intune compliant and Microsoft Entra compliant columns should show Yes, and the join type should be Workplace or AzureAD. If the last check in is more than 24 hours ago, the device has a bigger problem than the policy.

2. **Sync the device.** On a Windows device, open Settings, then Accounts, then Access work or school, select the account, choose Info and select Sync. Wait a few minutes and refresh the report. Many Pending statuses disappear here.

3. **Open the policy report.** Go to Devices, Manage devices, Configuration, and open the policy on the Policies tab. Select Device and user check in status and filter by Error or Conflict to get the list of affected devices.

4. **Use per setting status.** In the same policy, select Per setting status. It lists each setting and its status, which narrows an Error down to one line. Microsoft notes this is available for most endpoint security policies. For firewall rules and attack surface reduction rules managed through MDM, only policy level status is shown unless the devices use Defender for Endpoint security settings management.

5. **Look at the assignment failures.** Go to Devices, Manage devices, Configuration, then the Monitor tab and Configuration policy assignment failures. This shows which policies failed to assign at all.

6. **Check one device for conflicts.** Go to Devices, All devices, open the device, select Device configuration, and look for the row marked Conflict. Select the policy, and Intune shows the policies that contain the conflicting setting. Remember that the Device assignment status report can take 24 to 48 hours to reflect new assignments, so do not trust a fresh change in that report.

7. **Read the device log.** This is where the real error lives. On the affected device, open Event Viewer and go to the following path.

```
Applications and Services Logs > Microsoft > Windows > DeviceManagement-Enterprise-Diagnostic-Provider > Admin
```

Look for events that match the time of your sync. The entries contain the specific code and the setting that failed. Microsoft's support staff point to this log in almost every answer about 65000.

8. **Check enrolment health.** Open a command prompt as administrator and run `dsregcmd /status` and confirm the device shows the join state and a primary refresh token where it should. If enrolment is not healthy, settings will fail in confusing ways.

9. **Collect diagnostics remotely if you cannot reach the device.** In the Intune admin center, go to Devices, All devices, open the device and select Collect diagnostics, then Collect data. Progress is under Monitor, Device diagnostics. The data arrives in about 30 minutes, you download it from the three dots menu, and Microsoft keeps it for 28 days. It works for corporate owned Windows devices, and the device must be online and able to reach Microsoft's storage. You need a role such as Help Desk Operator.

10. **Fix the cause.** Decide which situation you are in.
    * **A real conflict.** Find the other policy with the same setting, whether it is another profile, a security baseline or an endpoint security policy. Remove the duplicate or make the values match. If the setting comes from Group Policy or a local setting, the device may be setting it as well, so check that too.
    * **A setting that cannot apply.** The device edition, version or join type may not support it. Use the log to confirm, then change the policy or the assignment.
    * **A missing dependency.** The log may show a missing account, file or feature. Fix that, as in the Administrator account example.

11. **Sync and recheck.** After the change, sync the device again and check the per setting status.

12. **Write it down.** Note the setting, the code and the cause. The same one will come back on another device group.

## Verify it worked

* **The status turns to Succeeded.** Check the per setting status for the policy as well as the overall one.
* **The log is quiet.** Open the Admin log on the device and confirm there is no new failure after the sync.
* **The setting is in effect.** Check the actual setting on the device, such as the encryption state, the password rule or the account name.
* **A second device agrees.** Pick another device from the same group and check it is clean too.

## Roll back

* **Policy edits.** If you changed a value or removed a duplicate, restore the previous value from your notes. Note the old value before you start.
* **Assignments.** Unassign the policy from the group to stop it applying, and sync a device to confirm.
* **Do not assume settings revert.** Some settings keep their last value when the policy is removed, so test on one device before you roll the change across a group.

## A short checklist for next time

* Is the device checking in, and is it enrolled properly?
* Does per setting status show one setting or many?
* Does another policy set the same setting?
* What does the device log say?
* Did you sync before you looked at the report?

If you see a code that is not in this post, tell me what it says and what the log showed, and I will add it.

<div class="refs" markdown="1">

**References**

1. [Troubleshoot policies and configuration profiles in Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-configuration/troubleshoot-policies-in-microsoft-intune)
2. [Monitor device configuration profiles in Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-configuration/monitor-device-profile)
3. [Error and status codes in Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/general/troubleshoot-company-resource-access-problems)
4. [Collect diagnostics device action in Microsoft Intune on Microsoft Learn](https://learn.microsoft.com/en-us/intune/device-management/actions/collect-diagnostics)
5. [Diagnose MDM enrollment failures on Microsoft Learn](https://learn.microsoft.com/en-us/windows/client-management/mdm-diagnose-enrollment)
6. [Getting 65000 error for multiple configurations in Setting Catalog on Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/1323868/getting-65000-error-for-multiple-configurations-in)

</div>
