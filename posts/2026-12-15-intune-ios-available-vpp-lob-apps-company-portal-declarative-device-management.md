---
title: "Available iOS apps not showing in Company Portal? The declarative device management detail Intune admins miss"
date: 2026-12-15
author: Mahesh
type: How to
description: "Intune now lets iPhone and iPad users install declarative device management apps from Company Portal when they are assigned as Available for enrolled devices. How to assign VPP and line of business apps this way, the one requirement that makes apps silently not appear, the limits that catch people out, how to verify it and how to roll back."
tags: [Intune, iOS]
---

Here is a ticket that will land on your desk sooner or later. You assigned an iOS app as **Available for enrolled devices**, the assignment shows as successful in Intune, and the user opens Company Portal and sees nothing. No error, no clue, just an empty Apps tab.

If your apps are managed through declarative device management, there is a specific reason this happens. Microsoft added support for it in the week of 30 November, and there is one requirement that is easy to read past. I went through the Intune release notes and the Microsoft documentation for VPP and line of business apps, and this is what I found.

<figure>
<img src="/images/2026/12/ios-ddm-company-portal-requirements.svg" alt="Three requirements for declarative device management apps to appear in Company Portal" width="760" height="300">
<figcaption>All three pieces must be in place. The Company Portal requirement is the one that gives no error.</figcaption>
</figure>

## What changed

The iOS and iPadOS Company Portal app now supports apps managed through **declarative device management (DDM)** that are assigned as **Available for enrolled devices**. That covers both Apple volume purchased (VPP) apps and line of business (LOB) apps. You assign the app to a **user group**, and users choose and install it from the **Apps** tab in Company Portal.

The important line in Microsoft's note is this one. **The iOS and iPadOS Company Portal app itself must be configured as a DDM managed app** for available DDM app assignments to show up. That applies to both VPP and LOB apps.

So if the apps are DDM managed but Company Portal is still on the older MDM path, the apps do not appear. That is the empty Apps tab.

## What you need

* Intune admin rights for apps, and access to Apple Business to manage tokens.
* Devices on **iOS or iPadOS 18 or later**. Microsoft says DDM requires version 18, and earlier versions must use MDM.
* For VPP apps, a location token whose **management type** is set to DDM.
* For LOB apps, an .ipa file of up to 2 GB and a valid provisioning profile.
* A **user group** for the assignment. For VPP apps the Available intent works only with user groups, not device groups.

## How to set it up

The numbered steps below cover a VPP app. LOB differences follow after them.

1. In the Intune admin center, find your Apple VPP token in the app management settings. The menu names change between releases, so search for "Apple VPP tokens" if you cannot see it.
2. Check the token's **management type**. It is set per token and is either MDM or DDM. Microsoft says you cannot move an existing token to DDM by uploading it again. You have to create a new token in Apple Business for DDM.
3. Add the new DDM token to Intune and let it sync. Intune syncs with Apple once a day by default, and you can start a manual sync.
4. Make sure the apps you want are purchased in Apple Business with enough licenses. Oversubscription is allowed, but extra members fail license assignment, and Intune raises an alert when 50 percent or more of the licenses are used.
5. Confirm the iOS and iPadOS Company Portal app is deployed as a DDM managed app. Microsoft's note states the requirement but does not give the steps in that entry, so check how Company Portal is deployed in your own tenant and match it to the DDM token.
6. Open **Apps**, then **All apps**, select the VPP app and go to **Properties**, then **Assignments**.
7. Under **Available for enrolled devices**, add your **user group**.
8. Choose the license type. New assignments default to **device** licensing. Device licensed apps install through device management and users cannot install them from the App Store by hand. User licensing uses one license for up to five devices on the same personal Apple Account.
9. Save the assignment and wait for the next device check in. On a test device, open Company Portal, go to the **Apps** tab and look for the app.
10. Tap the app, install it and confirm it opens.

For an LOB app the flow is nearly the same.

* Go to **Apps**, **All apps**, **Create**, choose **iOS/iPadOS** and **Line of business app**, and select your .ipa.
* Fill in the app information and choose **DDM** as the management type. The default is MDM.
* Assign it to a user group as **Available for enrolled devices**.
* Required and Available assignments cannot target the same Entra group. Use two groups with the same members if you need both.

## Limits that catch people out

These come straight from Microsoft's documentation, and several explain "why is this not working" tickets.

* **DDM needs iOS 18 or later.** Older devices need MDM, so they will not show DDM apps.
* **Apps using the Intune App SDK can only use MDM.** App configuration policies also work only with MDM based apps. If an app depends on either, keep it on MDM.
* **User Enrollment is different.** Company Portal does not show device licensed apps on User Enrollment devices, because only user licensed apps can be installed there.
* **Switching Required to Available stops automatic updates** for apps already installed. The user has to install the app again to resume them.
* **Available LOB apps only auto update** if the user installed them from Company Portal and the assignment stays in place.
* **Removing an assignment does not free the license.** You have to change it to **Uninstall** to reclaim it. Deleting a device from Intune also does not reclaim licenses.
* **Tokens last a year.** Renew them by downloading a fresh one from Apple Business and uploading it. A token shows as invalid if the managed Apple Account changes or expires.
* A location token can be used with only one MDM, and only one Intune tenant, at a time.

## How to verify it worked

Do this on a pilot device before telling anyone.

1. On the device, confirm iOS or iPadOS 18 or later and that it is enrolled.
2. Open Company Portal, go to **Apps** and confirm the available app is listed.
3. Install it and wait for the status to change.
4. In Intune, open the app and check **Device install status** for that device. DDM adds near real time app status reporting, so this should update quickly compared with MDM.
5. If the app is missing, check three things in order. Is the assignment to a **user group**, not a device group? Is the device on iOS 18 or later? Is Company Portal itself DDM managed? The last one is the easiest to miss, since it gives no visible error.

## How to roll back

If the DDM approach causes trouble, go back in small steps.

* For one app, remove the **Available** assignment and then set **Uninstall** if you want the license reclaimed. Removing the assignment alone does not release it.
* For a whole token, keep the old MDM token in place until the DDM one is proven. You cannot convert one to the other, so having both gives you a clean way back.
* For LOB apps, change the management type back to MDM on the app and reassign it.
* Remember that changing a Required app to Available stops automatic updates on devices that already have it.

I would not delete a token to roll back. Microsoft warns that Intune cannot revoke licenses after a token is deleted.

## My take

This is a useful change if you already moved to DDM, because users can finally pick their own apps the way they do on MDM. The risk is the silent failure. Put the Company Portal requirement in your build notes and your help desk checklist. If an available app is missing, that is the first thing to ask.

<div class="refs" markdown="1">

**References**

1. [What's new in Microsoft Intune](https://learn.microsoft.com/en-us/intune/whats-new/)
2. [Manage Apple volume purchased apps](https://learn.microsoft.com/en-us/intune/app-management/deployment/manage-vpp-apple#assign-a-volume-purchased-app)
3. [Manage iOS/iPadOS volume purchased apps in Microsoft Intune](https://learn.microsoft.com/en-us/mem/intune/apps/vpp-apps-ios)
4. [Add an iOS/iPadOS line of business app](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-lob-ios)

</div>
