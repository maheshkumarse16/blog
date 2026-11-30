---
title: "Entra at Ignite 2026: passkeys are now the default, and your AI agents are getting identities of their own"
date: 2026-11-30
author: Mahesh
type: What's new
description: "Microsoft announced more than thirty Microsoft Entra features at Ignite 2026. Passkeys by default for new accounts, Conditional Access policy plans, identity backup and recovery, guest lifecycle policies, and a long list of controls for AI agents. What each one does, where it stands, and what I would look at first."
tags: [Entra ID, Copilot, Microsoft 365]
---

Yesterday I went through what Intune announced at Ignite. Entra's list is even longer, more than thirty items in Microsoft's post, and it follows the same theme. AI agents are being treated as a new kind of identity that needs its own sign in rules, its own permissions and its own lifecycle, just like people.

As with the Intune post, I have sorted it into groups, with the real status of each item, and finished with what I would look at first. Most of it is preview, so plan pilots, not rollouts.

## Sign in and passkeys

* **Passkeys are now the default for new accounts.** Microsoft says passkeys are "now the default" sign in credential for new Entra accounts. That is a big symbolic shift away from passwords.
* **High assurance credentials (preview).** Passkeys paired with identity verification from partners, for onboarding, sensitive access and account recovery. This is aimed at the hardest moment in any passwordless rollout, which is proving who someone is when they have lost everything.
* **Secure enterprise browser for personal devices (preview).** Users on personal devices reach private apps through an Edge for Business work profile, with web and AI traffic protection, instead of needing a managed device or a VPN.

On the device side, this pairs nicely with web sign in now working on hybrid joined devices, which I covered in [the web sign in post](/2026/11/30/web-sign-in-hybrid-joined-devices/).

## Access control

* **Conditional Access policy plans (preview).** Define the intent of a policy once and apply it across identities, with templates, including some for AI agents. Anyone who has inherited a few hundred overlapping Conditional Access policies will see the appeal.
* **Expanded Privileged Identity Management (preview).** Just in time access for more users, resources and AI agents, plus session recording, AI role recommendations, a PIM only mode and bulk management.
* **Advanced dynamic membership groups (preview).** New rules that follow group memberships and reporting lines, so groups stay accurate as people move around.

## Protecting the directory itself

* **Backup and Recovery.** Entra automatically backs up critical identity data, including Conditional Access policies and agent identities, so you can restore them. Microsoft's post does not give a status for the base feature.
* **Backup and Recovery Premium (preview).** Longer retention, up to 30 days, and integration with Microsoft 365 Backup.
* **Hard deletion protection (preview).** Stops important objects, such as agent identities, from being permanently deleted.
* **Tenant Governance (preview).** Deploys and monitors configuration across multiple Entra directories and detects drift, which matters for anyone running more than one.

The backup feature is the one I would read about first. Until now, a badly edited Conditional Access policy has been something you fix from memory or from your own exported copy.

## Guests

* **Guest lifecycle policies (generally available).** Automatic reviews of guest accounts based on sponsorship, inactivity and invitation status, with reporting on the impact. Old guest accounts are one of the most common findings in any identity review, so this is a practical win.

## AI agents as identities

This is the largest group, and it is all about treating agents like accounts that need managing.

* **Agent ID for local agents (preview).** Defender and Global Secure Access discover around 60 types of AI agent running on devices, including coding assistants such as GitHub Copilot CLI and OpenAI Codex, and give each one an agent identity.
* **Agent identities for digital teammates (preview).** Agents that act like members of staff get their own agent account, with Conditional Access, ID Protection and governance applied separately from the person they work for.
* **Automated lifecycle management for agent identities (generally available).** Checks sponsorship, need and recent activity, then notifies, disables or deletes agents according to policy. A built in policy disables agents that have been inactive for 60 days.
* **Dynamic permissions remediation (preview).** Finds agent identities with more permissions than they need and recommends fixes.
* **Access packages for digital teammates (preview).** Approval and time limits for agent access, the same way you handle people.
* **Dynamic Agent Risk (preview).** A continuous risk score for each agent, built from identity, data, endpoint, cloud, network and runtime signals.
* **Conditional Access for assistive agents (preview).** Tells the difference between a person and a local agent acting for them, and can restrict sensitive actions and destinations for the agent.
* **Conditional Access for Windows 365 for Agents (generally available).** Conditional Access for Cloud PCs used by agents.

## Network controls for agents

* **Agent traffic controls in Global Secure Access (preview).** Visibility and control over network traffic from agents, including policies that target specific local agents.
* **MCP firewall (preview).** Policies on how agents talk to MCP servers, down to the tool, method and protocol version.
* **Data security for human and agent traffic (generally available).** Purview data loss prevention policies applied at the network layer, including traffic to AI apps you have not approved.

## For admins

* **Microsoft MCP Server for IT admins (generally available).** Connects AI tools to Entra, Purview and Intune data for queries and admin tasks.

## What I would look at first

1. **Guest lifecycle policies.** Generally available, low risk and an easy clean up win.
2. **Backup and Recovery.** Understand what is covered before you need it.
3. **Automated lifecycle management for agent identities.** Also generally available. Check what the built in 60 day policy would disable before it surprises anyone.
4. **Conditional Access policy plans**, in a test environment, if your Conditional Access estate has grown untidy.

Microsoft's post does not state licensing for these features. Check that before you promise anything to the business.

<div class="refs" markdown="1">

**References**

1. [Microsoft Entra blog on Microsoft Entra news announcements from Microsoft Ignite November 2026](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-microsoft-entra-helps-you-stay-ahead-/4556456)
2. [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

</div>
