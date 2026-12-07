---
name: rinda-campaign
description: Create, review, test, start and change email campaigns (캠페인) in Rinda — from "누구에게 무엇을 보낼지" to sending, with every option the web campaign builder has (recipients, send times, mailboxes, signature, products, company document, attachments, ad label). Use when the user wants to send emails to buyers ("이 그룹에 메일 보내줘", "캠페인 만들어줘", "후속 메일 바꿔줘", "테스트로 나한테 보내봐", "캠페인 복사해서 다른 그룹에도"), to check who got what, to pause, resume or stop one buyer or re-send to a corrected address, or to pause, resume, archive, postpone, copy or delete a campaign.
---

# Rinda campaigns

A campaign is 2–4 emails (steps) sent to buyer lists over days. Creating it sends nothing; starting it does. **You do not write the emails** — Rinda's email writer does, from the company profile, the products and the brief you give it. Your job is to find out who, what for and when, pass that on, and show the result. The web builder has many options — **don't walk the user through them.** Ask only what you can't decide, fill the rest with the web's defaults, and show what was used so the user can change anything in one sentence.

## Steps

0. **If the `rinda` base skill hasn't been read in this conversation, read it first** and follow it — especially the two-call rule for anything that sends, and showing the preview link.

1. **Who** — ask, unless already clear. `list_buyer_lists` and let the user pick one or more lists. If they want only some buyers ("독일만", "답장 없던 곳만"), find them with `search_buyers` and use `buyer_ids`. If no list fits, hand over to `rinda-buyers` first.

2. **What** — ask in one easy question: the goal of the emails and what export offer to lead with (product strength, certifications, sample/MOQ, catalog or company brochure, short intro call). Read `get_workspace_overview` for the company, products and brochures instead of asking what Rinda already knows. Pick the products this campaign sells (`product_ids`) and attach `brochure_id` if a relevant company brochure exists and the user wants to share it.

3. **Brief** — plan 3 steps (6 at most), each with a different job (introduce with concrete buyer fit → value/proof such as certifications, specs or sample offer → short polite check-in), and hand the writing over:
   - `writing_brief`: who the overseas buyers are, the goal, the angle, export facts to mention (e.g. target buyer language, certifications, sample/MOQ terms)
   - a `writing_note` per step: that step's job. A sentence the user wants word for word goes into that step's note in quotes
   - there is no field for a subject or a body — don't write the emails in the chat or promise exact wording before the draft exists
   - timing: step 1 on the start day, then 3 and 4 days later, at 10:00 **on the sender's time** (the user's, not each buyer's) — unless the user said otherwise (when targeting overseas regions, mention they can switch to each buyer's local morning and that Rinda automatically skips buyer-country weekends and public holidays). A step is at most 99 days after the one before
   - a date instead of a gap ("다음 주 화요일에") → `send_on` on that step; the result's `schedule_set` says the day it really lands on
   - dates are worked out in the workspace's time zone by default — don't stop to ask for one. Only when the user says which time zone they mean, pass it as `sender_timezone` wherever dates are worked out (draft, update, read, start) — the same value every time

4. **Save** — `draft_campaign`. Then show, in this order:
   - the **preview link** (opens without login, 30 minutes) — point out that they can switch between buyers (with country labels) and steps to see the exact email each overseas buyer will receive
   - a **settings card** from the returned `settings`, 5–6 lines at most: buyer group & expected recipients (`recipients`), products / company brochure if set, send plan (steps · whose time · times per step), from (mailbox), signature. End with one line: "바꾸고 싶은 게 있으면 말씀해 주세요."
   - `checks` — what the web editor lists under «보내기 전에 확인할 것». Say each in one plain line (avoid "변수" — say "자동 입력 항목"); a `blocker` must be fixed before it can start
   Wording feedback → `update_campaign` with a `rewrite_note` on that step (the writer rewrites it; quoted sentences are kept), then the new preview link. The user can also edit the text in the web editor.

