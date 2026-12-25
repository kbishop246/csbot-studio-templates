# Support Escalation and Churn Monster Triage

**Created by CSBot Studio.** Full guide and more workflows: [csbot.studio](https://csbot.studio) | [Starter kit](https://csbot.studio/starter-kit) | [Newsletter](https://csbotstudio.substack.com)

Classify escalated support tickets by urgency and the likely churn risk archetype, draft an internal CSM alert with evidence and a suggested counter-play, and require CSM approval in Slack before the alert reaches the escalation channel.

- **File:** [`workflow.json`](workflow.json)
- **Built for:** n8n 3.0 (core nodes only)
- **Tools used:** Webhook, OpenAI, Slack
- **Credentials needed:** Header Auth (webhook), OpenAI, Slack

## What it does

- Receives an escalated ticket, optionally with account context, from a helpdesk webhook.
- Normalizes Zendesk, Intercom, Freshdesk, HubSpot, or custom payloads.
- Sets a minimum urgency from helpdesk priority, outage, access, data or security language, cancellation or competitor language, escalation language, reopened count, account value, and renewal timing.
- Asks the AI model for one archetype (Disengaged, Cash-Strapped, Abandoned, Championless, Ghosted, Stuck, DIY, Bad Fit, Support Fatigued, Black Swan, or No Churn Signal), an alternate when evidence is mixed, evidence, an internal counter-play, and questions for the CSM.
- Validates the archetype and urgency against allowed values and never lets urgency fall below the rule based minimum.
- Posts the internal alert to a Slack review channel with **Approve** and **Hold** buttons. Only approved alerts go to the escalation channel.
- Uses keyword rules if the AI output is missing or invalid. Invalid payloads are recorded and skipped.

## Node flow

1. **Support ticket webhook**
2. **Workflow settings**
3. **Normalize ticket and account context**
4. **Ticket payload valid?** (invalid payloads go to **Record invalid ticket payload**)
5. **Classify churn archetype and urgency (LLM)** with **OpenAI chat model**
6. **Validate classification and draft internal alert**
7. **CSM review gate: approve internal alert**
8. **Alert approved?** then **Post approved alert to escalation channel** or **Record held alert**

## Setup

1. Import `workflow.json` into n8n (editor menu, **Import from File**, or paste the JSON onto the canvas).
2. Add a Header Auth credential to **Support ticket webhook**.
3. Add your OpenAI credential to **OpenAI chat model** and your Slack credential to every Slack node.
4. Open **Workflow settings** and set `reviewChannelId`, `escalationChannelId`, `highValueArr`, and `renewalSoonDays`.
5. Use the test URL of the webhook and send the sample payload below with your header auth.
6. Review the alert in Slack and approve or hold it.
7. Point your helpdesk escalation automation at the production webhook URL and activate the workflow.

### Slack requirements in n8n 3.0

- Enable **Interactivity** on your Slack app and paste the n8n interactivity URL. Without it, approvals never resume the workflow.
- In n8n 3.0 and later, the Slack API credential also requires your Slack app's Signing Secret in the **Signature Secret** field (under **Basic Information** in your Slack app settings), or you can authenticate with Slack OAuth2.

## Sample payload (synthetic)

```json
{
  "ticket": {
    "id": 5512,
    "subject": "Production outage, cannot login",
    "description": "Our team has been locked out since this morning. This is the third time. We are considering switching to a competitor.",
    "priority": "urgent",
    "tags": ["escalation"],
    "reopened_count": 2
  },
  "account": {
    "account_name": "Northwind Logistics",
    "csm_owner": "Sample CSM A",
    "arr": 48000,
    "renewal_date": "2027-01-31",
    "usage_change_pct_30d": -34,
    "champion_status": "left company"
  }
}
```

## Tests worth running

- Sample payload: expect critical urgency and a suggested archetype with evidence.
- Low priority how to question with no account context: expect low urgency and No Churn Signal or a mild archetype.
- Payload without ticket id and subject: expect the skipped record and no Slack message.
- Temporarily break the OpenAI credential: expect the keyword rule classification.
- Approve path posts to the escalation channel. Hold path records the alert and posts nothing.

## Limitations

- The archetype is always a suggestion and the CSM confirms it.
- The workflow never messages customers.
- Review window is 24 hours.
- Archetype names are inspired by churn risk taxonomies used in Customer Success and are not affiliated with any vendor.
- Validated against n8n 3.x node definitions and imported into a fresh n8n instance. Not yet run end to end with live OpenAI or Slack credentials.

## License

MIT. Copyright 2026 CSBot Studio.
