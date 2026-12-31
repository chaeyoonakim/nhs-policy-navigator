# Robustness plan

Why the live app answered "what is the NHS 10 year plan" with "No relevant
content found", and the order in which to fix it.

## What happened

1. The question was classified `factual`, which searches the plan only, with
   `text_search`.
2. Text search returned nothing. The screenshot shows "No sources".
3. There is no fallback to another strategy, so `generate_answer` returned its
   fixed "genuine gap" message without asking the model.

Steps 1 and 3 follow from `agent.py`. The reason for step 2 is **not yet
confirmed**.

| Candidate cause of the empty result | Notes |
| --- | --- |
| `text_index` is missing, or does not index `text` | Most likely. Atlas Search returns an empty result, not an error, in [both cases](https://www.mongodb.com/docs/search/query/query-ref/). |
| `$search` raised an error | `retrieve_text` logs it and returns `[]`. The Vercel logs would show `Text search failed`. |
| The chunks collection is empty or `DB_NAME` is wrong | `GET /api/health` reports the chunk count. |

The query log in `dump/` shows three `factual` text searches on 2 May 2026 that
each returned six chunks, so text search has worked before. Two of the three
still scored 1 out of 5 for relevance, so it was weak even then.

## Why it does not recover

- `select_strategy` learns only from strategies already tried. `factual` starts
  on `text_search`, so after five runs it stays there, however low it scores.
- An empty result is logged like any other run, with no alert.
- `/api/health` returns `ok` without running a search.

## Plan

### 1. Restore service (no code)

- In Atlas, check that `text_index` and `vector_index` exist on `nhs_chunks`
  and are `READY`. Recreate from the definitions in the README if not.
- Check the Vercel logs for `Text search failed`.

### 2. Never fail on an empty first search

- Fall back to the other retrievers when one returns nothing.
- Use `hybrid_search` as the default for `factual` queries.
- Only learn a strategy once at least two have been compared, and ignore runs
  with no chunks.
- Replace the "genuine gap" message. A retrieval failure is not evidence that
  the plan omits something. Say that the search failed and invite a retry.
- Tests: one retriever empty, both empty, both raising.

### 3. Detect it before users do

- Make `/api/health` run one text and one vector search, and report `degraded`
  if either is empty.
- Run a small set of golden questions, starting with this one, against the live
  app on a schedule. Check that each returns sources.
- Log `chunk_count == 0` as an error and record which retriever answered.

### 4. Model and API resilience

- Update `generate_models`. `gemini-2.0-flash` is reported
  [shut down](https://aistudio.google.com/docs/deprecations) since June 2026,
  and `gemini-2.5-flash` may be affected from December 2026.
- Send the API key in the `x-goog-api-key` header. It is in the URL today, so a
  logged HTTP error can contain it.
- Cap total retry time. One query makes several model calls in sequence, each
  with its own retries.
- Show an answer-shaped error in the interface instead of an alert box.
- Make `ingest.py` build the new chunks before deleting the old ones.

### 5. Safety and governance

- `/api/queries` shows everyone's questions to anyone. Warn users not to enter
  personal or patient information, and decide on retention and redaction.
- Escape plan, news and publication text before inserting it with `innerHTML`.
- Add rate limiting to `/api/query`.
