---
title: "Intune policy shows Not applicable on your AVD session hosts? Here is what multi session really supports and how to set it up properly"
date: 2026-12-13
author: Mahesh
type: How to
description: "Managing Azure Virtual Desktop multi session hosts with Intune works, but only for a defined set of policies, apps and scripts. Enrollment for Entra joined and hybrid joined hosts, the Enterprise multi session filter in the settings catalog, device scope versus user scope, what compliance supports, why update rings do not apply and how Microsoft recommends you patch. With verify and roll back steps."
tags: [AVD, Intune, Windows 11, Entra ID]
---

If you manage Azure Virtual Desktop with Intune, you have probably hit this. You build a perfectly good configuration profile, assign it to the session hosts and the status says **Not applicable**. Or you create an update ring and nothing happens. Or you cannot find the host in Intune at all.

None of that is a bug. Windows Enterprise multi session is managed differently from a normal Windows 11 laptop, and Intune supports only part of what you can do on a physical device. I read Microsoft's Intune guidance for multi session and its update management guidance for session hosts, and this post is the practical version. It covers how to enrol the hosts, what you can configure and what to do about updates.

## The short version

* Enrolment works for **Entra joined** and **hybrid joined** hosts. Entra Domain Services joined hosts are not supported.
* Use the **settings catalog** and filter by the OS edition **Enterprise multi session**. Most templates are not delivered.
* Device settings target devices and user settings target users. Mix them up and you get Error or Not applicable.
* **Update ring policies are not supported** on multi session. Microsoft recommends replacing hosts from an updated image instead of patching them in place.

## What you need

* A **pooled** host pool, created through an Azure Resource Manager template, in the same tenant as Intune. Microsoft says personal host pools of Windows client multi session are not supported.
* The Azure Virtual Desktop agent version **1.0.2944.1400 or later** on the session hosts.
* Valid licences for Azure Virtual Desktop and for Intune.
* Rights to create configuration profiles and groups in Intune, and to edit the host pool in the Azure portal.
* A session host image that has **not** been enrolled before you capture it. Microsoft does not support cloned images that were already enrolled.

## The steps, in order

1. **Check your hosts fit the supported scenario.** Windows Enterprise multi session in Azure Virtual Desktop is supported, including Azure Government. Citrix and VMware hosts are not, and neither is more than one MDM provider. If a host is joined to Entra Domain Services, it cannot be managed this way.

2. **Pick the enrolment method.** For Entra joined hosts, turn on **Enroll the VM with Intune** in the Azure portal when you deploy the host pool. For hybrid joined hosts, enrol through an Active Directory Group Policy for automatic MDM enrolment set to use **device credentials**, or use Configuration Manager co management.

3. **Do not clone an enrolled image.** Capture your golden image before it enrols, then let each new host enrol on its own. A cloned image that is already enrolled leads to error **0x8007064c**, which means already enrolled.

4. **Create a device group for the session hosts.** Use a group that contains the hosts, either static or dynamic. A rule based on a naming prefix works well, for example `device.displayName -startsWith "avd-"`. You will use this group for device policies, apps and compliance.

5. **Create a configuration profile with the settings catalog.** In the Intune admin center go to Devices, By platform, Windows, Manage devices, Configuration, Create, New policy, and choose Windows 10 and later with the Settings catalog. In the settings picker, add the filter **OS edition** equal to **Enterprise multi session**, and only pick settings that show up.

6. **Know which templates work.** Microsoft supports only a few templates for multi session. They are trusted certificates, SCEP certificates, PKCS certificates and a device tunnel VPN. Any other template will show Not applicable, so use the settings catalog for everything else.

7. **Keep device scope and user scope apart.** A device based profile can target only devices, and a user based profile can target only users. If you target the wrong thing, the status is Error or Not applicable. Settings catalog policies with a user scope, user certificates and PowerShell scripts that run in user context are the supported user scope items.

8. **Create compliance policies for devices only.** Assign them to your host group, not to users. Microsoft lists the supported settings, which include minimum and maximum OS version, valid OS builds, password settings, Defender antimalware, firewall, antivirus, real time protection and the Defender risk score. Anything else shows Not applicable. Conditional Access works with both user and device configurations.

