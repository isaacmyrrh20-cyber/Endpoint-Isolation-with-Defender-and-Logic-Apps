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

## 2. Find the laptop

Add an action: **Data Operations > Filter array**.

| Field | Value |
|---|---|
| From | `evidence`, from the alert |
| Left | `item()?['@odata.type']`, entered with the **fx** button |
| Condition | contains |
| Right | `deviceEvidence` |

The alert's evidence is a mix of files, users and devices. This keeps the devices. Watch the small d in `deviceEvidence`, as it is case-sensitive and you won't get an error if it's wrong.

## 3. Ask for approval

Add an action: **Office 365 Outlook > Send approval email**.

| Field | Value |
|---|---|
| To | The analyst's address |
| Subject | `Isolate this laptop? @{first(body('Filter_array'))?['hostName']}` |
| User Options | `Approve, Reject` |
| Importance | High |
| Use only HTML message | Yes |
| Show HTML confirmation dialog | **Yes** |

Don't skip the confirmation dialog. Without it, an email scanner that opens links could approve the isolation for you.

Body:

```html
<b>Laptop:</b> @{first(body('Filter_array'))?['hostName']}<br>
<b>Alert:</b> @{triggerBody()?['title']}<br>
<b>Severity:</b> @{triggerBody()?['severity']}<br>
<b>Detected (UTC):</b> @{triggerBody()?['createdDateTime']}<br>
<b>What happened:</b> @{triggerBody()?['description']}<br><br>
<a href="@{triggerBody()?['alertWebUrl']}">Open the alert in Defender</a><br><br>
<b>Approve</b> cuts this laptop off from the network until someone releases it.<br>
<b>Reject</b> takes no action.
```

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
| Machine ID | `@{first(body('Filter_array'))?['mdeDeviceId']}` |
| Comment | `Isolated by playbook after approval. Alert: @{triggerBody()?['title']}` |
| Isolation Type | Full |

I signed in with my own account, which is fine for a lab. For real use it should be a managed identity that can only isolate devices.

Once you save this, Approve is live and will isolate a real device.

## 6. Test it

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

## 7. Release the laptop

1. In Defender, open the device and click **... > Release from isolation**.
2. Add a comment that explains why it is safe.
3. Ping again from the laptop to confirm that it is back online.

I left releasing out of the playbook on purpose. Someone should look at the laptop first.
