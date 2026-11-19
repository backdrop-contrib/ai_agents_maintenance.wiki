## AI Agents Maintenance

Schedule assistants to propose site maintenance tasks. Administrators review
proposals in a queue and apply approved items with the matching task handler.

## Set up a scheduled assistant

1. Enable AI Agents Maintenance and AI Agents. Enable AI Assistants to
   configure scheduled assistants.
2. On each assistant's backing agent, enable `maintenance_propose_change` and
   `maintenance_list_proposals`.
3. With `administer ai maintenance`, open **AI Maintenance**
   (`admin/config/ai/ai-agents/maintenance`) and select **Settings**.
4. Under **Cron behavior**, select a dedicated active service account with
   maintenance access and the content permissions required by the tasks.
   Set the minimum interval and the number of approved items to apply per run.
5. Under **Scheduled assistants**, choose and enable an assistant and enter the
   trigger prompt. Save the settings.

## Review and apply changes

Use the **Dashboard** to run a scheduled assistant manually or let Backdrop
cron run it. Open **Queue** to inspect a proposal and approve or reject it.
Use the queue to apply approved changes, or let cron apply its configured
batch. A recommendation can be advisory. Check the Settings task list for
handlers that support automatic application.

## Troubleshooting

- If a run produces no proposals, check the selected assistant's allowed roles,
  the service account's access, and the backing agent's enabled tools.
- If scheduled runs are missing, check that automatic scanning is enabled and
  that Backdrop cron has run after the configured interval.
- If an approved item fails to apply, review its status and the **Log** tab
  before retrying.
