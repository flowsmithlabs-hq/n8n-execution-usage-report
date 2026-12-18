# n8n execution usage report

A free n8n workflow that tells you, every Monday, **whether you will hit your n8n execution limit this month**, and which workflows use up your runs.

It reads your runs through the n8n API, counts them per workflow for the current billing cycle, and projects where you will end the month. You get one email with:

- runs used so far, out of your plan's limit, and the projected total for the cycle
- the date you would reach the limit at the current pace
- the workflows that use the most runs, with their share and the last 7 days
- a tip next to each heavy workflow: schedules that fire every few minutes, and workflows whose failed runs still count
- a 14-day chart
- manual test runs, sub-workflow runs and error workflow runs kept out of the total, because n8n doesn't count them toward your plan

It is **read-only** and uses **no AI**.

Example of the email, in short:

```
n8n usage: My n8n
Billing cycle 1 Dec to 31 Dec, day 15.7 of 31

1,522 of 2,500 runs used (61%). On track to go over.
At this pace the cycle ends at about 3,003 runs (120% of your limit).
You would reach the limit around 26 Dec.

Where the runs go               Runs   Share   Last 7 days
Inbox poller                    1,000   66%    434
  Its schedule fires about 21,600 times a month. If hourly is enough, that drops to 720.
Orders webhook                    522   34%    225
  120 of its 522 runs failed. A run counts once it starts, so fixing the failures saves runs.
```

## Setup (5 minutes)

1. In n8n: **Create workflow → ⋯ → Import from File** and pick [`n8n-execution-usage-report.json`](n8n-execution-usage-report.json).
2. **Settings → n8n API → Create an API key** (read scopes are enough). Add it as an n8n API credential (base URL `https://<your-n8n>/api/v1`) to **Get all workflows** and **Get runs of this cycle**.
3. Add an SMTP credential to **Email the report**.
4. In the **Settings** node, set `editor_url`, `monthly_execution_limit`, `billing_cycle_start_day`, `email_to` and `email_from`.
5. Run it once with **Run report now**, then publish it for the weekly Monday run.

## Settings

| Setting | Default | What it does |
|---|---|---|
| `instance_name` | `My n8n` | Name shown in the report |
| `editor_url` | | Your n8n address. Used to read the runs and to link to each workflow |
| `email_to` / `email_from` | | Who gets the report, and the sender |
| `monthly_execution_limit` | `2500` | Your plan's execution limit. `0` if you have none: you still get the counts and the projection |
| `billing_cycle_start_day` | `1` | Day of the month your plan's cycle starts (1 to 28) |
| `warn_at_percent` | `80` | Projected use that counts as "close to the limit" |
| `max_runs_to_read` | `10000` | Cap on runs read per report. The email says so if the cap cut the cycle short |
| `top_workflows` | `10` | How many workflows the table shows |
| `ignore_workflows` | `[]` | Workflow names or IDs to leave out |
| `email_only_when_warning` | `false` | `true`: only email when you are close to or over the limit |

## Good to know

- Counts come from the runs n8n has saved. Runs that n8n already pruned, and successful runs of workflows set not to save them, are missing. The email names those workflows.
- What counts follows [n8n's docs on executions](https://docs.n8n.io/build/understand-workflows/understand-executions): production runs count; manual test runs, sub-workflow runs (only the parent counts) and error workflow runs don't. Check your own plan too.

## Requirements

- n8n 2.x, self-hosted or n8n Cloud (tested on n8n 2.49 against a real instance)
- An n8n API key and an SMTP account

Don't have n8n yet? [Start with n8n Cloud](https://n8n.io/pricing/) or self-host it for free.

## More workflows

This is one of the free workflows from [Flowsmith Labs](https://flowsmithlabs.com/?utm_source=github&utm_medium=readme&utm_campaign=usage-report): tested n8n workflow packs for sales, marketing, finance, support, IT, ops, HR and legal.

- [Weekly n8n health audit](https://github.com/flowsmithlabs-hq/n8n-workflow-health-audit): scores every workflow and catches risky setups
- [AI error triage for n8n](https://github.com/flowsmithlabs-hq/n8n-ai-error-triage): tells you why a workflow failed and what to try first
- [Free Sampler Pack](https://flowsmithlabs.com/free-sampler?utm_source=github&utm_medium=readme&utm_campaign=usage-report): nine workflows, one from each department pack
- [All 100 workflows](https://flowsmithlabs.com/workflows?utm_source=github&utm_medium=readme&utm_campaign=usage-report)

## Licence

MIT. Use it, change it, share it.
