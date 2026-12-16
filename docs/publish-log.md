# Publish log

Record of what was published, where, and what is still open. No secret values are recorded here, only where each one lives.

## Zoho Marketplace - Whats360 Order Alerts for Zoho CRM

| Field | Value |
| --- | --- |
| Platform | Zoho Marketplace, US data center |
| Vendor account | info@whats360.live |
| Developer portal | Partner Console (vendor account info@whats360.live) |
| Extension name | Whats360 Order Alerts |
| Extension plugin id | Kept in the developer console, not published |
| Namespace | whats360alerts |
| Service | Zoho CRM |
| Test organization | Zoho CRM test org (id kept in the developer console, not published) |
| Developer console | Zoho Developer Console, extension publish page (link kept private) |

### Published versions

| Version | Date (EET) | Status | Notes |
| --- | --- | --- | --- |
| 7.0 | 16 Dec 2026, 10:29 | Private, submitted for review | Phone cleanup fixed, delivery status written back to the deal, verified on a live deal |
| 6.0 | 16 Dec 2026, 10:25 | Deprecated | Diagnostics build |
| 5.0 | 16 Dec 2026, 10:17 | Deprecated | Map literal for the update call |
| 4.0 | 16 Dec 2026, 10:11 | Deprecated | Namespaced field API name |
| 3.0 | 16 Dec 2026, 09:51 | Deprecated | Adds the Deals field component |
| 2.0 | 16 Dec 2026, 09:41 | Deprecated | Regex fix in the phone cleanup |
| 1.0 | 16 Dec 2026, 09:15 | Deprecated | First private release |

Install URL (private, version 7.0): kept in the developer console, not published (it names the vendor portal and the version index).

### What was verified

A Deal created in the test organization runs the workflow rule **Whats360 Order Alert**, which calls the Deluge function, which calls `GET https://whats360.live/api/v1/send-text` and writes the result to the Deal field **Whats360 Alert Status**. Live result on deal "Whats360 Alert Final Proof": `WhatsApp sent to 201030741766`.

### Marketplace submission

Version 7.0 was submitted for Marketplace review on 16 Dec 2026. Zoho confirmed on screen: "Extension submitted for Marketplace Review". Review feedback arrives by email to info@whats360.live.

### Components

| Component | Name | Notes |
| --- | --- | --- |
| CRM variable | whats360alerts__Token | Admin editable in Extension Settings, single line, read and write |
| CRM variable | whats360alerts__Instance_ID | Admin editable in Extension Settings, single line, read and write |
| Field (Deals) | whats360alerts__Whats360_Alert_Status | Single line, 255 characters, holds the last delivery result |
| Workflow rule | Whats360 Order Alert | Deals, on create, all deals, instant action |
| Function | whats360_send_order_alert2 | Reads the settings, calls the Whats360 API, writes the status |

### Secrets map

| Secret | Where it lives | Notes |
| --- | --- | --- |
| Whats360 API token | Zoho extension setting Token, entered by each admin | Never stored in this repository, never in the extension code |
| Whats360 instance id | Zoho extension setting Instance ID | Not a secret, but configured per organization |
| Zoho account password | Vault entry "Zoho Developer - Whats360" | Never written to any file |
| GitHub credentials | Vault entries for whats360-api | Never written to any file |


