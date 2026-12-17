# Gold standard

A full drill session that the learner rated **Love it** on every exchange: 31 in a row. Use it as the reference for pacing, length and tone. Each exchange is shown as the coach's question, the learner's answer, then the coach's feedback, which ends with the next question.

What makes it work:

- **One small thing per message.** After the learner said a three-format question was too much, the coach split it: raw requests one at a time (R1–R4), then Python (P1–P3), then status codes, then mixed reps across formats.
- **A verdict first** (✅ or ❌), then only the fix, then a named rule, then the next rep straight away.
- **Status codes as a rapid loop:** one scenario per message, one-line verdicts, a memory hook on a miss.
- **Combined reps come last.** Mixing formats (raw, Python, Postman) only started once each one was clean on its own.

Learner answers are verbatim, including typos and casual phrasing.

## Exchange 003

**Question**

> **Drill 1b: same scenario, quick flip.** Python only:
>
> Staff at shelter 17 want to **list check-ins**, only those with `status=active`, **page 2**, 50 per page (`page`, `per_page`). Same auth.
>
> Write the `requests` call and say what status you expect.

**Answer**

```
i felt my knee buckle there. lets split it and do it quick check per thing, so imo honestly postman style i did decently besides Content-Type, 

raw kinda struggled looked up structure 

python just figured out what the args are. 

and also can we do a quick status code loop again.
```

**Feedback**

Got it: smaller reps, one thing at a time. Order: **raw (weakest) → Python args → status code loop.**

**Raw HTTP is always four parts:**
```
METHOD /path?query HTTP/1.1     ← 1. first line (no domain)
Host: domain.only               ← 2. Host header
Other-Header: value             ← 3. other headers
                                ← (blank line)
{ body }                        ← 4. body (only if sending data)
```

Read it once, then cover it.

---

**R1 (raw only):**
Get shelter **17**'s details. API: `https://api.shelters.example.jp`, path `/v1/shelters/17`. Auth `Bearer tok_abc123`.

Write the raw request.

## Exchange 004

**Question**

> **R1 (raw only):**
> Get shelter **17**'s details. API: `https://api.shelters.example.jp`, path `/v1/shelters/17`. Auth `Bearer tok_abc123`.
>
> Write the raw request.

**Answer**

```
GET /v1/shelters/17 HTTP/1.1
Host: api.shelters.example.jp
Authorization: Bearer tok_abc123
```

**Feedback**

✅ **R1 is correct.** You left out the body and Content-Type because a GET sends no data, which is right.

**R2 (raw):**
Update shelter **17**'s capacity to **240**. Only that field changes. Same API, same auth. The docs list `reason` as a query parameter; set it to `recount`.

## Exchange 005

**Question**

> ✅ **R1 is correct.** You left out the body and Content-Type because a GET sends no data, which is right.
>
> **R2 (raw):**
> Update shelter **17**'s capacity to **240**. Only that field changes. Same API, same auth. The docs list `reason` as a query parameter; set it to `recount`.

**Answer**

```
PUT /v1/shelters/17?reason="recount" HTTP/1.1
Host: api.shelters.example.jp
Authorization: Bearer tok_abc123
Content-Type: application/json

{ "capacity": 240}
```

**Feedback**

❌ **R2 has two fixes.** The structure itself is right.

1. **`PUT` → `PATCH`.** "Only that field changes" means a partial update, which is PATCH. PUT replaces the whole shelter, so the name, address and everything else would get wiped.
2. **No quotes in the query.** `?reason=recount`. Query values are plain text; with quotes, the server receives `"recount"` including the quote marks.

```
PATCH /v1/shelters/17?reason=recount HTTP/1.1
Host: api.shelters.example.jp
Authorization: Bearer tok_abc123
Content-Type: application/json

{"capacity": 240}
```

**R3 (raw):**
Remove check-in **ck_902** (entered by mistake). Check-ins have their own path once created: `/v1/checkins/{id}`. Same API, same auth.

## Exchange 006

**Question**

