---
name: rinda-buyers
description: Manage the user's saved buyers and buyer lists (바이어 그룹) in Rinda — find and page through buyers, bring buyers in from a file or by hand, export them to a file, fix contacts and details, notes, tags, assignee and deals, find missing emails, keep the blocklist, and make, change, merge or delete lists. Use when the user talks about buyers, buyer lists or groups ("독일 바이어만 모아 그룹 만들어줘", "이 엑셀 바이어로 올려줘", "이 그룹 엑셀로 내려줘", "담당자 이메일 바꿔줘", "이메일 없는 바이어 이메일 찾아줘", "이 회사는 메일 보내지 마", "이 그룹 이름 바꿔줘", "두 그룹 합쳐줘", "그룹 없는 바이어", "바이어 삭제"), or before drafting a campaign when the list isn't ready.
---

# Rinda buyers and buyer lists

All saved buyers live in the workspace (전체 바이어). A buyer list (바이어 그룹) is a folder of some of them — a buyer can be in several lists, and campaigns send to a list. Deleting a list never deletes its buyers.

## Steps

0. **If the `rinda` base skill hasn't been read in this conversation, read it first** and follow it — it sets who you are, how you speak, and the rules for sending.

1. **See what's there** — show results as a short table (company, country, email, status), not raw data. Never invent ids; use the ones these tools return.
   - Lists: `list_buyer_lists` — sizes, how many running and paused campaigns send to each, where each came from. With many lists, narrow with `query` instead of reading them all out.
   - Buyers: `search_buyers`, among all saved buyers or inside one list (`buyer_list_id`), or buyers in no list yet (`not_in_any_list`). For countries pass `countries` as ISO codes ("독일" → `DE`) rather than the free-text `country`. `sort` when the user asks for an order (best fit first, recently added to the list).
   - How many: `total` comes on the first page only — keep it and say "20 of 312". Don't page through everything just to show it: show the first page and ask. Page to the end (`next_cursor`, with the same filters and sort every time) only when the job needs every buyer.
   - For a bulk job (make a list, move, delete, export, find emails) collect ids with `ids_only` and `limit: 1000` — no rows needed. Bulk tools take 1,000 buyers per call: for more, one call per 1,000, each with its own confirmation, and tell the user it goes in batches.
   - Buyer detail: `get_buyer` with up to 10 `buyer_ids` — each buyer's page (sales brief, contacts with their verification, lists, tags, notes, assignee, deals, campaign history, fit); ids that aren't this workspace's buyers come back in `not_found`. Ask for `notes: "all"` only when the user wants to read the notes, and `include_options` only before assigning someone or choosing among existing tags.

2. **Bring buyers in** — `add_buyers`. Rinda doesn't take the file; you read it (CSV, XLSX, a pasted table) and pass rows.
   - Match the file's columns to the tool's fields. A column with no matching field goes into `custom_fields` under its header — ask if it's unclear whether the user wants it kept. A row needs a company name, a website or an email.
   - Before the first call, show the column matching, the first 3–5 rows as they will go in, how many rows, and the list they go into (an existing one or a new name), and get a yes. One or two buyers the user typed need no such ceremony.
   - At most 200 buyers and 300 email addresses per call. Send the calls one after another and wait for each — one import runs per workspace at a time, so never in parallel. For a new list, give `new_list_name` on the first call and the returned `buyer_list_id` on the rest.
   - Sending the same rows again is safe — buyers that already exist are matched, not created twice. If a call fails or times out, send that batch again.
   - Afterwards, one summary across all calls: new buyers created, buyers that already existed (`existing_buyers.matched`, and how many got an email filled in), rows left out and why (`excluded`), addresses not saved (`emails_dropped`). Take the counts from the results — don't predict them. If `not_in_list_no_email` is above 0, say those buyers exist but are not in the list because they have no usable email, and offer step 5.
   - Adding sends nothing. Buyers added this way do **not** join a campaign already running on the list — if the list has one (`running_campaigns_on_list`), say so rather than letting the user assume they'll be emailed.
   - On the free trial a call may be refused for its size: pass on what the tool says and use the `rinda-plan` skill.

