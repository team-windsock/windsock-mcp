---
name: registry-ownership
description: "Look up who an aircraft is registered to, its ownership history, lien status and registration details with Windsock, and order or read an FAA title and airworthiness records search. Use when someone asks who owns a tail number, whether an aircraft has a lien or is financed, how many owners it has had, or wants a title search before buying or lending."
---

# Registry and ownership (Windsock)

Use the Windsock MCP tools.

1. **Current registration.** `lookup_aircraft` with the registration. Report the registrant, city and state, registration status and expiry, `current_owner_start_date`, and `owner_type`.
2. **Ownership history.** `list_previous_owners` gives earlier FAA registrants, newest first. "REGISTRATION PENDING" rows are filings in progress between owners, not owners. If `withheld` is true, say the FAA withholds part of the history and list nothing earlier.
3. **Liens and financing.** Read `lien`, `loan_estimate` and `earlier_lien` from the lookup, using the wording below.
4. **Operator.** If `operator_of_record` is set, give its source and date.
5. **Title search (paid, only when the user wants one).**
   - `list_faa_records` first: the user may already have an order for this tail.
   - Otherwise call `get_faa_records_price` and show the price. If `can_order` is false, give its `message`.
   - Call `order_faa_records` only after the user has seen the price and said yes. It charges their saved card and cannot be undone. Use a new UUID as `idempotency_key` and the same one on any retry.
   - A person pulls the FAA file by hand, so findings take days. When `state` is `ready`, `get_faa_records` returns the ownership chain, liens and releases, recorded leases, title issues with their usual cure, and major repairs and alterations.

## Wording rules (these come from Windsock and are not optional)

- `lien.status` `financed` or `no_open_lien` comes from FAA filings since mid-2024. Give the loan or payoff date when one is present.
- `loan_estimate: "likely_financed"` is Windsock's model estimate, not an FAA filing. Say "Windsock estimates it is likely financed".
- `earlier_lien` means a lien was filed between Sep 2022 and Apr 2023 with no release seen since. Say "lien filed, no release seen", not "financed".
- `lien` and `loan_estimate` both null means unknown. Never say the aircraft is unencumbered or free and clear.
- `operator_of_record` is the operator of record per its listing as of its date, not proof of who flies the aircraft now. A row with `source_id` `dot_form41_b43` is "reported in the carrier's fleet to the US DOT", not an FAA or Part 121 certificate holder.
- `owner_type` describes the registrant only. Don't call an owner hidden or a shell company, and don't guess or name a beneficial owner.
- In title findings, a lease with `no_termination_found` has no termination on file; never call it active or in force. An empty lease list doesn't mean the aircraft is unleased, because recording a lease is optional.
- Title findings summarise what the FAA has on file. They are not a title opinion and don't determine airworthiness.

## Contacting owners

Registry names and cities are public. Don't look up or share an owner's phone, email or street address unless the user asks for it and has a reason, and then only through Windsock's own contact tools.
