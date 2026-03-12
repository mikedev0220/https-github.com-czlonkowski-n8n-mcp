# Setup Notes

Detailed setup instructions and notes for the Wedding RSVP Bot.

---

## Prerequisites

- An **n8n** instance (self-hosted or cloud) accessible via HTTPS
- A **Meta Developer** account with a WhatsApp-enabled app
- A **Google Cloud** project with Google Sheets API enabled
- A **Google Spreadsheet** set up as described in the README

---

## n8n Credentials Setup

### 1. Google Sheets Credential

1. In Google Cloud Console, create a **Service Account** or set up **OAuth2** credentials.
2. If using a Service Account:
   - Download the JSON key file.
   - Share the Google Spreadsheet with the service account email.
3. In n8n, go to **Settings > Credentials > New Credential**.
4. Select **Google Sheets API** (OAuth2 or Service Account).
5. Paste or upload the credentials.
6. Test the connection.

### 2. WhatsApp Bearer Token (HTTP Header Auth)

1. In n8n, go to **Settings > Credentials > New Credential**.
2. Select **Header Auth**.
3. Set:
   - **Name**: `Authorization`
   - **Value**: `Bearer WHATSAPP_ACCESS_TOKEN`
4. Replace `WHATSAPP_ACCESS_TOKEN` with your actual token.
5. This credential is used by all HTTP Request nodes that call the WhatsApp API.

---

## Meta / WhatsApp Setup

### 1. Create a Meta App

1. Go to [developers.facebook.com](https://developers.facebook.com).
2. Create a new app and select **Business** type.
3. Add the **WhatsApp** product.

### 2. Get Your Credentials

From the **WhatsApp > API Setup** page:

- **Phone Number ID** — This is `WHATSAPP_PHONE_NUMBER_ID` (a numeric ID, not the phone number).
- **Temporary Access Token** — Use for testing. For production, create a **System User** token.

### 3. Add Test Phone Numbers

While in development mode, you can only send messages to verified test numbers:

1. Go to **WhatsApp > API Setup > To field**.
2. Click **Manage phone number list**.
3. Add phone numbers and verify them with a code.

### 4. Configure the Webhook

1. Go to **WhatsApp > Configuration**.
2. Set **Callback URL** to: `https://YOUR_N8N_DOMAIN/webhook/whatsapp-rsvp`
3. Set **Verify Token** to the same value as `WHATSAPP_VERIFY_TOKEN` in the workflow.
4. Click **Verify and Save**.
5. Under **Webhook fields**, subscribe to **messages**.

**Important**: The `inbound-rsvp-handler` workflow must be **active** before you verify the webhook, because Meta will send a GET request to verify ownership.

---

## Placeholder Reference

| Placeholder | File(s) | Notes |
|---|---|---|
| `WHATSAPP_ACCESS_TOKEN` | HTTP Header Auth credential in n8n | Your Meta access token |
| `WHATSAPP_PHONE_NUMBER_ID` | All 3 workflow JSON files | Found in WhatsApp API Setup page |
| `WHATSAPP_VERIFY_TOKEN` | `inbound-rsvp-handler.json` | Any random string you choose |
| `PARTNER_NAME` | `invitation-sender.json`, `reminder-workflow.json` | The partner's name in the invitation text |
| `REPLACE_WITH_GOOGLE_SHEET_ID` | All 3 workflow JSON files | From the Google Sheet URL |
| `REMINDER_MIN_HOURS` | `reminder-workflow.json` | Number (e.g., `24`) — minimum hours between reminders |

### How to replace placeholders

**Option A: Before importing** — Open each JSON file in a text editor and find/replace.

**Option B: After importing** — Open each node in n8n and update the relevant fields.

---

## Phone Number Format

All phone numbers in the Google Sheet must use international format **without** the `+` prefix:

- Correct: `14155551234`
- Incorrect: `+14155551234`
- Incorrect: `(415) 555-1234`

The WhatsApp API expects numbers without the `+` sign.

---

## Conversation Flow Reference

```
INVITATION SENDER                    INBOUND HANDLER
─────────────────                    ───────────────
Read Groups (NOT_SENT)
  │
  ▼
Read Guests for GroupID
  │
  ▼
Build intro message
  │
  ▼
Send WhatsApp message  ──────────►  User receives invitation
with [Start RSVP] button            with [Start RSVP] button
  │
  ▼
Update Group → SENT
                                     User taps [Start RSVP]
                                       │
                                       ▼
                                     Parse webhook
                                       │
                                       ▼
                                     Lookup Group by phone
                                       │
                                       ▼
                                     Update Group → IN_PROGRESS
                                       │
                                       ▼
                                     Send "Will {Guest1} attend?"
                                     with [YES] [NO]
                                       │
                                     User taps [YES] or [NO]
                                       │
                                       ▼
                                     Update Guest RSVP
                                       │
                                       ▼
                                     More guests? ──YES──► Send next question
                                       │
                                       NO
                                       │
                                       ▼
                                     Send summary message
                                       │
                                       ▼
                                     Update Group → COMPLETED
```

---

## Troubleshooting

### Webhook verification fails

- Make sure the `inbound-rsvp-handler` workflow is **active** (not just saved).
- Make sure the URL is correct and accessible from the internet.
- Check that `WHATSAPP_VERIFY_TOKEN` matches in both the workflow code and Meta configuration.

### Messages not sending

- Check the WhatsApp access token hasn't expired (temporary tokens expire in 24 hours).
- Verify the phone number is in the test numbers list (during development).
- Check n8n execution logs for API error responses.

### Bot not responding to button taps

- Make sure the webhook subscription includes the **messages** field.
- Check that the `inbound-rsvp-handler` workflow is active.
- Look at the n8n execution history for errors.

### Google Sheets errors

- Verify the sheet is shared with the service account email (if using service account auth).
- Check that tab names are exactly `Groups` and `Guests` (case-sensitive).
- Ensure column headers match exactly as documented.

---

## Rate Limits

The WhatsApp Business API has rate limits:

- **Test mode**: Up to 1,000 messages per day.
- **Production**: Depends on your tier (250 to 100,000+ per day).

The workflows include a 2-second delay between messages to avoid hitting rate limits during batch sends.
