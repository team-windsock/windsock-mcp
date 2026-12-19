---
name: cost-of-ownership
description: "Estimate what an aircraft costs to own and fly per year and per hour with Windsock (fuel, engine reserve, maintenance, insurance, hangar, loan interest, depreciation, and crew for turbines), for a tail number or a make, model and year. Use when someone asks what it costs to own or operate an aircraft, compares running costs between models, or is budgeting a purchase."
---

# Cost of ownership (Windsock)

Use the Windsock MCP tools.

1. **Pick the aircraft.**
   - With a tail number, use `registration`.
   - With a model and no tail, resolve the name with `search_make_models` and pass `make_model_id` and `year`. If several models match (a 172 versus a 172RG, say), ask which one.
2. **Collect what the user knows.** Ask in one message, and leave anything they skip at its default:
   - hours flown per year (`annual_hours`, default 100)
   - home airport (`home_airport`, e.g. KDEN), which prices fuel and storage locally
   - hangar or tie-down (`hangar_mode`), or their actual cost (`hangar_usd_per_year`)
   - financing, if any (`financing`: `rate` in percent, `term_months`, `down`, `purchase_price`)
   - their real insurance premium or fuel price, if they have one
3. **Run** `estimate_cost_of_ownership`.
4. **Present it.**
   - Annual total and cost per hour first, then a short table: fuel, engine reserve, maintenance, insurance (a low to high range), storage, loan interest, depreciation, crew if any.
   - Split fixed costs from variable ones, since fixed costs per hour fall as the aircraft flies more.
   - Each line says where it came from (Windsock data, derived, a stated convention, the airport's published rate, or Windsock's estimate). Mention the conventions and estimates so the user knows which lines to replace with their own quotes.
   - All figures are estimates. Insurance depends on the pilot, so suggest a real quote before buying.
5. **Compare (if asked).** Run the tool for each aircraft with the same hours, home base and financing, and put the totals side by side.

Depreciation comes from Windsock's price forecast for the type and is an estimate. Don't present it as a guarantee of resale value.
