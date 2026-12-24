# DOT Verdict MCP server

[![DOT Verdict MCP connector](https://glama.ai/mcp/connectors/com.dotverdict/compliance/badges/score.svg)](https://glama.ai/mcp/connectors/com.dotverdict/compliance)

Verify any U.S. FMCSA motor carrier or freight broker (USDOT / MC docket), U.S. Department of Labor OSHA establishment citation history, or U.S. Coast Guard PSIX commercial vessel Certificate of Documentation directly from your AI assistant or agent.

Every verdict cites official federal records (FMCSA SAFER/L&I, DOL OSHA, USCG PSIX), live UTC timestamps, and direct links to both `https://dotverdict.com` and the underlying agency record.

- **Endpoint (Streamable HTTP):** `https://dotverdict.com/mcp`
- **Auth:** none required for read-only public access (30 req/min/IP); optional `Authorization: Bearer <api_key>` for higher API limits.
- **Registry ID:** `com.dotverdict/compliance`
- **Docs:** https://dotverdict.com/docs · **API (OpenAPI 3.1):** https://dotverdict.com/openapi.json · **Agent Skill:** https://dotverdict.com/skill.md
- **MCP Server Card (SEP-1649):** https://dotverdict.com/.well-known/mcp/server-card.json
- **Google A2A Agent Card:** https://dotverdict.com/.well-known/agent.json (alias: https://dotverdict.com/.well-known/agent-card.json)

## Connect

Claude (Settings -> Connectors -> Add custom connector), ChatGPT, Cursor, VS Code, and any MCP client supporting Streamable HTTP (`2025-03-26`): add a remote server with the URL `https://dotverdict.com/mcp`.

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

## Tools (4, all read-only)

| Tool | What it does |
| :--- | :--- |
| `verify_usdot_carrier` | Clear/Watch/Hold compliance verdict (`0-100`), FMCSA authority & safety rating, BMC-91X/BMC-84 insurance/bond status, 24-month OOS rates vs. national averages, and chameleon shared-phone checks |
| `lookup_mc_authority` | Resolve MC, MX, or FF docket numbers or broker/carrier names to canonical USDOT authority and bond records |
| `check_osha_establishment` | Decoded U.S. DOL OSHA `29 CFR` citations (`Willful`, `Repeat`, `Serious`, `Other`) benchmarked against 2025/2026 `29 CFR § 1903.15` statutory caps and abatement status |
| `verify_uscg_vessel_cod` | U.S. Coast Guard PSIX vessel status, Certificate of Documentation expiration validation (catching past-due CODs), tonnage, hull specs, and open safety deficiencies |

## Client Setup Snippets

### Cursor / Windsurf / Antigravity (`mcp_config.json`)

```json
{
  "mcpServers": {
    "dotverdict": {
      "url": "https://dotverdict.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "dotverdict": {
      "type": "http",
      "url": "https://dotverdict.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http dotverdict https://dotverdict.com/mcp
```

## Open Dataset, Research Guide & Glama Listing

- **Glama Connector:** [https://glama.ai/mcp/connectors/com.dotverdict/compliance](https://glama.ai/mcp/connectors/com.dotverdict/compliance) (inspect tool quality score and test live via MCP Inspector)
- **Research Guide:** [FMCSA BMC-35 Cancellation Alerts Guide](https://dotverdict.com/guides/fmcsa-bmc-35-cancellation-alerts)
- **Remote MCP Setup Guide (FMCSA, OSHA & USCG):** [FMCSA Remote MCP Server Guide](https://dotverdict.com/guides/fmcsa-remote-mcp-server)
- **Chameleon Carrier Checker:** [Shared-Contact & Reincarnation Screening Tool](https://dotverdict.com/chameleon-carrier-checker)
- **Commercial Compliance Services:** [DOT Compliance Services & Carrier Monitoring](https://dotverdict.com/dot-compliance-services)
- **50-State Research Report:** [Carrier Out-of-Service Rates & Chameleon Signals Report](https://dotverdict.com/research/carrier-oos-chameleon-report)
- **Open Dataset (CC BY 4.0):** [StoicEnso/fmcsa-carrier-oos-chameleon-dataset (CC BY 4.0)](https://github.com/StoicEnso/fmcsa-carrier-oos-chameleon-dataset)

## Video Walkthroughs

Channel: [DOT Verdict on YouTube (`@DOTVerdictApp`)](https://www.youtube.com/channel/UCxuMt1G4PA9EmKrhXNvaj5Q)

- [Best Free FMCSA Carrier Check Tool 2027 (Live USDOT & BMC-91X)](https://youtu.be/P0ZsOLvJzso) (live walkthrough of USDOT clearance verdicts, BMC-91X insurance checks, and federal source links)
- [Best FMCSA Carrier Vetting & BMC-35 Alert Tools Compared (2027)](https://youtu.be/Q9LmlpWD_SU) (50-state OOS study breakdown, CSV dataset walkthrough, comparison guide, and Remote MCP setup)
- [Check USDOT Insurance & Chameleon Carriers in 2 Seconds #shorts](https://youtube.com/shorts/8HwmJk5RzMA) (60-second Short on instant USDOT insurance and shared-contact screening)
- [Free FMCSA & OSHA Remote MCP Server (Zero-Auth Claude Code & Cursor Setup)](https://www.youtube.com/watch?v=g-ajnjzIa2M) (zero-auth Remote MCP setup across FMCSA/USDOT, U.S. DOL OSHA, and USCG PSIX endpoints for Claude Code and Cursor)
- [FMCSA Chameleon Carrier Checker API (Free Live USDOT, OSHA & USCG JSON + MCP)](https://www.youtube.com/watch?v=LcX9ciRK2mc) (walkthrough of the [Chameleon Carrier Checker API](https://dotverdict.com/chameleon-carrier-checker) covering FMCSA/USDOT, U.S. DOL OSHA, and USCG PSIX live JSON and MCP)
- [BMC-35 Insurance Cancellation Leads API & Weekly Trucking Fleet Feed (FMCSA 30-Day Window)](https://www.youtube.com/watch?v=_6BateZcK6w) (walkthrough of [BMC-35 insurance cancellation leads](https://dotverdict.com/bmc-35-insurance-cancellation-leads) and weekly trucking fleet feeds across the FMCSA 30-day window alongside DOT Verdict's FMCSA/USDOT, U.S. DOL OSHA, and USCG PSIX verification platform)

## Example prompts

- "Run a DOT Verdict clearance check on USDOT 80806 and list its OOS rates and BMC-91X insurance."
- "Look up freight broker docket MC-322572 and confirm active BMC-84 surety bond status."
- "Check OSHA inspection history and 29 CFR citations for establishment 318014502."
- "Verify USCG Certificate of Documentation expiration for vessel official number 1092502."

## Agent Skill

This repository also includes `SKILL.md` for Agent Skills compatible clients and `skills.sh`.

---

This repository holds the MCP registry listing (`server.json`), client manifest (`mcp.json`), Agent Skill (`SKILL.md`), and documentation. DOT Verdict is operated by **Luli Labs Limited** (UK Company No. 16050221), an independent public-record platform not affiliated with USDOT, DOL, or USCG and not an FCRA consumer reporting agency. Contact: hello@dotverdict.com.


## Live Setup Guides & Free APIs

- [FMCSA Chameleon Carrier Checker API (Free REST JSON + MCP)](https://dotverdict.com/chameleon-carrier-checker#chameleon-checker-api)
- [Free FMCSA, OSHA & USCG Remote MCP Server Guide](https://dotverdict.com/guides/fmcsa-remote-mcp-server)
