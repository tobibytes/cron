# cron

A scheduled GitHub Action that pings a Render-hosted backend every 5 minutes so its free-tier instance doesn't sleep.

## What's inside

A single workflow at [`.github/workflows/keep-alive.yaml`](.github/workflows/keep-alive.yaml):

- **Trigger:** `cron: */5 * * * *` (also `workflow_dispatch` for manual runs)
- **Action:** `curl -s -o /dev/null https://<service>/health`

The whole repo exists to host this single workflow — GitHub Actions runs on its schedule independent of any application code.

## Why

Render's free tier spins idle services down after 15 minutes. A periodic health-check keeps the container warm and saves ~1 minute of cold-start latency on the first request.

Adjust the cron expression or curl target to point at any service you want to keep warm.
