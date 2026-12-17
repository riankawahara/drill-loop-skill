# Sample reps

Twelve reps written in the gold-standard style on topics the gold standard doesn't cover, to show the format carries over. Each one is question → learner answer → feedback, and the feedback ends with the next question. They show one sequence per topic: misses, circle-backs, and a combined rep only once the parts are clean.

The same reps are in `../../data/sample-reps.jsonl` (one JSON object per line) for use as few-shot examples elsewhere.

## SQL aggregates

**1. Question:** `orders(id, customer_id, total)`. Count the orders per customer.
**Answer:** `SELECT customer_id, COUNT(*) FROM orders`
**Feedback:** ❌ Close. `COUNT(*)` is right. The fix: there's no `GROUP BY`, so it counts the whole table as one group. Corrected: `SELECT customer_id, COUNT(*) FROM orders GROUP BY customer_id;` Rule: *every plain column in SELECT goes in GROUP BY.* Circle back: total spend per customer.

**2. Answer:** `SELECT customer_id, SUM(total) FROM orders GROUP BY customer_id`
**Feedback:** ✅ Held. Next: only customers who spent over 1,000.

**3. Answer:** `SELECT customer_id, SUM(total) FROM orders WHERE SUM(total) > 1000 GROUP BY customer_id`
**Feedback:** ❌ The grouping is right. The fix: `WHERE` runs before grouping, so it can't see `SUM`. Corrected: `... GROUP BY customer_id HAVING SUM(total) > 1000;` Rule: *WHERE filters rows, HAVING filters groups.* Circle back: customers with 3 or more orders.

**4. Answer:** `SELECT customer_id FROM orders GROUP BY customer_id HAVING COUNT(*) >= 3`
**Feedback:** ✅ HAVING on the group. Each part is clean now, so the combined rep: per customer, the order count and total, only those over 1,000, biggest spender first.

**5. Answer:** `SELECT customer_id, COUNT(*), SUM(total) FROM orders GROUP BY customer_id HAVING SUM(total) > 1000 ORDER BY SUM(total) DESC`
**Feedback:** ✅ All the clauses, in the right order. Polish: `SUM(total) AS spent`, then `ORDER BY spent DESC`. Rule: *SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY.*

## Python dictionaries

**6. Question:** `counts = {}`. In one line, add 1 to `counts[word]`, starting from 0 if it's missing.
**Answer:** `counts[word] += 1`
**Feedback:** ❌ `KeyError` on the first word, because the key doesn't exist yet. Corrected: `counts[word] = counts.get(word, 0) + 1`. Rule: *`.get(key, default)` for anything that might be missing.* Circle back: get `user`'s `"age"`, or `None` if it's missing.

**7. Answer:** `user["age"] or None`
**Feedback:** ❌ Same trap: `user["age"]` raises before `or` ever runs. Corrected: `user.get("age")`. Rule: *`[]` assumes the key exists; `.get` doesn't.* Circle back: the same, defaulting to 0.

**8. Answer:** `user.get("age", 0)`
**Feedback:** ✅ Held.

## Git

**9. Question:** You committed to `main` by mistake. The commit belongs on a new branch, `feature/x`. Nothing is pushed. Which commands?
**Answer:** `git checkout -b feature/x` then `git reset --hard HEAD~1`
**Feedback:** ❌ Right two commands, wrong order. After `checkout -b` you're on `feature/x`, so the reset removes the commit from the branch you wanted to keep. Corrected: `git branch feature/x`, `git reset --hard HEAD~1` (still on `main`), `git checkout feature/x`. Rule: *make the branch without switching, fix main, then switch.* Circle back: same mistake with `feature/y`. The first two commands only.

**10. Answer:** `git branch feature/y && git reset --hard HEAD~1`
**Feedback:** ✅ Held: the branch keeps the commit, and main drops it.

## A spoken answer

**11. Question:** "Tell me about a time you fixed a production issue." Aim for 60 seconds.
**Answer:** "So at my last company we had this system that sent webhooks to partners, and it was kind of old, and the team had changed a lot, and one week we started getting complaints, and I looked into the logs, and it turned out retries weren't working, so I fixed the retry logic and added monitoring, and it was a lot better after that."
**Feedback:** ❌ A real example with real stakes, which is good. The fix: about 20 seconds of context before the point, and no number. Tightened: "I cut failed webhook deliveries from about 5% to under 0.1%. Partners reported missing events; the logs showed retries were silently dropped. I rewrote the retry logic with backoff and added an alert on the failure rate." Rule: *claim → example → number → stop.* Next, as the interviewer digs: "What was your part, specifically?"

**12. Answer:** "I found the root cause in the logs, rewrote the retry logic myself, and set up the alert. A teammate reviewed it."
**Feedback:** ✅ First person, specific actions, credit where due, then stopped. That's the shape.
