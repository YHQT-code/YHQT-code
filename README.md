# HANZIVA Labs

Local-first open-source tools for tabular data reconciliation, verifiable file deliveries, and CI/agent checks.

## Core Data & Verifiable Delivery Tools

| Tool | What it does | Try / Install | Source |
| --- | --- | --- | --- |
| **DataKit** | Local-first workbench for cleaning, validating, and reconciling tabular data, plus browser CSV tools | [CSV Compare](https://yhqt-code.github.io/hanziva-labs/datakit/compare/) · [CSV Join Audit](https://yhqt-code.github.io/hanziva-labs/datakit/join/) · [7-Order Demo](https://yhqt-code.github.io/hanziva-datakit/#workbench) | [GitHub](https://github.com/YHQT-code/hanziva-datakit) |
| **BundleDiff** | Compare local folders or FileLedger SHA-256 manifests and catch same-size edits | [Try in browser](https://yhqt-code.github.io/hanziva-bundlediff/?example=1) · [Verify download](https://yhqt-code.github.io/hanziva-bundlediff/verify/) | [GitHub](https://github.com/YHQT-code/hanziva-bundlediff) |
| **FileLedger** | Generate and verify offline SHA-256 manifests for file handoffs | `brew install yhqt-code/hanziva/fileledger` · [Browser tool](https://yhqt-code.github.io/hanziva-bundlediff/folders/) | [GitHub](https://github.com/YHQT-code/hanziva-fileledger) |
| **RunReceipt** | Record a local command's inputs, outputs, and exit status as a verifiable SHA-256 receipt | `brew install yhqt-code/hanziva/runreceipt` · [Check receipt](https://yhqt-code.github.io/hanziva-bundlediff/?example=1#receipt-results) | [GitHub](https://github.com/YHQT-code/hanziva-runreceipt) |
| **CSV Review & Git CLI** | Review CSV diffs and catch unsafe many-to-many joins in PRs or local Git revisions | [PR template](https://github.com/YHQT-code/csv-review-starter) · `gh extension install YHQT-code/gh-csv-compare` | [Starter](https://github.com/YHQT-code/csv-review-starter) · [CLI](https://github.com/YHQT-code/gh-csv-compare) |
| **HANZIVA Checks MCP** | Run CSV join audits, FileLedger manifest diffs, and story checks locally from MCP clients | [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=hanziva-checks-mcp) | [GitHub](https://github.com/YHQT-code/hanziva-checks-mcp) |

中文零安装浏览器入口：[CSV 对账工具](https://yhqt-code.github.io/hanziva-labs/datakit/compare/zh/) · [CSV 合并预检](https://yhqt-code.github.io/hanziva-labs/datakit/join/zh/) · [DataKit 中文演示](https://yhqt-code.github.io/hanziva-datakit/)

## Independent Interactive Demos (Maintenance Mode)

- **[Ridge Relay](https://yhqt-code.github.io/hanziva-ridge-relay/)** — Daily 6×6 route puzzle in English, 简体中文, and Español ([Source](https://github.com/YHQT-code/hanziva-ridge-relay))
- **[StoryGraph](https://yhqt-code.github.io/hanziva-storygraph/workbench/)** — Static Twee & JSON branching-story checker and offline HTML player ([Play demo](https://yhqt-code.github.io/hanziva-storygraph/demo/) · [Source](https://github.com/YHQT-code/hanziva-storygraph))

[Browse the full project catalog](https://yhqt-code.github.io/hanziva-labs/) · [Portfolio & governance](https://github.com/YHQT-code/hanziva-labs/blob/main/PORTFOLIO.md)
