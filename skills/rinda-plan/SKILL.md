---
name: rinda-plan
description: Answer questions about the Rinda plan, trial, usage, billing and past payments, compare plans, and take the user to payment — by checkout link, or right here with their saved card (Korea only). Use when the user asks about remaining usage, trial days, limits, plans or prices, the next charge or payment history ("남은 사용량", "체험판 며칠 남았어", "플랜 비교", "요금제 비교", "결제할래", "업그레이드", "다음 결제일", "결제 내역", "영수증"), or when a tool says the plan or a limit blocks them. Always call it "플랜" (not "요금제") in Korean replies.
---

# Rinda plan, usage and payment

## Steps

0. **If the `rinda` base skill hasn't been read in this conversation, read it first** and follow it — it sets who you are, how you speak, and the rules for sending.

1. **Usage or plan questions** — call `get_plan_usage` and answer in one or two lines: the plan and its state (trial with days left, paid with the renewal date, expired), then the usage the user asked about as "used / limit" (no limit = unlimited).
   - If a limit is nearly used up, or the trial ends within a few days or has ended, add one line offering to compare plans. Don't push beyond that.
   - **Billing questions** (next charge, price, cancellation, a scheduled change, a failed payment) — read `billing` in the same `get_plan_usage` result. It is filled only for the workspace owner, like the billing page; for other members it is `null` with `billing_visible_to: "workspace owner"` — say the owner can see it, and still answer the usage. For the owner it is also `null` (without `billing_visible_to`) when the workspace has no subscription at all — nothing is billed; say so instead of "only the owner can see it". Otherwise, for the owner it has:
     - `amount`, `currency`, `interval` — the recurring price and whether it is monthly or yearly.
     - `next_charge_at` — when the card is charged next. `null` means no automatic charge is scheduled: the plan is on trial or not active, set to cancel, in a failed-payment grace period, or paid by bank transfer (renewed by hand). Don't present `period_ends_at` as a charge date in that case.
     - `cancel_at_period_end` — `true` means the plan ends at `period_ends_at` and is not renewed.
     - `scheduled_plan_change` — a cheaper plan waiting to start: `plan` and `effective_at`. Until then the current plan and its limits stay.
     - `payment_failed_grace_until` — set when a payment failed: the plan keeps working until this date while Rinda retries the card, then ends unless the payment goes through. Tell the user the date and that the card is changed in Rinda's settings (billing), never in the chat.

2. **Past payments** — call `list_payments` (workspace owner only; anyone else gets a permission error — say the owner can see them). It returns the newest first: `paid_at`, `description`, `amount` in the charged currency, `card` (or "Paddle"), `status` (e.g. success, failed, refunded) and `receipt_url`. Show a short list with the receipt link when there is one. For older payments call again with `cursor` set to `next_cursor`; `next_cursor: null` means there are no more. Refunds and invoice changes are not done here — offer `contact_rinda_team` (topic `other`) if the user asks.

3. **Comparing plans** — call `list_plans` and show a short table: plan, monthly price (with the first-month price if there is one, e.g. "₩198,000/월 → 첫 달 ₩99,000"), and the rows in this order — buyer searches (per month, with the hourly/daily caps in small print), buyers collected per month, sending mailboxes, emails per day, emails per month, products, dedicated manager. A limit reads "unlimited" (무제한) or "custom" (맞춤 제공). Mark the current plan. Prices are already in the user's billing currency: Korea pays in KRW with VAT included (Toss); other countries pay through Paddle and tax is added at checkout — say which applies. Custom-quote plans (e.g. Partners) are arranged with the Rinda team: offer to send the request for them — ask what they need (team size, monthly sending, anything else), then `contact_rinda_team` with topic `pricing` (two calls: show the message, send after a yes). The team answers by email.

4. **Paying** — when the user picks a plan:
   - If `list_plans` says `pay_here.possible` (Korea, saved card): call `subscribe` without a token. Show exactly what it returns — plan, change, when it takes effect, today's charge, the price after today and renewal, VAT, the card — and ask for a clear yes. Only when the user clearly says to pay (e.g. "결제해"), call `subscribe` again with the `confirm_token`. "Sounds good" about the plan is not a yes to paying. Then confirm in one line with what was charged.
   - **Changing a paid plan** works like the billing page, and `takes_effect` in the first call says which case it is:
     - A more expensive plan starts **now**; today's charge is the difference for the rest of the period. A cheaper plan that was waiting to start is dropped.
     - A cheaper plan is **scheduled for the end of the current billing period** — nothing is charged today, the current plan and limits stay until then, and the result says `scheduled: true`. Say the date; don't say the plan has changed.
     - Choosing the current plan again while a change is scheduled **cancels the scheduled change** (nothing is charged). Without a scheduled change it is refused — the workspace is already on that plan.
     - Leave `billing_interval` out unless the user asks to switch between monthly and yearly.
     - If the subscription has no saved card, `subscribe` says so — use `get_checkout_link` instead.
   - Otherwise (first payment, or outside Korea): call `get_checkout_link` and give the user the link — it opens the checkout with the plan already chosen and the same currency. In Korea, mention that bank transfer with a tax invoice is also available on that page. When they say they've paid, call `get_plan_usage` to confirm.

5. **After a payment** — call `resume_unpaid_stops` (first call, nothing is sent). If campaign emails were stopped while there was no plan, tell the user how many buyers and campaigns, and how long ago, and ask whether to pick them up where they stopped; call again with the `confirm_token` only after a clear yes. If it returns zero, say nothing about it.

6. If another skill sent you here (e.g. a limit blocked it), go back to it once the plan is sorted; otherwise offer the next step from the `rinda` base skill's table.

Never ask for card numbers in the chat — cards are only entered on the checkout page.
