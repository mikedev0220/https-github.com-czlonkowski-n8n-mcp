# Wedding RSVP Bot — n8n + WhatsApp Business Cloud API + Google Sheets

An automated wedding RSVP collection system that sends invitations via WhatsApp, collects per-guest attendance responses through interactive buttons, and records everything in Google Sheets.

## Overview

The system uses **3 n8n workflows**:

| Workflow | Purpose |
|---|---|
| `invitation-sender.json` | Sends initial WhatsApp invitation messages to groups that haven't been contacted yet |
| `inbound-rsvp-handler.json` | Receives webhook callbacks from WhatsApp, processes button replies, and walks contacts through per-guest RSVP |
| `reminder-workflow.json` | Sends follow-up reminders to groups that haven't completed their RSVP |

Data is stored in a **single Google Spreadsheet** with two tabs: **Groups** and **Guests**.

---

## 1. Create the Google Spreadsheet

1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet.
2. Rename it (e.g., `Wedding RSVP Bot`).
3. Note the **spreadsheet ID** from the URL:
   ```
   https://docs.google.com/spreadsheets/d/SPREADSHEET_ID_HERE/edit
   ```
4. Create two tabs with the exact names and columns below.

### Tab 1: `Groups`

| Column | Description |
|---|---|
| GroupID | Unique identifier for the household/group (e.g., `GRP001`) |
| ContactName | Name of the WhatsApp contact |
| ContactPhone | Phone number in international format without `+` (e.g., `14155551234`) |
| InvitationStatus | One of: `NOT_SENT`, `SENT`, `IN_PROGRESS`, `COMPLETED` |
| CurrentGuestIndex | Tracks which guest the bot is currently asking about (starts at `0`, set to `1` when invitation is sent) |
| LastMessageSentAt | ISO timestamp of the last message sent to this contact |
| LastResponseAt | ISO timestamp of the last response received from this contact |
| CompletedAt | ISO timestamp when RSVP was fully completed |

### Tab 2: `Guests`

| Column | Description |
|---|---|
| GroupID | Links to `Groups.GroupID` |
| GuestIndex | Sequential number starting at `1` for each guest in the group |
| GuestName | Full name of the guest |
| RSVP | One of: `PENDING`, `YES`, `NO` |
| RSVPUpdatedAt | ISO timestamp when the RSVP was last updated |

### Sample data

See `samples/groups-sample.csv` and `samples/guests-sample.csv` for importable sample data. You can paste these directly into the spreadsheet or use Google Sheets' **File > Import** feature.

---

## 2. Import Workflows into n8n

1. Open your n8n instance.
2. Go to **Workflows > Add workflow** (or use the import option).
3. Click the **⋯** menu in the top-right and select **Import from File**.
4. Import each file from the `workflows/` folder:
   - `invitation-sender.json`
   - `inbound-rsvp-handler.json`
   - `reminder-workflow.json`

---

## 3. Replace Placeholders

After importing, open each workflow and replace the following placeholders:

