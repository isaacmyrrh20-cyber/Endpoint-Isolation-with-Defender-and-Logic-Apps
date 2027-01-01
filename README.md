# Isolating a laptop from an approval email with Microsoft Defender

I wanted to be able to isolate an infected laptop without being at my desk. When Defender raises a malware alert on a device, this playbook starts by itself and emails me. If I click Approve, Defender cuts the laptop off from the network. If I click Reject, nothing happens.

This is my own lab, not a company network. The "malware" was EICAR, a harmless test file, and Defender had already blocked it. I have removed people's names, email addresses and IDs. `mt-lp-02` in the screenshots is my test laptop.

- [How I built the playbook](PLAYBOOK-GUIDE.md)
- [The Live Response commands I used](LIVE-RESPONSE-GUIDE.md)

**Tools:** Defender for Endpoint, Defender automation rules, Azure Logic Apps, Live Response, PowerShell, VirusTotal

## How it works

```text
Malware alert > automation rule > look up the laptop > email with Approve / Reject > isolate if approved
```

Defender blocks the file by itself. The automation rule notices the alert and starts the playbook. The playbook asks me, and isolates the laptop only if I say yes.

![The automation rule conditions](images/automation-rule-conditions.png)

*The rule only runs for Defender for Endpoint alerts with "malware" in the title.*

## Testing it

I isolated and released the laptop by hand before building anything, so I knew that part worked.

Then I ran the playbook on an EICAR alert left over from earlier testing. I clicked Reject first. The run history showed the isolate step as skipped and the laptop stayed online. On the next run I clicked Approve with a ping running on the laptop. About two minutes after Defender got the request, the replies turned into "General failure".

| Time (UTC) | |
|---|---|
| 30 Dec, 13:24 | First run, rejected |
| 13:30 | Second run, approval email arrives |
| 13:32 | Approved, isolation request sent to Defender |
| 13:34 | Laptop isolated |
| 14:08 | Asked Defender for an investigation package |
| 14:20 | Connected with Live Response |
| 23:06 | Quick antivirus scan, finished in two minutes |

### Running by itself

Those first runs were started by hand. I then added the automation rule, fixed the problem described below, and tested it again:

| Time (UTC) | |
|---|---|
| 31 Dec, 23:07 | The rule starts the playbook for the first time, and it fails |
| 1 Jan, 02:24 | I send the same alert through the fixed playbook, and the approval email arrives |
| 02:27 | Approved, and the isolation request goes to Defender |
| 02:29 | Defender shows the laptop as isolated |
| 03:09 | New test file downloaded. The approval email arrives in the same minute, without me starting anything |

![The approval email](images/approval-email.png)

*The email from the 03:09 run. "Phonzy" is the name Defender gave one of the zipped EICAR test files, so this is still the harmless test.*

![The playbook run](images/playbook-run.png)

*The 02:24 re-run of the failed alert. The isolate step ran because I clicked Approve.*

![The laptop isolated in Defender](images/laptop-isolated.png)

## What I found on the laptop

I left it isolated and went through it with Live Response.

One process stood out. It was an updater running as SYSTEM and I didn't recognise the name. `findfile` showed it was in the folder of a VPN app that had been installed on the laptop. The signature was valid, VirusTotal had 0 detections out of 70, and Defender had only seen the file on this one machine. I also sent it to Deep Analysis, which runs the file in a sandbox. It dropped no files and made no network connections. So it wasn't malware, but on a work laptop I would still report it, because nobody should be installing their own VPN.

Only three connections were going out. Two belonged to Defender. The third was `svchost.exe` talking to an address I didn't know. I looked it up and the DNS names and certificates all pointed to Microsoft's push notification service.

The persistence output was over 13,000 lines, which nobody is going to read. I filtered out Microsoft's own scheduled tasks and was left with nine:

```powershell
Get-ScheduledTask | Where-Object TaskPath -notlike '\Microsoft\*' | Select-Object TaskName, Author, State
```

Eight were things like Edge, OneDrive and Azure Arc. The last one was new and ran a batch file as SYSTEM, so I checked it. It came from Npcap, which gets installed with Nmap, and Nmap was on the laptop.

The antivirus scan found nothing either. My conclusion was no malicious activity on the laptop.

I also used Live Response to quarantine a harmless test file and then restore it, while the laptop was still isolated.

## A problem I solved

The playbook worked when I ran it by hand, but failed when the automation rule started it.

![The error in the run history](images/filter-array-error.png)

I compared what the playbook received each time. The rule sends a shorter version of the alert. The label my filter step looked for wasn't there, and neither were the laptop's name and ID, so renaming the label would not have been enough.

The alert ID was still there. I removed the filter step, and the playbook now uses the alert ID to ask Defender for the full alert, then looks up the laptop from that. It no longer depends on how it was started.

## What else went wrong along the way

**I picked the wrong trigger.** I started with the case trigger, but it only tells you how many devices are affected, not which ones. I had to start again with the alert trigger.

**My first approval email was useless.** It gave the laptop name and the alert title and nothing else. Reading it as the person who has to decide, I had no reason to click Approve. I added the severity, a description and a link to the alert.

**The script wouldn't run.** I tried to do the filtering through Live Response with a short PowerShell script. Defender blocked it because it wasn't signed. I allowed unsigned scripts for the test and it still failed with a certificate error. I didn't get to the bottom of that and used the built-in commands instead.

I also turned on the confirmation page for the Approve button. Some email security tools open links to check them, and I didn't want one of those isolating a laptop.

## What I would do next

- Widen the automation rule. It looks for "malware" in the alert title, so an alert that only says "ransomware" would be missed.
- Check who the laptop was talking to before it was isolated. Live Response only shows what is happening now, so that means Advanced Hunting.
- Use a managed identity. The playbook signs in as me, so Defender records its actions under my name.
- Send the email to more than one person. If I miss it, nothing happens.
- Treat servers differently. Isolating one affects everybody using it, so someone senior should approve that.
