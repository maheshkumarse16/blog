---
title: "Copilot's built in browser becomes the default in January. I checked what policies control it, and Microsoft names only one"
date: 2026-12-09
author: Mahesh
type: How to
description: "From early January 2027 the Microsoft Copilot desktop app opens links inside its own browser by default. Microsoft says new policies cover security, privacy, downloads and authentication, but names only BrowsingEnabled. What I found in the message center and on Microsoft Learn, where the Edge controls stop, and a step by step plan to test and control it before the rollout."
tags: [Copilot, Intune, Windows 11, macOS]
---

A few friends who run Windows estates messaged me this week with the same worry. Their web filtering, their Edge policies and their download rules are all built around Edge. If Copilot starts opening links in a browser of its own, do any of those controls still apply?

I did not want to answer from a hunch, so I went through every Microsoft message center item and Learn page I could find on the Copilot desktop app browser and checked each claim against them. This post is what I found out, what I could not confirm, and the plan I would follow before January.

## What is actually changing

The Microsoft Copilot desktop app for Windows and Mac can open the websites it shares in chat inside the app, in a pane next to the conversation. Users can open several links as tabs, resize the pane or go full screen.

Here is the timeline from Microsoft's message center.

* **19 September 2026, MC1474455.** In app browsing arrives as opt in. An admin turns it on with the **BrowsingEnabled** policy.
* **13 November 2026, MC1552386.** Copilot can read the content of the open tabs in the built in browser and use it as page context. Microsoft says this is limited to the current conversation.
* **20 November 2026, MC1560922.** In app browsing becomes **on by default**. Worldwide rollout starts in early January 2027 and should finish by the end of January. The admin action date is 3 January 2027.
* **20 November 2026, MC1562269.** Optional sync between the Copilot desktop app and Microsoft Edge. Microsoft lists passwords, personal info, settings and browsing history, and says payment info is excluded. Rollout runs from mid to late December. Users opt in themselves.
* **25 November 2026, MC1568702.** Microsoft announces new in app browsing control policies.
* **1 December 2026, MC1574669.** A New Tab flow lets users type a web address or search directly in the built in browser, without waiting for Copilot to surface a link. This rolls out from mid December to early January.

That last one matters. Until now the browser only opened links Copilot gave the user. With a New Tab, it behaves much more like a normal browser.

## What I found about the controls

This is the part my friends were really asking about, and it is thinner than I expected.

**Microsoft says the controls exist.** MC1568702 says the new policies cover security, privacy, content access, authentication and network behavior, and downloads and permissions.

**Microsoft names exactly one policy.** Every message I read names only **BrowsingEnabled**. The message says the other policies apply only when that one is enabled. It does not list the other policy names, the settings, or how they are delivered. It does not say whether Edge policies carry over, and the Microsoft Korea write up of the same message says the controls do not mean every existing browser policy is compatible.

**The Learn page I could read documents the same single policy.** The Configure Microsoft Copilot policies page describes BrowsingEnabled as "Enable browsing capabilities" with these details.

* **ADMX file.** CopilotApp.admx
* **Group Policy path.** Administrative Templates, Microsoft Copilot, Browsing
* **Registry.** `HKLM\SOFTWARE\Policies\Microsoft\Copilot`, value name BrowsingEnabled, type REG_DWORD
* **Mac.** Preference key BrowsingEnabled
* **Behavior.** If enabled or not configured, users can browse inside the app. If disabled, browsing is off.

The page lists no URL block list, no download restriction and nothing about authentication. It also does not say whether the Edge policies apply. The copy I read had been refreshed on 28 October, so check the live page, because Microsoft says documentation is coming.

**The messages contradict each other on the default.** MC1560922 says it will be on by default from January. MC1568702 describes BrowsingEnabled as off by default, and the Learn page says "enabled or not configured" means users can browse. I would not rely on any of those readings. Set the value explicitly.

**One thing is documented about data.** MC1474455 says browsing history, cookies and autofill information are stored locally, using the same approach as Edge, in a User Data folder under `%localappdata%\Microsoft\Copilot`.

So my honest answer to my friends was this. Your Edge policies are not documented to apply to the Copilot browser. Microsoft says dedicated policies are coming or are here, but has not published their names. Until it does, the one control you can count on is the on and off switch.

## What you need

* Copilot desktop app version 152 or later on Windows, which is where Microsoft lists the BrowsingEnabled policy as supported.
* A way to deploy a registry value or an ADMX policy to Windows devices, and a preference to Macs.
* A pilot device with a user who can test sign in and downloads.
* A few URLs your organization blocks in Edge, and a harmless test file to download.

## The steps, in order

1. **Find out who has the app and which version.** Open the app on a test device and check the version in its settings. The policy needs a recent version, so any device on an older build will not follow it.