9. **Deploy apps in the system context, to devices.** The assignment intent must be **Required** or **Uninstall**, because Available is not supported. Web apps always run in user context and will not apply. RemoteApp and MSIX app attach are not supported. If a system context Win32 app depends on, or supersedes, a user context app, it will not install, so keep all dependencies in the same context.

10. **Target scripts at devices.** In the script settings, **Run this script using the logged on credentials** set to No runs as system, and Yes runs as the user.

11. **Plan updates differently.** Do not create an update ring for these hosts. Quality update settings are available in the settings catalog under the Windows Update for Business category, after you apply the multi session filter. They include active hours, deferral, deadline and grace period settings. Microsoft's update guidance goes further, as covered in the next section.

12. **Do not expect remote actions.** Autopilot reset, BitLocker key rotation, Fresh Start, remote lock, reset password and wipe are not available for these hosts. Autopilot and the enrolment status page are also not supported for multi session.

## About updates, the part people get wrong

This is where most of the confusion comes from, so here is how I read it.

Microsoft's Intune page says update ring policies are not supported and points you to the settings catalog for quality updates. The Azure Virtual Desktop update page then goes further and shows how each method fits multi session.

* **Session host update** and **Azure Compute Gallery** images are marked as **recommended** for monthly and feature updates.
* **Configuration Manager** is supported.
* **Windows Update** is marked as **not recommended**.
* **Windows Autopatch** (Windows Update for Business) and **Azure Update Manager** are marked as **not supported**.
* **Hotpatch** is not supported for multi session.
* **In place upgrades** with Setup or an ISO are not supported.

Microsoft's reasoning is that pooled environments do better when you update the image, publish a new version, deploy fresh hosts, drain the old ones and remove them. That gives consistent hosts and an easy rollback. The trade off, which Microsoft states, is that anything saved on a host's local storage is lost when it is replaced, so keep user data in FSLogix profiles or other storage.

If you use the settings catalog quality update settings, treat them as a stop gap and not as your main patching method. For a new design, plan on image based servicing.

## Verify it worked

* **The host is in Intune.** Open Devices, All devices and search for a session host. It should show as enrolled and not stuck in a pending state.
* **Enrolment is visible on the host.** Run `dsregcmd /status` on the session host and check the device is joined and that an MDM URL is present.
* **Profile status is sensible.** Open your configuration profile and look at the per device status. Succeeded is what you want. For anything marked Not applicable, check whether it is a template, a setting or a user scope mismatch.
* **Compliance reports.** The device should report as compliant or noncompliant for the supported settings, not stuck in an error.
* **An app installed.** Check one required system context app on a host.

## Roll back

* **Policies.** Unassign the profile from the host group, or delete it, and then sync a host to confirm the settings revert. Test this on one host first, because not every setting returns to its old value.
* **Apps.** Change the assignment to **Uninstall** for the group if you need an app removed.
* **Enrolment.** Wipe and retire are not available, so the practical way to remove a host is to drain it, remove it from the host pool and delete the virtual machine in Azure.
* **Orphaned records.** Deleting a VM in Azure leaves its Intune device record behind. Intune tries to delete records that have been inactive for 60 days or more, but Microsoft says that is not guaranteed, so clean up stale records yourself.

## Common problems and quick answers

* **A hybrid joined host will not enrol.** Check that the policy uses device credentials, the agent is 1.0.2944.1400 or later, only one MDM provider is in play, the host is in a host pool and the pool was created from an Azure Resource Manager template.
* **A settings catalog policy fails.** Confirm the host enrolled with device credentials.
* **Edge or Office settings are missing from the picker.** Remove the multi session filter in the settings picker and search again, as Microsoft says some of these settings do not show with the filter on.
* **A new Windows 11 image.** Windows 11 version 26H2 images for multi session are available in the Azure Marketplace.

If you run into a case that is not on this list, let me know and I will add it.

<div class="refs" markdown="1">

**References**

1. [Intune for Azure Virtual Desktop multi session on Microsoft Learn](https://learn.microsoft.com/en-us/intune/solutions/azure-virtual-desktop-multi-session)
2. [Windows update management methodologies for session hosts on Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-desktop/windows-update-management-methodologies-session-hosts)
3. [What's new in Azure Virtual Desktop on Microsoft Learn](https://learn.microsoft.com/en-us/azure/virtual-desktop/whats-new)

</div>
