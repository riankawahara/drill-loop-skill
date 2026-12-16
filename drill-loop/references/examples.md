# Examples

Real drill exchanges, anonymised and trimmed. They show the tone and length to aim for: short prompts, one question at a time, corrections in the fixed shape, and circle-backs that target only the miss. The learner's mistakes are left in because they're typical.

## Contents

1. Shrinking the circle (raw HTTP)
2. A fix plus a habit (Python request syntax)
3. A rapid status-code loop
4. A miss, then circle-backs (Python slices and sorting)
5. Off-by-one in a coding rep
6. Layering a data model (names and arrows first)
7. Nested JSON, then a circle-back
8. A sundae set closing a session

---

## 1. Shrinking the circle (raw HTTP)

The learner was asked to write one request in three formats at once and wobbled. The coach split it.

> **Learner:** I felt that wobble. Can we split it and check one thing at a time? Raw is where I struggled.

> **Coach:** Smaller reps, one at a time: raw first (weakest), then Python, then status codes.
>
> Raw HTTP is always four parts:
> ```
> METHOD /path?query HTTP/1.1     ← first line (no domain)
> Host: domain.only               ← Host header
> Other-Header: value             ← other headers
>                                 ← blank line
> { body }                        ← body, only if sending data
> ```
> **R1:** Get shelter 17's details. API `https://api.shelters.example.jp`, path `/v1/shelters/17`, auth `Bearer tok_abc123`. Write the raw request.

> **Learner:**
> ```
> GET /v1/shelters/17 HTTP/1.1
> Host: api.shelters.example.jp
> Authorization: Bearer tok_abc123
> ```

> **Coach:** ✅ Correct. No body and no Content-Type, because a GET sends no data.
>
> **R2:** Change only shelter 17's capacity to 120, with the reason "recount" as a query option.

> **Learner:**
> ```
> PUT /v1/shelters/17?reason="recount" HTTP/1.1
> ...
> ```

> **Coach:** ❌ Two fixes. The structure is right.
> 1. **PUT → PATCH.** "Only that field changes" means PATCH; PUT replaces the whole thing.
> 2. **No quotes in a query string:** `?reason=recount`.
>
> Rule: *only some fields change → PATCH, and send only those fields.*

## 2. A fix plus a habit (Python request syntax)

> **Learner:**
> ```python
> requests.get(
>     "https://api.shelters.example.jp/v1/shelters/17/checkins",
>     params={"status": "active"},
>     headers: {"Authorization": "Bearer tok_abc123"}
> )
> ```

> **Coach:** ❌ One character: `headers:` → `headers=`.
> - `:` goes **inside** a dict: `{"key": value}`
> - `=` goes **between arguments**: `headers=...`
>
> That's the second time, so it's a habit now. Rule: *`=` outside the braces, `:` inside.*

## 3. A rapid status-code loop

One scenario per message, one-line verdicts, a hook when something's missed.

> **Coach:** **S2.** POST a new supply request; it's created.
> **Learner:** 200
> **Coach:** ❌ **201.** Something new was created. 200 only means "worked, here's the data". Hook: *200 = got it, 201 = made one, 204 = done, nothing to send back.*
>
> **Coach:** **S4.** Valid token, but a read-only role tries to create.
> **Learner:** 403
> **Coach:** ✅ They know who you are; you're just not allowed.
>
> **Coach:** **C2.** Your token expired an hour ago and you call GET `/v1/shelters/17`.
> **Learner:** 403 maybe
> **Coach:** ❌ **401.** An expired token means the server can't confirm who you are any more. Test: *would a fresh token fix it? Yes → 401, no → 403.*
>
> **Coach:** **S12.** You POST a check-in and the request times out.
> **Learner:** No code. Wait and check whether it went through before calling again.
> **Coach:** ✅ No code, because no response came back. You don't know whether it worked, so retry **with the same idempotency key**, so you end up with exactly one either way.

## 4. A miss, then circle-backs (Python slices and sorting)

> **Coach:** Three one-liners:
> a) Sort `people` (dicts with `"age"`) youngest first.
> b) Take the last 3 items of `xs`.
> c) The names from `people` where age > 30, as a list.

> **Learner:**
> ```
> a) sorted(people, key=lambda r: ["age"])
> b) xs[len(xs), len(xs)-2]
> c) [r[age] > 30 for r in people]
> ```

> **Coach:** All three have the right idea. The misses are three syntax habits.
> - a) You dropped the `r`: `sorted(people, key=lambda r: r["age"])`
> - b) A comma, and the wrong direction: `xs[-3:]`
> - c) The filter goes after the loop, and keys need quotes: `[r["name"] for r in people if r["age"] > 30]`
>
> Rules: *slices use a colon. Keys are quoted strings on the variable. Comprehension = `[OUTPUT for x in xs if CONDITION]`.*
>
> Circle back, faster:
> d) The first 2 items of `xs`.

