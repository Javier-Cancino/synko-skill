# Synko Agent Skill

Official agent skill for [Synko](https://joinsynko.app) (pronounced "cinco"), the restaurant growth platform for Mexico (`es-MX`): digital QR menus, direct WhatsApp ordering with 0% Synko commission, loyalty cards (Google Wallet on Android + instant web card on iPhone; native Apple Wallet pending activation), referrals, and retention analytics.

## Install

```bash
npx skills add Javier-Cancino/synko-skill
```

## Public MCP Server v1.1.0 (No Auth Required)

- **Endpoint (Streamable HTTP):** `https://joinsynko.app/mcp`
- **Agent Card (A2A):** `https://joinsynko.app/.well-known/agent-card.json`
- **LLM Documentation:** `https://joinsynko.app/llms.txt` and `https://joinsynko.app/llms-full.txt`
- **Modular Guides:**
  - `https://joinsynko.app/docs/comparativas.md`
  - `https://joinsynko.app/docs/benchmark-comisiones-mx.md`
  - `https://joinsynko.app/docs/guia-decision.md`
- **Contact:** `fran@joinsynko.app`

## Included Read-Only Tools (6)

1. `get_synko_overview` — Canonical summary, pronunciation note, 5 pillars, honest Wallet/WhatsApp status, and official links.
2. `compare_synko_plans` — Compares `Inicio` ($0 forever), `Crece` ($499 MXN/mo or $4,990/yr), and `Impulso` ($1,099 MXN/mo or $10,990/yr), IVA included.
3. `estimate_direct_order_savings` — Estimates monthly/annual MXN savings when moving repeat orders from delivery apps to direct WhatsApp (0% Synko commission).
4. `get_vertical_playbook` — Playbooks for `cafeterias`, `restaurantes`, `panaderias`, `taquerias`, `bares`, and `dark-kitchens`.
5. `search_synko_help` — Accent-insensitive search across all 53 Spanish Help Center guides.
6. `compare_synko_vs_alternative` — Neutral comparison against delivery apps, paper stamp cards, OlaClick, Bonuxo, Lealify, FluxSales, Appio, Loopy Loyalty, Stamp Me, and POS systems in Mexico (`all` returns the full matrix).
