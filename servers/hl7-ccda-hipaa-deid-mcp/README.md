# HL7 C-CDA R2.1 Parser, USCDI v3/v4 & HIPAA Safe Harbor MCP Server

> **Official MCP Registry ID:** `io.github.CHInatsuShita/hl7-ccda-hipaa-deid-mcp`
> **Apify Store:** [apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp)
> **Direct Standby Endpoint (Streamable HTTP):** `https://chinatsushita--hl7-ccda-hipaa-deid-mcp.apify.actor/mcp`
> **Apify Hosted OAuth Endpoint:** `https://mcp.apify.com/?actors=chinatsushita/hl7-ccda-hipaa-deid-mcp`

100% offline deterministic **HL7 C-CDA R2.1 clinical document parser** (CCD, Discharge Summary, Progress Note, Referral Note), **ONC USCDI v3 / v4 conformance auditor** (verifying required section/header `templateId`s and `LOINC`, `SNOMED-CT`, `RxNorm`, `ICD-10-CM`, `CVX`, and `CPT-4` OID bindings), and **HIPAA Safe Harbor (45 CFR § 164.514(b)(2)) 18-identifier de-identifier**.

Redacts all 18 Safe Harbor identifier classes across BOTH structured CDA XML elements and narrative `<text>` blocks — including the 17 HHS low-population 3-digit ZIP exceptions (`-> 000`) and the Age > 89 (`90+`) aggregation rule — emitting sanitized XML plus a zero-PHI-leak audit certificate.

**100% offline deterministic engine, zero outbound network calls, zero third-party LLM calls, zero data retention.**

---

## Quick Connect

### Claude Code CLI (Direct Standby `/mcp`)

```bash
claude mcp add --transport http hl7-ccda-hipaa-deid-mcp \
  https://chinatsushita--hl7-ccda-hipaa-deid-mcp.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Claude Code / Claude.ai / Claude Desktop (Zero-Token Apify OAuth)

```bash
claude mcp add --transport http hl7-ccda-hipaa-deid-mcp \
  "https://mcp.apify.com/?actors=chinatsushita/hl7-ccda-hipaa-deid-mcp"
# Then run /mcp in Claude Code to sign in with Apify OAuth (includes $5/month free credits)
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "hl7-ccda-hipaa-deid-mcp": {
      "url": "https://chinatsushita--hl7-ccda-hipaa-deid-mcp.apify.actor/mcp",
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
    "hl7-ccda-hipaa-deid-mcp": {
      "type": "http",
      "url": "https://chinatsushita--hl7-ccda-hipaa-deid-mcp.apify.actor/mcp",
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
| `parse_ccda_document` | Parse HL7 C-CDA R2.1 XML into structured clinical JSON by LOINC & `templateId` with safe-by-default PHI masking, optional USCDI audit, and optional sanitized XML | `xmlPayload`, `recordId?`, `maskPhi?`, `includeUscdiAudit?`, `uscdiVersion?`, `includeSanitizedXml?`, `referenceYear?` | `ccda-document-parsed` ($0.015) + optional `uscdi-conformance-audited` ($0.008) / `hipaa-safeharbor-deidentified` ($0.010) |
| `audit_uscdi_conformance` | Score ONC USCDI v3 or v4 section completeness, required header/section `templateId`s, and standard code-system OID bindings (`LOINC`, `SNOMED-CT`, `RxNorm`, `ICD-10-CM`, `CVX`, `CPT-4`) | `xmlPayload`, `uscdiVersion?` (`"v3"` \| `"v4"`), `minScoreThreshold?`, `recordId?` | `uscdi-conformance-audited` ($0.008) |
| `deidentify_ccda_hipaa_safeharbor` | Deterministically redact all 18 HIPAA Safe Harbor identifiers across structured CDA XML nodes & narrative `<text>` blocks (ZIP3 `000` rule + Age > 89 -> `90+`), returning sanitized XML + zero-leak certificate | `xmlPayload`, `redactProviderIdentifiers?`, `referenceYear?`, `recordId?` | `hipaa-safeharbor-deidentified` ($0.010) |
| `extract_ccda_clinical_summary` | Extract compact, LLM-ready, HIPAA-masked clinical summary (anonymized cohort, active problems, medications, allergies, abnormal labs, vitals, SDOH, care team) | `xmlPayload`, `maskPhi?`, `referenceYear?`, `recordId?` | `ccda-document-parsed` ($0.015) |

> **Fair Billing:** Every Apify account starts with **$5/month free credits** (no credit card required). Automatic tier discounts apply (**Silver -10%**, **Gold+ -25%**). Malformed XML, non-CDA XML, XXE/DTD rejections, and 1-Click Built-In Demo runs incur **$0** custom event charges.

---

## 1-Click Public Example Tasks

All 6 Example Tasks use exclusively synthetic fictional test patients (zero real PHI):

1. [Extract HIPAA-Masked Clinical Summary from HL7 C-CDA CCD](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp/examples/ccda-ccd-clinical-summary-extraction)
2. [De-Identify HL7 C-CDA XML via HIPAA Safe Harbor 18-ID](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp/examples/ccda-hipaa-safeharbor-18-identifier-deid)
3. [Audit HL7 C-CDA R2.1 for ONC USCDI v3 (HTI-1) Readiness](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp/examples/ccda-onc-uscdi-v3-readiness-audit)
4. [Parse Hospital Discharge Summary C-CDA R2.1 Clinical XML](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp/examples/ccda-discharge-summary-ccda-parsing)
5. [Extract RxNorm Medications & Drug Allergies from C-CDA](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp/examples/ccda-medication-allergy-safety-extraction)
6. [Verify HIPAA Safe Harbor Age >89 & Restricted ZIP3 Rules](https://apify.com/chinatsushita/hl7-ccda-hipaa-deid-mcp/examples/ccda-hipaa-age-over-89-restricted-zip3-check)

---

## HIPAA Safe Harbor Scope, Security & Plain-Spoken Limits

- **100% Offline & Strict XXE Defense:** Zero outbound network calls, zero third-party LLM calls, and zero data retention inside isolated single-tenant containers (`256–512 MB`). Every XML document is screened with `defusedxml` (`forbid_dtd`, `forbid_entities`, `forbid_external`) and parsed with hardened `lxml` (`no_network=True`, `resolve_entities=False`, `load_dtd=False`, `huge_tree=False`).
- **Plain-Spoken HIPAA & BAA Scope Notice:** Implements deterministic rule-based HIPAA Safe Harbor (45 CFR § 164.514(b)(2)) de-identification across all 18 identifier categories (including the 17 HHS low-population ZIP3 `-> 000` rules and Age > 89 `-> 90+` aggregation). Automated deterministic rules do not constitute legal advice or substitute for a Business Associate Agreement (BAA) or covered-entity "no actual knowledge" review (45 CFR § 164.514(b)(2)(ii)). Unless your organization holds an applicable BAA and approved compliance boundary for Apify Cloud, submit **synthetic, sandbox, test, or already-authorized clinical XML** (e.g., HL7 `C-CDA-Examples` or Synthea fixtures).

See the [root repository README](../../README.md) for all live compliance MCP servers and additional clients (Windsurf, n8n, batch REST API).
