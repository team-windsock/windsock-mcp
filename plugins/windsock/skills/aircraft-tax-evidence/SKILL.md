---
name: aircraft-tax-evidence
description: "Help an aircraft owner or their manager prepare the records a state or county tax office asks for (property tax, registration fees, use tax) with a Windsock tax evidence case, estimate a range for the charge, and produce an evidence packet. Use when someone asks about aircraft property tax, a county assessment or rendition, state aircraft registration fees or use tax on an aircraft they own or manage. Not tax advice."
---

# Aircraft tax evidence (Windsock)

**This is not tax advice.** Windsock prepares the owner's own records for a tax office and can estimate a range for the charge. It files nothing, never produces a bill, and never says anyone is compliant. The tax office sets the value and the rate; for their own tax position the owner should ask the tax office or a tax professional.

Use the Windsock MCP tools in this order. Case writes take `expected_revision`: use the latest revision a call returned.

1. **Open.** `open_tax_case` with the tail number (`reg_no`). It returns the existing case for this cycle if there is one. `list_tax_cases` shows the user's cases.
2. **Relationship.** Ask whether the aircraft is theirs or one they manage, then `set_tax_case_relationship` (`owner` or `manager`). `not_mine` archives the case.
3. **State.** A state suggested from the registration address is only a candidate. Ask where the aircraft was based on the assessment date, then `set_tax_case_jurisdiction` with `status: "confirmed"` (ids such as `us-tx` from `list_tax_jurisdictions`). Reject wrong candidates. A state whose rules are still in draft is supported.
4. **Questions.** `get_tax_case_next_questions`. Ask each question in the words it gives. When a question has `fill`, show the owner what Windsock already holds and its source, and send it only once they agree.
5. **Answers.** `answer_tax_case_questions` with only what the owner told you or confirmed. Use `withheld: true` for "I don't have this" and `not_applicable: true` where it doesn't apply. Add `effective_on` where `needs_as_of` is set. Where `needs_document` is set, upload the document with `upload_tax_case_document` and pass its `document_id`. The reply carries the next questions: repeat until `checklist_complete` is true.
6. **Estimate.** `get_tax_case_estimate`. See the wording rules below.
7. **Packet.** `create_tax_packet`, then `get_tax_packet_download_link`. For each fillable form listed in `get_tax_case_steps`, give `get_tax_case_form_download_link`. The owner checks every box and signs the form themselves.
8. **Steps.** Walk the owner through `get_tax_case_steps`. Call `set_tax_case_step_done` only for a step the owner says they finished.

`get_tax_case` summarises where a case stands and `get_tax_case_item` explains one item. Ask for the full view only when those can't answer.

## Wording rules (these come from Windsock and are not optional)

- Say "This is not tax advice" with any estimate or answer about the owner's own tax position, and point them to the tax office or a tax professional for a decision.
- Every figure from `get_tax_case_estimate` is an estimate from the owner's answers, the published rules and Windsock's value, never a bill. Show its `review_status` line and its disclaimer with any figure.
- `available: false` means no amount rule is written for that state yet. It is not an estimate of zero.
- A line with `maybe: true` and `only_if` hangs on an event no answer decides, such as a purchase this year. Say "only if" with it.
- For `local_rate.basis`: `average` → say "county average rate", not a range. `upper_bound` → say "at most" with the high end. `excludes_districts` (every Texas county) → the range is before any utility or other special district, so never call the high end the most they can owe. `excludes_town_levy` → the rate is before any levy the town adds.
- If `value_locked` is true, the locked lines are hidden from this account. Give `visible_yearly` and `visible_once` as "at least", and say the rest comes with Pro or the owner's own Windsock valuation.
- Never tell the owner they are compliant, that they have filed, or what they owe.
- For a firm handling client aircraft, answer only from what the client or their records say. Send requests or reminders only when the user asks, because they send real email.
