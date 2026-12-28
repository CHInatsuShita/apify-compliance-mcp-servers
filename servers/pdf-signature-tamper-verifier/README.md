# PDF Digital Signature, Tamper Forensics & PDF/A Compliance MCP Server

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/github-com-chinatsushita-apify-compliance-mcp-servers-tree-main-servers-pdf-signature-tamper-verifier)

> **Official MCP Registry ID:** `io.github.CHInatsuShita/pdf-signature-tamper-verifier`
> **Apify Store:** [apify.com/chinatsushita/pdf-signature-tamper-verifier](https://apify.com/chinatsushita/pdf-signature-tamper-verifier)
> **Direct Standby Endpoint (Streamable HTTP):** `https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp`
> **Apify Hosted OAuth Endpoint:** `https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier`

Cryptographically verify **PAdES** (`B-B`, `B-T`, `B-LT`, `B-LTA`), **eIDAS**, **PKCS#7**, **DocuSign**, and **Adobe Sign** PDF digital signatures; detect post-signing tampering and **PDF Shadow Attacks**; traverse compressed PDF 1.5+ `ObjStm` streams for hidden `/JavaScript`, `/Launch`, and `/OpenAction` threats; detect **Factur-X / ZUGFeRD / XRechnung** hybrid e-invoices; and run deterministic **ISO 19005 PDF/A-1/2/3/4** preflight audits.

Powered by deterministic open-source cryptographic engines (`pyHanko`, `cryptography`, `asn1crypto`, `pypdf`) inside an isolated **Apify Single-Tenant Standby** container — **zero web scraping, zero data retention, zero local install.**

---

## Quick Connect

### Claude Code CLI (Direct Standby `/mcp`)

```bash
claude mcp add --transport http pdf-signature-tamper-verifier \
  https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Claude Code / Claude.ai / Claude Desktop (Zero-Token Apify OAuth)

```bash
claude mcp add --transport http pdf-signature-tamper-verifier \
  "https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier"
# Then run /mcp in Claude Code to sign in with Apify OAuth (includes $5/month free credits)
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pdf-signature-tamper-verifier": {
      "url": "https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp",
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
    "pdf-signature-tamper-verifier": {
      "type": "http",
      "url": "https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify_token}"
      }
    }
  }
}
```

---

## Exposed MCP Tools (4 Tools)

| Tool Name | Purpose | Key Inputs (`url` or `base64`) | Billable PPE Event(s) (Free / Bronze) |
| :--- | :--- | :--- | :--- |
| `verify_pdf_signatures` | Cryptographic `/ByteRange` hash & CMS/PKCS#7 verification, Shadow Attack & incremental-update diffing, PAdES tier, RFC 3161 TSA, X.509 & eIDAS QCStatements | `url` or `base64`, `fileName?`, `verifyTrustChain?`, `trustedRootCertsPem?`, `useEuLotl?`, `pdfPassword?` | `pdf-signature-audit` ($0.015) + optional `trust-chain-lotl-check` ($0.005) |
| `inspect_pdf_security_and_threats` | Decompressed `ObjStm` traversal for `/JavaScript`, `/JS`, `/OpenAction`, `/AA`, `/Launch`, `/RichMedia`, external `/URI`, embedded files & Factur-X/ZUGFeRD XML | `url` or `base64`, `fileName?`, `pdfPassword?` | `pdf-signature-audit` ($0.015) |
| `audit_pdfa_conformance` | Deterministic ISO 19005 PDF/A-1/2/3/4 archival preflight (XMP `pdfaid`, encryption prohibition, font embedding, ICC OutputIntent) | `url` or `base64`, `fileName?`, `pdfPassword?` | `pdf-signature-audit` ($0.015) + `pdfa-conformance-audit` ($0.005) |
| `evaluate_document_policy` | End-to-end compliance gate (`standard_integrity`, `strict_pades_bt`, `archival_pdfa`, `zero_active_content`) returning boolean `policyEvaluation.passed` | `url` or `base64`, `fileName?`, `policyPreset?`, `checkPdfA?`, `checkSecurityThreats?`, `verifyTrustChain?`, `useEuLotl?`, `pdfPassword?` | `pdf-signature-audit` ($0.015) + optional `pdfa-conformance-audit` ($0.005) / `trust-chain-lotl-check` ($0.005) |

> **Fair Billing:** Every Apify account starts with **$5/month free credits** (no credit card required). Automatic tier discounts apply (**Silver -10%**, **Gold+ -25%**). Non-PDFs, SSRF-blocked URLs, and 1-Click Built-In Demo runs incur **$0** custom event charges.

---

## 1-Click Public Example Tasks

Test live cryptographic verdicts in your browser before connecting your agent:

1. [Verify PAdES & eIDAS Digital Signatures & Certificates](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/verify-pades-eidas-signed-pdf)
2. [Detect PDF Tampering, Broken CMS Hashes & Shadow Attacks](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/detect-pdf-tampering-shadow-attack)
3. [Audit Multi-Signer Contract PDFs (51 Signatures)](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/audit-multi-signature-contract-pdf)
4. [Verify DocuSign & Adobe Sign PKCS#7 PDFs via Webhook](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/verify-docusign-adobe-sign-pdf-webhook)
5. [Audit PDF/A-1/2/3/4 Archival Compliance & Font Embedding](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/audit-pdfa-archival-compliance)
6. [Scan Inbound PDFs for Hidden JavaScript, Launch & Attachments](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/scan-pdf-javascript-active-content)
7. [Verify Factur-X & ZUGFeRD Hybrid PDF/A-3 E-Invoices](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/inspect-facturx-zugferd-signed-einvoice)

---

## Security & Scope Notes

- **Strict SSRF Protection:** HTTPS-only, DNS-validated across every redirect hop (max 3 hops), blocking loopback, RFC 1918, cloud metadata (`169.254.169.254`), CGNAT, and reserved ranges; 25 MB streaming cap.
- **Zero Data Retention:** PDFs are processed strictly in memory inside your isolated single-tenant Apify container and discarded when execution finishes.
- **Plain-Spoken Limits:** Verdicts (`VALID_INTACT`, `TAMPERED`, `QES_CANDIDATE`, `pdfAConformance.preflightPassed`) are deterministic technical forensics signals, not legal advice or a formal eIDAS QVAL / accredited veraPDF certification.

See the [root repository README](../../README.md) for all live compliance MCP servers and additional clients (Windsurf, n8n, batch REST API).