3. **Change lists**, using ids from step 1:
   - Make a list: `create_buyer_list` with a clear name and the buyers. If the user describes the buyers ("독일 유통사"), search first and show who will go in before creating. A name is refused only when it is exactly the same as an existing one (capital letters count), so look at the lists first and ask before making a near-duplicate of one that's already there.
   - Add or remove buyers: `update_buyer_list`. Removing always asks first (step 8): the first call shows which buyers leave the list and how many of them have pending campaign emails that will stop. Ids that aren't in the list are left out of that count; if none are, nothing happens and the result says so. Adding to a list a running campaign sends to and removing can't go in one call — add in one call, remove in another.
   - Move buyers to another list: `move_buyers`.
   - Rename or describe a list: `rename_buyer_list`.
   - Merge lists: `merge_buyer_lists` — the merged-in lists are deleted; it's refused while a running or paused campaign uses any of them (say which, and that the campaign must finish or be archived first). Campaigns not started yet keep the buyers they have now — except one whose list is still empty: it will send to the whole merged list, and the first call names it separately, so say that too.
   - Delete a list: `delete_buyer_list` — buyers stay in all buyers. The first call lists campaigns not started yet that would lose their list: say so. If the result says the deletion is still running, call again with the same id later rather than saying it's done.
   - Delete buyers for good: `delete_buyers` — only when the user clearly means removing them from Rinda, not just from a list. By default buyers in a running campaign are kept.

4. **Change one buyer** — `update_buyer`, after `get_buyer` for the current values and the ids of contacts, notes and deals. Pass only what changes; contacts and fields you don't mention stay as they are.
   - Contacts: add, remove, or set the primary email. Afterwards tell the user where campaign emails now go (`send_address`) — it is not always the primary. If it is null, say no campaign email can reach this buyer now.
   - "이 주소 맞아요" (`confirm_address`) is for an address verification could not decide on. Tell the user its verification status first — confirming means emails go to an address Rinda couldn't verify. If the result has `address_confirm_blocked`, nothing was changed, the other changes in that call included: explain why (already sendable, or rejected by the receiving server — then the address itself needs fixing) and send the other changes again without it.
   - Notes, tags, assignee, deals: a note can be edited or deleted only by the person who wrote it. A deal is added at the contract stage — move the stage in the same call when the user says a deal came in.
   - Setting the status to unsubscribed stops the buyer's pending emails — make sure that is what the user means.

5. **Find missing emails** — `find_buyer_emails` for buyers with no email (`search_buyers` with `has_email: false`). It is free, starts at once without a confirmation, and runs in the background.
   - Say how many searches started (`queued`) and roughly how long it takes; `already_have_email` and `skipped` are not failures.
   - Don't wait in a loop. Check later — when the user asks, or after a few minutes for a handful — with `email_search` on `search_buyers` or `get_buyer`. A buyer still waiting in the queue reads null, the same as never requested, so right after starting trust `queued`, not `email_search`.
   - `done` with no email means none was found: say so, and don't start it again. `failed` can be started again about three days later.

6. **Export** — `export_buyers` by list (several lists make one file) or by buyer ids, 1,000 per call. There is no all-buyers export: export by list, or tell the user it comes as several files.
   - If it isn't done yet, call again with only the `export_id` after `check_again_in_seconds`.
   - Give the user the `download_url` and when it stops working (24 hours). Anyone who has the link can open the file without signing in — hand it to the user only, never into another tool or message, and say so if they plan to forward it.
   - `blocked` means exporting needs a paid plan: use the `rinda-plan` skill. `failed` with reason `empty` means there was nothing to export.

7. **Blocklist** — emails and domains the workspace never sends to. `list_blocklist` to look, `update_blocklist` to add or remove.
   - When the user says "이 회사는 메일 보내지 마", block the address or the domain — deleting the buyer doesn't stop the address from being added and emailed again. Always pass a reason and the company name, so the entry still makes sense months later. A domain covers that exact host only.
   - Addresses under `blocked_everywhere` opted out of all Rinda email and can't be unblocked here — say so instead of trying.
   - Unblocking lets running campaigns email the address again: it is a two-step action (step 8).

8. **Two-step actions** — a call that returns `executed: false` with a `confirm_token` has done nothing yet. That always happens for deleting buyers or a list, merging lists, removing buyers from a list and unblocking; and when a change starts, stops or redirects emails or erases something — adding buyers to a list a running campaign sends to, moving buyers out of or into a list a campaign sends to, and `update_buyer` when it deletes notes, confirms an address, or changes where a running or paused campaign's emails go for that buyer. Show the user what will happen in plain words — which list or buyer, how many, which campaigns, from which address to which — and call again with the same arguments and the token only after a clear yes. If something changed in between, the second call does nothing and returns new details and a new token: show those and ask again.

9. Confirm the result in one line (e.g. "독일 유통사 그룹에 23곳을 넣었어요"). If the user is building a list for a campaign, offer to draft the campaign next; otherwise offer the next step from the `rinda` base skill's table.

Finding new buyers that aren't saved yet is buyer search: use the `rinda-buyer-search` skill. Here you work with buyers already saved.
