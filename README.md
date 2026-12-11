# Review Reputation Engine

## What this template does

This workflow watches your public reviews and handles them automatically:

1. Polls Google Business Profile and Trustpilot once an hour.
2. Normalizes both API response shapes into one common review record.
3. Scores sentiment from keyword hits and star rating, and labels each review `positive`, `neutral`, `negative`, or `urgent`.
4. Sends negative and urgent reviews to the owner as an escalation (Slack/Teams/Discord/email catch-hook).
5. Drafts a public reply for everything else and posts it back to the platform that produced the review.

It uses a schedule trigger, so it runs on any n8n instance with cron access (n8n Cloud, or self-hosted).

## How to use

1. Import this workflow into n8n (workflow JSON: `n8n-workflow.json` in this repository).
2. Set up the credentials (all generic n8n Header Auth):
   - **Google**: Header `Authorization` = `Bearer <Google OAuth access token>`, from a Google Cloud project with the Business Profile API enabled. Point the fetch URL at your business units' reviews endpoint.
   - **Trustpilot**: Header `apikey` = your Trustpilot API key; set your business unit ID in the fetch URL.
   - **Reply posting**: the token or key for the platform you are posting back to (Google or Trustpilot), matching the source.
   - **Escalation**: your Slack/Teams/Discord/email catch-hook URL; header auth usually not required.
3. Set the schedule to hourly (or the interval you prefer) in the schedule trigger node.
4. Activate the workflow. First run picks up the backlog of existing reviews; sentiment labels and the urgent threshold are editable in the Code nodes.

## Notes

- Review volume and API access: Trustpilot requires an API key per your plan tier; Google Business Profile API access may be gated for new Google Cloud projects, so allow time for enablement.
- Replies are posted automatically for non-negative reviews; negative/urgent ones are only escalated, never auto-replied.

## Provenance

See `PROVENANCE.md` in this directory (exported from n8n 1.x, validated via GitHub Actions).

---

## More templates

Browse 752 niche website and automation kits (static HTML from `$10`, Next.js from `$15`, n8n automations from `$20`):

**https://teamcaligex-eng.github.io/caligex-templates/**

Card checkout: https://whop.com/momentum-lab-4b5a