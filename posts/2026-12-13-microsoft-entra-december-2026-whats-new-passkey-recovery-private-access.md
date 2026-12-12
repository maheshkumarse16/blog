---
title: "Microsoft Entra December 2026 update, the six changes that matter if you run Windows devices"
date: 2026-12-13
author: Mahesh
type: What's new
description: "Microsoft's December 2026 Entra update is long and most of it is in preview. The items that matter to endpoint teams are passkey registration during account recovery, hard deletion protection, private access to domain resources before Windows sign in, Edge for Business private app access, the Identity Risk Reduction Agent and the new agent controls. What each one does, its status and what to try."
tags: [Entra ID, Windows 11, Intune, Defender]
---

Every month Microsoft publishes a long list of Entra announcements, and every month I read it looking for the ones that change how devices and users behave. This month the list is full of agent and AI controls, but hidden in it are some changes that matter much more to a normal Windows estate.

I read Microsoft's December 2026 Entra post and picked out the items I would actually look at. Almost everything here is **public preview**, so treat it as something to test, not something to roll out to everyone.

## 1. Passkey registration during account recovery

Public preview. After a user proves who they are during recovery, they can register a passkey in the same session. On supported devices this does not need a **Temporary Access Pass**. Microsoft also says the recovery flow can be protected with Conditional Access.

This matters because recovery is where many password free rollouts fall apart. People lose a phone, get locked out and the helpdesk ends up issuing a temporary code, which is exactly the process attackers like to imitate. A recovery path that lands on a passkey is a better outcome.

**What to try.** If you are moving users to passkeys, test the recovery flow with a pilot group and compare it to your current helpdesk process.

## 2. Hard deletion protection

Public preview. Critical Entra objects cannot be permanently deleted for **seven days** after they are soft deleted. That gives you time to notice and restore something that should not have gone.

If you have ever seen a cleanup script or an automation remove the wrong objects, you will understand why this is useful. It is a safety net rather than a feature people will notice day to day.

## 3. Private resources before Windows sign in

Public preview, as part of Entra Private Access. Windows devices can reach approved private resources, such as domain controllers, before a user has signed in. Microsoft says this supports the sign in itself, Group Policy processing and changing an expired password.

This is the one I find most interesting for hybrid estates. The classic problem is a remote laptop with an expired password or a cached sign in that cannot reach a domain controller until a VPN connects, and the VPN needs a signed in user. Anything that closes that loop is worth a close look. Setup is covered by a device access profile guide that Microsoft links from the post.

**What to try.** Use a test device that is off the corporate network, and check sign in, an expired password change and Group Policy refresh.

## 4. Edge for Business private app access

Public preview. Users sign in to the Edge for Business work profile, even on a personal device, and reach private web apps through Entra Private Access. No Global Secure Access client is needed. Microsoft positions it as an alternative to a VPN for unmanaged Windows and Mac devices.

This is relevant for contractors and bring your own device. It is also a good reason to check your Edge for Business profile settings and Conditional Access conditions, because that browser profile is becoming the access point.

## 5. Identity Risk Reduction Agent

Public preview. It reviews sign in patterns, your Conditional Access policies and identity risk, then recommends protections. Microsoft says administrators stay in control and approve what it suggests. Two examples from the post.

* **Credential phishing risk.** It checks whether privileged users are ready for phishing resistant sign in, such as passkeys, and recommends a Conditional Access policy that requires it. Emergency access accounts are excluded, and the policy starts in report only mode.
* **Attack paths.** It uses detections such as device code phishing and adversary in the middle attacks to find targeted users that no Conditional Access policy covers. With approval it can create report only policies, and Microsoft says it does not modify policies you created yourself.

Licensing and setup details are not given in the post, so check the linked documentation before planning.

## 6. Controls for AI agents

Most of the length of this month's post is about agents, and a few items are worth knowing even if you are not using agents yet.

* **Local agent discovery** (public preview). Finds about 60 types of agents running on employee devices and gives each one an agent identity. This one needs Defender and Global Secure Access.
* **Agent lifecycle policies** (generally available). Rules for sponsor reconfirmation, minimum sponsor counts and inactivity, so agents with no owner can be flagged and disabled automatically. It needs Agent 365 with Entra ID P1 or Microsoft 365 E7.
* **Conditional Access for assistive agents** (public preview). Separates a person from the local agent acting for them, so a risky agent can be blocked while the employee keeps working.
* **MCP firewall** (public preview). Policies for MCP servers, tools and connections through Entra Internet Access.
* **Microsoft MCP Server for IT Admins** (generally available). Lets approved tools query and automate tasks across Entra, Purview and Intune.

If staff are already running agents on their laptops, local discovery is a good way to see what is out there before you write a policy.

## What I would do this week

* Pick one preview item that matches a real problem you have, most likely passkey recovery or private access before sign in, and run a small pilot.
* Leave report only on for anything the Identity Risk Reduction Agent proposes until you understand what it would change.
* Check licensing for anything on the agent side before you promise it to anyone.
* Remember that preview features can change or disappear, and do not build a production process on them.

<div class="refs" markdown="1">

**References**

1. [What's new in Microsoft Entra, December 2026 on the Microsoft Entra Blog](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/whats-new-in-microsoft-entra-december-2026/4556459)
2. [Microsoft Entra releases and announcements on Microsoft Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new)

</div>