| Placeholder | Where to find it | Description |
|---|---|---|
| `WHATSAPP_ACCESS_TOKEN` | [Meta Developer Portal](https://developers.facebook.com) > Your App > WhatsApp > API Setup | Permanent or temporary access token |
| `WHATSAPP_PHONE_NUMBER_ID` | Same page as above | The Phone Number ID (not the phone number itself) |
| `WHATSAPP_VERIFY_TOKEN` | You create this yourself | Any random string used to verify the webhook |
| `PARTNER_NAME` | Your choice | The partner's name (e.g., `Sarah`) shown in invitation messages |
| `REPLACE_WITH_GOOGLE_SHEET_ID` | Google Sheets URL | The spreadsheet ID from step 1 |
| `REMINDER_MIN_HOURS` | `reminder-workflow.json` | Minimum hours between reminders (default: `24`) |

### How to replace in n8n

1. Open the workflow.
2. Double-click each node.
3. Look for the placeholder strings in fields like URL, headers, body, and code.
4. Replace them with your actual values.

Alternatively, you can do a find-and-replace in the JSON files before importing.

---

## 4. Configure Meta WhatsApp Webhook

### Prerequisites

- A [Meta Developer](https://developers.facebook.com) account
- A Meta App with WhatsApp product added
- A WhatsApp Business Account

### Webhook setup

1. In the Meta Developer Portal, go to **WhatsApp > Configuration**.
2. Under **Webhook**, click **Edit**.
3. Set the **Callback URL** to your n8n webhook URL:
   ```
   https://YOUR_N8N_DOMAIN/webhook/whatsapp-rsvp
   ```
4. Set the **Verify Token** to the same value you used for `WHATSAPP_VERIFY_TOKEN`.
5. Click **Verify and Save**.
6. Subscribe to the **messages** webhook field.

### How webhook verification works

When you save the webhook configuration, Meta sends a `GET` request to your callback URL with these query parameters:

- `hub.mode` = `subscribe`
- `hub.verify_token` = your verify token
- `hub.challenge` = a random string

The `inbound-rsvp-handler` workflow handles this by:
1. Checking that `hub.verify_token` matches your `WHATSAPP_VERIFY_TOKEN`.
2. If it matches, responding with the `hub.challenge` value (HTTP 200).
3. If it doesn't match, responding with HTTP 403.

This proves to Meta that you own the webhook endpoint.

---

## 5. Google Sheets Credentials in n8n

1. In n8n, go to **Settings > Credentials**.
2. Create a new **Google Sheets OAuth2** (or **Service Account**) credential.
3. In each workflow, open the Google Sheets nodes and select your credential.

---

## 6. Testing with One Sample Group

### Step-by-step test

1. **Populate the spreadsheet** with the sample data (see `samples/`). Start with just one group.
2. **Activate** the `inbound-rsvp-handler` workflow (it needs to be listening for webhooks).
3. **Run** the `invitation-sender` workflow manually (click **Execute Workflow**).
4. Check your WhatsApp — you should receive the invitation message.
5. Tap **Start RSVP**.
6. The bot will ask about each guest one by one. Tap **YES** or **NO** for each.
7. After the last guest, you'll get a summary message.
8. Check Google Sheets — the `Groups` row should show `COMPLETED` and each `Guests` row should show `YES` or `NO`.

### Validate logic

- **1-person group**: After tapping "Start RSVP" and answering once (YES or NO), the bot should immediately send the summary and mark the group `COMPLETED`.
- **3-person group**: The bot should ask 3 separate questions, then send the summary and mark `COMPLETED`.

---

## 7. Moving from Test Mode to Live Mode

1. **Verify your business** in Meta Business Manager if not done already.
2. **Request access** to send messages to non-test numbers (Meta review process).
3. **Add all groups** to the Google Sheet `Groups` tab with `InvitationStatus = NOT_SENT`.
4. **Add all guests** to the `Guests` tab with corresponding `GroupID` values.
5. **Run** the `invitation-sender` workflow. You can run it in batches by updating the Google Sheet in stages.
6. **Activate** the `reminder-workflow` on a schedule (e.g., every 6 hours) to nudge non-responders.
7. **Monitor** the Google Sheet for progress. Filter by `InvitationStatus` to see who hasn't responded.

### Tips for production

- Use a **permanent access token** (System User token) instead of the temporary developer token.
- Set up **error notifications** in n8n to alert you if a workflow fails.
- Keep the `inbound-rsvp-handler` workflow active at all times.
- Back up your Google Sheet regularly.

---

## File Structure

```
├── README.md
├── workflows/
│   ├── invitation-sender.json
│   ├── inbound-rsvp-handler.json
│   └── reminder-workflow.json
├── samples/
│   ├── groups-sample.csv
│   └── guests-sample.csv
└── docs/
    ├── whatsapp-payload-examples.md
    └── setup-notes.md
```
