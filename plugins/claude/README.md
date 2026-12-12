# Foliopar for ChatGPT and Claude

Use 15 private fund skills for accounting, distributions, investor reporting and due diligence.
The skills work from redacted figures supplied in chat or synthetic examples.
The optional MCP connection provides two fixed examples. It cannot access accounts or make changes.

## Install from GitHub

Choose one installation method per client. [Browse the public source](https://github.com/davendra/foliopar-plugins) or use the [ZIP downloads](https://foliopar.com/plugins).

### Claude Code

```sh
claude plugin marketplace add davendra/foliopar-plugins
claude plugin install foliopar@foliopar
```

Restart Claude Code and try `/foliopar:nav-bridge` with the example below. Update with `claude plugin marketplace update foliopar` followed by `claude plugin update foliopar@foliopar`. Remove with `claude plugin uninstall foliopar@foliopar`.

### Codex

```sh
codex plugin marketplace add davendra/foliopar-plugins
codex plugin add foliopar@foliopar
```

Restart Codex after installation. To remove it run `codex plugin remove foliopar@foliopar`.

## Install from ZIP or connect tools only

1. Read [the release index](https://foliopar.com/plugins/index.json). Select packages.chatgpt for ChatGPT or packages.claude for Claude Code. Download the HTTPS URL to a fresh directory. Compare the full SHA-256 using shasum -a 256 FILE or Get-FileHash FILE on Windows. Stop on mismatch. Inspect the skill links and archive before installing. Respect workspace permissions.
2. ChatGPT web — open Plugins, choose Add ZIP file where available and select the ChatGPT archive. If the server is missing, use Add custom MCP server with the URL below and no authentication. If uploads are disabled, ask the workspace owner. Do not create duplicate connections.
3. Claude Code — extract the Claude archive into a new folder named foliopar, preserving hidden files. From its parent run `claude plugin validate ./foliopar` then `claude --plugin-dir ./foliopar`. Check /mcp and try /foliopar:fund-multiples with a demo request. This loads the plugin for this session.
4. Claude web or Desktop — in Settings → Connectors add a custom connector using the URL below. This installs tools only. For other MCP clients use Streamable HTTP with the same URL.

## Verify

Try the NAV bridge skill with opening NAV 100, contributions 20, distributions 8, net gains 6 and reported close 117. Expect a calculated close of 118 and a reported shortfall of 1.

Endpoint https://foliopar.com/mcp (no credentials). Send JSON-RPC over POST with Content-Type application/json and Accept application/json, text/event-stream. Initialise with protocol 2025-06-18, clientInfo and capabilities, send notifications/initialized, then tools/list. Use the negotiated MCP-Protocol-Version header. GET returns 405 by design.

Call foliopar_demo_returns with {}. Expect synthetic true, TVPI 1.30x, DPI 0.40x and RVPI 0.90x. Call foliopar_demo_pacing with {} for eight quarters per scenario. Never send client data or secrets. If no tools appear, confirm the URL, review connector permissions and start a new chat. A successful offline answer alone does not verify MCP.

## Update and remove

Compare the version and checksum in the index. Verify a fresh archive before replacing the previous upload or extracted directory. Keep the previous ZIP for rollback. To remove, uninstall the uploaded plugin or omit --plugin-dir on the next launch. Disconnect separately added servers in connector settings.

[Privacy](https://github.com/davendra/foliopar-plugins/blob/main/PRIVACY.md) · [Setup guide](https://foliopar.com/plugins)

## Included skills

- [bank-reconciliation](https://foliopar.com/plugins/skills/bank-reconciliation/SKILL.md) — Match settled cash ledger entries to redacted bank activity.
- [capital-call-check](https://foliopar.com/plugins/skills/capital-call-check/SKILL.md) — Compare capital call notices with receipts by investor and identify mismatches hidden by a balanced fund total.
- [ddq-evidence](https://foliopar.com/plugins/skills/ddq-evidence/SKILL.md) — Map due diligence questions to dated supporting evidence and gaps.
- [distribution-check](https://foliopar.com/plugins/skills/distribution-check/SKILL.md) — Compare declared distributions against investor entitlements and deductions.
- [expense-allocation](https://foliopar.com/plugins/skills/expense-allocation/SKILL.md) — Check shared invoices against an agreed allocation policy.
- [fund-multiples](https://foliopar.com/plugins/skills/fund-multiples/SKILL.md) — Reconcile TVPI, DPI and RVPI for a private fund or demonstrate Foliopar returns using sample cash flows.
- [lp-report](https://foliopar.com/plugins/skills/lp-report/SKILL.md) — Draft an investor update from approved quarter-end figures and commentary.
- [management-fee-check](https://foliopar.com/plugins/skills/management-fee-check/SKILL.md) — Recalculate a management fee invoice against the agreed fee basis and offsets.
- [nav-bridge](https://foliopar.com/plugins/skills/nav-bridge/SKILL.md) — Reconcile opening and closing fund NAV across a reporting period.
- [pacing-review](https://foliopar.com/plugins/skills/pacing-review/SKILL.md) — Compare baseline and stressed private fund pacing over eight quarters, including liquidity needs and ending NAV.
- [quarter-close](https://foliopar.com/plugins/skills/quarter-close/SKILL.md) — Organise close dependencies and identify missing sign-offs.
- [side-letter-tracker](https://foliopar.com/plugins/skills/side-letter-tracker/SKILL.md) — Extract investor reporting obligations and deadlines from supplied clauses.
- [unfunded-commitment](https://foliopar.com/plugins/skills/unfunded-commitment/SKILL.md) — Track remaining callable commitments and eligible recalls by investor.
- [valuation-review](https://foliopar.com/plugins/skills/valuation-review/SKILL.md) — Separate changes in holdings from price and exchange rate effects.
- [waterfall-review](https://foliopar.com/plugins/skills/waterfall-review/SKILL.md) — Trace a distribution through specified capital, preference and carry tiers.


## Example prompts

- Compare two calls of £50 each with receipts of £45 and £55. Show both investor differences.
- Reconcile £100 of opening NAV, £20 contributions, £8 distributions and £6 net gains to reported NAV of £117.
- Trace £150 through £100 capital and £10 preference to LPs, no catch-up and an 80/20 LP/GP residual split.

[Support](https://github.com/davendra/foliopar-plugins/issues) · [Documentation](https://github.com/davendra/foliopar-plugins#readme)
