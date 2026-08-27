# Siemba for Claude

Connects Claude to [Siemba](https://siemba.io), a Continuous Threat Exposure
Management (CTEM) platform. Once connected, Claude can run AI-driven
penetration tests (GenPT), review External Attack Surface Management (EASM)
findings, and manage assets directly from chat.

## Requirements

- An existing Siemba account (this plugin does not create accounts)
- Access to Siemba's GenPT and/or EASM products

## Install

```shell
/plugin marketplace add siemba/siemba-claude-plugin
/plugin install siemba@siemba-claude-plugin
```

On first use, Claude will guide you through connecting your Siemba account
(email/password, then a 2FA code, then a short validation step).

## Example prompts

- "Show me the open critical findings on our production assets."
- "Start a GenPT pentest against our staging environment."
- "What's the current EASM overview for our domains?"

## Privacy Policy

See [Siemba's Privacy Policy](https://siemba.io/privacy) for details on data
collection, usage, storage, and retention.

## Support

Contact support@siemba.io for help with this plugin.
