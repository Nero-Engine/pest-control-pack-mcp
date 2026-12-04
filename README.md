# Pest Control Pack

[![Pest Control Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/pest-control-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/pest-control-pack)

Free tools a UK pest controller's AI assistant uses on the job: which pest it is from the signs, visit by visit treatment plans with customer prep and re-entry times, quotes with visit charges and out of hours rates, UK law checks on rodenticides, glue traps, spring traps and bird control, and yearly business contract quotes.

**Endpoint:** `https://pest-control-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://pest-control-pack.nerolabs.workers.dev/docs
**Privacy:** https://pest-control-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Pest Control Pack can do. Lists Pest Control Pack's tools, treatments with their visits, times and materials, proofing items, time of day factors, signs it reads, control methods it checks, contract premises, default rates and what it deliberately does not do. |
| `identify_pest` | Which pest is it? From the signs. Ranks the likely pests from the signs a customer describes (droppings, noises, bites, nests, smells, damage), with a confidence, the urgency, the health risk, the treatment to price and the questions that settle it. |
| `treatment_plan` | Treatment plan: visits, prep and re-entry. A visit by visit plan for one pest problem: what happens at each visit and on which day (from start_date if given), hours, what the customer must do before the first visit, the re-entry time, method notes and the law (rodenticide code, glue traps, wildlife)... |
| `quote_pest_treatment` | Pest treatment and proofing quote. Prices pest treatments and proofing: every visit in the treatment (rats and mice 3, bed bugs 2, wasps 1 and so on), hours at the business's rate, a visit charge per visit, bait, insecticide and parts at trade cost plus markup, a time of day uplift on the fi... |
| `pest_method_check` | May I use this control method? UK law check. Before using a control method, returns a verdict (allowed, allowed_with_conditions, licence_needed or not_allowed) for that pest and nation, with the conditions, the records to keep and the law: rodenticide stewardship and proof of competence (CRRU code, GB... |
| `commercial_contract_quote` | Yearly pest control contract quote for a business. Prices a yearly contract: routine visits for the premises (restaurants and shops 8, food factories 12, offices 4, or your own), time per bait point and fly killer, bait and glue boards, yearly UV tube changes, included call outs, margin and VAT, giving the ... |
| `food_business_check` | Live food hygiene rating and structural score of a food business. Looks up a restaurant, cafe, takeaway, shop or other food business live on the Food Standards Agency ratings service by name and postcode: its current rating (0 to 5), inspection date, hygiene, structural (building, proofing and pest control) and management... |
| `bat_check` | Live bat records near a postcode before proofing work. Looks up bat records since 2000 within 2 km of the postcode (0.5 to 10 km) live on the NBN Atlas, by species, with the council and nation and what the pest controller must do before loft, roof, eaves or bird proofing work, because bats and roosts are protected. |
| `trade_profile` | Check the pest controller's business details. Checks the pest controller's own details (Nero Trade Profile v1: trading name, Companies House number, trade body or scheme and number such as the British Pest Control Association or the National Pest Technicians Association, postcode, contact, Nero Work se... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **price-a-pest-job**: Turn a customer's pest enquiry into a safe, priced treatment for a UK pest controller: work out which pest it is, check it is not bees or bats, plan the visits, price every visit with visit charges and out of hours rates, and write the price and prep the customer agrees before the first visit. Use when a pest controller says "quote this", pastes an enquiry about rats, mice, wasps, bed bugs or other pests, or lists jobs.
- **set-up-a-business-contract**: Quote and set up a yearly pest control contract for a UK food business, shop, warehouse or block of flats: routine visits, bait points and fly killers, the price a year and a month, what Environmental Health, BRCGS or SALSA expect in the pest control file, and the contract terms. Use when a pest controller is asked for a contract, a restaurant or takeaway asks for regular visits, or after an Environmental Health inspection.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http pest-control-pack https://pest-control-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"pest-control-pack": { "type": "streamableHttp", "url": "https://pest-control-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/pest-control-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "pest-control-pack": { "type": "http", "url": "https://pest-control-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "Price a wasp nest on a Saturday."
- "Can I use glue traps for mice in a restaurant in England?"
- "Quote a yearly contract for a takeaway with 10 bait points and 2 fly killers."

## Good to know

- Built for UK pest controllers. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Visits, times and prices are indicative defaults from usual UK practice and are labelled in every answer; pass your own rates and costs. Product labels and licences always win.
- Control method checks summarise the GB Biocidal Products Regulation, the CRRU UK Code of Best Practice, the Glue Traps (Offences) Act 2022, the Pests Act 1954, the Wildlife and Countryside Act 1981, the Conservation of Habitats and Species Regulations 2017 and food hygiene law in our own words, with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://pest-control-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