> {"capacity": 240}
> ```
>
> **R3 (raw):**
> Remove check-in **ck_902** (entered by mistake). Check-ins have their own path once created: `/v1/checkins/{id}`. Same API, same auth.

**Answer**

```
DELETE /v1/checkins/ck_902 HTTP/1.1
Host: api.shelters.example.jp
Authorization: Bearer tok_abc123
```

**Feedback**

✅ **R3 is correct.** DELETE, the ID in the path, no body.

**R4 (raw, the full one):**
Create a supply request for shelter **17**: item `water_2l`, quantity `500`. Created at `/v1/shelters/{shelterId}/supply-requests`. The docs list `urgent` as a query parameter; set it to `true`. Same API, same auth.

## Exchange 007

**Question**

> **R4 (raw, the full one):**
> Create a supply request for shelter **17**: item `water_2l`, quantity `500`. Created at `/v1/shelters/{shelterId}/supply-requests`. The docs list `urgent` as a query parameter; set it to `true`. Same API, same auth.

**Answer**

```
POST /v1/shelters/17/supply-requests?urgent=true
Host: api.shelters.example.jp
Authorization: Bearer tok_abc123
Content-Type: application/json

{
    "item": "water_2l",
    "quantity": 500
}
```

**Feedback**

✅ **R4 is correct.** It's a complete request with all four parts. (You left off `HTTP/1.1`, which is fine; the checker accepts it either way.)

**Raw: 3 of 4 passed, and the one miss was a method choice, not structure.** On to Python.

**The Python `requests` args:** the function name sets the method, then four slots:
```python
requests.METHOD(
    url,               # full URL, no ?query
    params={...},      # query string
    headers={...},     # auth etc.
    json={...},        # body (sets Content-Type for you)
)
```

**P1 (Python):** Get shelter **17**'s details. API `https://api.shelters.example.jp`, path `/v1/shelters/17`, auth `Bearer tok_abc123`.

## Exchange 008

**Question**

> **The Python `requests` args:** the function name sets the method, then four slots:
> ```python
> requests.METHOD(
>     url,               # full URL, no ?query
>     params={...},      # query string
>     headers={...},     # auth etc.
>     json={...},        # body (sets Content-Type for you)
> )
> ```
>
> **P1 (Python):** Get shelter **17**'s details. API `https://api.shelters.example.jp`, path `/v1/shelters/17`, auth `Bearer tok_abc123`.

**Answer**

```
request.get(
    "https://api.shelters.example.jp/v1/shelters/17",
    header={
        "Authorization": "Bearer tok_abc123"
    }
)
```

**Feedback**

❌ **P1 has two typos.** The shape is right.

