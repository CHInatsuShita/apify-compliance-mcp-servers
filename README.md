# Deterministic Compliance & Verification MCP Servers (Apify Standby)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Transport: Streamable HTTP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0A7EA4)](https://modelcontextprotocol.io/)
[![Hosted on Apify](https://img.shields.io/badge/Hosted%20on-Apify%20Standby-00C853)](https://apify.com/chinatsushita)

**Three production-grade, deterministic Remote Model Context Protocol (MCP) servers** for **cryptographic PDF forensics**, **SBOM + VEX exploitability triage (EU CRA)**, and **ISO 8583 / EMV Field 55 card payment decoding with PCI-DSS masking** — exposing **12 typed MCP tools** over stateless **Streamable HTTP (`/mcp`)** on **Apify Single-Tenant Standby**.

- **Zero local installs & zero browser bloat:** Pure-Python deterministic engines in `256 MB` isolated single-tenant containers.
- **Zero data retention & zero web scraping:** All PDFs, SBOMs, VEX files, and payment frames are processed strictly in memory and discarded on exit.
- **Predictable Pay-Per-Event (PPE) billing:** Every Apify account includes **$5/month in free platform credits** (no credit card required), **$0 idle server cost**, **$0 failed-input / demo charges**, and automatic **Silver (-10%)** / **Gold+ (-25%)** discounts.
- **Connect with Bearer Token OR Zero-Token OAuth:** Connect directly to each Standby `/mcp` endpoint with an Apify token, or connect with browser OAuth via `https://mcp.apify.com`.

---

## Live Remote MCP Servers (3 Servers · 12 Typed Tools)

| MCP Server | Official Registry ID | Direct Standby Endpoint (`/mcp`) | Apify OAuth Gateway | Apify Store & Primary PPE Price |
| :--- | :--- | :--- | :--- | :--- |
| [**PDF Signature, Tamper & PDF/A Auditor**](./servers/pdf-signature-tamper-verifier/README.md) | `io.github.CHInatsuShita/pdf-signature-tamper-verifier` | `https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp` | `https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier` | [Store](https://apify.com/chinatsushita/pdf-signature-tamper-verifier) · **$0.015** / PDF (`4` tools) |
| [**OpenVEX / CycloneDX / CSAF VEX Triage & EU CRA Gate**](./servers/vex-sbom-cra-triage/README.md) | `io.github.CHInatsuShita/vex-sbom-cra-triage` | `https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp` | `https://mcp.apify.com/?actors=chinatsushita/vex-sbom-cra-triage` | [Store](https://apify.com/chinatsushita/vex-sbom-cra-triage) · **$0.025** / SBOM (`4` tools) |
| [**ISO 8583 & EMV Field 55 Decoder + PCI-DSS Masking**](./servers/iso8583-emv-pci-decoder/README.md) | `io.github.CHInatsuShita/iso8583-emv-pci-decoder` | `https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp` | `https://mcp.apify.com/?actors=chinatsushita/iso8583-emv-pci-decoder` | [Store](https://apify.com/chinatsushita/iso8583-emv-pci-decoder) · **$0.008** / frame (`4` tools) |

> **All 3 Servers via One Apify OAuth URL:**
> `https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier,chinatsushita/vex-sbom-cra-triage,chinatsushita/iso8583-emv-pci-decoder`

---

## Quick Start: Connect Your MCP Client

Get a free Apify API token ($5/month free credits, no credit card) at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) — or use **Apify OAuth** with zero tokens to paste.

### 1. Claude Code CLI

**Option A — Direct Standby `/mcp` (lowest latency, exposes all 4 native tools per server directly):**

```bash
export APIFY_TOKEN="apify_api_your_token_here"

claude mcp add --transport http pdf-signature-tamper-verifier \
  https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"

claude mcp add --transport http vex-sbom-cra-triage \
  https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"

claude mcp add --transport http iso8583-emv-pci-decoder \
  https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

**Option B — Hosted Apify MCP Server (Zero-Token OAuth 2.0 browser login for all 3 servers):**

```bash
claude mcp add --transport http apify-compliance \
  "https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier,chinatsushita/vex-sbom-cra-triage,chinatsushita/iso8583-emv-pci-decoder"
# Run /mcp inside Claude Code to sign in to Apify via OAuth
```

### 2. Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "pdf-signature-tamper-verifier": {
      "url": "https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    },
    "vex-sbom-cra-triage": {
      "url": "https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    },
    "iso8583-emv-pci-decoder": {
      "url": "https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

*(Prefer OAuth in Cursor? Replace the entries above with `"apify-compliance": { "url": "https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier,chinatsushita/vex-sbom-cra-triage,chinatsushita/iso8583-emv-pci-decoder" }`.)*

### 3. VS Code / GitHub Copilot (`.vscode/mcp.json` or portable `.mcp.json`)

This repository ships a ready-to-use portable [`.mcp.json`](./.mcp.json) at the root. For VS Code's interactive secret prompt (`.vscode/mcp.json`), use:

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
    },
    "vex-sbom-cra-triage": {
      "type": "http",
      "url": "https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify_token}"
      }
    },
    "iso8583-emv-pci-decoder": {
      "type": "http",
      "url": "https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${input:apify_token}"
      }
    }
  }
}
```

### 4. Windsurf / Devin Desktop (`mcp_config.json`)

Open Cascade's MCP menu -> **Open MCP config file** (`~/.codeium/windsurf/mcp_config.json` or `~/.config/devin/mcp_config.json`) and add:

```json
{
  "mcpServers": {
    "pdf-signature-tamper-verifier": {
      "serverUrl": "https://chinatsushita--pdf-signature-tamper-verifier.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    },
    "vex-sbom-cra-triage": {
      "serverUrl": "https://chinatsushita--vex-sbom-cra-triage.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    },
    "iso8583-emv-pci-decoder": {
      "serverUrl": "https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

### 5. Claude.ai & Claude Desktop (Custom Connectors — Zero-Token OAuth)

1. Open **Settings -> Customize -> Connectors -> Add custom connector**.
2. Paste: `https://mcp.apify.com/?actors=chinatsushita/pdf-signature-tamper-verifier,chinatsushita/vex-sbom-cra-triage,chinatsushita/iso8583-emv-pci-decoder`
3. Complete the one-click **Apify OAuth** sign-in in your browser.

### 6. n8n AI Agents (`MCP Client Tool` Node)

1. Attach an **MCP Client Tool** node to your n8n **AI Agent** node.
2. Set **Transport** to **HTTP Streamable** and **Endpoint URL** to any of the 3 Standby `/mcp` URLs above.
3. Set **Authentication** to **Bearer Auth** and paste your Apify API token.
4. For deterministic batch/webhook workflows (without an LLM loop), you can also use the native **Apify** n8n node (`Run Actor & Get Dataset Items`).

---

## Tool Catalog (12 Deterministic Tools)

### 1. PDF Signature, Tamper Forensics & PDF/A Auditor (`pdf-signature-tamper-verifier`)

Cryptographic PDF forensics powered by `pyHanko`, `cryptography`, `asn1crypto`, and `pypdf`.

| Tool | What It Does | Core Inputs |
| :--- | :--- | :--- |
| `verify_pdf_signatures` | Verifies `/ByteRange` hashes & CMS/PKCS#7 signatures (`PAdES B-B/B-T/B-LT/B-LTA`, DocuSign, Adobe Sign), detects post-signing tampering & **PDF Shadow Attacks**, validates RFC 3161 TSA timestamps, and extracts X.509 & eIDAS QCStatements | `url` or `base64`, `verifyTrustChain?`, `trustedRootCertsPem?`, `useEuLotl?`, `pdfPassword?` |
| `inspect_pdf_security_and_threats` | Decompresses PDF 1.5+ `ObjStm` streams to detect hidden `/JavaScript`, `/JS`, `/OpenAction`, `/AA`, `/Launch`, `/RichMedia`, external `/URI`, embedded attachments, and Factur-X / ZUGFeRD / XRechnung hybrid e-invoice XML | `url` or `base64`, `pdfPassword?` |
| `audit_pdfa_conformance` | Deterministic ISO 19005 PDF/A-1/2/3/4 archival preflight (XMP `pdfaid`, encryption prohibition, non-Standard-14 font embedding, ICC OutputIntent, active content) | `url` or `base64`, `pdfPassword?` |
| `evaluate_document_policy` | Combined compliance gate (`standard_integrity`, `strict_pades_bt`, `archival_pdfa`, `zero_active_content`) returning boolean `policyEvaluation.passed` | `url` or `base64`, `policyPreset?`, `checkPdfA?`, `checkSecurityThreats?`, `verifyTrustChain?`, `useEuLotl?` |

**7 Live 1-Click Example Tasks:**
[PAdES/eIDAS Verify](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/verify-pades-eidas-signed-pdf) ·
[Tamper & Shadow Attack](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/detect-pdf-tampering-shadow-attack) ·
[Multi-Signer (51 Sigs)](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/audit-multi-signature-contract-pdf) ·
[DocuSign/Adobe Webhook](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/verify-docusign-adobe-sign-pdf-webhook) ·
[PDF/A Preflight](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/audit-pdfa-archival-compliance) ·
[JS & Active Threats](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/scan-pdf-javascript-active-content) ·
[Factur-X / ZUGFeRD E-Invoice](https://apify.com/chinatsushita/pdf-signature-tamper-verifier/examples/inspect-facturx-zugferd-signed-einvoice)

---

### 2. OpenVEX / CycloneDX / CSAF VEX Exploitability Triage & EU CRA Gate (`vex-sbom-cra-triage`)

Deterministic SBOM-to-VEX reconciliation with live **OSV.dev** (official FIRST **CVSS v3.0 / v3.1 / v4.0**), **CISA KEV**, and **FIRST EPSS** feeds (zero third-party API keys).

| Tool | What It Does | Core Inputs |
| :--- | :--- | :--- |
| `triage_sbom_with_vex` | Reconciles CycloneDX (1.4–1.6) / SPDX (2.2–2.3) SBOMs with OpenVEX v0.2, CycloneDX VEX, and OASIS CSAF 2.0 VEX, enriches with OSV/KEV/EPSS, rejects unjustified `not_affected` claims, and computes noise-reduction metrics | `sbomJson` or `sbomUrl`, `vexDocuments?`, `vexUrls?`, `enrichOsv?`, `enrichCisaKev?`, `enrichEpss?`, `policyPreset?`, `epssThreshold?`, `generateOpenVex?`, `generateCycloneDxVex?` |
| `validate_vex_document` | Audits OpenVEX, CycloneDX VEX, or CSAF 2.0 VEX documents against **CISA VEX Minimum Elements** and flags multi-vendor conflicting statements without needing an SBOM | `vexDocument?`, `vexDocuments?`, `vexUrl?`, `vexUrls?` |
| `generate_compliant_vex` | Generates audit-ready, CISA-compliant **OpenVEX v0.2.0** and/or **CycloneDX 1.6 VEX** JSON documents from an SBOM and upstream threat feeds | `sbomJson` or `sbomUrl`, `outputFormat` (`"openvex"` \| `"cyclonedx_vex"` \| `"both"`), `vexAuthor?` |
| `evaluate_eu_cra_gate` | Fast CI/CD & AI-agent **EU Cyber Resilience Act (CRA) Art. 14** release gate (`eu_cra_strict`, `cisa_kev_gate`, `enterprise_standard`, `audit_only`) returning boolean `passed` and `craReadinessStatus` | `sbomJson` or `sbomUrl`, `vexDocuments?`, `vexUrls?`, `policyPreset?`, `epssThreshold?` |

**7 Live 1-Click Example Tasks:**
[CycloneDX + OpenVEX](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/triage-cyclonedx-sbom-with-openvex) ·
[EU CRA Art. 14 Gate](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/eu-cra-art14-release-gate) ·
[CISA Minimum Elements](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/validate-openvex-cisa-minimum-elements) ·
[SPDX + CSAF 2.0](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/merge-spdx-sbom-with-csaf2-vex) ·
[Generate CycloneDX 1.6 VEX](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/generate-cyclonedx-16-vex-report) ·
[CISA KEV + EPSS Gate](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/cisa-kev-high-epss-triage-gate) ·
[Multi-Vendor Conflict Audit](https://apify.com/chinatsushita/vex-sbom-cra-triage/examples/audit-conflicting-multi-vendor-vex)

---

### 3. ISO 8583 & EMV Field 55 BER-TLV Decoder + PCI-DSS Masking (`iso8583-emv-pci-decoder`)

100% offline sub-20ms card payment protocol decoder with **PCI-DSS Safe-By-Default masking** (`maskSensitiveData: true`).

| Tool | What It Does | Core Inputs |
| :--- | :--- | :--- |
| `decode_iso8583_message` | Decodes ASCII and Binary/Hex ISO 8583:1987/1993/2003 messages (64/128-bit Primary & Secondary Bitmaps, TCP length headers, ISO 4217 currency scaling, MCC, DE 39 declines) + embedded EMV Field 55 with PCI-safe PAN/Track/PIN masking | `payload`, `encoding?`, `isoVersion?`, `stripLengthHeader?`, `maskSensitiveData?`, `decodeEmvField55?`, `policyPreset?` |
| `decode_emv_field55_tlv` | Decodes standalone EMV Book 3 Field 55 BER-TLV hex strings (65+ tags, recursive `71`/`72`/`6F`, 40-bit `95` TVR, 16-bit `82` AIP, `9F26` ARQC, `9F27` CID, `9F33`, `9F34` CVM, `84` AID RID) while masking Tags `5A`/`57`/`5F20` | `hexPayload`, `maskSensitiveData?`, `strictValidation?` |
| `sanitize_payment_payload_pci` | Audits ISO 8583 or EMV Field 55 payloads for exposed PCI-DSS cardholder data (PAN, Track 1/2/3, PIN block, EMV `5A`/`57`) and returns an LLM-safe masked preview + Luhn/BIN/network & remediation checklist | `payload`, `mode?` (`"auto"` \| `"iso8583"` \| `"emv_tlv"`) |
| `validate_iso8583_compliance` | Deterministic QA compliance gate (`pci_safe_standard`, `emv_online_auth_strict`, `acquirer_network_check`, `audit_only`) returning boolean `policyEvaluation.passed` | `payload`, `policyPreset?`, `encoding?`, `isoVersion?`, `decodeEmvField55?` |

**7 Live 1-Click Example Tasks (synthetic RFC test cards only):**
[ISO 8583 `0100` + EMV](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/decode-iso8583-auth-request-emv) ·
[Standalone EMV Field 55](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/decode-emv-field55-tvr-aip-arqc) ·
[Binary Hex `0110` Decline](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/decode-binary-hex-iso8583-response) ·
[PCI-DSS Masking Audit](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/pci-dss-pan-track2-pin-masking) ·
[ISO 8583:1993 `1420` Reversal](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/validate-iso8583-1993-financial-reversal) ·
[Network `0800` Echo/Sign-On](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/acquirer-network-echo-signon-check) ·
[EMV Strict QA Policy Gate](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/emv-online-auth-strict-policy-gate)

---

## Transparent Pay-Per-Event (PPE) Pricing

All usage is metered strictly per successful operation on Apify with **$5/month free credits** on Free plans, **$0 idle charges**, **$0 charges on demo or invalid inputs**, and automatic Apify plan tier discounts:

| Server | Event ID | Free / Bronze | Silver (-10%) | Gold+ (-25%) |
| :--- | :--- | :---: | :---: | :---: |
| **PDF Verifier** | `pdf-signature-audit` *(primary)* | **$0.015** | $0.0135 | $0.01125 |
| **PDF Verifier** | `pdfa-conformance-audit` / `trust-chain-lotl-check` *(optional)* | **$0.005** | $0.0045 | $0.00375 |
| **VEX Triage & CRA** | `sbom-vex-triaged` *(primary)* | **$0.025** | $0.0225 | $0.01875 |
| **VEX Triage & CRA** | `live-threat-enrichment` / `vex-document-generated` *(optional)* | **$0.010** | $0.0090 | $0.00750 |
| **VEX Triage & CRA** | `vex-document-validated` *(standalone)* | **$0.005** | $0.0045 | $0.00375 |
| **ISO 8583 & EMV** | `iso8583-message-decoded` *(primary)* | **$0.008** | $0.0072 | $0.00600 |
| **ISO 8583 & EMV** | `emv-tlv-decoded` / `pci-sanitization-audit` | **$0.005** | $0.0045 | $0.00375 |
| **All 3 (Batch Runs)** | `apify-actor-start` *(once per Standard Actor run)* | **$0.00005** | $0.00005 | $0.00005 |

---

## Security, Privacy & Plain-Spoken Limits

- **Zero Data Retention:** Every server runs inside an isolated Apify `SINGLE_TENANT` container (`256–512 MB`), processes inputs strictly in memory, and discards them on exit.
- **Strict SSRF Guardrails (SKU #1 & #2):** Remote URL inputs permit HTTPS only and re-validate DNS on every redirect hop (max 3 hops), blocking loopback, RFC 1918, cloud metadata (`169.254.169.254`), CGNAT, and reserved ranges.
- **Offline Execution & PCI Hygiene (SKU #3):** Zero outbound network calls; PAN/Track/PIN fields are masked at decode time. Apify Cloud is not a certified PCI-DSS Cardholder Data Environment (CDE) — use synthetic/test-card fixtures or pre-tokenized payloads unless your QSA approves the boundary.
- **Technical Signals, Not Legal Certification:** Cryptographic PDF verdicts, EU CRA Art. 14 readiness statuses, and ISO 8583 policy gates are deterministic engineering telemetry — not legal advice, eIDAS QVAL attestation, ENISA filing, or HSM cryptographic verification.

---

## Repository Layout & Official MCP Registry Publishing

This showcase repository contains the verified Official MCP Registry (`2025-12-11`) manifests, portable client configuration, Glama ownership metadata, and automated GitHub Actions OIDC release workflow:

- [`servers/pdf-signature-tamper-verifier/server.json`](./servers/pdf-signature-tamper-verifier/server.json) — Official MCP Registry manifest (`io.github.CHInatsuShita/pdf-signature-tamper-verifier`)
- [`servers/vex-sbom-cra-triage/server.json`](./servers/vex-sbom-cra-triage/server.json) — Official MCP Registry manifest (`io.github.CHInatsuShita/vex-sbom-cra-triage`)
- [`servers/iso8583-emv-pci-decoder/server.json`](./servers/iso8583-emv-pci-decoder/server.json) — Official MCP Registry manifest (`io.github.CHInatsuShita/iso8583-emv-pci-decoder`)
- [`.mcp.json`](./.mcp.json) — Portable Streamable HTTP configuration for Claude Code, VS Code, Cursor & Grok Build
- [`glama.json`](./glama.json) — Glama directory maintainer ownership manifest (`CHInatsuShita`)
- [`.github/workflows/publish-mcp-registry.yml`](./.github/workflows/publish-mcp-registry.yml) — Cosign-verified `mcp-publisher` GitHub Actions OIDC publishing workflow (zero stored secrets)

Licensed under the [MIT License](./LICENSE).
