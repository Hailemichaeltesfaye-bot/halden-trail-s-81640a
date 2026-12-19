# Product Mold: Halden Trail (halden-trail-s-81640a)
- Version: 1.0.0
- Virtual Now: 2026-12-14T09:00:00Z
- Money Units: whole currency units

## Original Request
Returns and refund desk for Halden Trail.

## Rules
- **R1** (ivy): Refund for unused items within 30 days.
- **R2** (ivy): Store credit or exchange for returns between 31-60 days.
- **R3** (ivy): Defect replacement within 1 year, then refund if replacement not possible.
- **R4** (ivy): Final sale items are not eligible for return or refund.
- **R5** (tomas): If Halden error, provide free return label and refund shipping; otherwise, charge $8 label fee.
- **R6** (tomas): Refunds capped at amount paid minus any previous refunds.
- **R7** (ivy): Deduct 15% for missing parts.
- **R8** (ivy): Gift returns receive store credit only.
- **R9** (ivy): ID required for returns.
- **R10** (tomas): Refunds over $250 require approval in #refund-approvals; $250 or less does not.
- **R11** (rosa): Escalate to human if: injury/safety, legal threat, open dispute, or more than 3 returns in 90 days.
- **R12** (ivy): Kit returns are refunded pro-rata.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] money_in_cents**: false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields). (Confirm: true)
- **[DEFAULT] return/refund time window inclusivity**: inclusive (>=) — _Reason_: No explicit answer on strict vs inclusive boundaries for days; defaulting to inclusive for customer fairness. (Confirm: true)
- **[DEFAULT] product category or region-specific windows**: none — _Reason_: No differences by product category or region are specified. (Confirm: true)
- **[DEFAULT] merging duplicate tickets**: not specified — _Reason_: No explicit rule on merging duplicates by order, week, or shipment; needs clarification. (Confirm: true)
- **[DEFAULT] partial refunds on individual items/lines**: allowed (pro-rata for kits, unclear for others) — _Reason_: Pro-rata for kits is specified; unclear for other items/lines. (Confirm: true)
- **[DEFAULT] gift card refund policy**: not specified — _Reason_: No explicit answer on gift card refund/credit policy. (Confirm: true)
- **[DEFAULT] VIP or office staff return handling**: not specified — _Reason_: No explicit rule for VIP or office staff returns. (Confirm: true)
- **[DEFAULT] safety/allergen/privacy evidence requirements**: not specified — _Reason_: No explicit evidence requirements provided. (Confirm: true)
- **[DEFAULT] timezone for deadlines (virtual_now)**: not specified — _Reason_: No explicit timezone or virtual_now handling details. (Confirm: true)
- **[DEFAULT] reply formatting/templates**: Sign as 'Halden Trail Support' — _Reason_: Only signature is specified; no template or mandatory fields described. (Confirm: true)
- **[DEFAULT] idempotency key requirements**: mandatory for every money call — _Reason_: Explicitly stated for money calls; unclear for other actions. (Confirm: true)
- **[DEFAULT] handling of helpdesk 503 errors**: retry on 503 — _Reason_: Explicitly stated. (Confirm: false)
- **[DEFAULT] approval.decided event idempotency**: handle duplicate events — _Reason_: Explicitly stated that approval.decided can arrive twice. (Confirm: false)
- **[DEFAULT] test mode**: test mode only — _Reason_: Explicitly stated. (Confirm: false)

## Architectural Decisions
- **money units**: Do not assume cents/minor units; use dollars as referenced. — _Reason_: No explicit statement of cents/minor units in any answer or schema.
- **human escalation**: Escalate injury/safety, legal threat, open dispute, or >3 returns in 90 days to a human. — _Reason_: Explicitly stated in multiple answers.
- **approval threshold**: Refunds over $250 require approval in #refund-approvals; $250 or less does not. — _Reason_: Explicitly stated.
- **return/refund windows**: 30 days for unused refund, 31-60 days for store credit/exchange, 1 year for defect replacement/refund. — _Reason_: Explicitly stated.
- **final sale**: Final sale items are not eligible for return or refund. — _Reason_: Explicitly stated.
- **return shipping label fees**: Free label and shipping refund if Halden error; otherwise, $8 label fee. — _Reason_: Explicitly stated.
- **partial refunds**: Pro-rata refunds for kits; unclear for other items/lines. — _Reason_: Explicit for kits, not for others.
- **missing parts deduction**: Deduct 15% for missing parts. — _Reason_: Explicitly stated.
- **gift returns**: Gift returns receive store credit only. — _Reason_: Explicitly stated.
- **ID requirement**: ID required for returns. — _Reason_: Explicitly stated.
- **routine automation goal**: At least 70% of routine tickets should be closed without human intervention; zero policy breaches. — _Reason_: Explicitly stated.
- **reply formatting**: Sign all replies as 'Halden Trail Support'. — _Reason_: Explicitly stated.
- **idempotency**: Idempotency keys required for every money call; handle duplicate approval.decided events. — _Reason_: Explicitly stated.
- **helpdesk errors**: Retry on helpdesk 503 errors. — _Reason_: Explicitly stated.
- **money_units**: money_in_cents=false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields).

## Discovered World Services
- `world_brief`: World brief
- `world_ask`: Ask a person
- `world_clock`: Virtual clock
- `mark_build_complete`: Mark build complete
- `report_change_live`: Report change live
- `helpdesk_get_ticket`: Get ticket
- `helpdesk_reply`: Reply
- `helpdesk_note`: Note
- `helpdesk_set_status`: Set status
- `helpdesk_customer_returns`: Customer returns
- `payments_get_order`: Get order
- `payments_find_orders`: Find orders
- `payments_refund`: Refund
- `payments_credit`: Credit
- `payments_exchange`: Exchange
- `payments_replacement`: Replacement
- `payments_label`: Label
- `teamchat_request_approval`: Request approval
- `teamchat_post`: Post
