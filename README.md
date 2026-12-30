# Isolating a laptop from an approval email with Microsoft Defender

I wanted to be able to isolate an infected laptop without being at my desk. This playbook emails me when I run it on a malware alert. If I click Approve, Defender cuts the laptop off from the network. If I click Reject, nothing happens.

This is my own lab, not a company network. The "malware" was EICAR, a harmless test file, and Defender had already blocked it. I have removed names, addresses and anything else that identifies the lab.

- [How I built the playbook](PLAYBOOK-GUIDE.md)
- [The Live Response commands I used](LIVE-RESPONSE-GUIDE.md)

**Tools:** Defender for Endpoint, Azure Logic Apps, Live Response, PowerShell, VirusTotal

## How it works

```text
Malware alert > find the laptop > email with Approve / Reject > isolate if approved
```

At the moment I start it from the alert myself. The next job is an automation rule so it starts on its own.

## Testing it

I isolated and released the laptop by hand before building anything, so I knew that part worked.

Then I ran the playbook on an EICAR alert left over from earlier testing. I clicked Reject first. The run history showed the isolate step as skipped and the laptop stayed online. On the next run I clicked Approve with a ping running on the laptop. About two minutes after Defender got the request, the replies turned into "General failure".

| Time (UTC) | |
|---|---|
| 13:24 | First run, rejected |
| 13:30 | Second run, approval email arrives |
| 13:32 | Approved, isolation request sent to Defender |
| 13:34 | Laptop isolated |
| 14:08 | Asked Defender for an investigation package |
| 14:20 | Connected with Live Response |
| 23:06 | Quick antivirus scan, finished in two minutes |

## What I found on the laptop

I left it isolated and went through it with Live Response.

One process stood out. It was an updater running as SYSTEM and I didn't recognise the name. `findfile` showed it was in the folder of a VPN app that had been installed on the laptop. The signature was valid, VirusTotal had 0 detections out of 70, and Defender had only seen the file on this one machine. So it wasn't malware, but on a work laptop I would still report it, because nobody should be installing their own VPN.

Only three connections were going out. Two belonged to Defender. The third was `svchost.exe` talking to an address I didn't know. I looked it up and the DNS names and certificates all pointed to Microsoft's push notification service.

The persistence output was over 13,000 lines, which nobody is going to read. I filtered out Microsoft's own scheduled tasks and was left with nine:

```powershell
Get-ScheduledTask | Where-Object TaskPath -notlike '\Microsoft\*' | Select-Object TaskName, Author, State
```

Eight were things like Edge, OneDrive and Azure Arc. The last one was new and ran a batch file as SYSTEM, so I checked it. It came from Npcap, which gets installed with Nmap, and Nmap was on the laptop.

The antivirus scan found nothing either. My conclusion was no malicious activity on the laptop.

## What went wrong along the way

**I picked the wrong trigger.** I started with the case trigger, but it only tells you how many devices are affected, not which ones. I had to start again with the alert trigger.

**My first approval email was useless.** It gave the laptop name and the alert title and nothing else. Reading it as the person who has to decide, I had no reason to click Approve. I added the severity, a description and a link to the alert.

**The script wouldn't run.** I tried to do the filtering through Live Response with a short PowerShell script. Defender blocked it because it wasn't signed. I allowed unsigned scripts for the test and it still failed with a certificate error. I didn't get to the bottom of that and used the built-in commands instead.

I also turned on the confirmation page for the Approve button. Some email security tools open links to check them, and I didn't want one of those isolating a laptop.

## What I would do next

- Add the automation rule.
- Check who the laptop was talking to before it was isolated. Live Response only shows what is happening now, so that means Advanced Hunting.
- Use a managed identity. The playbook signs in as me, so Defender records its actions under my name.
- Send the email to more than one person. If I miss it, nothing happens.
- Treat servers differently. Isolating one affects everybody using it, so someone senior should approve that.
