# Live Response commands I used

These are the commands from my investigation, in the order I ran them, apart from the quarantine practice, which I did in a later session. The names and paths of the app I investigated are made up.

[Back to the project](README.md)

Live Response gives you a command line on a device from the Defender portal, and it keeps working while the device is isolated. It looks like Command Prompt but it isn't, so most normal Windows commands won't work. Type `help` to see what you have.

## Before connecting

Collect the investigation package first: open the device, then **... > Collect Investigation Package**. Mine took about four minutes. You download it from **... > Action center**. It has the startup items, scheduled tasks, processes, connections and security log, so you have a record before you touch anything.

Then click **... > Initiate Live Response Session** and wait for it to say Connected. This took around six minutes for me.

## Processes

```text
processes
```

It's a long list. I crossed off Windows, Defender, the monitoring agent, VMware and the normal apps, and looked at what was left. The Parent Id column is useful because it tells you what started each process.

## Checking a file

```text
findfile Example.Update.Service.exe
fileinfo "C:\Program Files (x86)\ExampleApp\Example.Update.Service.exe"
```

In the `fileinfo` output I looked at:

- `path`. Temp or a random folder would worry me more than Program Files.
- `verified`, which says if the signature is valid.
- the certificate, for who signed it. Don't rely on the company name field, as anyone can type anything there.
- `sha256`, to search on VirusTotal.

I found out afterwards that searching the hash in the Defender portal gives you the signer, the VirusTotal score and which devices have the file, all on one page. I would start there next time.

## Connections

```text
connections
```

Ignore anything that says LISTEN, and anything on 127.0.0.1 or ::1, which is the laptop talking to itself. What matters is ESTABLISHED with an outside address. Copy and paste the address when you look it up. I mistyped one and got a page for a completely different server.

This only shows what is connected now, not before the laptop was isolated.

## Persistence and services

```text
persistence
services
```

`persistence` covers startup entries and scheduled tasks but not services, so run both. If you match the process ID in `services` with the one in `processes`, you can see which service started a program.

I had the laptop in front of me, so I used PowerShell to cut the task list down:

```powershell
Get-ScheduledTask | Where-Object TaskPath -notlike '\Microsoft\*' | Select-Object TaskName, Author, State
```

This can miss things, because malware can use Microsoft-looking names.

## Taking a copy of a file

```text
download "C:\Program Files (x86)\ExampleApp\Example.Update.Service.exe"
```

I tried `getfile` first, but my version didn't recognise it.

The file arrives as a normal .exe that will run if you double-click it. Mine was safe. With real malware, only do this on a separate analysis machine.

To check the copy matches the original:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Example.Update.Service.exe"
```

## Quarantining a file and putting it back

I practised this on a harmless text file I made myself.

```text
remediate file C:\Users\Public\undo-test.txt
undo file C:\Users\Public\undo-test.txt
```

`remediate` should come back with `"remediation_status": "Quarantined"`, and `undo` with `File was restored from quarantine`. To check on the laptop:

```powershell
Test-Path C:\Users\Public\undo-test.txt
```

Run `remediate` once and wait, even if it seems slow. On my first file I ran it twice, and `undo` then failed with `Ambiguous name`.

## Antivirus scan

Start it from **... > Run Antivirus Scan**. The portal still said pending after mine had finished, so I checked on the laptop:

```powershell
Get-MpComputerStatus | Select-Object QuickScanStartTime, QuickScanEndTime, AntivirusSignatureLastUpdated
Get-MpThreatDetection | Where-Object InitialDetectionTime -ge (Get-Date).AddHours(-1) | Select-Object InitialDetectionTime, ThreatID, Resources
```

The first one shows when the scan ran. The second lists anything found in the last hour, and mine came back empty. The virus definitions hadn't updated while the laptop was isolated, so it needs another scan once it is back online.
