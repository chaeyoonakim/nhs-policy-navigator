# Robustness plan

Why the live app answered "what is the NHS 10 year plan" with "No relevant
content found", and the order in which to fix it.

## What happened

1. The question was classified `factual`, which searches the plan only, with
   `text_search`.
2. Text search returned nothing. The screenshot shows "No sources".
3. There is no fallback to another strategy, so `generate_answer` returned its
   fixed "genuine gap" message without asking the model.

**Cause: the live chunk store is empty.** On 31 December 2026 `GET /api/health`
returned `"status": "ok"` with `"chunks_in_db": 0`, so every retriever has
nothing to search.

The query history shows the last run scoring above 1 out of 5 at 13:50 UTC on
28 May 2026. The 63 runs after it, from 14:42 that day, all scored 1.0. That
points to the chunks being lost between those two times. Why they were lost is
not known. One route in the code: `ingest.py` deletes every chunk before it
embeds the new ones, so a failed run leaves the collection empty.

The same checks found a second fault: page 9 of `/api/queries` (at 10 per page),
the oldest entries, returns HTTP 500. A likely cause is timestamps stored as
text, which the endpoint cannot format. This is not confirmed.

## Why it does not recover

- `select_strategy` learns only from strategies already tried. `factual` starts
  on `text_search`, so after five runs it stays there, however low it scores.
- An empty result is logged like any other run, with no alert.
- `/api/health` returns `ok` even with no chunks.

## Plan

### 1. Restore service (no code)

- Reload the chunks. `dump/nhs_chunks.json` holds 586 chunks with 3072-value
  embeddings, so nothing needs to be embedded again:

  ```bash
  mongoimport --uri "$MONGODB_URI" --db "$DB_NAME" \
    --collection nhs_chunks --jsonArray --drop --file dump/nhs_chunks.json
  ```

- `--drop` removes the search indexes too. Recreate `text_index` and
  `vector_index` from the definitions in the README and wait for `READY`.
- Check that `/api/health` reports 586 chunks, then ask the question again.

### 2. Never fail on an empty first search

Implemented.

- Fall back to the other retrievers when one returns nothing.
- Use `hybrid_search` as the default for `factual` queries.
- Only learn a strategy once at least two have been compared, and ignore runs
  with no chunks.
- Replace the "genuine gap" message. A retrieval failure is not evidence that
  the plan omits something. Say that the search failed and invite a retry.
- Tests: one retriever empty, both empty, both raising.

### 3. Detect it before users do

- Make `/api/health` report `degraded` when there are no chunks, or when a test
  text or vector search is empty.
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
- Handle old timestamp formats in `/api/queries`.
- Make `ingest.py` build the new chunks before deleting the old ones.

### 5. Safety and governance

- `/api/queries` shows everyone's questions to anyone. Warn users not to enter
  personal or patient information, and decide on retention and redaction.
- Escape plan, news and publication text before inserting it with `innerHTML`.
- Add rate limiting to `/api/query`.
