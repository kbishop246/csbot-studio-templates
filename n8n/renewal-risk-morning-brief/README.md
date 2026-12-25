# Renewal Risk Morning Brief

**Created by CSBot Studio.** Full guide and more workflows: [csbot.studio](https://csbot.studio) | [Starter kit](https://csbot.studio/starter-kit) | [Newsletter](https://csbotstudio.substack.com)

Score upcoming renewals every weekday morning with transparent risk rules, have an AI model explain each flag and suggest a next step, and let a CSM approve the brief in Slack before it is posted to the team.

- **File:** [`workflow.json`](workflow.json)
- **Built for:** n8n 3.0 (core nodes only)
- **Tools used:** Schedule Trigger, Webhook, OpenAI, Slack
- **Credentials needed:** OpenAI, Slack, Header Auth (for the on-demand webhook and, with live data, the signals endpoint)

## What it does

- Starts every weekday at 8:00 AM (workflow timezone America/New_York) or on demand through a webhook.
- Loads synthetic sample account signals, or fetches live signals from your own endpoint.
- Keeps accounts renewing inside the renewal window and scores them with visible rules: days to renewal, usage drop, open escalations and tickets, meeting gaps, champion changes, and sentiment.
- Asks the AI model for a brief with the reason for each flag and one next step per account. The model cannot add accounts that were not in the input.
- Posts the brief to a Slack review channel with **Approve** and **Decline** buttons. Only approved briefs go to the digest channel.
- Falls back to the rule based brief if the AI output is missing or invalid, alerts the review channel if the signals fetch fails, and posts a short note when no renewals are in the window.

## Node flow

1. **Every weekday morning** (Schedule Trigger) or **Run on demand (webhook)**
2. **Workflow settings**
3. **Use sample data?** then **Load sample account signals** or **Fetch account signals**
4. **Normalize accounts and score renewal risk**
5. **Any renewals in window?**
6. **Draft renewal risk brief (LLM)** with **OpenAI chat model**
7. **Build brief and fall back to rules if AI fails**
8. **CSM review gate: approve or decline brief**
9. **Brief approved?** then **Post approved brief to digest channel** or **Record held brief for manual follow up**

## Setup

1. Import `workflow.json` into n8n (editor menu, **Import from File**, or paste the JSON onto the canvas).
2. Open **OpenAI chat model** and add your OpenAI credential. Change the model if needed.
3. Add your Slack credential to every Slack node.
4. Open **Workflow settings** and set `reviewChannelId` and `digestChannelId` to Slack channel IDs. Adjust `renewalWindowDays` and `maxAccountsInBrief` if needed.
5. Leave `useSampleData` on for the first test. Click **Execute workflow** from **Every weekday morning**.
6. In Slack, review the brief and click **Approve and post** or **Decline and hold**.
7. For live data, set `useSampleData` to false, set `signalsApiUrl`, and add a Header Auth credential to **Fetch account signals**. The endpoint should return a JSON array of accounts, or an object with an `accounts`, `data`, or `results` array.
8. Add a Header Auth credential to **Run on demand (webhook)** before activating the workflow.

### Slack requirements in n8n 3.0

- Enable **Interactivity** on your Slack app and paste the n8n interactivity URL. Without it, approvals never resume the workflow.
- In n8n 3.0 and later, the Slack API credential also requires your Slack app's Signing Secret in the **Signature Secret** field (under **Basic Information** in your Slack app settings), or you can authenticate with Slack OAuth2.

## Expected account fields

`account_id`, `account_name`, `csm_owner`, `arr`, `renewal_date` (YYYY-MM-DD), `usage_change_pct_30d`, `open_tickets`, `open_escalations`, `last_meeting_days_ago`, `champion_status`, `sentiment`, `notes`.

## Tests worth running

- Sample data run: expect 4 of 5 sample accounts in the brief, with Northwind Logistics and Tailspin Toys high.
- Approve path posts to the digest channel. Decline path records the held brief and posts nothing.
- Turn off sample data with a bad URL: expect the fetch failure alert.
- Set `renewalWindowDays` to 1: expect the "no renewals in window" note.
- Temporarily break the OpenAI credential: expect the rule based brief.

## Limitations

- Repeats daily by design.
- Approval buttons need Slack app interactivity.
- If nobody responds within 4 hours, the brief is held.
- The workflow never contacts customers.
- Validated against n8n 3.x node definitions and imported into a fresh n8n instance. Not yet run end to end with live OpenAI or Slack credentials.

## License

MIT. Copyright 2026 CSBot Studio.
