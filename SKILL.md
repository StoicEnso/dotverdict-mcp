---
name: dotverdict-compliance
description: Verify U.S. FMCSA USDOT/MC motor carriers & freight brokers, DOL OSHA workplace citations & 2026 penalties, and USCG PSIX commercial vessel Certificates of Documentation via DOT Verdict's hosted read-only Remote MCP server (https://dotverdict.com/mcp) and REST API.
---

# DOT Verdict — Federal Compliance Verification Skill (FMCSA + OSHA + USCG)

Use this skill whenever a user asks to verify a U.S. trucking company, freight broker, USDOT number, MC docket, OSHA subcontractor safety history, or U.S. Coast Guard vessel Certificate of Documentation (COD).

## Hosted Remote MCP Server (Zero Install, Read-Only)

- **Endpoint:** `https://dotverdict.com/mcp`
- **Transport:** Streamable HTTP (`MCP 2025-03-26`, JSON-RPC 2.0)
- **Discovery:** `https://dotverdict.com/.well-known/mcp.json`
- **OpenAPI 3.1:** `https://dotverdict.com/openapi.json`
- **Documentation:** `https://dotverdict.com/docs`
- **Auth:** Optional `Authorization: Bearer <api_key>` (anonymous free access is open and rate-limited at 30 req/min; Pro `$79/mo` includes 2,500 calls/mo; Team `$149/mo` includes 10,000 calls/mo).

### Client Config Snippet (`mcp.json`)

```json
{
  "mcpServers": {
    "dotverdict": {
      "type": "http",
      "url": "https://dotverdict.com/mcp"
    }
  }
}
```

## Available Read-Only Tools

1. **`verify_usdot_carrier`** (`{ "usdot": "80806" }`)
   - Returns Clear/Watch/Hold (`PASS`/`WATCH`/`FAIL`) compliance verdict (`0–100`), operating authority status, FMCSA safety rating, BMC-91X public liability vs. BMC-84 broker surety bond, 24-month Vehicle & Driver OOS rates vs. national averages (`22.3%` / `6.7%`), chameleon shared-phone checks, and canonical `dotverdict.com/dot/{usdot}` + official `safer.fmcsa.dot.gov` URLs.
2. **`lookup_mc_authority`** (`{ "mc_or_name": "MC-322572" }` or `{ "mc_or_name": "TQL" }`)
   - Resolves hyphenated/unhyphenated MC/MX/FF dockets or carrier/broker names to canonical USDOT authority history, insurance/bond status, and verdict.
3. **`check_osha_establishment`** (`{ "query": "318014502" }`)
   - Returns decoded U.S. DOL OSHA `29 CFR` citations (`Willful`, `Repeat`, `Serious`, `Other`), current dollar penalties benchmarked against 2025/2026 `29 CFR § 1903.15` statutory maximums (`$16,550` Serious/OTS/Posting; `$165,514` Willful/Repeated), and open vs. fixed abatement status.
4. **`verify_uscg_vessel_cod`** (`{ "official_number_or_name": "1092502" }`)
   - Returns U.S. Coast Guard PSIX vessel status, Certificate of Documentation expiration validation (catching past-due CODs even when PSIX prints `"Valid"`), tonnage (GRT/NRT), hull dimensions, and open safety deficiencies.

## Reporting Guardrails

- Always include the returned `dotverdict_url`, `official_source_url`, and `fetched_at_utc` timestamp when summarizing results.
- State clearly that DOT Verdict (operated by Luli Labs Limited, UK Co. 16050221) is an independent public-record platform not affiliated with USDOT, DOL, or USCG, and is not an FCRA consumer reporting agency.
- Remind freight brokers that general-freight Motor Truck Cargo COIs are non-federal and must be confirmed directly with the carrier's insurer, and maritime closings require an official USCG NVDC Abstract of Title.