> **Learner:** `xs[:2]`
> **Coach:** ✅ e) Sort `orders` by `"total"`, biggest first.
> **Learner:** `sorted(orders, key=lambda r: r["total"], reverse=True)`
> **Coach:** ✅ f) The ids of orders whose `"status"` is `"paid"`.
> **Learner:** `[r["id"] for r in orders if r["status"] == "paid"]`
> **Coach:** ✅ All three habits held. Circle closed.

## 5. Off-by-one in a coding rep

> **Coach:** Count the elements strictly greater than the average of everything before them; skip the first. `[100, 200, 150, 300]` → `2`.

> **Learner:**
> ```python
> def count_regressions(times):
>     count = 0
>     if not times:
>         return count
>     total = times[0]
>     for i in range(1, len(times) - 1):
>         if times[i] > total / i:
>             count += 1
>         total += times[i]
>     return count
> ```
> 11 of 15 tests pass.

> **Coach:** Very close. The logic is right; one boundary is wrong.
> - **Right:** the running total, dividing by `i` (there are exactly `i` elements before index `i`), and returning instead of printing.
> - **Fix:** `range(1, len(times) - 1)` never checks the last element, because `range` already stops before its end value.
> - **Corrected:** `for i in range(1, len(times)):`
> - **Rule:** *the end is exclusive everywhere (range, slices), so `- 1` is almost always the bug.*

## 6. Layering a data model (names and arrows first)

> **Coach:** Layer 1 is tables and arrows only. `A -< B` means one A has many B; many-to-many is `A -< join >- B`.
>
> A region runs **drills**. Each drill involves several **agencies**, and each agency joins many drills. For each agency in a drill we record its **role** (lead, support).

> **Learner:** `drill -< sessions >- agencies`, `sessions -< roles`

> **Coach:** Mostly right: you found the join table, which is the hard part. Two tweaks:
> - `role` is a **column on the join row**, not its own table. It's a fact about the pairing.
> - Name the join after the pairing: `drills -< drill_participants >- agencies`.
>
> Rule: *facts about a pairing live on the join row.* Before drawing, say what's recorded *per what*: "role per agency per drill" points straight at the join.

> **Coach:** Next rep. Equipment items are lent to associations. Who has item 7 right now? And how do you stop it being lent twice at once?

> **Learner:** A loans table with `returned_at`. The active loan is the one where it's null. Then a unique index on the loan id for nulls.

> **Coach:** "Who has it now" is exactly right. One word to fix: the index goes on **`item_id`**, not the loan's id:
> ```sql
> CREATE UNIQUE INDEX one_active_loan
>   ON loans (item_id) WHERE returned_at IS NULL;
> ```
> Rule: *one active at a time → a partial unique index; a second active row fails, and the API returns 409.*

## 7. Nested JSON, then a circle-back

> **Coach:** A 404 came back with `{"error": {"code": "not_found", "message": "No such certificate"}}`. Get the message.
> **Learner:** `r.json()["message"]`
> **Coach:** ❌ It's nested: `r.json()["error"]["message"]`. Rule: *read JSON from the outside in, one `[...]` per level.*
>
> Circle back. The body is `{"data": {"household": {"id": "H-88", "members": [{"name": "Sato"}]}}}`. Get the first member's name.
> **Learner:** `r.json()["data"]["household"]["members"][0]["name"]`
> **Coach:** ✅ Outside in, including the list index in the middle.

## 8. A sundae set closing a session

Rapid, mixed, one line each.

> **Coach:** Q1. Your token expires mid-batch and the next call comes back. What code, and do you retry?
> **Learner:** 401. Get a new token, then retry.
> **Coach:** ✅ Retry **once**. If it 401s again, stop, because the credentials themselves are bad.
>
> **Coach:** Q2. `range(1, len(xs) - 1)`: what does it skip?
> **Learner:** The first and the last.
> **Coach:** ✅ The fix depends on intent: everything is `range(len(xs))`; skip only the first is `range(1, len(xs))`.
>
> **Coach:** Q3. A 409 comes back on create. One line to get the reason.
> **Learner:** `r.json["message"]`
> **Coach:** ❌ Two earlier slips came back: `r.json()` needs `()`, and errors nest: `r.json()["error"]["message"]`.
>
> **Coach:** End of session. Misses as rules:
> - `()` on every method call: `r.json()`, `cur.fetchall()`
> - Errors nest under `["error"]`
> - The end is exclusive: `range(len(xs))`, `xs[:k]`
