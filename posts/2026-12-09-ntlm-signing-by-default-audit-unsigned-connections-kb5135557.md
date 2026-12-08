---
title: "NTLM signing is now on by default. Find the apps that will break in May 2027 before your servers start rejecting them"
date: 2026-12-09
author: Mahesh
type: How to
description: "Windows updates from 10 November 2026 make clients offer NTLM message signing by default, and in May 2027 Windows servers will start requiring it. Some third party authentication proxies and single sign on products get NTLM wrong and will fail. How to audit your estate, find the unsigned connections, use the temporary workaround and test the requirement on a pilot server."
tags: [Windows 11, Entra ID, Vulnerability Management]
---

NTLM never quite goes away, does it? Every estate has a printer, a proxy, an old line of business app or an appliance that still falls back to it. Microsoft is now tightening how NTLM is used, and the second phase in May 2027 is the one that can stop things working.

The good news is that Microsoft has given us time and a way to audit. This post is the plan I would follow, based on the support article for **KB5135557**, so that May is a non event.

## What changed

Windows updates released on or after **10 November 2026** address **CVE-2026-118737**. NTLM sessions that are authenticated now always set up a session key and negotiate real message signing. That makes NTLM relay attacks harder. Microsoft describes two phases.

* **Phase 1, 10 November 2026.** Windows clients offer signing on all connections by default. Servers accept both signed and unsigned clients. Auditing events show you the clients that are not signing.
* **Phase 2, May 2027.** Windows servers require signing by default. Unsigned clients are rejected.

Microsoft says all supported Windows Server versions can already sign, so the change mainly makes sure signing is actually negotiated. Kerberos is not affected. Anonymous and guest connections stay exempt.

## The known issue to watch for

On 24 November Microsoft added a known issue to the article. Some third party authentication proxies, single sign on products and packaging tools implement NTLM incorrectly. A common case is a challenge message that says it has target information but sends an empty or incomplete field. When signing is on, Windows needs two pieces of information in that field, the computer name and the domain name. If either is missing, authentication fails with a logon failure.

That is the failure you are hunting for. If an app or appliance cannot authenticate after the update, this is the first thing to suspect.

## What you need

* Windows clients and servers updated with the 10 November 2026 security update or later.
* Servers on Windows Server 2019 or later where you want to collect audit events, because Microsoft says the enhanced NTLM auditing needs that level.
* Permission to read event logs on the servers and to deploy a registry value if you need the workaround.
* A list of the apps, proxies and appliances in your estate that you know use NTLM, so you can compare it with what the audit finds.

## The steps, in order

1. **Read the Microsoft article once, start to finish.** The support article for KB5135557 has the audit script, the registry settings and the known issue. Everything below follows it, and it is the source to trust if anything changes.

2. **Confirm the update is installed.** Check that clients and servers have a security update from 10 November 2026 or later. Devices without it do not offer signing, so they will not show up as clients in the audit the way you want.

3. **Turn on NTLM enhanced auditing on the servers you want to watch.** Follow the instructions in the article. The events are written to the log **NTLM Operational** under Microsoft, Windows. Start with the servers that matter most, such as file servers, application servers and domain controllers.

4. **Learn the three events.** Microsoft names them.
   * **4023** is logged on the server and shows the flags that were negotiated.
   * **4022** is logged on the client and shows the flags that were negotiated.
   * **4021** is a client side warning that includes the target information, which is useful for finding the affected device.

5. **Do not filter on the event level.** Microsoft is clear that signed and unsigned connections are both logged at the Warning level. The thing to check is the negotiated flags, specifically whether the signing bit is set.

6. **Know what good and bad look like.** A connection that is ready has the signing bit **0x10** and the key exchange bit **0x40000000** both set, and shows the session key as present. Microsoft's example of a good value is 0xE0888215. A value like 0xA0888205, with no signing bit and the session key missing, needs attention.

7. **Run Microsoft's audit script.** The support article includes a PowerShell script that reads events 4022 and 4023 and returns the connections where the signing bit is not set. Run it on each server you are auditing, and keep the output. Run it again after a week, and again after month end, so that things that only run occasionally show up.

8. **Identify the device or app behind each result.** For each unsigned connection, find the client and the service it is calling. If you see event 4021 with target information shown as **Not Found**, that points at the broken challenge problem. A network trace of the authentication, looking at an empty target information list in the challenge message, confirms it.

9. **Fix it properly where you can.** Check whether the app or device can use Kerberos instead. Check whether the vendor has an update that follows the NTLM specification, which Microsoft references as section 3.1.5.1.2 of the NTLM protocol document. Raise a ticket with the vendor and keep the reference.

10. **Use the temporary workaround only where you must.** On a client that cannot sign yet, Microsoft's documented workaround is to set **ClientAllowUnsignedNtlm** to 1 so the client stops offering signing. The page calls this temporary, and it says the keys might be removed in a future release. Set it with a script or a policy, and keep a record of every device that has it.

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' -Name 'ClientAllowUnsignedNtlm' -Value 1 -PropertyType DWord -Force
```

11. **Test the requirement on a pilot server.** When the audit shows no unsigned connections for a server, Microsoft says you can enable **ServerRequireNtlmSign** by setting it to 1. No restart is needed. Do this on one server first, in a quiet period, and watch for rejected clients. In phase 2, rejected clients see the error 0x80090302 and the server logs a warning event 4023 with that status.

```powershell
New-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' -Name 'ServerRequireNtlmSign' -Value 1 -PropertyType DWord -Force
```

12. **Keep a register until May.** List every exception, the owner, the vendor ticket and the date it must be fixed by. Review it monthly.

## Verify it worked

* **The audit script is clean.** After a full business cycle, it returns no unsigned connections for the servers you checked.
* **Your known NTLM apps still work.** Test each one on a client with the update, with and without the workaround.
* **The pilot server is stable.** With ServerRequireNtlmSign set to 1, normal users and services still connect, and there are no new 0x80090302 rejections in the log.
* **The register is short.** The exceptions left are the ones with a vendor date.

## Roll back

If setting the requirement on a server causes problems, put the value back to 0 and the server accepts signed and unsigned clients again, with no restart. Microsoft says 0 is the default.

```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0' -Name 'ServerRequireNtlmSign' -Value 0
```

To undo the client workaround, set ClientAllowUnsignedNtlm back to 0, which is the default and means the client offers signing. Do this only after the app or device is fixed, otherwise it will fail again in phase 2.

## Why start now

May 2027 sounds far away, and it is, but the whole point of the audit is that it needs time. Quarterly jobs, year end processes and rarely used appliances only appear in the logs when they run. Starting in December gives you several months of data and a long vendor conversation window.

<div class="refs" markdown="1">

**References**

1. [NTLM signing security improvements in Windows, KB5135557](https://support.microsoft.com/en-us/servicing/os/windows/docs/2026/11/kb5135557-ntlm-signing-security-improvements)
2. [Windows message center on Microsoft Learn](https://learn.microsoft.com/en-us/windows/release-health/windows-message-center)
3. [Retiring NTLM, frequently asked questions on the Windows IT Pro Blog](https://techcommunity.microsoft.com/blog/windows-itpro-blog/retiring-ntlm-frequently-asked-questions/4550522)

</div>
