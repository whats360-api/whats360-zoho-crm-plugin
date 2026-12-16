# Whats360 Order Alerts for Zoho CRM

Send WhatsApp order and record notifications from Zoho CRM through the Whats360 API, and keep the delivery result on the record itself.

- Extension namespace: `whats360alerts`
- Supported product: Zoho CRM
- Current release: 7.0 (private build, submitted for Marketplace review)
- Vendor: Whats360, https://whats360.live

## What it does

When a Deal is created in Zoho CRM, the extension calls the Whats360 API and sends a WhatsApp message with the deal name to the phone number of the linked account. The result is written back to the Deal field **Whats360 Alert Status**, so the sales team can see on the record whether the alert went out.

Nothing is sent until an admin connects their own Whats360 account: the API token and instance ID are entered in the extension settings, never in code.

## Requirements

- A Zoho CRM account with permission to install extensions.
- A Whats360 account with an API access token and an instance ID. Both are shown on https://whats360.live/user/developers.
- The account linked to the Deal must have a phone number in international format, for example +201030741766.

## Install

1. Open the extension listing and click Install.
2. Accept the terms and authorize the extension for your Zoho CRM organization.
3. Open Setup, then Marketplace, then Installed, then Whats360 Order Alerts, then Extension Settings.
4. Paste your Whats360 API Token and Instance ID and save.

## How it works

1. A Deal is created in Zoho CRM.
2. The workflow rule **Whats360 Order Alert** runs the function `whats360_send_order_alert2`.
3. The function reads the API token and instance ID from the extension settings, takes the phone number from the linked account, and calls `GET https://whats360.live/api/v1/send-text`.
4. The result is written to the Deal field **Whats360 Alert Status**, for example `WhatsApp sent to 201030741766`. If no phone number is found, the field says so instead of failing silently.

## Field reference

| Field | API name | Type | Module | Purpose |
| --- | --- | --- | --- | --- |
| Whats360 Alert Status | whats360alerts__Whats360_Alert_Status | Single Line (255) | Deals | Result of the last WhatsApp send attempt for that deal |

## Settings reference

| Setting | Purpose |
| --- | --- |
| Token | The access token from your Whats360 account |
| Instance ID | The WhatsApp instance that sends the message, for example `whats360user` |

## Support

- Email: info@whats360.live
- Website: https://whats360.live
- API documentation: https://whats360.live/user/developers

## License

MIT. See LICENSE.

