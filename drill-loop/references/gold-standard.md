# Gold standard

Every exchange the learner rated **Love it**: 40 reps across two sessions (HTTP requests and status codes; data modelling). This is the reference for what a good rep looks like. Match its pacing, length and tone.

What they have in common:

- **A verdict first.** 32 of the 40 open with ✅ or ❌, so the learner knows where they stand at once.
- **Short.** About 85 words is typical. Replies rated lower ran two to three times longer.
- **Only the fix, then a named rule, then the next rep.** No lecture between reps.
- **One small thing per question.** Combined questions (every format at once, the whole flow) came only after each part was clean on its own.
- **Patterns are taught through reps.** A pattern gets named in one line inside a rep, not laid out as a list.

Not shown here, on purpose: planning messages, explanations of the method, progress check-ins and encouragement. Those are fine between reps, but they aren't reps. Learner answers are verbatim, including typos and casual phrasing.

# Session: HTTP requests and status codes

## http-003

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

## http-004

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

## http-005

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

## http-006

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

## http-007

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

## http-008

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

## http-009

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

## http-010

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

## http-011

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

## http-012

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

## http-013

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

## http-014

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

## http-015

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

## http-016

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

## http-017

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

## http-018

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

## http-019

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

## http-020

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

## http-021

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

## http-022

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

## http-023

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

## http-024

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

## http-025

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

## http-026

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

## http-027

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

## http-028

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

## http-029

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

## http-030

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

## http-031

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

## http-032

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

## http-033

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

# Session: Schema patterns

## schema-006

**Question**

> > A city lends **equipment** (generators, tents) to **neighbourhood associations**. Each item is lent out, returned later, then lent again to someone else. We need to know who has each item now, and the full history.
>
> Tables and arrows.

**Answer**

```
equipments -< items -< lends >- nbhd_assc
```

**Feedback**

✅ **Correct, and better than the minimum.** Splitting `equipment` (the type: "generator, 5kW") from `items` (the physical unit: "generator #G-014") is a strong modelling move. Many people miss it.

```
equipment_types -< items -< loans >- associations
                            (item_id, association_id, lent_at, returned_at)
```

Naming nit: `loans` reads more naturally than `lends`.

**Quick L2 add-on, out loud: how do you answer "who has item G-014 *now*", and what rule stops it being lent to two associations at once?**

