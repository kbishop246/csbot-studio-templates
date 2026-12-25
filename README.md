# CSBot Studio Templates: n8n and Make.com Workflows for Customer Success

Open-source Customer Success automation templates, **Created by CSBot Studio**.

- Website and directory: [csbot.studio](https://csbot.studio)
- Starter kit: [csbot.studio/starter-kit](https://csbot.studio/starter-kit)
- All 164 published Customer Success workflows: [csbot.studio/directory](https://csbot.studio/directory)
- Newsletter: [CSBot Studio on Substack](https://csbotstudio.substack.com)

## Overview

CSBot Studio publishes practical AI workflows for Customer Success teams: renewals, onboarding, sales to CS handoffs, support escalations, and account health. This repository holds our three n8n 3.0 Customer Success workflow templates as importable JSON files, each with its own setup guide.

Every template keeps a person in the loop. Drafts go to a Slack review channel with approval buttons, and nothing reaches the wider team until a CSM approves it. None of the templates contact customers.

The templates use core n8n nodes only (no community nodes) and ship with synthetic sample data. They have been validated against n8n 3.x node definitions and imported into a fresh n8n instance, but they have not been run end to end against live OpenAI, Slack, or Google Docs accounts. Test them with sample data before connecting production systems.

## The 3 n8n 3.0 templates

| Template | Folder | Tools used | What it solves |
| --- | --- | --- | --- |
| Renewal Risk Morning Brief | [n8n/renewal-risk-morning-brief](n8n/renewal-risk-morning-brief) | n8n Schedule Trigger, Webhook, OpenAI, Slack | Scores accounts renewing soon every weekday morning with transparent risk rules, has AI explain each flag and suggest a next step, and lets a CSM approve the brief in Slack before it is posted to the team. |
| Deal Won Sales to CS Onboarding Handoff | [n8n/deal-won-sales-to-cs-onboarding-handoff](n8n/deal-won-sales-to-cs-onboarding-handoff) | n8n Webhook, OpenAI, Google Docs, Slack | Turns a CRM Closed Won webhook into an AI kickoff brief and onboarding checklist, saves it as a draft Google Doc, and lets the receiving CSM approve the handoff in Slack before onboarding is notified. |
| Support Escalation and Churn Monster Triage | [n8n/support-escalation-churn-monster-triage](n8n/support-escalation-churn-monster-triage) | n8n Webhook, OpenAI, Slack | Classifies escalated support tickets by urgency and likely churn risk archetype, drafts an internal CSM alert with evidence and a suggested counter-play, and requires CSM approval in Slack before the alert reaches the escalation channel. |

## Quick start (n8n 3.0)

1. Open the template folder above and download `workflow.json` (or copy its raw contents).
2. In n8n, create a new workflow, open the editor menu, and choose **Import from File**. You can also paste the JSON directly onto the canvas.
3. Add your credentials:
   - **OpenAI** on the **OpenAI chat model** node (all three templates).
   - **Slack** on every Slack node (all three templates).
   - **Header Auth** on the webhook nodes (and on **Fetch account signals** in the Renewal Risk Morning Brief when using live data).
   - **Google Docs OAuth2** on both Google Docs nodes (Deal Won handoff only).
4. Open the **Workflow settings** node and replace the placeholder Slack channel IDs and thresholds with your own.
5. Run a manual test with the included sample data (or the sample payload in each template README) before activating.

### Slack note for n8n 3.0

- **Signing Secret:** In n8n 3.0 and later, the **Slack API** credential requires your Slack app's Signing Secret in the **Signature Secret** field. You can find it under **Basic Information** in your Slack app settings. Alternatively, authenticate with Slack OAuth2.
- **Interactivity:** The approval buttons use Slack "send and wait for response". Enable **Interactivity** on your Slack app and paste the n8n interactivity URL, or approvals will never resume the workflow.
- The webhook-triggered templates (Deal Won handoff and Support Escalation triage, plus the on-demand webhook in the Renewal Risk Morning Brief) should have Header Auth configured before you activate them.

Each template README lists the expected input fields, a synthetic sample payload, and the tests worth running.

## Curated Make.com Customer Success workflows

Prefer Make? These published workflows on csbot.studio cover common Customer Success jobs and include a **Build This Workflow** section with an **Open Make** option:

| Published workflow | What it helps with |
| --- | --- |
| [Audit a Sales-to-CS handoff](https://csbot.studio/workflows/sales-to-cs-handoff-audit) | Checks for missing commitments before the first kickoff call. |
| [Detect stalled onboardings and draft CSM re-engagement](https://csbot.studio/workflows/onboarding-stall-detector-csm-reengagement-drafts) | Flags stalled onboarding accounts and drafts re-engagement outreach for CSM review. |
| [Renewal Exception Queue](https://csbot.studio/workflows/renewal-exception-queue) | Finds automated renewals that need a person, such as failed payments, plan changes, or churn signals. |
| [Track stale customer commitments before renewal](https://csbot.studio/workflows/stale-customer-commitment-tracker) | Matches promises made to customers against completion evidence and flags overdue items. |
| [Pix, Boleto, and Card Payment Failure Save Queue](https://csbot.studio/workflows/pix-boleto-card-payment-failure-save-queue) | Prioritizes failed recurring payments across Pix, boleto, and card before they become involuntary churn. |

More n8n workflows are published in the directory, for example [Escalate angry support tickets to Slack with n8n](https://csbot.studio/workflows/n8n-gemini-support-escalation-agent) and [Score SaaS churn risk daily with n8n and GPT-4](https://csbot.studio/workflows/n8n-gpt4-daily-churn-risk-retention-engine).

Some links on csbot.studio are affiliate links, and each page that uses them carries an affiliate disclosure.

## Newsletter

Get new Customer Success AI workflows, templates, and practitioner guides from the [CSBot Studio newsletter on Substack](https://csbotstudio.substack.com).

## Contributing

Issues and suggestions are welcome. If a node behaves differently on your n8n version, please open an issue with your n8n version and the error message.

## License

[MIT](LICENSE). Copyright 2026 CSBot Studio.
