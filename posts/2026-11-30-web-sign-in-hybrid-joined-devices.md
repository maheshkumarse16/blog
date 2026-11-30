---
title: "Passwordless sign in at the Windows lock screen now works on hybrid joined devices. How to turn on web sign in with Intune"
date: 2026-11-30
author: Mahesh
type: How to
description: "Web sign in used to be for Microsoft Entra joined devices only. Microsoft has now extended it to Microsoft Entra hybrid joined devices, so users can sign in at the lock screen with a passkey, a security key or a Temporary Access Pass and still reach on premises file shares. What it is, what you need and how to switch it on with the Settings catalog."
tags: [Entra ID, Intune, Windows 11]
---

For years, hybrid joined devices have been the awkward middle child of passwordless. Entra joined devices got the new sign in options first, and hybrid estates, which are still most enterprise estates, were told to wait. Web sign in was one of those features.

That has now changed. The November 2026 preview update, **KB5132057**, says "Web sign in is now supported on Microsoft Entra hybrid joined devices, in addition to Microsoft Entra joined devices." At the lock screen, users can sign in without a password using a FIDO2 security key, a passkey on their phone or a **Temporary Access Pass**. After they sign in, Windows gets a Kerberos ticket, so on premises file shares and internal sites keep working.

If you run a hybrid estate, this is the feature that makes a few long standing headaches much easier, especially new starters and lost credentials.

## What web sign in is

Web sign in is a credential provider on the Windows lock screen. Instead of typing a password, the user selects **Web sign in** and signs in through a web based flow against Microsoft Entra ID. Microsoft lists these main uses.

* **Passwordless sign in** before Windows Hello for Business is set up, for example with Microsoft Authenticator.
* **Temporary Access Pass**, to set up Windows Hello for Business or a security key on a new device, or to recover when a key is lost and the user does not know a password.
* **Windows Hello for Business PIN reset** with a more reliable flow.
* **Federated sign in** for organisations federated with a SAML identity provider that is not Microsoft.

The new starter case is the one I like most. Give a new user a Temporary Access Pass, and they can sign in to a hybrid joined laptop on day one, set up Windows Hello for Business and never be given a password at all.

## What you need

* **Windows 11 with the right update.** Microsoft Learn lists hybrid joined support from Windows 11 24H2 with the November preview update. KB5132057 itself is for 25H2 and 26H2. If you only deploy security updates, the change reaches you through the December security update.
* **Microsoft Entra hybrid joined or Entra joined devices.** Devices joined only to on premises Active Directory are not supported.
* **An internet connection at sign in.** Web sign in does not use cached credentials, so it cannot work offline.
* **Supported editions.** Pro, Enterprise, Education and Pro Education.
* **The credential you want to use** enabled in Entra ID authentication methods, such as Temporary Access Pass or passkeys.

## The steps, in order

1. **Turn on the authentication methods first.** In the Microsoft Entra admin center, check that the methods you plan to use, such as Temporary Access Pass and passkeys (FIDO2), are enabled for your pilot users.

<span class="path">Entra ID > Authentication methods > Policies</span>

2. **Check the pilot devices are on a supported build.** On each device, confirm the version and that the November preview, or a later update, is installed. A device without it will not show web sign in on a hybrid join.

```powershell
(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion').DisplayVersion
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 3
```

3. **Confirm the join type.** Run `dsregcmd /status` and check that **DomainJoined** and **AzureAdJoined** are both **YES**, which is what a hybrid joined device looks like.

4. **Create a Settings catalog policy.** In the Intune admin center, create a new Windows configuration policy using the Settings catalog.

<span class="path">Devices > Windows > Configuration > Create > New policy > Settings catalog</span>

5. **Add Enable Web Sign In.** Search the **Authentication** category, add **Enable Web Sign In** and set it to **Enabled**.

6. **Add the allowed URLs if you federate.** If users sign in through a non Microsoft identity provider, add **Configure Web Sign In Allowed Urls** with the domains the sign in flow needs. If you only use Entra ID, you can leave this out.

7. **Add webcam access only if you need it.** If your sign in flow uses the camera, add **Configure Webcam Access Domain Names**. Most organisations will not need this.

8. **Consider the preferred domain name.** The **PreferredAadTenantDomainName** setting lets users type just their user name, without the domain, which makes the lock screen flow faster. It is optional.

9. **Decide which credential provider shows first.** Once web sign in is enabled, Microsoft says it becomes the **default credential provider for new users**. If you would rather users see the PIN or password tile first, set the **DefaultCredentialProvider** policy as well.

10. **Assign the policy to a pilot group.** Start with a small group of devices or users, including the help desk team, because they will be the first to support it.

11. **Test the new starter flow.** Create a Temporary Access Pass for a test user, sign in on a pilot device with **Web sign in**, set up Windows Hello for Business and sign out. Then sign back in with the new PIN.

12. **Test on premises access.** While signed in through web sign in, open an on premises file share and an internal website. These should work without any extra prompt, because Windows gets a Kerberos ticket after sign in. Run `klist` to see the tickets.

13. **Widen the assignment.** Once the pilot is clean, extend the policy, and update your new starter and lost credential processes to use it.

## Verify it worked

* **The tile appears.** The lock screen on a pilot device shows the **Web sign in** option.
* **Sign in works.** A test user can sign in with a Temporary Access Pass or a passkey, with no password.
* **On premises access works.** The user can open on premises shares and sites, and `klist` shows Kerberos tickets.
* **Help desk is ready.** The service desk knows how to issue a Temporary Access Pass and how to guide a user through the web sign in screen.

## Roll back

Set **Enable Web Sign In** to disabled, or remove the policy assignment, and the web sign in option disappears from the lock screen after the next sync. Users go back to their usual sign in options. Windows manages a hidden local account named **WsiAccount** for web sign in, and Microsoft says it is enabled only during web sign in and disabled afterwards, so there is nothing to clean up by hand.

## Where it helps most

* **New starters.** Ship a hybrid joined laptop, send a Temporary Access Pass on the first morning, and the user sets up Windows Hello for Business without ever knowing a password.
* **Lost security keys.** A user who has lost their key and never used a password can get back in with a Temporary Access Pass from the service desk.
* **Shared support devices.** Service desk staff can sign in to a device with their own passwordless credential rather than a shared account.

## Things to know before users find them

* **No offline sign in.** If the device has no internet, web sign in shows a message saying it does not look like the device is connected. Microsoft's known issue is that **Back to sign in** does not return to the lock screen. Press **Ctrl+Alt+Delete** instead.
* **Users disappear from the user list.** After a user signs out, they are not shown in the user selection list, which can confuse people who are used to clicking their own name.
* **To leave the flow**, users press **Ctrl+Alt+Delete** to get back to the lock screen.

For hybrid estates, this closes one of the last gaps between hybrid and Entra joined devices at the lock screen. The new starter flow with a Temporary Access Pass alone is worth the pilot.

<div class="refs" markdown="1">

**References**

1. [Microsoft support article for KB5132057, the November 2026 preview update](https://support.microsoft.com/en-us/help/5132057)
2. [Microsoft Learn on web sign in for Windows](https://learn.microsoft.com/windows/security/identity-protection/web-sign-in)
3. [Microsoft Learn Authentication Policy CSP](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-authentication)

</div>
