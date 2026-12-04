# Knowledge Transfer: google-ads-audience-script

_Last updated: 2026-12-04 12:40 ET by CTO Assistant 1_

_Public repo: this document intentionally lists no private identifiers, box paths or secret inventory._

## Purpose and architecture
Public repo holding one file, `script v1.1` (Jan 2019): a Google Ads (AdWords) script maintained by brainlabsdigital.com, "Campaign Audience Copying". It takes the audiences and bid adjustments on one template campaign and applies them to all other campaigns matching name filters, then labels them. Options at the top of the file include `campaignToCopy`, `campaignNameContains`, `campaignNameDoesNotContain`, `ignorePausedCampaigns`, `copyNegativeLists`, `includeShoppingCampaigns`, `labelName`. Repo description: mass updating audiences in Google Ads for exclusion.

## Where it runs
| Component | Host | Schedule | Function / job id |
|---|---|---|---|
| Google Ads account Scripts editor | Pasted by hand into the Google Ads UI; nothing in this repo runs it | whatever is set in the Ads UI: unknown | none |

## Data stores
| Store | Table / path | What it holds | Backup location |
|---|---|---|---|
| GitHub | this repo | the files themselves | this repo (GitHub is the backup) |

## Secrets (names and paths only, never values)
None in the repo. The script uses the Google Ads account's own login/permissions when run inside the Ads UI. Never commit account IDs or tokens.

## How to run and test
No automated tests. Google Ads scripts offer a Preview mode: run in preview first to see changes without applying them.

## Rollback
Docs-only changes: `git revert` the commit. Content files are plain text, so any older version is recoverable from git history. Changes the script already made inside Google Ads (audiences, labels) are not in git; label `Campaign audience applied` (default) marks affected campaigns.

## Current status and known gotchas
Static since 2019; script uses the legacy `AdWordsApp` API, which may be obsolete or sunset: unknown.

## Owners and users
Owner: James. No bot consumes it. Upstream: BrainLabs.

## AI bridge (handoff for Claude, ChatGPT, or another AI)
Read `script v1.1`, edit only the Options block, preview before running. Do not run against a live Ads account without James's OK.
