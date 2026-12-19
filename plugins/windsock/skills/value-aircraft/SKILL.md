---
name: value-aircraft
description: "Estimate what a specific aircraft is worth from its registration (US N-number or one of 17 international registers) using Windsock, with an uncertainty range, the inputs behind it and comparable aircraft. Use when someone gives a tail number and asks what it is worth, what to offer or list it at, or how hours, avionics or condition change the price."
---

# Value an aircraft (Windsock)

Use the Windsock MCP tools. Run the lookup first: it gives the ids the other tools need.

1. **Identify.** `lookup_aircraft` with the registration. Note the year, make/model (`make_model_id`), engine count and type, and `avionics_ids`. For a non-US tail, say which authority registers it.
2. **Value.** `value_aircraft` with the registration and `include: ["uncertainty"]`.
   - Lead with the range at the confidence `uncertainty.primary` names (usually 68%), then the point estimate. Never give the point estimate on its own.
   - Read `inputs.stats_imputed`. Any field listed there (airframe hours `aftt`, engine time `smoh_1`/`smoh_2`, condition scores) was filled with the make/model median, not this aircraft's data. Say so in one line and ask the user for those numbers.
   - When the user gives hours, condition or equipment, run `value_aircraft` again with them in `aircraft_info`. Condition scores run 1 to 10 (10 = like-new), but a value of 1 or less is read on the old 0 to 1 scale, so send 0.1 for the worst condition, not 1. Avionics go in `avionics_ids` (from `search_avionics`) and modifications in `stc_ids` (from `search_stcs`). Do not add an STC's dollar value on top of the result.
   - Jets and turboprops only: ask whether the engines are on an hourly maintenance program and send `aircraft_info.engine_program`. Leave it out for pistons.
   - Ask at most one owner-detail question per turn, and only one that fits the type (prop strike for pistons and turboprops, Cirrus options for Cirrus, and so on).
3. **Comparables (if asked or useful).** `find_similar_aircraft` with the registration. Comps stay on the aircraft's own register unless the user asks for the global fleet.
4. **Past values (if asked).** `value_aircraft` with `as_of_date` gives the value on an earlier date, back to 1960.

## How to word it

- A Windsock value is a model estimate, not a certified appraisal. Say that once, plainly, with the first figure.
- Round to the nearest $1,000 in prose. Keep the band.
- Don't call an aircraft under- or overpriced from the estimate alone; a listing price is a seller's ask and the band is wide.
- If a tool returns an error saying it needs Windsock Pro or a paid plan, tell the user which tool needs the upgrade and carry on with the free tools.

## Example

User: "What's N62WP worth?"

1. `lookup_aircraft` → 1962 Cessna 172C, one piston engine, no avionics on file.
2. `value_aircraft` (`registration: "N62WP"`, `include: ["uncertainty"]`) → about $81,000, 68% range roughly $56,000 to $113,000. Airframe and engine hours were cohort medians, so ask for them.
3. Answer: "Windsock estimates N62WP at about $81,000, likely between $56,000 and $113,000. This is a model estimate, not an appraisal. It assumed typical hours for a 1962 172C; if you have the airframe total time and the hours since engine overhaul, I can tighten it."
