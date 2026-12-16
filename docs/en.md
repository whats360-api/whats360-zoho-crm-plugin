# Setup guide (English)

This guide walks through connecting Whats360 Order Alerts to your Zoho CRM organization.

## Before you start

You need:

- A Whats360 account. Sign in at https://whats360.live/login
- Your Whats360 API access token and instance ID. Both are on https://whats360.live/user/developers
- A Zoho CRM account with admin rights, so you can install the extension and edit settings.

## Step 1: Get your Whats360 API token

1. Open https://whats360.live/user/developers
2. Copy the value under Access Token. It is a long string of letters and numbers.
3. Copy the instance ID shown on the same page, for example \`whats360user\`.

Keep the token private. Do not paste it into an email, a chat, or a public repository.

## Step 2: Install the extension in Zoho CRM

1. In Zoho CRM open Setup, then Extensions, then Marketplace.
2. Search for Whats360 Order Alerts and open the listing.
3. Click Install, accept the terms, and authorize the extension for your organization.

## Step 3: Enter your Whats360 settings

1. In Zoho CRM open Setup, then Extensions, then Whats360 Order Alerts.
2. Open Extension Settings.
3. Paste your API Token and Instance ID.
4. Save.

The token is stored in the extension settings of your organization. It is never written into the extension code.

## Step 4: Add a phone number to the account

The alert is sent to the phone number of the account linked to the Deal.

1. Open Accounts and pick the account you use for orders.
2. Set Phone to the number in international format, for example \`+201030741766\`.
3. Save.

## Step 5: Test it

1. Create a Deal for that account, for example "Test order" with any amount.
2. Save the Deal.
3. Open the Deal. The field **Whats360 Alert Status** shows the result, for example \`Message sent successfully! (+201030741766)\`.
4. Check the phone: the WhatsApp message arrives from your connected Whats360 instance.

If the field says "No WhatsApp number found", the linked account has no phone number yet.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| The field stays empty | The workflow rule is turned off | In Setup, Automation, Workflow Rules, open Whats360 Order Alert and check that it is active |
| The field says the token is missing | Extension Settings were never saved | Open Extension Settings and save the token and instance ID again |
| The message does not arrive | The number is not on WhatsApp or is missing the country code | Use the full international format, for example +201030741766 |
| The field shows an error from the API | The token was revoked or the instance is disconnected | Create a new token on the Whats360 developers page and save it in Extension Settings |

## Field limits

The **Whats360 Alert Status** field holds 255 characters. The extension writes a short status, for example `WhatsApp sent to +201030741766`, so it stays well inside that limit. If you change the function, keep the status text under 255 characters: a longer text is rejected by the field and the delivery result is not saved, even though the rule still reports a successful run.

## Support

Email info@whats360.live and include the Deal record ID and the text shown in Whats360 Alert Status.