5. **Test** — offer once: "제 메일로 1번째 메일을 먼저 보내볼까요?" → `send_test_email` (goes to the user's own address). If it reports auto-fill items that can't be filled, fix that first.

6. **Start** — `start_campaign` (first call) returns what the web's send dialog shows. Pass it on calmly and briefly:
   - who gets it (`recipients.planned`, in Korean use «N곳» for B2B companies) and why any others are left out (`excluded_by_reason`); buyers still without an email address join once one is found (`waiting_for_email` says how many, `total_emails_max` the most that can then go out) — say so, don't call them dropped
   - how many emails in all, the first send (date, time, time zone — `right_away` means it leaves about 5 minutes after starting, not at the set time), and how many days until everything is out (`send_pace`: estimated days and daily capacity — exporters always want to know if a large list goes out in one day or across several days)
   - `checks` again, and anything `blocked`
   Ask start now or later. "Later" = change step 1's timing with `update_campaign` (`send_on`, `delay_days`, `hour`), then start. Second call only after a clear yes, with the same `sender_timezone` as the first.

## Options — offer only when the situation calls for it

| Situation | Offer | Tool field |
|---|---|---|
| Many buyers excluded because another campaign is emailing them | "그 바이어들에게도 보낼까요?" | `send_to_active_elsewhere` |
| Many excluded because they were emailed recently (30 days / 3 campaigns) | "최근에 받은 바이어에게도 보낼까요?" — mention it can feel like spam | `allow_recontact` |
| Buyers who already replied are in the chosen buyers | ask whether they should get it too | `include_replied_buyer_ids` |
| Chosen buyers before, now the whole list | go back to everyone | `all_buyers` |
| The user mentions a catalog, brochure or price list | the company document as a tracked link in email 1 (`list_brochures`), or a file attachment (`create_upload_link` kind `attachment`) | `brochure_id`, `steps[].attachment_ids` |
| Several mailboxes in `list_mailboxes`, or a large list | send from several mailboxes in turn | `mailbox_ids` |
| Several signatures or languages in `list_signatures` | which signature / language version | `signature_id`, `signature_language` |
| Buyers in Korea and the email advertises | the legal ad label | `steps[].is_advertisement` |
| The user wants each buyer to get it in their own morning | send on each buyer's local time | `send_time_basis` |
| The user wants to keep editing in the web app | save without making it startable | `save_as: "draft"` |

Never list these up front. One relevant question at a time, in plain words — not field names.

## Changing

Read with `get_campaign` first and send `update_campaign` only what should change — a value sent back as read changes nothing. Tell the user what changed from the result's `changed`, not from what you sent, and show the new preview link.

What can change depends on where the campaign is:

- **Not started, or paused** — everything: settings, timing, rewriting a step, attachments, ad label, signature, adding or removing steps (6 in all).
- **Sending** — step timing only. For text, attachments, the ad label or the signature: pause (`set_campaign_state` paused), change, resume. Say that before doing it.
- **A step that already went out to someone** (`locked`) can't change at all. Buyer lists can't change once anything has been sent.
- **A campaign whose emails were written per buyer (AI design)** takes only its name, step timing, the send-time basis before it starts, and removing unsent steps. Read its emails with `list_emails`.
- **Move one step's send time on a running campaign** ("2단계는 한 시간 뒤에") → `postpone_campaign_step`. It moves the time only.

**«따로 고친 메일»** — a buyer can have their own edited version of a step, written in the web app. `get_campaign` counts them per step (`buyer_only_pending`), and with `buyer_id` shows the steps as that buyer will get them. When an `update_campaign` result carries `buyer_only_edits`, those buyers keep their own version and won't get the new shared text: tell the user who, and ask. Yes → `revert_buyer_mail` for that step; keep the `reverted_ids` it returns, `restore_buyer_mail_ids` undoes it. A buyer-only email itself can't be written here — point to the web app.

## Checking

- `get_campaign` (settings, steps, how far each step has gone, and before the start the date each step would go out) and `get_campaign_stats` (sent, opens, replies, health score). Replies are handled with the inbox tools.
- "캠페인들 어때?" → one `list_campaigns` call has each campaign's buyers, sent and replies. Ask for `include_planned_counts` only when the user wants to know how many a not-yet-started campaign would reach — it is slower.
- **Right after starting**, `get_campaign_stats` → `activation` tells whether buyers are still being added, it finished (`first_send_at`), or it `failed` (say the `error` plainly). Don't say emails are going out until it is `completed`.
- **Who got what** ("누가 몇 번째까지 받았어?", "A사는 어떻게 됐어?") → `list_campaign_recipients`. "몇 명" is `total` — don't count pages. When the user wants everyone, follow `next_cursor` with the same filters until it is gone. Narrow with `buyer_name`, `replied`, `opened`, `clicked`, `delivered`, `outcome` (bounced, spam) or `buyer_only_edits`; `excluded: true` lists buyers left out at the start and why — a buyer whose first email was skipped is only there. Answer with what was asked, not the whole table.

## One buyer

- **Pause, resume or stop one buyer** ("이 회사는 잠깐 멈춰줘", "이 회사는 빼줘") → `set_recipient_state` with their buyer ids; the rest keep going. Pausing happens at once. Resuming sends again and stopping can't be undone for this campaign — both take two calls; say which buyers before the second (for stopping, the first call also lists as `skipped` the buyers it won't stop — not in the campaign, already finished or already stopped — so say those too). Pausing and resuming one buyer work only while the campaign is sending. To hold everyone, pause the campaign instead.
- **A step skipped because of the address** (`address_problem` in `list_campaign_recipients`) → `resend_to_new_address`. Call it first with just the campaign and the buyer: it says whether it can be re-sent and from which step, and which other addresses are saved. Ask the user for the right address — or, when the address only couldn't be verified, whether it is right as it is. It sends, so two calls: before the second, say the address, the step it restarts from, that this address becomes the buyer's main email, and — when the first call lists `other_running_campaigns` — that those campaigns will send their remaining emails to it too. If `campaign_status` is paused, say the emails go out only after the campaign is resumed.

## Pausing, copying, deleting

- **Pause / resume / archive** with `set_campaign_state`. Pause and archive happen at once (archiving a sending campaign stops it). Resume sends again — two calls: the first shows how many buyers still have emails to get and the next send; if nothing is left it says so instead.
- **Same campaign for another list** → `copy_campaign` with that list, show its preview, then start it like a new one.
- **Delete** with `delete_campaign` (two calls) only when the user clearly wants it gone; otherwise pause or archive.
