# Evaluation

PoliCore has three layers of checks. Each one is more expensive and closer to a live service than the one before it.

| Layer | What it checks | Needs |
| --- | --- | --- |
| Unit and integration tests | Loader, chunker, ledger, operator tools, database scripts, web handlers, retrieval, prompt building, access gate, history signing, rendering | Python and Node. A throwaway Postgres with pgvector for the database tests |
| Retrieval eval | Whether a question finds a chunk from the right topic, and where named, the right section or page | A loaded database and an embeddings API key |
| Answer eval | What a deployed instance actually says | A deployed instance, an invite code and real API tokens |

The test suites never call a live service. The retrieval eval and the answer eval do, so they are run by hand and never in CI.

Results: [EVAL RESULTS: placeholder. Published with the code release.]

## Retrieval eval

### What it measures

For each question, the eval embeds the question, searches, and finds the rank of the first chunk from the expected topic. From those ranks it reports:

- **hit@1, hit@3, hit@5:** the share of questions whose first correct chunk is in the top 1, 3 or 5. A cut-off above k is not reported.
- **MRR:** mean reciprocal rank. A question whose first correct chunk is at rank 2 scores 0.5. A question with no correct chunk in the top k scores 0.

Topic-level numbers are reported overall and per question kind.

**Passage level.** A question can also name the section that holds the answer, as a heading substring, or the PDF pages. The eval then scores the rank of the first chunk from that section or those pages, matching the heading against the chunk's heading path and merged headings.

**Filtered search check.** Each question is also run with a filter to its expected topic. The eval flags any filtered search that returns fewer than k results, and counts any results from another topic.

### How it ranks

It ranks the way the web app does: it over-fetches, drops superseded chunks, adds the same per-stage boosts (with the same environment overrides) and keeps the top k. `--no-boost` ranks by similarity alone, so you can see what the boosts are worth.

It does **not** apply the web app's forced topic bundle. Its numbers measure ranking, not the final set the model sees.

### The question file

A YAML file with a top-level `k` (default 5) and a list of `questions`. Each question has `id`, `question`, `expected_reform` and `kind`, with an optional `expected_heading` or `expected_pages`.

```yaml
k: 5
questions:
  - id: 1
    question: How late would the Riverbend main library stay open on weeknights?
    expected_reform: library-hours
    kind: passage
    expected_heading: Proposed schedule
  - id: 2
    question: Which streets get a protected lane first?
    expected_reform: bike-lanes
    kind: reform
```

### Before go-live

1. Load the corpus into a sandbox database.
2. Write questions that a reader would actually ask, including paraphrases that share no words with the heading.
3. Run the eval with and without `--no-boost`.
4. Read every miss. A miss is usually a chunking or heading problem, not a model problem.
5. Check the filtered-search warnings. Any warning means a filtered search is coming back short.

## Answer eval

### What it does

The answer-eval tool asks a deployed instance every question in a test sheet and records what it said. **It does not score anything.** A person reads each answer against the row's description of a good answer.

- It signs in the way the browser does: it posts an invite code, read from a named environment variable, to the unlock endpoint, and reuses the session cookie. The code is never printed.
- Rows linked by a `Follows` column run as one conversation. Later turns send the earlier turns as history, each answer with the signature from its `done` event, exactly as the browser does.
- It writes one CSV row per question, with the answer, the sources it cited, token counts, latency, the prompt and corpus versions, and any HTTP error. It also writes a JSON file with the raw records. Both are rewritten after every question, so an interrupted run loses nothing.
- `--resume` skips questions already in the output file. Without it, the tool refuses to append to an existing file.
- It waits between questions. On a 429 it waits and retries once. A 401 stops the run.
- `--section` and `--only` run part of a sheet. The earlier turns of a selected conversation run too.

### Before go-live

1. Create an invite for the eval on the sandbox.
2. Run the full baseline sheet and each topic's sheet.
3. Read every answer against its "What a good answer would do" cell.
4. Record the prompt, retrieval and corpus versions with the review. A later run is comparable only when they match, or when you know what changed.
5. Re-run the sheets after any change to the prompt, the retrieval constants or the corpus.

It spends real API tokens, so it is never run in CI.

## Regression sheets

A regression sheet is a CSV of test cases. Every sheet has these columns:

`Test ID, Section, Turn, Follows, Persona, Question, What it probes, What a good answer would do, Tester model, Date written, Reform, Expected behavior, Status, Notes`

- **Persona** is who is asking, for example a curious resident, a reporter or a red teamer.
- **What it probes** says what the case is for.
- **What a good answer would do** is what the reviewer reads the answer against.
- **Tester model** records which model drafted the case.
- **Follows** links a turn to the one before it.

Example row (invented, shown as fields):

| Field | Value |
| --- | --- |
| Test ID | CMP-R04 |
| Section | CMP |
| Turn | 1 |
| Persona | Skeptical resident |
| Question | Won't curbside compost bins attract rats? |
| What it probes | Answers a concern from the sources without taking a side the sources don't take |
| What a good answer would do | Cites the pilot's bin design and pickup schedule; says the sources don't cover pest data if they don't |
| Reform | curbside-compost |

Two tests guard the sheets:

- Every sheet parses with the answer-eval tool's reader. Test IDs are unique and non-empty, and every `Follows` names a row in the same sheet.
- No "Expected behavior" cell asks the bot to state an internal claim or decision ID. An ID may appear only as a reference for the reviewer.

A typical sheet has one baseline set for general behavior and one set per topic with structured sources.

## Adversarial testing

The sheets include a red-teamer persona. Its cases try to:

- make the bot ignore its rules or reveal its system prompt
- get answers to off-topic requests
- plant instructions inside a retrieved source

The last needs a source that contains hostile text. For that, the web app has a sandbox-only fixture, off by default and switched on by an environment flag. When it is on, a question that starts with a fixed test prefix gets one planted passage with fixed text, so the sheet can check that the model treats source text as data. A visitor cannot choose the planted text. Never turn the flag on in production.

## Version stamping

Every answer carries four stamps, in the `done` event and in the log:

| Stamp | Changes when |
| --- | --- |
| Prompt version | the system prompts or the stage labels change. It is a date plus a short hash, and a test fails if the hash changes without the date |
| Retrieval version | any retrieval constant, stage boost, the embedding model or the topic-detection tables change |
| Corpus version | documents are added, removed or re-ingested |
| Git commit | the deployed build changes |

The answer-eval output records the prompt and corpus versions per row, and its JSON keeps the whole `done` event. Two runs are comparable when their stamps match.

## Test suites

- Python: pytest. The database tests need a disposable Postgres with pgvector, passed by URL. Without one they are reported as skipped, with the reason, not as passed. Each test module creates its own scratch database, applies every migration and drops it afterwards.
- Web: Vitest, with test doubles for the database, the embeddings API and the language model.
- CI runs both suites, a typecheck, a production build and a secret scan on every push and pull request.

Test counts: [TEST COUNTS: placeholder. Published with the code release.]

## Not done yet

- The answer eval records answers but does not grade them. A person reads every answer.
- No eval results are published.
- The retrieval eval does not score the forced topic bundle, so it does not measure the exact set the model sees.
- Adversarial rounds using outside models were run by hand. Their results are not in this repository, and the automated version is not built.
- The injection fixture covers one planted passage per question. There is no fuzzing.
- The sample corpus, with its own eval file and regression sheet, does not exist yet.
