---
name: l3r-property
description: Answer questions about one US property, parcel, city or site with the L3R connector. Use when the user asks what is at an address, its parcel number, building facts, zoning, permits and planning cases, hazards, flood or wetlands, Census figures, what is nearby, its utilities, a city's hearings, budgets, ordinances, municipal code or affordable housing, data center projects, or about a power plant, grid operator or coal shipments.
---

# Using L3R

L3R's tools are read-only and answer for one property, facility, city or area at a time.

## Pick the tool

Use the tool that answers the question asked. Call another only when the user asks for more.

| Question | Tool |
|---|---|
| Everything about a property in one card | `property_profile` |
| What is at an address or parcel number: type, buildings, year built, parcel, PROP- key | `lookup_property` |
| A map or a photo of the lot | `show_property_map`, `show_property_photo` (only when asked) |
| Population, income, home value, rent for the area | `census_for_area` |
| Zoning district at a property | `zoning_for_property` |
| What districts a city has and their rules, or what a district such as RS-3 in Tulsa allows | `zoning_table_for_city` |
| FEMA hazard ratings, EPA cleanup sites within a mile | `hazards_for_property` |
| Nearest water, roads, rail, airports, power plants, schools, EV charging | `nearby_for_property` (set `topics` to what was asked) |
| Wetlands, protected areas, contamination, sewer for a lot | `site_screen_for_property` |
| Grid, electric utility, retail supplier, gas utility | `energy_service_for_property` |
| Congressional, state legislative and school districts | `districts_for_property` |
| Who governs a property, who represents it, who decides | `municipal_for_property` |
| Planning cases, permits and development at an address or area | `projects_for_property` |
| A city's hearings, decisions, boards and budget | `city_hall_for_place` |
| New ordinances and local laws | `ordinances_for_place` |
| What a city's or county's code says | `municipal_code_for_place` |
| Affordable housing in a city | `affordable_for_place` |
| New housing projects by stage (SF, NYC) | `developments_for_place` |
| Rezonings and landmark designations (SF, NYC) | `land_use_changes_for_place` |
| Housing incentive programs (SF, NYC) | `housing_programs_for_place` |
| A building's energy use and emissions | `energy_benchmarking_for_property` |
| Energy benchmarking across NYC or SF | `energy_benchmarking_for_place` |
| What L3R holds for a county, a state or the US | `coverage_for_county` |
| Data center projects from official records | `data_center_projects` |
| A power plant, airport, port or hospital by name or ID | `lookup_facility` |
| A plant's generation and fuel history | `energy_plant_history` |
| A state's electricity prices, sales and emissions | `electricity_state_profile` |
| A grid operator's hourly demand and fuel mix | `grid_demand_mix` |
| Power flows between grid operators | `grid_interchange` |
| Coal shipped from mines to a plant | `coal_shipments` |
| Mineral output from federal and tribal lands | `mineral_production` |
| Ranked lists of seaports, risk tracts or power plants | `list_reference_data` |

## Rules

- **One per call.** Give one address, parcel number or ID per call. L3R never lists properties, searches an area for them or answers in bulk. If the user gives several properties, tell them it answers one at a time.
- **Show the card.** Each result's text is a Markdown card. Show it nearly as is. Keep its source line, any Census or FEMA notice, and its closing line about Athena.
- **Don't recompute.** Use the numbers as returned. Don't convert, total, round or derive new figures from them.
- **Maps.** `lookup_property` returns a map of the lot with a `Map:` link; show the image. The other property tools give only the `Map:` link; pass `map: true` only when the user asks to see the map again.
- **Use the PROP- key.** When the user asks more about a property already looked up, give its `PROP-` key as `property_key` rather than the address.
- **Missing means not held.** A value L3R leaves out, or lists under `not_held`, is one L3R doesn't hold. Never say it doesn't exist, and never estimate it.
- **Zoning is not a determination.** Overlays, variances and recorded restrictions are not applied. Say so when zoning matters to a decision.
- **Ambiguous results.** On `AMBIGUOUS`, show the candidates and ask which one, or ask for the county, ZIP or unit.
- **No owners, values, sales or rights.** L3R's public tools don't return them. For those, point the user to Athena at 3drights.com.
- **Answer in the user's language.** Keep addresses, parcel numbers, permit names and form names in English as written, since those are what the city uses.
