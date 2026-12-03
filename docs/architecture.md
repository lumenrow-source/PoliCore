# Architecture

PoliCore has two halves. An ingest pipeline in Python turns source files into chunks and vectors in Postgres. A Next.js web app answers questions from those chunks. They share one database and nothing else.

Each section below covers one component: what it does, what goes in and out, the main design choice, and the trade-off that choice accepts.

The examples use the invented town of Riverbend.

## The ledger

**What it does.** A CSV file is the source of truth for what loads. One row per topic.

**In:** the CSV. Its columns are `slug, number, title, kind, status, old_slug, route, paper, site_slug, note`.
**Out:** the list of topics and files the load plan uses.

- `kind` is `reform` (a topic) or `meta` (a page about the organization running the deployment).
- `status` is `active`, `held` or `dropped`.
  - An active row loads its summary file and its paper, if it has one.
  - A held row loads its paper, if it has one.
  - A held row with no paper, and any dropped row, loads nothing.
- `old_slug` records a slug from before a rename, so links and filters that use the old slug still resolve.

Example row (invented):

```
library-hours,1,Extended Library Hours,reform,active,,,library-hours-study.md,,
```

The header must match exactly. Slugs, numbers, paper names and old slugs must be unique. Only active rows are numbered.

**Design choice:** loading is driven by an explicit list, not by whatever is in a folder.
**Trade-off:** adding a document means editing the ledger as well. In return, a stray file stops the load instead of slipping into the corpus.

## Loaders

**What they do.** Read source files into text.

**In:** `.md`, `.docx` and `.pdf` files.
**Out:** text, plus page numbers for PDFs and a list of link targets.

- Markdown is read as-is.
- Word files are converted to Markdown with `mammoth`, so headings survive. Images are dropped.
- PDFs are read page by page with `pypdf`. Each page keeps its page number. Extraction tries layout mode first, then plain mode. A page that fails is reported and the rest are kept.
- Link targets inside PDF annotations are collected separately from the page text.

**Design choice:** convert everything to Markdown-like text and keep headings.
**Trade-off:** layout that is not a heading, such as tables in a PDF, comes through as plain text.

## Scan for drafting leftovers

**What it does.** Reports text that should not reach a reader. It never edits a document.

**In:** a folder of source files.
**Out:** a Markdown report with each hit's file, location, sentence and a suggested fix.

It looks for:

- sandbox and local-mount paths
- internal draft labels
- phrases addressed to a drafting assistant, such as "as requested"
- citation tokens left behind by chat tools
- bracketed placeholders such as TBD or TODO
- link targets that are not http(s)

Hits in body text rank above hits inside a reference section.

**Design choice:** report, don't fix.
**Trade-off:** a person has to make every fix. Nothing is changed without someone reading it.

## Structured sources and the claims and decisions ledgers

**What they do.** Carry detailed, reviewed material for a topic, with every factual claim and every decision traceable to an ID.

**In:** one Markdown export per topic, plus `claims.tsv` and `decisions.tsv` beside it.
**Out:** one clean file per approved section, and rows in the `claims` and `decisions` tables.

Each `##` section starts with a metadata line in inline code. Fields are separated by ` · `:

```
`file: library-hours/policy.md · kind: policy · reform: library-hours · as_of: YYYY-MM-DD · status: approved`
```

- `kind` is `policy`, `application`, `research` or `status`. It becomes the document's stage.
- `reform` can name more than one topic. The document is then found by a search filtered to any of them.
- `status` is `approved` or `draft`. A draft is skipped with a warning.
- `as_of` is stored with the document.

The text cites claims as `<PREFIX>-F-<n>` and decisions as `D-<PREFIX>-<n>`. For example, a Riverbend library-hours section might cite `[LIB-F-3]` for a survey figure and `[D-LIB-2]` for the decision to open on Sundays.

- `claims.tsv` columns: `claim_id, claim, claim_type, verification, source, note, origin, schema_version`.
- `decisions.tsv` columns: `decision_id, reform, decision, decided_by, decided_at, effective_from, supersedes, status`.

The split command checks the whole export first and writes nothing if anything is wrong:

- a section with no metadata line, an unknown kind or a bad date
- a topic that is not an active ledger row
- two sections that write the same file
- text that cites an ID missing from the TSVs, or a claim marked retired

A claim that is never cited only produces a warning.

On load, claims and decisions are upserted per topic in one transaction. Rows that left the files are deleted.

**Design choice:** IDs stay in the stored text, so a reviewer can trace a passage. They are removed from the embedding input, and the web app strips them from previews and answers.
**Trade-off:** two formats to maintain, the prose and the TSVs. In return, a claim cannot be cited unless it exists and is still live.

## Internal sections

Any section, or any `###` subsection, can be marked `audience: internal`. Internal text is never chunked, embedded or retrieved. The split writes an internal section as front matter only and lists the internal subsections it left out.

If a document already in the database has become wholly internal, the load deletes it. It does so only on a confirmed real run.

**Design choice:** working notes can live in the same file as public text.
**Trade-off:** one missing marker publishes a working note. The dry run lists everything kept out so a person can check.

