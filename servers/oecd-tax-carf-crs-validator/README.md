# OECD CARF, CRS, FATCA, CbCR & DAC7 Tax XML Validator MCP Server

> **Official MCP Registry ID:** `io.github.CHInatsuShita/oecd-tax-carf-crs-validator`
> **Apify Store:** [apify.com/chinatsushita/oecd-tax-carf-crs-validator](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator)
> **Direct Standby Endpoint (Streamable HTTP):** `https://chinatsushita--oecd-tax-carf-crs-validator.apify.actor/mcp`
> **Apify Hosted OAuth Endpoint:** `https://mcp.apify.com/?actors=chinatsushita/oecd-tax-carf-crs-validator`

100% offline deterministic **XSD** & **OECD/IRS/EU business-rule XML preflight validator** for **OECD CARF 1.5 / EU DAC8** (crypto-asset reporting), **OECD CRS 2.0 & 3.0**, **IRS FATCA 2.0.1** (Form 8966), **OECD CbCR 2.0** (Pillar Two), and **EU DAC7 / OECD DPI 1.0** platform-seller filings.

Enforces two-stage **XXE / DTD / Billion-Laughs rejection** (`defusedxml` + locked-down `lxml`), validates against bundled official OECD/HMRC/IRS XSD schemas, audits `DocTypeIndic`/`MessageTypeIndic` alignment, `DocRefId` uniqueness, `CorrDocRefId` correction chains, ISO 3166/4217 codes, and TIN/GIIN syntax, and applies **safe-by-default format-preserving TIN/GIIN/AccountNumber PII masking** (`maskSensitiveIds: true`).

**100% offline deterministic engine, zero outbound network calls, zero web scraping, zero data retention.**

---

## Quick Connect

### Claude Code CLI (Direct Standby `/mcp`)

```bash
claude mcp add --transport http oecd-tax-carf-crs-validator \
  https://chinatsushita--oecd-tax-carf-crs-validator.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Claude Code / Claude.ai / Claude Desktop (Zero-Token Apify OAuth)

```bash
claude mcp add --transport http oecd-tax-carf-crs-validator \
  "https://mcp.apify.com/?actors=chinatsushita/oecd-tax-carf-crs-validator"
# Then run /mcp in Claude Code to sign in with Apify OAuth (includes $5/month free credits)
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "oecd-tax-carf-crs-validator": {
      "url": "https://chinatsushita--oecd-tax-carf-crs-validator.apify.actor/mcp",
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
    "oecd-tax-carf-crs-validator": {
      "type": "http",
      "url": "https://chinatsushita--oecd-tax-carf-crs-validator.apify.actor/mcp",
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
| `validate_tax_xml` | Full XSD + OECD/IRS/EU business-rule XML preflight across CARF 1.5/DAC8, CRS 2.0/3.0, FATCA 2.0.1, CbCR 2.0, and DAC7/DPI 1.0 with XXE defense and safe-by-default PII masking | `xml`, `recordId?`, `schemaHint?`, `validateXsd?`, `runBusinessRules?`, `maskSensitiveIds?`, `maskNamesAndAddresses?`, `includeMaskedXml?`, `policyPreset?` | `tax-xml-validated` ($0.020) |
| `audit_carf_crs_business_rules` | Standalone business-rule audit (`DocTypeIndic`/`MessageTypeIndic` alignment, `DocRefId` uniqueness, `CorrDocRefId` chains, ISO 3166/4217 codes, CARF/CRS/FATCA/CbCR/DAC7 rules & TIN/GIIN checks) | `xml`, `recordId?`, `schemaHint?`, `maskSensitiveIds?`, `policyPreset?` | `tax-business-rules-audited` ($0.010) |
| `mask_tax_xml_pii` | Format-preserving deterministic masking of TIN, GIIN, Entity IN, VAT, AccountNumber, and FinancialIdentifier values before LLM inspection or support escalation | `xml`, `recordId?`, `maskNamesAndAddresses?`, `schemaHint?` | `tax-pii-masked` ($0.005) |
| `detect_tax_schema_and_summarize` | Auto-detect tax regime and schema version (CARF 1.5, CRS 2.0/3.0, FATCA 2.0.1, CbCR 2.0, DAC7/DPI 1.0) with strict XXE checks and PII-safe `MessageSpec` summary | `xml`, `recordId?`, `maskSensitiveIds?`, `schemaHint?` | `tax-pii-masked` ($0.005) |

> **Fair Billing:** Every Apify account starts with **$5/month free credits** (no credit card required). Automatic tier discounts apply (**Silver -10%**, **Gold+ -25%**). Malformed XML, XXE/DTD rejections, and 1-Click Built-In Demo runs incur **$0** custom event charges.

---

## 1-Click Public Example Tasks

Test live deterministic tax XML validation in your browser using synthetic test filings:

1. [OECD CARF 1.5 / EU DAC8 Crypto Tax XML Preflight Check](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator/examples/tax-carf-1-5-dac8-crypto-xml-preflight)
2. [OECD CRS 2.0 & CRS 3.0 Financial Account XML Preflight](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator/examples/tax-crs-2-0-3-0-financial-account-preflight)
3. [IRS FATCA 2.0.1 Form 8966 XML & GIIN Preflight Validation](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator/examples/tax-irs-fatca-2-0-1-form-8966-validation)
4. [OECD CbCR 2.0 XML Validation & Pillar Two Reconciliation](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator/examples/oecd-cbcr-2-0-pillar-two-reconciliation)
5. [EU DAC7 / OECD DPI 1.0 Platform Seller XML Validation](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator/examples/tax-eu-dac7-dpi-1-0-platform-seller-check)
6. [Mask TIN, GIIN & AccountNumber PII in Tax XML for LLMs](https://apify.com/chinatsushita/oecd-tax-carf-crs-validator/examples/tax-xml-tin-giin-pii-masking-audit)

---

## Security, Privacy & Plain-Spoken Limits

- **100% Offline & Strict XXE Protection:** All 6 official OECD/HMRC/IRS XSD bundles run locally inside the container with zero outbound network calls. Every XML payload passes `defusedxml` (`forbid_dtd`, `forbid_entities`, `forbid_external`) and locked-down `lxml` (`no_network=True`, `resolve_entities=False`, `load_dtd=False`, `huge_tree=False`).
- **Zero-PII Default Hygiene & Zero Data Retention:** With `maskSensitiveIds: true` (default), raw TINs, GIINs, VAT IDs, and AccountNumbers are redacted before output extraction and never logged; payloads are processed strictly in ephemeral single-tenant memory and discarded on exit.
- **Plain-Spoken Scope:** Deterministic preflight QA engine against public OECD/HMRC/IRS XSDs and standard AEOI business rules — not a government submission portal or tax advisor. National Competent Authorities (NCAs) may enforce domestic wrappers, IDES/SOAP envelopes, or country-specific extensions; use synthetic or pre-sanitized filings where required by your data-governance policy.

See the [root repository README](../../README.md) for all live compliance MCP servers and additional clients (Windsurf, n8n, batch REST API).
