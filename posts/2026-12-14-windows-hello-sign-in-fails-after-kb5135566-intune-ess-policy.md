---
title: "Windows Hello stopped working after the December update? Check this one Intune policy first"
date: 2026-12-14
author: Mahesh
type: Known issue
description: "Microsoft has confirmed that the December 2026 security update KB5135566 can stop Windows Hello face, fingerprint and PIN sign in on Intune managed Windows 11 devices that use the EnableESSwithSupportedPeripherals policy. What is affected, why it happens, how to check your devices, what is still unknown and what to do while the fix is pending."
tags: [Windows 11, Intune, Entra ID]
---

If users have been telling you since last week that they cannot sign in with their face, their fingerprint or even their PIN, do not start by reimaging anything. Microsoft has now confirmed a known issue with the December update, and it only hits a specific group of devices. Checking one Intune setting tells you quickly whether you are in that group.

I pulled together what is public so far. Some details are still missing, and I will point out where.

<figure>
<img src="/images/2026/12/windows-hello-ess-issue-scope.svg" alt="Scope of the Windows Hello issue, from Windows 11 with KB5135566 to Intune managed devices with the ESS policy" width="760" height="300">
<figcaption>How narrow the confirmed scope is. Devices outside the ESS policy are not described as affected.</figcaption>
</figure>

## What Microsoft has confirmed

After installing the December 2026 security update **KB5135566**, some users cannot sign in with Windows Hello using facial recognition, fingerprint or PIN.

The scope, as reported, is narrow. It affects **Windows 11 devices managed with Intune that have the policy `EnableESSwithSupportedPeripherals` turned on**. Devices without that policy are not described as affected.

Microsoft's explanation is that a recent change to the **Enhanced Sign in Security (ESS)** requirements stopped some biometric devices that used to be supported from working correctly. The incident is tracked as **MO1587500** in the Microsoft 365 admin center under Health, Message center.

The status when I checked on 14 December is this.

* Microsoft is validating a possible workaround with some affected users.
* A permanent fix is being worked on.
* No release date has been announced.

I could not open the advisory itself, so the incident details above come from news coverage of it. Before you act on anything in this post, look at MO1587500 in your own admin center. It is the authoritative text and it may have been updated since.

## Why ESS matters here

ESS adds protection to Windows Hello biometric data. Virtualization based security isolates the face and fingerprint matching, and TPM 2.0 protects the keys and the channel. It needs a sensor that supports ESS, drivers that are ESS compatible and, for face sign in, firmware set up by the manufacturer.

Per Microsoft's documentation, with ESS on, sensors that do not support it are not enumerated by the biometric framework, so they cannot be used to sign in. External camera modules are not supported with ESS at all. That is the background to this incident. The ESS requirements changed, and some hardware that passed before is no longer accepted.

The policy named in the advisory is the one that turns ESS on for supported peripherals, which is why Intune managed devices using it are the ones in scope.

## How to check whether you are in scope

1. Open the Intune admin center and go to **Devices**, then **Configuration**.
2. Search your profiles for **Enhanced Sign in Security**, or for the setting name `EnableESSwithSupportedPeripherals`. It may sit in a settings catalog profile or in a baseline.
3. Open the profile and confirm the setting is enabled.
4. Check the **assignments** to see which groups receive it.
5. Compare that list with the devices where users report the problem. Look at the update history for KB5135566.

If the affected users are on devices outside that group, your problem is probably something else, and a different check is needed. The PIN failing too on some devices matters, because it suggests the failure is wider than the camera or fingerprint reader.

## What you can do while waiting

* **Do not push KB5135566 to rings that use this policy** until you have confirmed a fix, if you have not yet deployed it. In Intune you can pause the quality update ring or lengthen the deferral for the group. This is the safest step, and it only costs you some delay on a monthly update.
* **Keep a working sign in route for users.** Make sure password sign in and your recovery path work. Windows Hello for Business setups with a Temporary Access Pass in Entra can help you get users back in.
* **Test on a pilot group** before widening any change, and note the hardware models, because the problem looks tied to specific biometric devices.
* **Do not copy workarounds from forums.** Turning ESS off can bring non compliant sensors back, and Microsoft documents that option, but it also removes the isolation ESS gives you. Treat that as a security decision and do it on purpose, not as a quick fix.

## How to verify your device is healthy

On a test device, open Event Viewer and go to **Applications and Services Logs, Microsoft, Windows, Biometrics, Operational**. Event ID **1108** tells you whether the sensor is running isolated, which means ESS is active, or in a normal system process. Compare an affected model with a working one.

## How to roll back

Rolling back is the last resort. If a device is stuck and the user cannot sign in at all, uninstall the update from Settings, Windows Update, Update history, Uninstall updates. For a fleet, use the Intune update ring to pause and uninstall, and plan for a rollback only after the user has signed in with another method. Remember the December security fixes will be removed from that device too, so put it back as soon as Microsoft ships the fix.

## What I do not know yet

Microsoft has not said which sensors or models are affected, what the workaround is or when the fix lands. I will update this post when MO1587500 changes. If you have seen this on a particular model, check the advisory first and then tell Microsoft through your support case so it is counted.

<div class="refs" markdown="1">

**References**

1. [Windows Hello Enhanced Sign in Security](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/windows-hello-enhanced-sign-in-security)
2. [December 8, 2026, KB5135566 (OS Builds 26300.10248, 26200.10248 and 26100.10248)](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/12/kb5135566-windows-11-24h2-25h2-26h2-security-update)
3. Microsoft 365 admin center, Health, Message center, incident MO1587500
4. [December 2026 Patch Tuesday is out](/2026/12/09/december-2026-patch-tuesday-kb5135566/)

</div>