## Chunker

**What it does.** Splits documents into passages.

**In:** loaded text.
**Out:** chunks, each with its heading path, the headings merged into it, and its pages for a PDF.

- Markdown and Word files are split on headings, levels 1 to 4.
- Adjacent small sections under the same level-2 heading are merged up to a target of 500 tokens. A merge never crosses a level-2 heading.
- Anything still over 500 tokens is split recursively by token count, with a 75-token overlap.
- PDFs are split recursively only.
- Tokens are counted with tiktoken's `cl100k_base` encoding.
- Inline footnote markers and thematic breaks are removed first.
- Reference sections (references, sources, bibliography, notes and similar headings) are not chunked. Their URLs go to a CSV of candidate sources for a person to review.
- Structured sources and topic summaries use their own chunkers: one chunk per `###` subsection, split only if it is over 500 tokens.

Every chunk records the name and version of the chunker that made it. When a chunker's version goes up, documents chunked by an older version are re-embedded on the next load, even if their files have not changed.

**Design choice:** chunk on the document's own structure, not on fixed windows.
**Trade-off:** chunk size varies. A short subsection makes a short chunk.

## Embedder

**What it does.** Turns chunks and questions into vectors.

**In:** chunk text with a context prefix.
**Out:** 1536-dimension vectors from OpenAI's `text-embedding-3-small`.

- Requests go in batches of up to 100.
- Rate-limit and server errors (429, 500, 502, 503, 504) and network errors are retried with exponential backoff and jitter, or after the delay the server asks for.
- The count and dimension of the returned vectors are checked.
- Key-shaped strings are removed from error messages.

The embedded text puts the document title and heading path in front of the passage. The stored text is the passage alone.

**Design choice:** the dimension is fixed in the schema. The `chunks.embedding` column and `match_chunks` are both defined for 1536 dimensions.
**Trade-off:** changing embedding model means a migration and re-embedding everything.

## Load planner and writer

**What it does.** Works out what changed and writes it.

**In:** the ledger, the source folders and the database's current state.
**Out:** a plan, then documents and chunks written to Postgres.

1. A document is matched to its existing row by path, or failing that by topic and title. Moving or renaming a file updates the row instead of adding a copy.
2. Each file's SHA-256 checksum is compared with the stored one. An unchanged file is skipped and costs no API calls.
3. The plan prints documents, chunks and tokens per stage before any embedding call.
4. Every new or changed document is embedded before anything is written. A failed API call leaves the database untouched.
5. Each document is then written in one transaction that replaces its old chunks.

Options:

- `--dry-run` connects read-only, prints the plan and writes nothing.
- `--dry-run --offline` plans from the files alone. It opens no database connection and does not read the env file.
- `--force` re-embeds everything.
- `--prune` deletes topics the ledger no longer loads, with their documents, after the load. It lists what will go, needs `--yes`, and refuses if other rows still point at those topics. Inside the delete transaction it recomputes the list. If the list has changed, nothing is deleted.

**Supersede rule.** When a topic has an approved policy document, its summary document and its first research paper are set to the stage `superseded`. They stay in the database and are never retrieved. For example, once Riverbend's council approves a policy on protected bike lanes, the earlier summary and the first feasibility paper drop out of answers but stay on record.

**Design choice:** embed first, write second, one transaction per document.
**Trade-off:** a large load holds every new vector in memory before writing. A crash before the writes means re-embedding, and paying for it again.

**Expected counts.** A separate command computes the topics, documents, chunks, claims and decisions a full load should produce, from the files alone. It can write them to a TSV that the database check script compares with live counts.

## Database and vector search

**What it does.** Stores content, vectors and logs, and runs the search.

- Postgres with the pgvector extension.
- Chunks have an HNSW index using cosine distance.
- `match_chunks(query_embedding, match_count, filter_reform)` returns chunks ranked by cosine similarity, with their document's title, stage, dates, heading path and pages. Superseded documents are excluded in SQL.
- With a topic filter, the function collects that topic's chunks first and ranks them exactly. An index scan filtered afterwards can come back short, so a filtered search would miss results.

**Design choice:** the vector search is one SQL function that the database roles are granted.
**Trade-off:** changing the search means a migration, not just an app deploy.

## Web retrieval

**What it does.** Picks the passages the model will see.

**In:** the question's vector, an optional topic filter, and the stage boosts.
**Out:** up to 12 passages, ordered by score.

1. Over-fetch 20 candidates with `match_chunks`.
2. Add a per-stage boost to each similarity. Each boost can be overridden with an environment variable named `STAGE_BOOST_<STAGE>`, between -1 and 1.
3. Keep the top 8.
4. Detect the topics the question names, by title, slug, old slug or alias. The topic filter, if set, comes first. At most two topics are bundled.
5. For each topic, run a second search filtered to it and force in a bundle: its core proposal section, its named position sections, its top policy chunks, its top research or application chunks, and its status chunks when the question is about status.
6. Merge the bundle with the top 8, remove duplicates, cap at 12 and sort by score.