2. **Decide whether you want the feature at all.** Be honest about the risk. A browser that opens inside the app, can read the page context, has its own stored cookies and autofill, and soon accepts any typed address is a browser you have not yet governed. For many organizations, off until the controls are documented is a sensible position.

3. **Set BrowsingEnabled explicitly, whatever you decide.** Because the messages disagree on the default, do not leave it as not configured. For Windows, the policy lives under `HKLM\SOFTWARE\Policies\Microsoft\Copilot`. This is the script I would use as an Intune platform script or part of a remediation. Use 0 to turn browsing off and 1 to allow it.

```powershell
$path = 'HKLM:\SOFTWARE\Policies\Microsoft\Copilot'
if (-not (Test-Path $path)) { New-Item -Path $path -Force | Out-Null }
New-ItemProperty -Path $path -Name 'BrowsingEnabled' -Value 0 -PropertyType DWord -Force
```

4. **Prefer ADMX if you manage it that way.** Import CopilotApp.admx and set Enable browsing capabilities under Administrative Templates, Microsoft Copilot, Browsing. I could not confirm a settings catalog entry for this policy, so I would not promise one.

5. **Set a pilot ring to on, and the rest to off.** Pilot users get the feature so you can see how it behaves. Everyone else stays off until you are happy.

6. **Test your blocked sites.** From a Copilot chat on a pilot device, get a link to a site your web filter and Edge policies block, then open it in the Copilot browser. Try typing the address into the New Tab once that is available. Record what happens, because this is the question my friends asked.

7. **Test downloads.** Download a harmless test file through the Copilot browser. Check whether your download restrictions, file type rules and Defender scanning react the same way they do in Edge.

8. **Test sign in.** Open an internal site and a Microsoft 365 site. Check single sign on, Conditional Access and device compliance, and watch the sign in logs in Entra to see which application and device the request comes from.

9. **Check the network path.** Look in your proxy, web filter or secure access logs and confirm the traffic from the Copilot browser shows up and is filtered. If it bypasses your inspection, that is the finding to escalate.

10. **Look at the local data.** After a test session, open `%localappdata%\Microsoft\Copilot` and see what is stored. Decide whether your device encryption and your data policies are enough, and decide whether users should sign in to sync with Edge at all, because that includes passwords.

11. **Write down the result and brief the service desk.** Say who has it, why, and who to contact. Add a calendar reminder to read the Microsoft documentation again, because the policy names are expected to arrive.

## Verify it worked

* **The registry value is present.** Run `Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Copilot'` on a device and confirm BrowsingEnabled shows the value you expect.
* **The behavior matches.** On a device set to 0, clicking a link in Copilot should open your default browser rather than the side pane. On a device set to 1, it should open in the pane.
* **Your tests are written down.** You should be able to say for each of blocked sites, downloads, sign in and network logs whether the Copilot browser respected your controls.
* **Nothing is left on default.** Every device group has an explicit value, so the January rollout changes nothing for you by surprise.

## Roll back

Set BrowsingEnabled back to its earlier value, or remove the value to return to the not configured state. Microsoft's page says the policy refreshes dynamically, so devices should pick it up without a restart, but allow time for the policy to sync. If you removed the value, remember that not configured means users can browse, so only do that if you are happy with the January default.

If you turned the feature on for a pilot and found a gap, set the pilot group back to 0 first, then raise it with Microsoft.

## What I have not verified

I want to be clear about the limits of this post. Everything above comes from Microsoft's own message center and Learn pages, and I checked the dates and policy names against them. I have not seen Microsoft publish the full list of in app browsing policies, and I have not seen it confirm whether Edge policies apply. The testing steps above are how you find out for your own estate, and I would trust your own test results over any article, including this one. If Microsoft publishes the policy names, I will update this post.

<div class="refs" markdown="1">

**References**

1. [Configure Microsoft Copilot policies on Microsoft Learn](https://learn.microsoft.com/en-us/windows/client-management/configure-microsoft-copilot-policies)
2. [Manage Copilot Chat on Microsoft Learn](https://learn.microsoft.com/en-us/copilot/manage)
3. Microsoft 365 message center, MC1474455, In app browsing in Copilot app, in the Microsoft 365 admin center under Health, Message center
4. Microsoft 365 message center, MC1560922, In app browsing will be enabled by default, in the Microsoft 365 admin center under Health, Message center
5. Microsoft 365 message center, MC1568702, Adding in app browsing control policies, in the Microsoft 365 admin center under Health, Message center
6. Microsoft 365 message center, MC1552386, Page context for open tabs, in the Microsoft 365 admin center under Health, Message center
7. Microsoft 365 message center, MC1562269, Sync between the Copilot desktop app and Microsoft Edge, in the Microsoft 365 admin center under Health, Message center
8. Microsoft 365 message center, MC1574669, New tab for the Copilot desktop app built in browser, in the Microsoft 365 admin center under Health, Message center

</div>
