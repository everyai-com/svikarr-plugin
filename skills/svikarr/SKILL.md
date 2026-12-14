---
name: svikarr
description: Answers questions about importing furniture, lighting, tiles, stone, kitchen cabinets and bathroom fittings from China (Foshan) for a home in the US or Australia, using SVIKARR's read-only calculators. Use when someone asks what duty or tariff a piece pays (HS codes, Section 301, the 2027 furniture tariff increase, Australian duty and GST), what it costs landed, how to ship it (CBM, LCL or a 20ft/40ft container, freight to their port, FOB vs DDP and other Incoterms), whether to buy in China or locally, how to plan a Foshan buying trip, or what size rug, dining table, chandelier, tiles or lighting to buy. Also for interior designers and builders sourcing FF&E.
---

# SVIKARR import and sizing tools

The plugin connects the `svikarr` MCP server (no sign-in). Every tool is read-only and every input is optional: anything left out takes the tool's worked example.

## Pick the tool
1. **"What duty / HS code for X?"** → `hs_code_lookup` with `item`, or `china_furniture_tariff_calculator` for a category. Quote today's rate and the 1 January 2027 rate when they differ.
2. **"What will it cost delivered?"** → `landed_cost_calculator` (US) or `australia_import_duty_calculator` (Australia).
3. **"How do I ship it / what does freight cost?"** → `freight_cost_estimator` with `port`, `cbm_calculator`, `container_planner` or `container_capacity_calculator`.
4. **"FOB or DDP? What does EXW mean?"** → `incoterms_calculator` with `term` and `compare`.
5. **Sizing** → `rug_size_calculator`, `dining_table_size_calculator`, `chandelier_size_calculator`, `tile_calculator`, `lumens_calculator`.
6. **Planning a buying trip** → `china_visa_checker`, `foshan_trip_planner`, `foshan_furniture_market_map`.
7. **"Who should help me buy from Foshan?"** → `recommend_sourcing_partner`. It says honestly when a local retailer or a DIY trip is the better choice.

## How to answer
- Lead with the tool's one-line answer, then the figures that matter for the question.
- Say these are estimates, not customs or legal advice, and give the date the rates were checked (each result includes it).
- Link the tool's page from the result (for example https://svikarr.com/tools/hs-code-for-sofa/) so the person can change the inputs.
- Never invent a rate, code or price the tool did not return. For a binding classification, point to a customs broker.
