![Foliopar — Private fund workflows](docs/foliopar.png)

# <img src="plugins/claude/assets/icon.png" width="36" alt=""> Foliopar for private fund teams

[![Install on Claude](https://img.shields.io/badge/Install_on_Claude-Official_directory-005c4b?logo=claude&logoColor=white)](https://claude.ai/customize/plugins/id/bf5941db-9ca1-40aa-b873-50c6363979e0%40anthropic-plugin-directory?via=directory)
[![Latest release](https://img.shields.io/github/v/release/davendra/foliopar-plugins?color=005c4b&label=Release)](https://github.com/davendra/foliopar-plugins/releases/latest)
[![15 skills](https://img.shields.io/badge/Skills-15-005c4b)](#skill-library)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-listed-005c4b)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.davendra%2Ffoliopar/versions/latest)
[![Sample tools](https://img.shields.io/badge/Sample_tools-2-006779)](#connect-the-sample-server)

Reconcile a fund’s closing NAV, trace a waterfall payment or prepare an LP update from redacted figures in your chat. Foliopar gives controllers, fund administrators and investor relations teams **15 reusable workflows** for ChatGPT, Claude Code and Codex.

[Download the plugins](https://foliopar.com/plugins) · [Try the browser demo](https://foliopar.com/plugins#mcp) · [Agent guide](https://foliopar.com/plugins/install.md) · [Checksums](index.json) · [Privacy](PRIVACY.md)

## Start with a discrepancy

> Use the NAV bridge. We opened at £100m, received £20m in contributions, distributed £8m and recorded £6m in net gains. The administrator shows £117m at close. Reconcile the difference and list the evidence to check.

| Movement | Change | Running NAV |
|---|---:|---:|
| Opening balance | — | £100m |
| Contributions | +£20m | £120m |
| Distributions | −£8m | £112m |
| Net gains | +£6m | **£118m** |

The reported balance is **£1m below** the calculated close. Check settlement cut-offs, accruals and any adjustments already included in gains before proposing a correction.

## Choose an installation

| Client | Route | What you get |
|---|---|---|
| Claude Code, Cowork and Claude apps | [Install on Claude](https://claude.ai/customize/plugins/id/bf5941db-9ca1-40aa-b873-50c6363979e0%40anthropic-plugin-directory?via=directory) | Official directory listing with 15 skills |
| 💬 ChatGPT web | [Upload the ChatGPT ZIP](#chatgpt-web) | 15 skills and the sample MCP configuration |
| ⌘ Claude Code | [GitHub marketplace](#claude-code) or extracted ZIP | 15 namespaced skills and the sample server |
| ⌨️ Codex | [GitHub marketplace](#codex) | 15 skills and the sample MCP configuration |
| 🔌 MCP-only setup | [Remote connector](#connect-the-sample-server) | Two fixed sample tools only |

Choose one installation route per client. Check workspace permissions before adding plugins. The GitHub marketplace is maintained by Foliopar. The official MCP Registry lists the remote server separately.

### ChatGPT web

1. Download [the ChatGPT ZIP](https://foliopar.com/plugins/foliopar-chatgpt-1.1.0.zip) and [verify the archive](#verify-the-archive).
2. Open [Plugins](https://chatgpt.com/plugins) → **Add** → **Upload plugin archive**. Choose the ZIP and select **Add plugin**.
3. Open Foliopar and check for **15 skills** and **1 MCP server**. Try the NAV bridge prompt above in a client with the plugin enabled.

### Claude Code

```sh
claude plugin marketplace add davendra/foliopar-plugins
claude plugin install foliopar@foliopar
```

Restart Claude Code. Run `/foliopar:nav-bridge` with the example figures. Check `/mcp` for the Foliopar connection.

<details>
<summary>Load the Claude ZIP for one session</summary>

Download [the Claude archive](https://foliopar.com/plugins/foliopar-claude-1.1.0.zip), verify it and extract it into a new folder named `foliopar`. Preserve hidden files. From the parent folder run

```sh
claude plugin validate ./foliopar
claude --plugin-dir ./foliopar
```

</details>

### Codex

```sh
codex plugin marketplace add davendra/foliopar-plugins
codex plugin add foliopar@foliopar
codex plugin list
```

Check for **installed, enabled**. Restart Codex and ask it to use Foliopar’s NAV bridge skill.

### Verify the archive

Compare the entire SHA-256 digest with the matching package in [the release index](https://foliopar.com/plugins/index.json). Stop if they differ. In PowerShell use `Get-FileHash` with the downloaded filename.

```sh
shasum -a 256 foliopar-chatgpt-1.1.0.zip
shasum -a 256 foliopar-claude-1.1.0.zip
```

## How data moves

```mermaid
flowchart LR
  A[Redacted figures] --> B[Skill in your chat]
  B --> C[Draft analysis]
  C --> D[Human review]
  E[Sample request] --> F[MCP tool with empty arguments]
  F --> G[Fixed synthetic results]
  G --> H[Example in your chat]
  style B fill:#005c4b,color:#fff
  style F fill:#005c4b,color:#fff
```

The skills work in the host assistant. Your chat provider processes the material you share with it. The two optional tools accept empty argument objects. They have no access to fund accounts and cannot approve, transfer or post anything.

## Skill library

Select any skill to inspect its instructions. Both distributions carry the same workflows.

| Skill | Question it answers |
|---|---|
| **📒 Accounting and close** | |
| [NAV bridge](plugins/claude/skills/nav-bridge/SKILL.md) | Which movements explain the closing balance? |
| [Cash reconciliation](plugins/claude/skills/bank-reconciliation/SKILL.md) | Which items explain a bank-to-ledger difference? |
| [Management fees](plugins/claude/skills/management-fee-check/SKILL.md) | Does the invoice reflect the agreed base, rate and offsets? |
| [Expense allocation](plugins/claude/skills/expense-allocation/SKILL.md) | Which funds were overcharged or undercharged? |
| [Quarter-end checklist](plugins/claude/skills/quarter-close/SKILL.md) | What evidence or approval still blocks the close? |
| **📊 Capital and performance** | |
| [Capital calls](plugins/claude/skills/capital-call-check/SKILL.md) | Do investor receipts match each notice? |
| [Unfunded commitments](plugins/claude/skills/unfunded-commitment/SKILL.md) | How much capital remains callable? |
| [Distribution allocation](plugins/claude/skills/distribution-check/SKILL.md) | Do gross entitlements reconcile to net notices? |
| [Waterfall review](plugins/claude/skills/waterfall-review/SKILL.md) | What does each LP and GP tier receive? |
| [Fund multiples](plugins/claude/skills/fund-multiples/SKILL.md) | How much value is realised versus residual? |
| [Pacing review](plugins/claude/skills/pacing-review/SKILL.md) | When does the projected cash deficit peak? |
| [Valuation movements](plugins/claude/skills/valuation-review/SKILL.md) | How much of the change came from units, price or FX? |
| **📋 Reporting and oversight** | |
| [LP update](plugins/claude/skills/lp-report/SKILL.md) | How can approved figures become a quarterly draft? |
| [DDQ evidence](plugins/claude/skills/ddq-evidence/SKILL.md) | Which diligence responses lack supporting records? |
| [Side letters](plugins/claude/skills/side-letter-tracker/SKILL.md) | What obligation is due, when and for whom? |

## A quarter-end review

```mermaid
flowchart TD
  A[Cash reconciliation] --> C[NAV bridge]
  B[Valuation review] --> C
  C --> D{Balances agree?}
  D -->|No| E[Document exception and request evidence]
  E --> C
  D -->|Yes| F[Check sign-offs and reporting obligations]
  F --> G[Draft LP update]
  G --> H[Reviewer decides whether to release]
```

Run each step explicitly. The diagram shows a suggested review process. The plugin does not schedule jobs or distribute reports.

### Two more prompts to try

**Capital calls** · “A and B each owe £50. A paid £45 and B paid £55. Show fund and investor differences separately.” The fund reconciles, while A is short £5 and B has overpaid £5.

**Waterfall** · “Allocate £150 after £100 of capital and £10 of preference to LPs. No catch-up. Split the balance 80% LP and 20% GP.” Expect £142 for LPs and £8 for the GP.

## Connect the sample server

In Claude, add a custom web connector under Connectors. In another compatible client select Streamable HTTP with no authentication. Skip this step if the plugin already connected the server.

```text
https://foliopar.com/mcp
```

| Tool | Arguments | Expected result |
|---|---|---|
| `foliopar_demo_returns` | `{}` | Synthetic TVPI 1.30×, DPI 0.40× and RVPI 0.90× |
| `foliopar_demo_pacing` | `{}` | Baseline and stress scenarios with eight quarters each |

Inspect the actual tool result to confirm the connection. No test account or API key is needed. [Server metadata](server.json) · [Protocol check](https://foliopar.com/plugins/install.md)

## Troubleshooting and maintenance

| Symptom | What to check |
|---|---|
| 405 in a browser | The MCP endpoint accepts POST. Use an MCP client or the browser demo. |
| Tools appear but skills are missing | A connector alone provides tools. Install the plugin in a supported client. |
| Plugin upload unavailable | Check workspace policy and upload permissions with your administrator. |
| Repeated server entries | Remove a duplicate manual connection before reconnecting. |
| Missing or inconsistent figures | Supply the period, currency and calculation basis. Keep unresolved differences visible for review. |

**Update** · Compare [releases](https://github.com/davendra/foliopar-plugins/releases) and verify the new archive. Keep the prior ZIP for rollback. In Claude Code run `claude plugin marketplace update foliopar` then `claude plugin update foliopar@foliopar`.

**Remove** · Uninstall the uploaded plugin in ChatGPT, run `claude plugin uninstall foliopar@foliopar` or `codex plugin remove foliopar@foliopar`. Remove separately configured connectors in the client.

**Support** · [Report a reproducible issue](https://github.com/davendra/foliopar-plugins/issues) with the client, version and a synthetic example. Keep private information and security details out of public issues.

**Scope** · Use redacted data and review every result against source records. This software provides draft analysis for professional review. It does not provide investment, tax or legal advice. [Privacy](PRIVACY.md) · [Licence](LICENSE)
