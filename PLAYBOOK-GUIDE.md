# How I built the playbook

Menu names are what I saw at the time. Microsoft moves things around a lot.

[Back to the project](README.md)

## Before you start

You need a test laptop onboarded to Defender for Endpoint, a licence that includes device isolation, an Azure resource group for the Logic App, and a Microsoft 365 mailbox for the email.

Isolate and release the laptop by hand first. If the playbook fails later, you know it isn't the laptop. Don't test this on a domain controller.

## 1. Create the playbook

1. In the Defender portal, go to **Automation > Playbooks > Create**.
2. Choose the Logic App playbook with the **alert trigger**.
3. Choose the resource group, and name it `pb-isolate-device-approval`.
4. Click **Create**, and wait for the designer to open.

The first box should say **Microsoft Defender SOC alert**. I used the case trigger the first time and had to start again, because it doesn't say which device is affected.

## 2. Look up the laptop

Add two actions from **Microsoft Defender ATP**, in this order:

| Action | Field | Value |
|---|---|---|
| **Alerts - Get single alert** | ID of the alert | `id`, from the Microsoft Defender SOC alert |
| **Machines - Get single machine** | ID of the machine | `Alert Machine ID`, from Get single alert |

The first gets the full alert, which says which laptop it is. The second turns the laptop's ID into a name people will recognise.

My first version used a **Filter array** step to pick the laptop out of the alert's `evidence`. That only worked when I ran the playbook by hand. When an automation rule starts it, the evidence arrives without the laptop's name or ID. Looking it up works both ways.

## 3. Ask for approval

Add an action: **Office 365 Outlook > Send approval email**.

| Field | Value |
|---|---|
| To | The analyst's address |
| Subject | `Isolate this laptop? [Machine Computer name]` |
| User Options | `Approve, Reject` |
| Importance | High |
| Use only HTML message | Yes |
| Show HTML confirmation dialog | **Yes** |

Don't skip the confirmation dialog. Without it, an email scanner that opens links could approve the isolation for you.

Body. Replace each part in square brackets with the matching value from the dynamic content list (the lightning icon):

```html
<b>Laptop:</b> [Machine Computer name]<br>
<b>Alert:</b> [title]<br>
<b>Severity:</b> [severity]<br>
<b>Detected (UTC):</b> [Alert Alert creation time]<br>
<b>What happened:</b> [description]<br><br>
<a href="https://security.microsoft.com/alerts/[Alert Alert ID]">Open the alert in Defender</a><br><br>
<b>Approve</b> cuts this laptop off from the network until someone releases it.<br>
<b>Reject</b> takes no action.
```

`Machine Computer name` comes from Get single machine. The creation time and alert ID come from Get single alert. `title`, `severity` and `description` come from the trigger. I first used the trigger's own date and link too, but they were blank when the rule started the playbook.

## 4. Check the answer

Add an action: **Control > Condition**.

| Field | Value |
|---|---|
| Left | `@{body('Send_approval_email')?['SelectedOption']}` |
| Condition | = |
| Right | `Approve` |

Check the condition is **=** before you save. Leave the **False** side empty so Reject does nothing.

## 5. Isolate the laptop

On the **True** side, add an action: **Microsoft Defender ATP > Actions - Isolate machine**.

| Field | Value |
|---|---|
| Machine ID | `Alert Machine ID`, from Get single alert |
| Comment | `Isolated by playbook after approval. Alert: @{triggerBody()?['title']}` |
| Isolation Type | Full |

I signed in with my own account, which is fine for a lab. For real use it should be a managed identity that can only isolate devices.

Once you save or publish this, Approve is live and will isolate a real device.

## 6. Test it by hand

Run it from an alert. The **Run** button in the designer doesn't send any alert details.

1. In Defender, open a test malware alert.
2. Click **... > Run playbook**, then run `pb-isolate-device-approval`.
3. On the laptop, start a continuous ping:

```powershell
ping -t 8.8.8.8
```

| Test | Expected result |
|---|---|
| **Reject** | The ping carries on. In the run history, **Isolate machine** shows **Skipped** |
| **Approve** | Within a few minutes, the ping changes to **General failure**. Defender shows the laptop as **Isolated** |

Each email only works once, so run the playbook again for each test.

## 7. Make it start by itself

In Defender, go to **Automation > Automation rules > Create** and make an **Enhanced rule**.

| Field | Value |
|---|---|
| Name | `Isolate laptop on malware - approval` |
| Trigger | When alert is created |
| Workspaces | **All** |
| Sentinel scope | All available and future Sentinel scopes |
| Condition 1 | Alert Product Name, Equals, Microsoft Defender for Endpoint |
| Condition 2 | Alert Title, Contains, `malware` |
| Action | Run Logic App playbook, `pb-isolate-device-approval` |

Three things I learned here:

- **Workspaces matters.** I have two Sentinel workspaces. With only one selected the rule never ran. It ran on the next test after I chose All.
- **Don't filter on severity.** Blocked malware comes through as Informational, so a High filter would skip it.
- **Use the alert trigger, not the case trigger.** A new alert can join a case that is already open, and then no new case is created.

To test it, download the EICAR test file on the laptop and don't touch anything else. The approval email should arrive by itself. If it doesn't, tick the rule and check **Automation runs**:

| Automation runs shows | Where to look |
|---|---|
| Nothing | The rule's workspace, scope or conditions |
| Failed | The Logic App's run history, for the step with the red mark |

After fixing the playbook, tick the failed run and click **Resubmit** to send the same alert through again.

## 8. Release the laptop

1. In Defender, open the device and click **... > Release from isolation**.
2. Add a comment that explains why it is safe.
3. Ping again from the laptop to confirm that it is back online.

I left releasing out of the playbook on purpose. Someone should look at the laptop first.
