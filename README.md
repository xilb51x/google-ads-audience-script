# google-ads-audience-script

README v1.0 — updated Dec 16 2026

**What it is:** a Google Ads (formerly AdWords) script, "Campaign Audience Copying" (Version 1.0 in its header, maintained by brainlabsdigital.com). It takes the audiences and audience bid adjustments on one template campaign and applies them to every other campaign that matches name filters, then labels those campaigns. Used to mass-update audiences (for example exclusions) across campaigns.

**Status:** Legacy (2019), not maintained. Added Jan 2019; nothing runs from this repo. It uses the legacy `AdWordsApp` API, which may no longer work in current Google Ads scripts (not verified).

## Files
| File | What it holds |
|---|---|
| `script v1.1` | The script (JavaScript for the Google Ads Scripts editor) |
| `CHANGELOG.md` | Change history |
| `docs/KNOWLEDGE_TRANSFER.md` | Full handoff doc |
| `CLAUDE.md` | Rules for AI coding partners |

## How to use
1. In Google Ads, open Tools > Bulk actions > Scripts and create a new script.
2. Paste `script v1.1`.
3. Edit only the Options block at the top: `campaignToCopy`, `campaignNameContains`, `campaignNameDoesNotContain`, `ignorePausedCampaigns`, `copyNegativeLists`, `includeShoppingCampaigns`, `labelName`.
4. Run **Preview** first to see the changes, then Run. Changed campaigns get the label set in `labelName`.

No tests, no secrets (it runs with the Ads account's own permissions). Never commit account IDs. Do not run against a live Ads account without James's OK.

See the [knowledge-transfer doc](docs/KNOWLEDGE_TRANSFER.md) for the full handoff.
