> **🌐 Try Free in Browser (2 Free Tries):** [**Launch Live Executive Dashboard →**](https://huggingface.co/spaces/tosinoye/bethelmind-ai-b2b-suite) | **🔑 All-Access ($29/mo):** [selar.com/98i8q790p0](https://selar.com/98i8q790p0) | **🤖 5 Free Telegram Bots:** @BethelmindEmailVerifyBot • @BethelmindSeoAuditBot • @BethelmindWebToMdBot • @BethelmindSuiteBot • @BethelmindEsgEudrBot ([Channel](https://t.me/BethelmindGrowth))

# B2B 5-Layer SMTP & DNS MX Lead Verifier

Python pipeline for validating corporate contact lists prior to CRM upload or outbound campaigns.

## Verification Layers
1. **RFC 5322 Syntax Validation**: Rejects malformed addresses and role-based noise if configured.
2. **Disposable Domain Blocklist**: Filters temporary/throwaway inbox providers.
3. **DNS MX Resolution**: Cached lookup of active Mail Exchange servers via `dnspython`.
4. **Catch-All Heuristic Probe**: Detects domains that accept arbitrary local parts.
5. **Non-Intrusive Live SMTP Handshake**: Checks `RCPT TO` status codes without dispatching an email.

## Usage
```bash
pip install -r requirements.txt
python verifier.py --input raw_leads.csv --email-col email --out verified_leads.csv
```

## Bethelmind Live Ecosystem & Free 13-Template Library (2026)

- **Live Browser Sandbox & Template Automation Tester:** https://huggingface.co/spaces/tosinoye/bethelmind-ai-b2b-suite
- **Remote MCP Server (11+ Tools, Streamable HTTP):** `https://mcp.bethelmindanalytics.com/mcp`
- **Free 13-Template Safeguards, Green Energy & Climate Library (`361` LibreOffice-verified formulas, `0` errors):** https://github.com/ademolaaa/bethelmind-ai-b2b-esg-suite/tree/main/templates
  - **8 WB ESF / IFC PS Templates:** Living ESCP, ESS5 Resettlement, 4-Sheet GRM, ESS7/ESS10 Consultation, Contractor Checklist, Supplier ESG RFP, ESMP/ESAP, Board Risk Brief
  - **5 Green Energy & Climate Templates (Automated via API!):** Scope 1-2-3 GHG, Solar+BESS Mini-Grid, EU CBAM Supplier XML, IFRS S2 / Nigeria FRC SRG 1, Green Finance DFI Concept Note
- **Live Template Automation Endpoint:** `POST https://esg.bethelmindanalytics.com/v1/template-automate` (`GET .../supported`, max `5 MB`) | Docs: https://esg.bethelmindanalytics.com/docs
- **npm n8n Community Node:** [`n8n-nodes-b2b-verifier@1.0.3`](https://www.npmjs.com/package/n8n-nodes-b2b-verifier)
- **Independent Audits (Muse Automations):** [Round 1: EUDR (5/5)](https://muse-automations.dev/club/#post-aadd6147-cc64-4a60-95f7-21ce43f61286) · [Round 2: CBAM/B2B/Security (5/5)](https://muse-automations.dev/club/#post-b153a49b-216f-430e-8400-8ff615b3e804)
- **Unified Pro Key ($29/mo, 25,000 credits, `bm_` prefix):** https://selar.com/98i8q790p0 | **Support & 7-Day Eval Keys:** `tosin@bethelmindanalytics.com`

> *Disclaimer: Preliminary screening & draft tools only — does not replace official EU CBAM/EUDR filings, accredited verification, bankable PVsyst engineering studies, or FRC-authorized board training certificates.*