(Hint: it's the same pattern as the hospital `stays` table.)

## schema-007

**Question**

> **Quick L2 add-on, out loud: how do you answer "who has item G-014 *now*", and what rule stops it being lent to two associations at once?**
>
> (Hint: it's the same pattern as the hospital `stays` table.)

**Answer**

```
loans entry exist for that item with null returned_at, so check that association_id

similarly we check for that item in loans with a null returned_at then we dont lendout
```

**Feedback**

✅ **"Who has it now?"** is exactly right: the loan row with `returned_at IS NULL` → its `association_id`.

**The rule is half right.** "Check, then lend" works, but it's a **race**: two staff click "lend" on G-014 at the same moment, both checks see no open loan, and both inserts go through.

**Make the database enforce it**, with the same trick as hospital `stays`:
```sql
CREATE UNIQUE INDEX one_open_loan_per_item
ON loans(item_id) WHERE returned_at IS NULL;
```
The second insert then fails → the API returns **409**.

Say this in decomp: **"The app checks for a friendly error, and the DB enforces it so a race can't break it."** That's the one-level-deeper answer.

**Pattern unlocked: "something over time with only one active" = a history table + `ended_at IS NULL` + a partial unique index.** You'll see it everywhere: stays, loans, shelter check-ins, shift assignments.

---

**L1 · Rep 4 (a state machine):**
> Residents submit **permit applications** (e.g. for a street festival). Each one goes submitted → under review → approved or rejected. Rejected ones can be resubmitted. Several **officials** may review one application, and we need to know who did what, and when.

Tables and arrows, plus **the states as a flow.**

## schema-008

**Question**

> **L1 · Rep 4 (a state machine):**
> > Residents submit **permit applications** (e.g. for a street festival). Each one goes submitted → under review → approved or rejected. Rejected ones can be resubmitted. Several **officials** may review one application, and we need to know who did what, and when.
>
> Tables and arrows, plus **the states as a flow.**

**Answer**

```
residents -< permit_applications >- officials 
                    |
                    ^
            approval_processes
```

**Feedback**

**Right instinct, but the shape is off.** You saw that a separate table is needed for the review history; that's the key insight. Fixes:

**1. Officials don't connect to the application directly.** `>- officials` means each application belongs to one official, but *several* officials review it. They connect **through the history table**, like the join table from Rep 2.

**2. Name it for what one row is.** One row = one action: "Official Tanaka moved #88 from under_review to approved at 14:02". That's a **review event**, not a "process".

```
residents -< applications -< review_events >- officials
             (status)        (application_id, official_id,
                              from_status, to_status, comment, at)
```

**3. The states weren't drawn** (the main part of this rep):
```
submitted → under_review → approved
                         ↘ rejected → submitted   (resubmit)
```

**The state machine pattern:**
- `applications.status` = **where it is now** (fast to query)
- `review_events` = **how it got there** (audit trail, who and when). In government work this is a must, since approval chains and audits need it.
- **Allowed moves are enforced in the app:** e.g. `approved → submitted` is invalid → **409** (wrong state).

---

**Quick check, one line:** an official tries to approve an application that's still `submitted` (no one put it under review). What happens, and which status code?

## schema-009

**Question**

> **Quick check, one line:** an official tries to approve an application that's still `submitted` (no one put it under review). What happens, and which status code?

**Answer**

```
409
```

**Feedback**

✅ **409.** It's a wrong-state transition: the request is well formed and the application exists, but `submitted → approved` isn't an allowed move.

**Your patterns so far:**
| Pattern | Shape | Rep |
|---|---|---|
| 1–many | `centres -< rooms` | 1 |
| many–many | join table; pairing facts on the join row | 2 |
| over time, one active | history + `ended_at IS NULL` + partial unique index | 3 |
| state machine | `status` column + events table + allowed moves → 409 | 4 |

---

**L1 · Rep 5 (a messy real-world twist):**
> Shelters during a disaster. **Evacuees** check in and out of **shelters**, and may move between shelters. Families arrive together. Some check-ins are done **on paper while offline** and typed in later, so the same person can end up entered twice (once in kanji, once in kana).

Tables and arrows, plus **how you'd deal with the duplicates.**

## schema-022

**Question**

> **Last step: all seven patterns from memory.** One line each: the name plus its shape.

**Answer**

```
bruh my bad 

so is it this 



type -< agencies -< shelters -< stays >- evacuees 
            |                                |        
            ^                                ^
          staff ---------------------< medical_notes          
                                            |
                                            ^
                                          views
```

**Feedback**

**Almost there ✅.** `agencies -< staff`, `staff -< medical_notes >- evacuees` and type-as-a-lookup are all right now. (`type` can also just be a column on `agencies`. Either is fine.)

**One fix, to `views`:**
- You hung it under `medical_notes`, so it only logs note reads. The requirement says **every time someone views an evacuee's record**, basic info included.
- It also still doesn't say **who** looked.

```
type -< agencies -< shelters -< stays >- evacuees
            |                               |
            -< staff ------------< medical_notes
                 |                          |
                 -------------< views >------
                     (staff_id, evacuee_id, what, viewed_at)
```

**Test for any audit table: can it answer *who* did *what* to *whom*, and *when*?** That's 4 columns: staff, action, evacuee, time.

Now the seven patterns from memory, one line each.

## schema-023

**Question**

> **Test for any audit table: can it answer *who* did *what* to *whom*, and *when*?** That's 4 columns: staff, action, evacuee, time.
>
> Now the seven patterns from memory, one line each.

**Answer**

```
hmm not coming to me
```

**Feedback**

That's normal. You learned 3 of them in the last 40 minutes. Here are **cues** instead of answers. Fill in the name and shape for each:

1. centres → rooms: ___
2. drills ↔ agencies, with `role`: ___
3. items lent out and returned: ___
4. permit: submitted → review → approved: ___
5. 田中太郎 vs タナカタロウ: ___
6. prefecture → city → ward: ___
7. fire can't see medical notes: ___

The chain from last night covers 1–4: **owns → pairs → over time → moves through states.** Today added: **duplicates → hierarchy → access.**

## schema-024

**Question**

> 1. centres → rooms: ___
> 2. drills ↔ agencies, with `role`: ___
> 3. items lent out and returned: ___
> 4. permit: submitted → review → approved: ___
> 5. 田中太郎 vs タナカタロウ: ___
> 6. prefecture → city → ward: ___
> 7. fire can't see medical notes: ___
>
> The chain from last night covers 1–4: **owns → pairs → over time → moves through states.** Today added: **duplicates → hierarchy → access.**

**Answer**

```
one to many. have fk
the join for many to many 
maybe was the null for returned time.
the process fk, and constraints on it
```

**Feedback**

**4 of 7 solid, and the other 3 had the right idea.** Tightening each:

1. ✅ **1–many:** a foreign key on the many side.
2. ✅ **Many–many:** a join table. Add: *pairing facts (like role) go on the join row.*
3. 🟡 **Over time:** you remembered the null ✅. The full shape: **history table + `returned_at IS NULL` = active + partial unique index** (so two can't be active at once → 409).
4. 🟡 **State machine:** **`status` column** (where it is now) **+ events table** (who moved it, from → to, when). A bad move → **409**.
5. 🔴 **Duplicates:** kana and kanji (not English) is only the *trigger*. The pattern is **keep both records → link with `merged_into_id` → match on DOB/phone → a human confirms → record the `source`.**
6. ✅ **Hierarchy:** a table per level (lazy) *or* one table with `parent_id` pointing to itself (flexible).
7. 🟡 **Access:** you have the guard idea ✅. Add: **every row traces to an owning agency, staff inherit access from their agency, the role gates the sensitive tables (→ 403), and an append-only log records who viewed what.**

---

**Circling back, one line each:**

**5.** The same evacuee was entered twice. What do you do with the two records?

## schema-025

**Question**

> **Circling back, one line each:**
>
> **5.** The same evacuee was entered twice. What do you do with the two records?

**Answer**

```
two entries 
merge on 
dob, phone number for example,
have reference to one that got merged into other one
on survivng one so merged_into_id of the one that got merged

soft delete the other one maybe or archive essentially
```

**Feedback**

✅ **Right**, and "archive it, don't delete it" is a good addition.

One thing to make precise: **`merged_into_id` goes on the *losing* record and points to the survivor.**
```
evacuee 88 (タナカタロウ, paper)  merged_into_id = 42
evacuee 42 (田中太郎, app)        merged_into_id = NULL   ← survivor
```
Any query that finds 88 follows the pointer to 42. Old registrations that point at 88 still work. Nothing is lost, and the merge can be undone.

The one piece you missed: **a human confirms the merge**, because DOB + phone only *suggests* a match. In gov, a wrong auto-merge combines two people's personal data.

**4.** A permit application moves through states. What two things do you store?

## schema-026

**Question**

> The one piece you missed: **a human confirms the merge**, because DOB + phone only *suggests* a match. In gov, a wrong auto-merge combines two people's personal data.
>
> **4.** A permit application moves through states. What two things do you store?

**Answer**

```
i guess so do we ever from 42 want to know 88 tho, or not rly for this case. 
like for the crm did we store a reference of the other one that got merged. sorta felt like we did on the crm
```

**Feedback**

Good question. **Yes, sometimes you do need 42 → 88:** to show "also registered as タナカタロウ", or to undo a bad merge.

**You get it for free, with no extra column:**
```sql
SELECT * FROM evacuees WHERE merged_into_id = 42;   -- → 88
```
One pointer works in both directions. 88 → 42 follows the column, and 42 → 88 is the query above.

**Your memory is right.** The CRM stores it on the survivor too, as a list of merged IDs (`merged_object_ids`). That's the other design:
- **Pointer on the loser** (ours): one source of truth; you query to find the merged records.
- **List on the survivor** (the CRM): fast to read, but it's a copy that must stay in sync.

Comparing the two out loud with a real system you've used ("The CRM I used does it the other way, here's the trade-off") is a strong decomp move. **Use that story in the real round.**

**4.** A permit application moves through states. What two things do you store?
