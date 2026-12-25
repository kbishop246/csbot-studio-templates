# Deal Won Sales to CS Onboarding Handoff

**Created by CSBot Studio.** Full guide and more workflows: [csbot.studio](https://csbot.studio) | [Starter kit](https://csbot.studio/starter-kit) | [Newsletter](https://csbotstudio.substack.com)

Turn a CRM Closed Won webhook into a kickoff brief and onboarding checklist, save it as a draft Google Doc, and let the receiving CSM approve the handoff in Slack before the onboarding team is notified.

- **File:** [`workflow.json`](workflow.json)
- **Built for:** n8n 3.0 (core nodes only)
- **Tools used:** Webhook, OpenAI, Google Docs, Slack
- **Credentials needed:** Header Auth (webhook), OpenAI, Google Docs OAuth2, Slack

## What it does

- Receives a Closed Won deal from a CRM webhook.
- Extracts deal, scope, goals, promises, risks, and stakeholder fields from flat, HubSpot style, or Salesforce style payloads.
- Checks for a deal ID and company, and rejects deals whose stage is not won. Problem payloads alert the review channel.
- Lists missing handoff fields (CS owner, goals, stakeholders, products, close date) as handoff gaps.
- Asks the AI model for a kickoff brief: snapshot, goals and success criteria, stakeholders, scope sold, promises to confirm, risks, kickoff agenda, onboarding checklist, and open questions for sales.
- Creates a Google Doc with the draft marked pending CSM approval.
- Posts the doc link to a Slack review channel with **Approve** and **Needs changes** buttons. Only approved handoffs are announced in the onboarding channel.
- Builds the doc from CRM fields alone if the AI output is missing or invalid, and includes the draft text in Slack if the Google Doc cannot be created.

## Node flow

1. **CRM deal won webhook**
2. **Workflow settings**
3. **Extract deal and stakeholder fields**
4. **Handoff payload valid?** (invalid payloads go to **Alert: incomplete or non won deal payload**)
5. **Draft kickoff brief and checklist (LLM)** with **OpenAI chat model**
6. **Build onboarding doc text**
7. **Create onboarding doc** and **Write handoff brief into doc**
8. **CSM approval gate for handoff**
9. **Handoff approved?** then **Notify onboarding channel of approved handoff** or **Tell review channel the handoff needs changes**

## Setup

1. Import `workflow.json` into n8n (editor menu, **Import from File**, or paste the JSON onto the canvas).
2. Add a Header Auth credential to **CRM deal won webhook**.
3. Add your OpenAI credential to **OpenAI chat model**, your Google Docs OAuth2 credential to both Google Docs nodes, and your Slack credential to every Slack node.
4. Open **Workflow settings** and set `reviewChannelId`, `onboardingChannelId`, optional `onboardingFolderId`, and `kickoffTargetDays`.
5. Use the test URL of the webhook and send the sample payload below with your header auth.
6. Check the Google Doc, then approve or mark the handoff in Slack.
7. Point your CRM Closed Won automation at the production webhook URL and activate the workflow.

### Slack requirements in n8n 3.0

- Enable **Interactivity** on your Slack app and paste the n8n interactivity URL. Without it, approvals never resume the workflow.
- In n8n 3.0 and later, the Slack API credential also requires your Slack app's Signing Secret in the **Signature Secret** field (under **Basic Information** in your Slack app settings), or you can authenticate with Slack OAuth2.

## Sample payload (synthetic)

```json
{
  "deal_id": "D-1001",
  "deal_name": "Northwind expansion",
  "company_name": "Northwind Logistics",
  "stage": "Closed Won",
  "amount": 48000,
  "close_date": "2026-12-20",
  "products_sold": ["Core", "Analytics"],
  "sales_owner": "Sample AE",
  "cs_owner": "Sample CSM A",
  "customer_goals": "Cut dispatch time by 20 percent",
  "promises_made": "Custom onboarding sessions",
  "stakeholders": [
    { "name": "Ana Lee", "title": "VP Ops", "role": "Champion", "email": "ana@example.com" }
  ]
}
```

## Tests worth running

- Sample payload: expect a draft doc and a Slack review request.
- HubSpot style payload with `properties` and `dealstage: closedwon`: expect a valid handoff.
- Payload without `deal_id`, and a Closed Lost payload: expect the review channel alert and no doc.
- Temporarily break the OpenAI credential: expect the CRM only handoff.
- Approve path announces in the onboarding channel. Needs changes path keeps the draft unapproved.

## Limitations

- Repeated CRM deliveries create another draft doc, so deduplicate in the CRM automation if needed.
- Nothing is sent to customers.
- Review window is 48 hours.
- Validated against n8n 3.x node definitions and imported into a fresh n8n instance. Not yet run end to end with live OpenAI, Slack, or Google Docs credentials.

## License

MIT. Copyright 2026 CSBot Studio.