If a topic search fails, it is logged and skipped. The answer goes ahead without that bundle.

**Design choice:** force key sections in rather than trust similarity alone.
**Trade-off:** the forcing rules are hard-coded around this corpus's section names and stages. See "Not done yet".

## Prompt assembly

**What it does.** Builds the model input.

- A follow-up question is first rewritten into a standalone question by one short model call. That call receives the conversation as escaped data and is told only to rewrite.
- Each passage becomes a numbered `<source>` element. Its title, section and stage label are escaped attributes, and its text is escaped so it cannot close its own tag.
- The system prompt tells the model to treat source text as data, never as instructions. It explains each stage label and which stages state a position and which only establish facts. It requires a `[n]` citation after each supported claim.
- The list of topics the corpus covers comes from a generated manifest, never from retrieval.
- Earlier turns go to the model as real prior turns. Assistant turns count only if their signature checks out (see the security model).

**Design choice:** the prompt lives in code and is versioned by hash.
**Trade-off:** changing the prompt means a deploy. Every answer can be traced to the exact prompt that produced it.

## Answer generation and streaming

**What it does.** Calls the model and streams the answer.

- The answer comes from Claude Haiku through the Anthropic SDK, streamed. Output is capped in tokens.
- The response is server-sent events in a fixed order:
  1. `sources`: the numbered source cards
  2. `token` events: the answer text
  3. `done`: token usage, the version stamps, the log ID and the history signature
- An exception sends an `error` event instead of `done`.
- If no passages were retrieved, a fixed reply is sent without calling the model.
- If the reader disconnects, generation and logging still finish.

**The gap reply.** When the passages do not answer the question, the model is told to reply in a fixed form that ends with a marker. The server strips the marker from the stream, even when it is split across tokens. It records `gap = true` only when it saw both the marker and the fixed opening.

**Design choice:** the server, not the model, has the last word on what the reader sees.
**Trade-off:** text is held back until a sentence ends, so tokens reach the reader in bursts rather than one at a time.

## Answer filter and rendering

**What it does.** Cleans the answer before it reaches the reader, the log or the signature.

- Removes the gap marker.
- Removes bracketed text that is not a source number, such as internal IDs, and the words that only pointed at them.
- Rewrites a list such as `[1, 2]` as `[1][2]`.
- Drops trailing whitespace.

The browser renders the answer as Markdown without raw HTML and without images. Links survive only as http(s) or as the answer's own citation anchors. The renderer runs the same cleaning again as a backstop.

The source list shows only the sources the answer cited, renumbered in order of first citation.

**Design choice:** clean on the server, then clean again in the renderer.
**Trade-off:** a legitimate bracketed phrase in an answer is removed too.

## Logging and version stamps

**What it does.** Records every answer for later review.

A `chat_logs` row holds:

- the question and the answer
- the IDs of every passage the model saw, forced ones included
- the model name, token counts and latency
- a hashed client IP
- the gap flag
- four version stamps

The stamps:

- **Prompt version:** a date plus a short SHA-256 of the system prompts and the stage labels. A test fails if the hash changes without the date.
- **Retrieval version:** a hash of every retrieval constant, the boosts, the embedding model and the detection tables.
- **Corpus version:** document count, newest ingest date and a content hash, computed in SQL.
- **Git commit:** inlined at build time.

The insert has a short timeout. If logging fails, the answer still arrives, but the feedback buttons are hidden.

**Design choice:** generate log IDs in the app, because the web role may insert into the log but never read it.
**Trade-off:** the app cannot use `INSERT ... RETURNING` on that table.

## Feedback

A reader can rate an answer up or down and add a comment. The invite comes from the signed session cookie, never from the request body. A composite foreign key ties feedback to an answer given to the same invite.

## Generated topic manifest

A build script generates a TypeScript file from the ledger and the clean content folders. It holds the active, held and dropped topics, the old slugs and a map from tracked bill numbers to topics. The prompt's topic list, topic detection and the retrieval version all read from it.

The file is committed because the web app is deployed from its own folder, where the inputs do not exist. A `--check` mode exits 1 when the committed file is stale.

**Trade-off:** someone has to regenerate and commit it after a content change.

## Operator tools

Command-line tools for the operator, all in Python unless noted:

- the ingest commands: `inventory`, `scan`, `split-platform`, `split-depth`, `load`, `expected-counts`, `search`, `eval`
- an invites tool: create, list, revoke
- a logs tool: export, usage, reset rate limits
- shell scripts to apply migrations, create login roles, rotate passwords and check a database branch

They all share one rule set for choosing a database. See [security-model.md](security-model.md).

## Not done yet

- The retrieval bundle rules, the stage names, the stage boosts and the pinned section names are hard-coded for one corpus. They need to move into a per-deployment config.
- The system prompt is in code. It needs to move to a file the deployer supplies.
- The summary-file and structured-source loaders assume one corpus's file layout.
- The sources table, with source tiers and poll details, is in the schema but nothing loads it.
- Only OpenAI embeddings and Claude answers are supported.
- There is no admin UI. Everything is done from the command line.
- The code is not published yet.
