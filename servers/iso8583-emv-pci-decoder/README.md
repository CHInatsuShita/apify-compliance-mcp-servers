# ISO 8583 & EMV Field 55 BER-TLV Decoder + PCI-DSS Masking MCP Server

> **Official MCP Registry ID:** `io.github.CHInatsuShita/iso8583-emv-pci-decoder`
> **Apify Store:** [apify.com/chinatsushita/iso8583-emv-pci-decoder](https://apify.com/chinatsushita/iso8583-emv-pci-decoder)
> **Direct Standby Endpoint (Streamable HTTP):** `https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp`
> **Apify Hosted OAuth Endpoint:** `https://mcp.apify.com/?actors=chinatsushita/iso8583-emv-pci-decoder`

Decode, validate, and PCI-safely inspect **ISO 8583:1987, 1993, and 2003** card payment messages (**ASCII** and **Binary/Hex**, 64-bit & 128-bit Primary/Secondary Bitmaps, optional 2-byte big-endian or 4-char ASCII TCP length headers) alongside full bit-level **EMV Book 3 Field 55 BER-TLV** tags (**`9F26` ARQC**, **`9F27` CID**, **`95` TVR 40-bit**, **`82` AIP 16-bit**, **`9F33` Terminal Capabilities**, **`9F34` CVM Results**, **`84` AID RID**).

Built with **PCI-DSS Safe-By-Default masking** (`maskSensitiveData: true`) so payment switch engineers, POS/ATM QA teams, and AI coding agents never leak raw PAN (`DE 2`, EMV `5A`), Track 1/2/3 (`DE 35`/`36`/`45`, EMV `57`), Cardholder Name (`5F20`), or PIN blocks (`DE 52`) into outputs or LLM context windows.

**100% offline deterministic engine (sub-20ms), zero outbound network calls, zero web scraping, zero data retention.**

---

## Quick Connect

### Claude Code CLI (Direct Standby `/mcp`)

```bash
claude mcp add --transport http iso8583-emv-pci-decoder \
  https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp \
  --header "Authorization: Bearer $APIFY_TOKEN"
```

### Claude Code / Claude.ai / Claude Desktop (Zero-Token Apify OAuth)

```bash
claude mcp add --transport http iso8583-emv-pci-decoder \
  "https://mcp.apify.com/?actors=chinatsushita/iso8583-emv-pci-decoder"
# Then run /mcp in Claude Code to sign in with Apify OAuth (includes $5/month free credits)
```

### Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "iso8583-emv-pci-decoder": {
      "url": "https://chinatsushita--iso8583-emv-pci-decoder.apify.actor/mcp",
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

---

## Exposed MCP Tools (4 Tools)

| Tool Name | Purpose | Key Inputs | Billable PPE Event(s) (Free / Bronze) |
| :--- | :--- | :--- | :--- |
| `decode_iso8583_message` | Decode ASCII or Binary/Hex ISO 8583:1987/1993/2003 messages + optional embedded EMV Field 55 BER-TLV with PCI-DSS safe-by-default masking | `payload`, `recordId?`, `encoding?`, `isoVersion?`, `stripLengthHeader?`, `maskSensitiveData?`, `decodeEmvField55?`, `strictValidation?`, `policyPreset?` | `iso8583-message-decoded` ($0.008) + optional `emv-tlv-decoded` ($0.005) |
| `decode_emv_field55_tlv` | Decode standalone EMV Book 3 Field 55 BER-TLV hex strings with bit-level TVR (`95`), AIP (`82`), CID/ARQC (`9F27`/`9F26`), CVM (`9F34`), Terminal Capabilities (`9F33`), AID (`84`) & Tag `5A`/`57`/`5F20` masking | `hexPayload`, `recordId?`, `maskSensitiveData?`, `strictValidation?` | `emv-tlv-decoded` ($0.005) |
| `sanitize_payment_payload_pci` | Audit ISO 8583 or EMV Field 55 payloads for exposed PCI-DSS data (PAN, Track 1/2/3, PIN block, EMV `5A`/`57`) and return a masked, LLM-safe preview + Luhn/BIN/network & remediation checklist | `payload`, `mode?` (`"auto"` \| `"iso8583"` \| `"emv_tlv"`), `recordId?` | `pci-sanitization-audit` ($0.005) |
| `validate_iso8583_compliance` | Strict ISO 8583 protocol + Luhn + EMV Field 55 TVR/ARQC compliance gate (`pci_safe_standard`, `emv_online_auth_strict`, `acquirer_network_check`, `audit_only`) returning boolean `passed` verdict | `payload`, `policyPreset?`, `recordId?`, `encoding?`, `isoVersion?`, `stripLengthHeader?`, `maskSensitiveData?`, `decodeEmvField55?` | `iso8583-message-decoded` ($0.008) + optional `emv-tlv-decoded` ($0.005) |

> **Fair Billing:** Every Apify account starts with **$5/month free credits** (no credit card required). Automatic tier discounts apply (**Silver -10%**, **Gold+ -25%**). Malformed hex, truncated bitmaps, and 1-Click Built-In Demo runs incur **$0** custom event charges.

---

## 1-Click Public Example Tasks

All 7 Example Tasks use exclusively RFC/scheme-standard synthetic non-real test cards (`4111111111111111`, `5500000000000004`, `378282246310005`):

1. [Decode ISO 8583:1987 `0100` EMV Chip Authorization Request (ASCII + Field 55)](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/decode-iso8583-auth-request-emv)
2. [Decode Standalone EMV Field 55 BER-TLV (`9F26` ARQC, `95` TVR, `82` AIP, `9F34` CVM)](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/decode-emv-field55-tvr-aip-arqc)
3. [Decode Binary Hex ISO 8583 `0110` Issuer Authorization Response & DE 39 Decline Reason](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/decode-binary-hex-iso8583-response)
4. [Audit & Mask PCI-DSS Sensitive Fields (PAN, Track 2, PIN Block) Before LLM Debugging](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/pci-dss-pan-track2-pin-masking)
5. [Parse & Validate ISO 8583:1993 (`1420`) Acquirer Reversal Advice with Secondary Bitmap](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/validate-iso8583-1993-financial-reversal)
6. [Validate Acquirer Network Management (`0800` / DE 70 Echo & Sign-On) Messages](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/acquirer-network-echo-signon-check)
7. [Run Strict EMV Online Authorization QA Policy Gate (Detect TVR PIN Limit / Expired Card Flags)](https://apify.com/chinatsushita/iso8583-emv-pci-decoder/examples/emv-online-auth-strict-policy-gate)

---

## PCI-DSS Scope & Plain-Spoken Limits

- **100% Offline & Zero Retention:** Runs strictly in memory with zero outbound network calls; raw PAN/Track/PIN fields are masked at decode time and never logged or emitted.
- **Not a Certified PCI-DSS CDE:** Apify Cloud is a general-purpose cloud compute platform — submit synthetic/test-card fixtures, sandbox simulator captures, or pre-tokenized payloads unless your QSA/PCI governance explicitly approves this boundary.
- **No HSM / Cryptographic Key Storage:** Performs deterministic ISO 8583 & EMV Book 3 wire/bit decoding; does not hold Issuer Master Keys (IMKs), verify ARQC/MAC signatures, or decrypt PIN blocks.

See the [root repository README](../../README.md) for all live compliance MCP servers and additional clients (Windsurf, n8n, batch REST API).
