# Publish log

Record of what was published, where, and what is still open. No secret values are recorded here, only where each one lives.

## Zoho Marketplace - Whats360 Order Alerts for Zoho CRM

| Field | Value |
| --- | --- |
| Platform | Zoho Marketplace, US data center |
| Vendor account | info@whats360.live |
| Developer portal | portal265009572 |
| Extension plugin id | 4612630000000320005 |
| Namespace | whats360orderalerts |
| Service | Zoho CRM |
| Test organization | org951612142 (crm.zoho.com) |
| Developer console | https://platform.zoho.com/portal/portal265009572/editAction.do?pluginId=4612630000000320005&tab=pluginPublishPage |

### Published versions

| Version | Date (EET) | Status | Notes |
| --- | --- | --- | --- |
| 3.0 | 16 Dec 2026, 19:32 | Private | API token editable from Extension Settings, Whats360 Alert Status field on Deals |
| 2.0 | 15 Dec 2026, 19:20 | Deprecated | Added the status field and the settings |
| 1.0 | 15 Dec 2026, 19:08 | Deprecated | Initial release |

Install URL (private, version 3.0): https://crm.zoho.com/market/installPrivatePlugin.do?portalName=portal265009572&nameSpace=whats360orderalerts&versionIndex=4612630000000321005

### Open item: version 4.0 could not be published

The publish action in the developer console returns: "Your extension cannot be published as it doesn't include any components or customizations." The extension still lists its custom field on Deals and its custom properties, so the message does not match the visible state.

The developer console pages under Automate (Workflow, Functions, Webhooks) embed the developer sandbox at plugin-whats360orderalerts.zohosandbox.com. After the sandbox restarted twice on 16 Dec 2026 (around 06:10 and 06:15 EET), that embedded frame fails with "refused to connect", so the Deluge function cannot be opened from the console to edit the draft.

Consequence: the corrected function code exists only in the developer sandbox copy, not in the publishable draft. Marketplace submission is on hold until publishing works.

### Secrets map

| Secret | Where it lives | Notes |
| --- | --- | --- |
| Whats360 API token | Zoho extension setting Whats360_API_Token, entered by each admin | Never stored in this repository, never in the extension code |
| Whats360 instance id | Zoho extension setting Whats360_Instance_ID | Not a secret, but configured per organization |
| Zoho account password | Vault entry "Zoho Developer - Whats360" | Never written to any file |
| GitHub credentials | Vault entries for whats360-api | Never written to any file |
