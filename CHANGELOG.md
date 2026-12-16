# Changelog

All notable changes to Whats360 Order Alerts for Zoho CRM.

## 7.0 - 2026-12-16

- Delivery status now lands on the deal. The status text fits the field limit, so the write-back no longer fails.
- Verified end to end on a live deal: the workflow rule calls the function, the function calls the Whats360 API, and the deal shows the result.
- Submitted to the Zoho Marketplace for review.

Known limit: the Whats360 Alert Status field holds 255 characters. The extension writes a short status (`WhatsApp sent to <number>`). Any longer status text must be trimmed before it is written, or the field rejects it while the rule still reports success.

## 6.0 - 2026-12-16

- Diagnostics build used to capture the API response during testing.

## 5.0 - 2026-12-16

- The update call now uses a map literal.

## 4.0 - 2026-12-16

- The status is written to the extension field using its full API name, \`whats360alerts__Whats360_Alert_Status\`.

## 3.0 - 2026-12-16

- Adds the Whats360 Alert Status field on Deals as an extension component, so the extension owns the field it writes.

## 2.0 - 2026-12-16

- Fixes the phone number cleanup: the Deluge replaceAll call takes a regular expression, so the previous pattern failed.

## 1.0 - 2026-12-16

- First private release: sends a WhatsApp order alert through Whats360 when a Deal is created in Zoho CRM, with the API token and instance ID configured in Extension Settings.

