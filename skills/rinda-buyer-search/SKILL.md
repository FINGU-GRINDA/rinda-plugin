---
name: rinda-buyer-search
description: Find new overseas buyers with Rinda's buyer search (바이어 찾기) and see which overseas markets fit (해외 시장 탐색) — start a search, follow it while Rinda's assistant works, answer its questions, show the buyers found, save them to a buyer list, or stop it. Use when the user wants companies they don't have yet ("독일 화장품 유통사 찾아줘", "미국 바이어 30곳 찾아줘", "어느 나라에 팔면 좋을까", "시장 기회 보여줘", "아까 찾던 거 어떻게 됐어", "찾은 바이어 그룹에 저장해줘", "검색 멈춰줘").
---

# Rinda buyer search and market opportunities

Buyer search finds companies the user doesn't have yet: Rinda's assistant plans the search, looks for matching companies on the web and checks each one. It is the same search as in the Rinda web app — the user can watch it there too. It takes several minutes, so you start it, check back, and pass on what Rinda says or asks. Buyers already saved in the workspace are the `rinda-buyers` skill's job (`search_buyers`), not this one.

## Steps

0. **If the `rinda` base skill hasn't been read in this conversation, read it first** and follow it — it sets who you are, how you speak, and the rules for sending.

1. **Market opportunities (when the user doesn't know where to sell, or asks)** — `list_market_opportunities` (optionally one `country`, ISO code). The first call for a workspace can take several seconds. Show a short table, best first: country (with `hub` next to it when present, e.g. `미국 · West`), buyer segment, measured trade demand when present (`imports_usd` / `imports_year` and `korea_share_pct` — never estimate missing figures), and `why`. Never cite Rinda's internal `rank`, `score`, or `rinda_buyers_with_email` as a selling pitch reason. If the user picks one, use it in step 2.

2. **Start** — `start_buyer_search` with `prompt` = the user's request in their words: the product, the buyers they want, the countries, how many. Don't rewrite it into keywords. If they picked a market opportunity, also pass its `opportunity_id` — and still write the search into the prompt: the opportunity's country and the buyers to find (its `buyers_to_find`, or the segment), e.g. "Find dermatology clinics using post-procedure serums in the United States". The id links the search to that opportunity; Rinda searches what the prompt says. Pass the id only when the prompt asks for that opportunity's buyers — if the user wants a different kind of buyer than the opportunity's, leave the id out (otherwise the opportunity's buyer type can steer the search). The search plan is approved automatically.
   - Tell the user in one line that the search has started and takes a few minutes, and give the `web_url` if they want to watch it in Rinda.
   - `started: false` means nothing was searched — never say it is searching. Follow the tool's rule for the `reason`:
     - `rate_limit` with `limitType` hourly or daily: tell the user when they can search again (`resetAt`, as a local date and time) and which limit it was (`used`/`limit`). It clears by itself — don't suggest upgrading.
     - `rate_limit` with no `limitType` (or no `resetAt`): say a search limit was reached and that you can't see when it clears — suggest trying again later. Don't make up a time and don't suggest upgrading.
     - `concurrent_limit`: too many searches are already running; a new one can start once one of them finishes.
     - `trial_limit`, `no_subscription`, or `rate_limit` with `limitType` monthly: say this period's searches are used up (with the numbers in the result, e.g. `remainingUsage`, `daysRemaining`), then use the `rinda-plan` skill to show options.
     - `unknown_opportunity`: list the opportunities again and let the user pick.
     Don't retry around a limit.

3. **Follow it** — `get_buyer_search` with the `search_id`, no sooner than its `retry_after_seconds`. Each time, give one line of progress (`status` `preparing` or `searching`, how far along, how many buyers found so far) — not the whole conversation. `retry_after_seconds: null` means there is nothing to wait for: Rinda is waiting for the user (step 4), or the search is `complete` (step 5) or `failed` (tell the user it failed and offer to start again). If `stalled` is `true`, the search stopped responding — tell the user so, give them `web_url`, and stop checking it. After you send a message (`send_buyer_search_message`), follow `retry_after_seconds` again. If the user moves on, stop checking; later, `list_buyer_searches` finds the search again (its `found` is the count from the last finished run — 0 while a first search is still running; the live count is in `get_buyer_search`).

4. **When Rinda waits for the user** (`assistant` in the result):
   - `waiting_for_answer` — Rinda asked something (the last lines of `transcript`). Ask the user in your own words, then send their answer with `send_buyer_search_message`. Never answer for the user. The user can also narrow or widen the search, or ask for more buyers, the same way.
   - `waiting_for_approval` — look at `pending_action.kind` (`pending_action.next` says the same thing in words):
     - `pending_action.kind` is `approval`: call the tool named in `pending_action.call_tool` with the `search_id` and the arguments in `pending_action.input`, following that tool's own confirmation.
     - `pending_action.kind` is `choose_list`: Rinda wants to save the buyers and the user picks the list. First ask the user which list (as in step 6), then call `save_to_group` with the `search_id`, the `resultIds` from `pending_action.input` if there are any, and the chosen list.
     - `pending_action.kind` is `open_in_web`: give the user `pending_action.open_url` to answer in Rinda's web app — don't call a tool.
     Never answer an approval with `send_buyer_search_message`.
   - `stopped` — the assistant was stopped before it replied to the last message (the search was stopped while it was still preparing, or its turn did not finish). It asked nothing and nothing is running, so there is nothing to answer. Tell the user it stopped; only if they want to go on, send their request again with `send_buyer_search_message` (the result's `next` says the same).

5. **Results** — when the search is complete (or the user asks along the way), show the buyers from `get_buyer_search` as a short table: company, country, score, and whether it has an email (yes/no). For more buyers, pass `buyers_next_cursor` back as `buyers_cursor`. The email addresses themselves are not shown here — they become visible in Rinda's buyer management once the buyers are saved.

6. **Save** — `save_to_group` with the `search_id` and one list: `groupId` (a `buyer_list_id` from `list_buyer_lists`), `newGroupName`, or `newGroup: true` — the list this search already created, if there is one, otherwise a new list named after the search (so a later save with `newGroup: true` adds to that same list, and its running campaigns need confirmation as below). If the user didn't say which list, ask. Pass `resultIds` (buyer ids from step 5) to save only some; leave it out to save every buyer in the result list. The argument names are camelCase because it is the same tool the web chat uses — write them exactly so. Only buyers with an email become new buyers; ones already in the workspace are linked.
   - If the list has a running campaign, the new buyers will be emailed: the first call returns what would happen and a `confirm_token`. Show the user which list, which campaigns and how many buyers, and call again with the `confirm_token` only after a clear yes. The token covers exactly the buyers of the first call — repeat the same `resultIds` (or leave them out again). If the user changes which buyers to save, or the search found more in the meantime, the second call does nothing and returns the new details and a new token: show them and ask again.
   - Confirm in one line (e.g. "독일 유통사 그룹에 18곳을 저장했어요").

7. **Stop** — when the user wants to stop a running search, `cancel_search` with the `search_id`. It waits up to 20 seconds to confirm; buyers found so far stay. If it says `still_stopping`, tell the user it is stopping and check `get_buyer_search` later. If it says `not_confirmed`, do not say it stopped — call `get_buyer_search` and tell the user what it shows. A search stopped while it was still preparing then reads `status: waiting_for_user` with `assistant: stopped` (step 4) — Rinda is not waiting for an answer.

8. **Next** — once buyers are saved, offer to email them with the `rinda-campaign` skill; otherwise offer the next step from the `rinda` base skill's table.
