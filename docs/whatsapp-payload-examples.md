# WhatsApp Cloud API Payload Examples

This document contains example payloads for the WhatsApp Business Cloud API as used by the wedding RSVP bot.

---

## Outbound: Interactive Button Message (Invitation)

Sent by the **invitation-sender** workflow to introduce the invitation and offer a "Start RSVP" button.

```json
{
  "messaging_product": "whatsapp",
  "to": "14155551001",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": {
      "text": "Hello Alice Johnson, you are invited to celebrate the wedding of Michael & Sarah.\n\nThis invitation includes:\n• Alice Johnson\n\nPlease tap Start RSVP to begin."
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "START_RSVP",
            "title": "Start RSVP"
          }
        }
      ]
    }
  }
}
```

---

## Outbound: Interactive Button Message (Per-Guest Question)

Sent by the **inbound-rsvp-handler** to ask attendance for each guest.

```json
{
  "messaging_product": "whatsapp",
  "to": "14155551002",
  "type": "interactive",
  "interactive": {
    "type": "button",
    "body": {
      "text": "Will Bob Williams attend?"
    },
    "action": {
      "buttons": [
        {
          "type": "reply",
          "reply": {
            "id": "RSVP_YES",
            "title": "YES"
          }
        },
        {
          "type": "reply",
          "reply": {
            "id": "RSVP_NO",
            "title": "NO"
          }
        }
      ]
    }
  }
}
```

---

## Outbound: Text Message (Summary)

Sent by the **inbound-rsvp-handler** after all guests in a group have responded.

```json
{
  "messaging_product": "whatsapp",
  "to": "14155551002",
  "type": "text",
  "text": {
    "body": "Thank you. Your RSVP has been recorded.\n\n• Bob Williams: YES\n• Carol Williams: NO\n• Danny Williams: YES"
  }
}
```

---

## Inbound: Webhook Payload (Button Reply)

This is what Meta sends to your webhook when a user taps a button.

```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "id": "WHATSAPP_BUSINESS_ACCOUNT_ID",
      "changes": [
        {
          "value": {
            "messaging_product": "whatsapp",
            "metadata": {
              "display_phone_number": "15551234567",
              "phone_number_id": "WHATSAPP_PHONE_NUMBER_ID"
            },
            "contacts": [
              {
                "profile": {
                  "name": "Bob Williams"
                },
                "wa_id": "14155551002"
              }
            ],
            "messages": [
              {
                "from": "14155551002",
                "id": "wamid.ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh",
                "timestamp": "1710000000",
                "type": "interactive",
                "interactive": {
                  "type": "button_reply",
                  "button_reply": {
                    "id": "START_RSVP",
                    "title": "Start RSVP"
                  }
                }
              }
            ]
          },
          "field": "messages"
        }
      ]
    }
  ]
}
```

---

## Inbound: Webhook Payload (YES / NO Reply)

Same structure as above, but the button reply changes:

```json
{
  "interactive": {
    "type": "button_reply",
    "button_reply": {
      "id": "RSVP_YES",
      "title": "YES"
    }
  }
}
```

Or:

```json
{
  "interactive": {
    "type": "button_reply",
    "button_reply": {
      "id": "RSVP_NO",
      "title": "NO"
    }
  }
}
```

---

## Inbound: Webhook Verification (GET Request)

When you configure the webhook in Meta, it sends a GET request:

```
GET /webhook/whatsapp-rsvp?hub.mode=subscribe&hub.verify_token=YOUR_VERIFY_TOKEN&hub.challenge=1234567890
```

Your endpoint must respond with the `hub.challenge` value as plain text with HTTP 200.

---

## Inbound: Status Update (Delivery Report)

Meta also sends status updates (delivered, read, etc.). These are **not** user messages and should be ignored.

```json
{
  "object": "whatsapp_business_account",
  "entry": [
    {
      "id": "WHATSAPP_BUSINESS_ACCOUNT_ID",
      "changes": [
        {
          "value": {
            "messaging_product": "whatsapp",
            "metadata": {
              "display_phone_number": "15551234567",
              "phone_number_id": "WHATSAPP_PHONE_NUMBER_ID"
            },
            "statuses": [
              {
                "id": "wamid.ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefgh",
                "status": "delivered",
                "timestamp": "1710000005",
                "recipient_id": "14155551002"
              }
            ]
          },
          "field": "messages"
        }
      ]
    }
  ]
}
```

The **inbound-rsvp-handler** detects the absence of `messages` in the payload and responds with HTTP 200 without processing.
