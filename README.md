# Quikirr

Connect your Quikirr account to work with customer analytics directly from Antigravity: find saved analyses, start a new analysis from a workbook link or upload, read ARR and retention results, configure calculation settings and workbook cuts, and download Excel workbooks.

## Prerequisites

- An active Quikirr account (sign in once at [quikirr.com](https://quikirr.com) if your account has not been initialized yet).
- Access to at least one saved Quikirr analysis, or a revenue workbook to analyze.

## Setup and Authentication

This plugin connects to Quikirr's remote Streamable HTTP MCP server at `https://mcp.quikirr.com/api/mcp` using OAuth 2.0 (`auth.quikirr.com`). No API keys or local environment variables are required.

1. Install and enable the **Quikirr** plugin.
2. Sign in with your Quikirr account when prompted and approve the requested scopes (`analytics.read`, `analytics.write`, `analytics.export`, and `offline_access`).
3. You see only the analyses your Quikirr account can open.

## Example Workflows

- **Find and summarize analyses:** "Show my Quikirr analyses and summarize the latest results."
- **Configure workbook cuts:** "Add Region alongside Segment in my Summary Waterfalls, then export the Excel workbook."
- **Analyze a new workbook:** "Analyze this revenue workbook in Quikirr. The values are monthly recurring revenue in USD."
- **Filter across portfolio companies:** "Which of my analyses have net retention under 100%?"

## Scope and Behavior

- **Excel-first release:** Exports produce the same Excel workbooks built by Quikirr's Download workbook flow, delivered as private download links valid for 15 minutes. PowerPoint deck generation is deferred from this release.
- **In-chat intake:** Direct link and file intake keep source review, mapping review, explicit no-acquisition/no-migration confirmation, final processing approval, results, and Excel delivery in chat. Special acquisition or migration treatment rules use Quikirr's validated editor.

## Support and Privacy

- Help and setup guide: [quikirr.com/connectors](https://quikirr.com/connectors)
- Privacy policy: [quikirr.com/privacy](https://quikirr.com/privacy)
- Terms of service: [quikirr.com/terms](https://quikirr.com/terms)
- Support: [support@quikirr.com](mailto:support@quikirr.com)
