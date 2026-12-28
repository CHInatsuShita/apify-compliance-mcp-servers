# OpenVEX / CycloneDX / CSAF 2.0 VEX Exploitability Triage & EU CRA Gate MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/github-com-chinatsushita-apify-compliance-mcp-servers-tree-main-servers-vex-sbom-cra-triage)

> **Official MCP Registry ID:** `io.github.CHInatsuShita/vex-sbom-cra-triage`
> **Apify Store:** [apify.com/chinatsushita/vex-sbom-cra-triage](https://apify.com/chinatsushita/vex-sbom-cra-triage)
> **Direct Standby Endpoint (Streamable HTTP):** `https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp`
> **Apify Hosted OAuth Endpoint:** `https://mcp.apify.com/?actors=chinatsushita/vex-sbom-cra-triage`

Eliminate **SBOM CVE alert fatigue** by reconciling **CycloneDX (1.4–1.6)** and **SPDX (2.2–2.3)** SBOMs with **OpenVEX v0.2**, **CycloneDX VEX**, and **OASIS CSAF 2.0 VEX** statements — enriched live against official **OSV.dev** (with official FIRST **CVSS v3.0 / v3.1 / v4.0** scoring), **CISA KEV**, and **FIRST EPSS** feeds. Enforces **CISA VEX Minimum Elements** (automatically rejecting unjustified `not_affected` claims), evaluates **EU Cyber Resilience Act (CRA) Art. 14** 24-hour early-warning release gates, and exports audit-ready OpenVEX v0.2 and CycloneDX 1.6 VEX artifacts.

**100% deterministic policy & VEX engine, 100% official public threat feeds, zero third-party API keys, zero web scraping, zero data retention.**

---

## Quick Connect

### Claude Code CLI (Direct Standby `/mcp`)

```bash
claude mcp add --transport http vex-sbom-cra-triage \
  https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Claude Code / Claude.ai / Claude Desktop (Zero-Token Apify OAuth)

```bash
claude mcp add --transport http vex-sbom-cra-triage \
  "https://mcp.apify.com/?actors=chinatsushita/vex-sbom-cra-triage"
# Then run /mcp in Claude Code to sign in with Apify OAuth (includes $5/month free credits)
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "vex-sbom-cra-triage": {
      "url": "https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "apify_token",
      "description": "Apify API Token (https://console.apify.com/settings/integrations)",
      "password": true
    }
  ],
  "servers": {
    "vex-sbom-cra-triage": {
      "type": "http",
      "url": "https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify_token}"
      }
    }
  }
}
```

---

## Exposed MCP Tools (4 Tools)

| Tool Name | Purpose | Key Inputs | Billable PPE Event(s) (Free / Bronze) |
| :--- | :--- | :--- | :--- |
| `triage_sbom_with_vex` | Full CycloneDX/SPDX SBOM + multi-format VEX reconciliation, CISA validation, live OSV (CVSS v3/v4.0) / KEV / EPSS enrichment, EU CRA gate & optional VEX export | `sbomJson` or `sbomUrl`, `vexDocuments?`, `vexUrls?`, `enrichOsv?`, `enrichCisaKev?`, `enrichEpss?`, `policyPreset?`, `epssThreshold?`, `generateOpenVex?`, `generateCycloneDxVex?`, `vexAuthor?` | `sbom-vex-triaged` ($0.025) + optional `live-threat-enrichment` ($0.010) + optional `vex-document-generated` ($0.010) |
| `validate_vex_document` | Audit OpenVEX v0.2, CycloneDX VEX, or CSAF 2.0 VEX against **CISA VEX Minimum Elements** & detect multi-vendor conflicts without an SBOM | `vexDocument?`, `vexDocuments?`, `vexUrl?`, `vexUrls?` | `vex-document-validated` ($0.005) |
| `generate_compliant_vex` | Generate CISA-compliant **OpenVEX v0.2.0** and/or **CycloneDX 1.6 VEX** JSON artifacts from an SBOM, upstream VEX, and live threat feeds | `sbomJson` or `sbomUrl`, `vexDocuments?`, `vexUrls?`, `outputFormat` (`"openvex"` \| `"cyclonedx_vex"` \| `"both"`), `vexAuthor?`, `enrichOsv?`, `enrichCisaKev?`, `enrichEpss?` | `sbom-vex-triaged` ($0.025) + `vex-document-generated` ($0.010) + optional `live-threat-enrichment` ($0.010) |
| `evaluate_eu_cra_gate` | Fast CI/CD & AI-agent **EU CRA Art. 14** release gate (`eu_cra_strict`, `cisa_kev_gate`, `enterprise_standard`, `audit_only`) returning boolean `passed`, `craReadinessStatus` & actionable findings | `sbomJson` or `sbomUrl`, `vexDocuments?`, `vexUrls?`, `policyPreset?`, `epssThreshold?`, `enrichOsv?`, `enrichCisaKev?`, `enrichEpss?` | `sbom-vex-triaged` ($0.025) + optional `live-threat-enrichment` ($0.010) |

> **Fair Billing:** Every Apify account starts with **$5/month free credits** (no credit card required). Automatic tier discounts apply (**Silver -10%**, **Gold+ -25%**). Malformed JSON, SSRF blocks, and 1-Click Built-In Demo runs incur **$0** custom event charges.

---

## 1-Click Public Example Tasks

1. [Triage CycloneDX SBOM with OpenVEX v0.2 & Live OSV/KEV/EPSS](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/triage-cyclonedx-sbom-with-openvex)
2. [EU Cyber Resilience Act (CRA) Art. 14 Active-Exploit Release Gate](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/eu-cra-art14-release-gate)
3. [Validate OpenVEX & Reject Unjustified `not_affected` Claims (CISA Minimum Elements)](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/validate-openvex-cisa-minimum-elements)
4. [Merge SPDX 2.3 SBOM with OASIS CSAF 2.0 VEX Advisories](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/merge-spdx-sbom-with-csaf2-vex)
5. [Generate CISA-Compliant CycloneDX 1.6 VEX from SBOM & Threat Feeds](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/generate-cyclonedx-16-vex-report)
6. [Prioritize CISA KEV & High-EPSS Vulnerabilities in CI/CD](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/cisa-kev-high-epss-triage-gate)
7. [Detect Conflicting Multi-Vendor VEX Statements (OpenVEX + CycloneDX VEX)](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/audit-conflicting-multi-vendor-vex)

---

## Data Sources, Security & Scope Notes

- **Official Public Threat Feeds:** OSV.dev (`api.osv.dev`), CISA KEV (`cisa.gov`), and FIRST EPSS (`api.first.org`) — zero third-party API keys, zero web scraping.
- **Strict SSRF Protection & Zero Retention:** Remote SBOM/VEX URLs require HTTPS with DNS + redirect-hop validation (max 3 hops, 20 MB cap). All payloads are processed strictly in memory and discarded on exit.
- **Plain-Spoken Limits:** Deterministic SBOM/VEX reconciliation and policy telemetry — does not perform static/dynamic code reachability analysis (SAST/eBPF) and does not constitute legal counsel or an official ENISA/CSIRT filing.

See the [root repository README](../../README.md) for all live compliance MCP servers and additional clients (Windsurf, n8n, batch REST API).