- `request` → `requests` (the library name has an s)
- `header=` → `headers=` (plural: it's a dict of many)

Both s's are plural: **requests**, **headers**. Python would raise `NameError` on the first and `TypeError` on the second.

**P2 (Python):** Make the same capacity update as R2: shelter **17**, capacity **240** (only that field), query `reason=recount`.

## Exchange 009

**Question**

> Both s's are plural: **requests**, **headers**. Python would raise `NameError` on the first and `TypeError` on the second.
>
> **P2 (Python):** Make the same capacity update as R2: shelter **17**, capacity **240** (only that field), query `reason=recount`.

**Answer**

```
requests.patch(
    "https://api.shelters.example.jp/v1/shelters/17",
    params = {"reason": "recount"},
    headers= {"Authorization": "Bearer tok_abc123"},
    json= {
        "capacity": 240
    }
)
```

**Feedback**

✅ **P2 is correct.** PATCH, all four slots, both s's, and no quotes problem in the params.

**P3 (Python):** **List** shelter 17's check-ins, only `status=active`, page **2**, **50** per page (`page`, `per_page`). Path `/v1/shelters/17/checkins`. Same auth.

## Exchange 010

**Question**

> ✅ **P2 is correct.** PATCH, all four slots, both s's, and no quotes problem in the params.
>
> **P3 (Python):** **List** shelter 17's check-ins, only `status=active`, page **2**, **50** per page (`page`, `per_page`). Path `/v1/shelters/17/checkins`. Same auth.

**Answer**

```
requests.get(
    "https://api.shelters.example.jp/v1/shelters/17/checkins",
    params= {"status":"active", "page": 2, "per_page": 50},
    headers: {"Authorization": "Bearer tok_abc123"}
)
```

**Feedback**

❌ **P3 has one character wrong.** `headers:` → `headers=`.

- `:` goes **inside** a dict: `{"key": value}`
- `=` goes **between** function arguments: `headers={...}`

Everything else is right: GET, every filter in `params`, no body. Ints in `params` are fine, since `requests` converts them to text.

**Python: 1 of 3 clean, and every miss was a typo, not a concept.** That's a fluency gap; another round of reps fixes it.

---

**Status code loop.** Answer with the number only. Shelter API:

**S1.** GET `/v1/shelters/17`, shelter exists, data returned.

## Exchange 011

**Question**

> **Status code loop.** Answer with the number only. Shelter API:
>
> **S1.** GET `/v1/shelters/17`, shelter exists, data returned.

**Answer**

```
200
```

**Feedback**

✅

**S2.** POST a new supply request; it's created.

## Exchange 012

**Question**

> ✅
>
> **S2.** POST a new supply request; it's created.

**Answer**

```
200
```

**Feedback**

❌ **201.** Something new was created, so it's **201 Created**. 200 means only "worked, here's the data".

Hook: **POST that creates → 201.** (I'll come back to this one.)

**S3.** You forgot the `Authorization` header entirely.

## Exchange 013

**Question**

> Hook: **POST that creates → 201.** (I'll come back to this one.)
>
> **S3.** You forgot the `Authorization` header entirely.

**Answer**

```
ok memorized for 200s. giving back but 0 for nothing created, 1 for something created thats easy to remember a 0 and 1 switch indicator essentially. 

besides the degree of failure is there a difference in layer of 400s and 500s
```

**Feedback**

Nice mnemonic: **200 = got it, 201 = made one.** (Bonus: **204 = done, nothing to send back**, which is common for DELETE.)

**4xx vs 5xx isn't about how bad the failure is. It's about whose fault it is:**

| | Whose fault | Retry the same request? |
|---|---|---|
| **4xx** | **You**, the caller (bad request, no auth, wrong state) | ❌ It will fail again. Fix the request first. *(Exception: 429, wait and retry.)* |
| **5xx** | **Them**, the server (crashed, overloaded, down) | ✅ Can work. Use backoff and the same idempotency key. |

That's why it matters in an interview: **the status class decides your retry logic.** 4xx → fix it or show the user. 5xx → retry carefully.

**S3.** You forgot the `Authorization` header entirely.

## Exchange 014

**Question**

> That's why it matters in an interview: **the status class decides your retry logic.** 4xx → fix it or show the user. 5xx → retry carefully.
>
> **S3.** You forgot the `Authorization` header entirely.

**Answer**

```
0 is like huh, 1 is like first person nah mate bouncer, 3 is third person idk thrs something here like degree u in, from 4 on wards its like what they got well 404 is so famous cant find it, 409 like idk clashes. hmm decent enough ok got it sorta in my head
```

**Feedback**

That works. Here it is tightened so it sticks:

- **400**, **0 = "huh?"** I can't even read your request.
- **401**, **1 = "who are you?"** The bouncer wants your ID.
- **403**, **3 = "I know you. Still no."** The bouncer has your ID, but you aren't on the list.
- **404**, **"can't find it."** The famous one.
- **409**, **"clash."** It conflicts with what's already there.

Now use it:

**S3.** You forgot the `Authorization` header entirely.

## Exchange 015

**Question**

> Now use it:
>
> **S3.** You forgot the `Authorization` header entirely.

**Answer**

```
400
```

**Feedback**

❌ **401.** A missing auth header is the **"who are you?"** case: the bouncer has no ID to check.

The test: **is the problem *who* you are, or *what* you sent?**
- Missing or bad token → identity → **401**
- Missing field or broken JSON → the request itself → **400**

(Coming back to this one.)

**S4.** Your token is valid, but it belongs to a **read-only** volunteer account and you tried to create a supply request.

## Exchange 016

**Question**

> (Coming back to this one.)
>
> **S4.** Your token is valid, but it belongs to a **read-only** volunteer account and you tried to create a supply request.

**Answer**

```
403
```

**Feedback**

✅ The bouncer knows you, but you're not on the list.

**S5.** GET `/v1/shelters/9999`; no such shelter.

## Exchange 017

**Question**

> ✅ The bouncer knows you, but you're not on the list.
>
> **S5.** GET `/v1/shelters/9999`; no such shelter.

**Answer**

```
404
```

**Feedback**

✅

**S6.** POST a check-in, but the body has no `evacuee_id` (a required field).

## Exchange 018

**Question**

> ✅
>
> **S6.** POST a check-in, but the body has no `evacuee_id` (a required field).

**Answer**

```
400
```

**Feedback**

✅ That's the "what you sent" problem.

**S7.** Evacuee 5521 is **already checked in** to shelter 17, and you POST the same check-in again.

## Exchange 019

**Question**

> ✅ That's the "what you sent" problem.
>
> **S7.** Evacuee 5521 is **already checked in** to shelter 17, and you POST the same check-in again.

**Answer**

```
409 cuz it contradicts with what they got
```

**Feedback**

✅ A clash with existing data.

**S8.** You try to check someone in to shelter 17, but the shelter's status is **closed**.

## Exchange 020

**Question**

> ✅ A clash with existing data.
>
> **S8.** You try to check someone in to shelter 17, but the shelter's status is **closed**.

**Answer**

```
409
```

**Feedback**

✅ That's the wrong-state version of a clash. The request is fine, but the shelter is in the wrong state for it.

**S9.** GET `/v1/shelters?page=abc`.

## Exchange 021

**Question**

> ✅ That's the wrong-state version of a clash. The request is fine, but the shelter is in the wrong state for it.
>
> **S9.** GET `/v1/shelters?page=abc`.

**Answer**

```
400
```

**Feedback**

✅

**S10.** You've sent 300 requests in a minute and the API says slow down.

## Exchange 022

**Question**

> ✅
>
> **S10.** You've sent 300 requests in a minute and the API says slow down.

**Answer**

```
hmm not sure server isnt down tho but 500?
```

**Feedback**

❌ **429, Too Many Requests.** It's the exception from the table above: a 4xx you *can* retry, but only after waiting.

- Your fault (sending too fast) → 4xx
- The response often includes a `Retry-After: 30` header → wait that long, then retry with **backoff** (1s, 2s, 4s…)

Hook: **429 = "4 too 9 many", slow down.**

(Coming back to it.)

**S11.** The shelter API's database crashes while handling your request.

## Exchange 023

**Question**

> (Coming back to it.)
>
> **S11.** The shelter API's database crashes while handling your request.

**Answer**

```
500
```

**Feedback**

✅ Their side broke. Retry later.

**S12.** You POST a check-in and the request **times out**, with no response at all. What's the status code, and what do you do?

## Exchange 024

**Question**

> ✅ Their side broke. Retry later.
>
> **S12.** You POST a check-in and the request **times out**, with no response at all. What's the status code, and what do you do?

**Answer**

```
no code. give it some time and call again, see what response u get and determine if previous request went through or if new request solely cleanly went through
```

**Feedback**

✅ **There's no code. A timeout means no response came back.** Your instinct is right: you *don't know* whether it went through.

Make it bulletproof in one move: **retry with the same idempotency key** (`Idempotency-Key: ck-5521-17`).
- First request went through → the server sees the key and returns the original result, with no duplicate check-in.
- It didn't → it's created now.

Either way you end up with exactly one check-in, so you don't have to work out which case happened. (Checking with a GET first works too, but it's a two-step race.)

**Round score: 9/12.** Misses: S2 (201), S3 (401), S10 (429).

---

**Circling back. Number only:**

**C1.** POST a new evacuee record; it's created.

## Exchange 025

**Question**

> **Circling back. Number only:**
>
> **C1.** POST a new evacuee record; it's created.

**Answer**

```
201
```

**Feedback**

✅

**C2.** Your bearer token **expired** an hour ago and you call GET `/v1/shelters/17`.

## Exchange 026

**Question**

> ✅
>
> **C2.** Your bearer token **expired** an hour ago and you call GET `/v1/shelters/17`.

**Answer**

```
403 maybe
```

**Feedback**

❌ **401.** An expired token is an **invalid ID**: the bouncer can't confirm who you are anymore.

- **401** = the token is missing, wrong or **expired** → *fix: refresh the token, retry once*
- **403** = the token is **valid**, but your role isn't allowed → *fix: retrying won't help; you need permission*

Test: **would a fresh token fix it?** Yes → 401. No → 403.

(Coming back once more.)

**C3.** Your sync script hits the API too fast and gets told to slow down.

## Exchange 027

**Question**

> (Coming back once more.)
>
> **C3.** Your sync script hits the API too fast and gets told to slow down.

**Answer**

```
429
```

**Feedback**

✅

**C4.** You call with `Authorization: Bearer tok_WRONG` (a typo in the token).

## Exchange 028

**Question**

> ✅
>
> **C4.** You call with `Authorization: Bearer tok_WRONG` (a typo in the token).

**Answer**

```
401 cuz its wrong
```

**Feedback**

✅ **The status loop is cleared.** All three misses came back right.

**Tonight so far:**
- **Postman:** solid (just watch `Content-Type`)
- **Raw:** 3/4. The structure is in; the miss was PUT vs PATCH.
- **Python:** the shape is in. Clean up `requests`, `headers=` and `=` vs `:`.
- **Status:** 401 vs 403 is the one to keep testing. Ask yourself whether a fresh token would fix it.

**Next is Drill 2, end-to-end with hospitalbedtracker:** curl a request → watch the SQLite row change → see the status code. Ready, or do you want a quick break first?

## Exchange 029

**Question**

> **Tonight so far:**
> - **Postman:** solid (just watch `Content-Type`)
> - **Raw:** 3/4. The structure is in; the miss was PUT vs PATCH.
> - **Python:** the shape is in. Clean up `requests`, `headers=` and `=` vs `:`.
> - **Status:** 401 vs 403 is the one to keep testing. Ask yourself whether a fresh token would fix it.
>
> **Next is Drill 2, end-to-end with hospitalbedtracker:** curl a request → watch the SQLite row change → see the status code. Ready, or do you want a quick break first?

**Answer**

```
lets do one of each for http requests. i feel it mightve tlted my mental model so lets see how i do like idk postman, raw, python idk can mix and match order for random apis see if i can be decent through changing patterns, then drill 2 (yeah then before drill 2 id probs go on a walk)
```

**Feedback**

Mixed reps: a new API each time and the format changes every round. One at a time.

**M1 (raw):**
A city runs a garbage-collection API at `https://api.waste.city.example.jp`. Auth header: `X-Api-Key: key_778`.

Report a **missed pickup** at address ID **4410**. Missed pickups are created at `/v2/addresses/{addressId}/missed-pickups`. Send `bin_type` = `burnable` and `date` = `2026-11-20`.

## Exchange 030

**Question**

> **M1 (raw):**
> A city runs a garbage-collection API at `https://api.waste.city.example.jp`. Auth header: `X-Api-Key: key_778`.
>
> Report a **missed pickup** at address ID **4410**. Missed pickups are created at `/v2/addresses/{addressId}/missed-pickups`. Send `bin_type` = `burnable` and `date` = `2026-11-20`.

**Answer**

```
POST /v2/addresses/4410/missed-pickups HTTP/1.1
Host: api.waste.city.example.jp
X-Api-Key: key_778
Content-Type: application/json

{
    "bin_type": "burnable",
    "date": 2026-11-20
}
```

**Feedback**

❌ **M1: one fix.** Everything else is right, including the custom `X-Api-Key` header.

- `2026-11-20` → `"2026-11-20"`. Dates are **strings** in JSON. Unquoted, the JSON is invalid (the parser reads `2026` as a number, then hits `-11`), so the server returns **400**.

JSON only has: strings `"..."`, numbers `500`, `true`/`false`, `null`, arrays and objects. **Anything that isn't a plain number goes in quotes.**

**M2 (Python):**
A national library API at `https://api.library.example.go.jp`. Auth: `Authorization: Bearer lib_tok_55`.

**Search** books: query param `q` = `earthquake`, `lang` = `ja`, `limit` = `20`. Path `/v1/books`.

## Exchange 031

**Question**

> **M2 (Python):**
> A national library API at `https://api.library.example.go.jp`. Auth: `Authorization: Bearer lib_tok_55`.
>
> **Search** books: query param `q` = `earthquake`, `lang` = `ja`, `limit` = `20`. Path `/v1/books`.

**Answer**

```
requests.get(
    "https://api.library.example.go.jp/v1/books",
    params: {"q" : "earthquake", "lang": "ja", "limit":20},
    headers: {"Authorization": "Bearer lib_tok_55"}
)
```

**Feedback**

❌ **M2 has the same bug as P3, twice:** `params:` and `headers:` → `params=` and `headers=`.

This is now your one recurring Python bug. Lock it in:

```python
requests.get(url, params={...}, headers={...})
#                       ↑ =            ↑ =
#  inside the {}:  "key": value   ← colon
```

**Outside the braces you use `=`. Inside the braces you use `:`.**

Everything else is right: GET, the search terms in params, no body.

**M3 (Postman):**
A hospital-transfer API at `https://api.transfers.health.example.jp`. Auth: `Authorization: Bearer htx_901`.

Transfer **TR-3307** already exists. **Replace** it entirely with: `from_hospital` = `H-12`, `to_hospital` = `H-40`, `priority` = `high`. Path `/v1/transfers/{transferId}`.

## Exchange 032

**Question**

> **M3 (Postman):**
> A hospital-transfer API at `https://api.transfers.health.example.jp`. Auth: `Authorization: Bearer htx_901`.
>
> Transfer **TR-3307** already exists. **Replace** it entirely with: `from_hospital` = `H-12`, `to_hospital` = `H-40`, `priority` = `high`. Path `/v1/transfers/{transferId}`.

**Answer**

```
Method: PUT
URL: https://api.transfers.health.example.jp/v1/transfers/TR-3307
Headers: 
    Authorization: Bearer htx_901
Body: 
{
    "from_hospital": "H-12",
    "to_hospital": "H-40",
    "priority": "high"
}
```

**Feedback**

✅ **M3 passes.** PUT for a full replacement, the ID in the path, every field in the body, the strings quoted.

One note: `Content-Type: application/json` is missing. In Postman that's fine, because choosing **Body → raw → JSON** adds it for you. In **raw** you must write it yourself.

**Mixed round: 1/3 clean, and both misses were syntax, not concepts:**
- JSON: **non-numbers need quotes** (dates!)
- Python: **`=` outside the braces, `:` inside**

Your mental model isn't tilted. Methods, paths, params vs body and auth placement were all right every time.

**One last Python rep to burn in `=` before your walk:**

**M4 (Python):** Waste API again (`https://api.waste.city.example.jp`, `X-Api-Key: key_778`). Cancel missed-pickup report **mp_221**. Path `/v2/missed-pickups/{id}`.

## Exchange 033

**Question**

> **One last Python rep to burn in `=` before your walk:**
>
> **M4 (Python):** Waste API again (`https://api.waste.city.example.jp`, `X-Api-Key: key_778`). Cancel missed-pickup report **mp_221**. Path `/v2/missed-pickups/{id}`.

**Answer**

```
request.delete(
    "https://api.waste.city.example.jp/v2/missed-pickups/mp_221", 
    headers= {"X-Api-Key": "key_778"},
)
```

**Feedback**

❌ **Almost.** `headers=` is fixed ✅, but `request` → **`requests`** is back.

Everything else is right: DELETE, the ID in the path, no body. (The trailing comma after `headers` is fine in Python. Only JSON forbids it.)

**Your two Python reflexes, as one line:**
```python
requests.METHOD(url, params={...}, headers={...}, json={...})
```
**Plural library, plural headers, `=` between arguments, `:` inside the braces.**

Go take your walk. When you're back: **Drill 2, end-to-end with hospitalbedtracker** (curl → SQLite row → status code). We'll open with one quick Python warm-up to check that `requests` and `=` have stuck.
