# Product Mold: Halden Trail (halden-trail-s-81640a)
- Version: 1.1.0
- Virtual Now: 2026-12-14T10:30:00Z
- Money Units: whole currency units

## Original Request
Our holiday returns policy starts now. Orders delivered from November 15 to December 31 get 45 days for a full refund; other orders keep 30. Store credit for late returns gets a 10% bonus on the credit amount, after the label fee. And finance wants to see more of the refunds: the approval limit drops to $150. Everything else stays the same.

## Rules
- **R1** (ivy): Refund for unused items within 30 days (except holiday window).
- **R2** (ivy): Store credit or exchange for returns between 31-60 days (except holiday window).
- **R3** (ivy): Defect replacement within 1 year, then refund if replacement not possible.
- **R4** (ivy): Final sale items are not eligible for return or refund.
- **R5** (tomas): If Halden error, provide free return label and refund shipping; otherwise, charge $8 label fee.
- **R6** (tomas): Refunds capped at amount paid minus any previous refunds.
- **R7** (ivy): Deduct 15% for missing parts.
- **R8** (ivy): Gift returns receive store credit only.
- **R9** (ivy): ID required for returns.
- **R10** (change_order): Refunds over $150 require approval in #refund-approvals; $150 or less does not.
- **R11** (rosa): Escalate to human if: injury/safety, legal threat, open dispute, or more than 3 returns in 90 days.
- **R12** (ivy): Kit returns are refunded pro-rata.
- **R1a** (change_order): Refund for unused items within 45 days if delivered between November 15 and December 31 (inclusive).
- **R2a** (change_order): Store credit or exchange for returns between 46-60 days if delivered between November 15 and December 31 (inclusive).
- **R13** (change_order): Store credit for late returns (after refund window) gets a 10% bonus on the credit amount, after the label fee is deducted.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] money_in_cents**: false — _Reason_: No explicit cents/minor units indicator in schemas or Q&A; all amounts referenced in dollars. (Confirm: true)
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
- **[DEFAULT] holiday return window inclusivity**: inclusive (>= Nov 15 and <= Dec 31) — _Reason_: Change order says 'delivered from November 15 to December 31'; no explicit exclusion of boundary dates. (Confirm: true)
- **[DEFAULT] maximum store credit bonus or expiry**: not specified — _Reason_: No explicit maximum or expiry for store credit bonus. (Confirm: true)
- **[DEFAULT] store credit bonus tax handling**: bonus applies after label fee, taxes not specified — _Reason_: Change order says 'after the label fee'; taxes not mentioned. (Confirm: true)

## Architectural Decisions
- **money units**: Do not assume cents/minor units; use dollars as referenced. — _Reason_: No explicit statement of cents/minor units in any answer or schema.
- **human escalation**: Escalate injury/safety, legal threat, open dispute, or >3 returns in 90 days to a human. — _Reason_: Explicitly stated in multiple answers.
- **approval threshold**: Refunds over $150 require approval in #refund-approvals; $150 or less does not. — _Reason_: Change order lowers limit from $250 to $150.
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
- **money_units**: money_in_cents=false — _Reason_: No explicit statement in schemas or Q&A that amounts are in cents/minor units; all references use dollar values (e.g., $8 label fee, $150/$250 approval limits).
- **holiday return window**: Orders delivered from November 15 to December 31 (inclusive) get 45 days for full refund, then 46-60 days for store credit/exchange. — _Reason_: Change order specifies these dates and windows.
- **standard return/refund windows**: 30 days for unused refund, 31-60 days for store credit/exchange, 1 year for defect replacement/refund. — _Reason_: Explicitly stated.
- **store credit bonus**: Late returns (after refund window) get store credit with a 10% bonus after label fee deduction. — _Reason_: Change order specifies 10% bonus after label fee.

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
