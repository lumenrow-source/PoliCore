# PoliCore

PoliCore is a retrieval-augmented question-and-answer engine for policy research. It answers only from a corpus you load, cites its sources by number, and says so when the corpus does not cover a question.

## In plain words

If you ask a general chatbot a question, it answers from everything it has ever read. It
sounds confident whether or not it's right, and you can't see where the answer came from.

PoliCore works the other way round. You give it a set of documents you trust, and it
answers questions from those documents only.

- **It shows its sources.** Each answer carries numbered references to the passages it
  used, so a reader can check them.
- **It says when it doesn't know.** If the documents don't cover a question, it says so
  and doesn't guess.
- **It keeps facts and positions apart.** What the research found and what the
  organization has decided are stored separately, so the assistant doesn't present one
  as the other.
- **It keeps a record.** Every answer is logged with the version of the documents and
  the instructions that produced it, so a wrong answer can be traced to its cause.
- **It gets tested before it goes live.** Built-in tools score whether it finds the
  right passages, and replay a list of test questions so a person can check the answers.

**An example.** A town council loads its reports on a plan to open the library on
Sundays. A resident asks, "Would the Sunday hours cost more?" PoliCore answers from the
council's own budget report and points to the passage. Asked about something the reports
don't mention, it says the documents don't cover it.

**Who it's for.** Any group that needs to answer public questions from its own material
and be able to show its work: a council, a research team, an advocacy group, a help desk.

It reduces wrong answers; it doesn't eliminate them. The language model can still
misread a passage, which is why the sources are shown and the tests exist.

## Status

**The documentation is published first. The code release is in progress.** Nothing in this repository runs yet.

PoliCore is being extracted from the code behind a private policy-research deployment. These documents describe the design of that code. Planned for the code release:

- the engine: an ingest pipeline in Python and a web app in Next.js
- the source loaders, including the claims and decisions ledger format
- the retrieval eval and answer-eval tools
- the test suites
- a fictional sample corpus with a quickstart

Until the code release lands, read these pages as a design description, not as setup instructions.

## Architecture

```mermaid
flowchart LR
  subgraph Ingest["Ingest (Python, run by an operator)"]
    L[Ledger CSV] --> P[Plan]
    S[Source files<br/>md, docx, pdf] --> C[Scan for drafting leftovers]
    S --> K[Chunk]
    K --> E[Embed]
    P --> E
    E --> W[Write in one transaction<br/>per document]
  end
  subgraph DB["Postgres + pgvector"]
    T[(documents, chunks,<br/>claims, decisions)]
    F[match_chunks]
    G[(chat_logs, feedback)]
  end
  subgraph Web["Web app (Next.js)"]
    Q[Question] --> R[Condense follow-up]
    R --> V[Embed question]
    V --> F
    F --> B[Boost by stage,<br/>add topic bundle]
    B --> A[Answer with numbered citations]
    A --> X[Strip markers and<br/>non-citation brackets]
    X --> O[Stream to the reader]
    X --> G
  end
  W --> T
  T --> F
```

The path a source takes, in order:

1. **Ledger.** A CSV file lists every topic and says which files load for it. A file that matches no ledger row stops the load.
2. **Loading.** Markdown is read as-is. Word files are converted to Markdown so headings survive. PDFs are read page by page and keep their page numbers.
3. **Cleaning.** A scan command reports drafting leftovers, such as placeholder text and local file links, and edits nothing. A person fixes the files.
4. **Chunking.** Documents are split on headings, small sections are merged, and anything too long is split by token count. Reference sections are left out of the chunks.
5. **Embeddings.** Each chunk is embedded with its document title and heading path in front of it, so a passage carries its context. The stored text is the passage alone.
6. **Vector search.** Chunks and their vectors live in Postgres with pgvector. One SQL function, `match_chunks`, does the search. It can filter to one topic.
7. **Retrieval rules.** The web app over-fetches candidates, adds a small score boost by document stage, keeps the best few, and forces in a bundle of key chunks for any topic the question names. Superseded documents are never returned.
8. **Answer generation.** A language model answers from the retrieved passages only and cites each claim by source number. When the passages do not cover the question, it says so in a fixed form that the server can detect.
9. **Logging.** Each answer is logged with the passages the model saw and four version stamps: prompt, retrieval, corpus and git commit.
10. **Evals.** A retrieval eval scores ranking against a question file. An answer-eval tool runs a question sheet against a deployed instance and records what it said.

[docs/architecture.md](docs/architecture.md) covers each component in detail.

## What makes it different from a basic RAG demo

- **Claims and decisions ledgers.** Structured sources cite claim and decision IDs kept in two TSV files. The loader refuses text that cites an unknown ID or a retired claim, and the IDs are kept out of the embedding input.
- **Source tiers.** The schema has a sources table that grades each source in one of three tiers and keeps poll details, such as sample size and question wording, in their own columns. No loader writes to it yet.
- **Document stages and supersede rules.** Each document has a stage, such as policy, application, research or status. The stage changes ranking and tells the model which sources state a position and which only establish facts. When a topic gains an approved policy document, its older summary and its first research paper are marked superseded. They stay in the database and are never retrieved.
- **Version stamps on every answer.** Every answer carries the prompt version, retrieval version, corpus version and git commit, both in the stream and in the log.
- **Least-privilege database roles.** The web app's role can read content and insert logs. It cannot read the logs back, and it reaches invites and rate limits only through functions. The ingest role cannot see visitor data at all.
- **Eval tools.** A retrieval eval reports hit@1, hit@3, hit@5 and MRR. An answer-eval tool replays regression sheets against a deployed instance, including multi-turn conversations.

## Documentation

- [Architecture](docs/architecture.md): each component, its inputs and outputs, and the trade-offs
- [Evaluation](docs/evaluation.md): retrieval scoring, answer evals, regression sheets, version stamps
- [Security model](docs/security-model.md): roles, rate limits, invites, sessions, injection, secrets
- [How it was built](docs/how-it-was-built.md): the agent workflow and its gates

## How it was built

AI coding agents wrote the code. The owner set the design, reviewed the work and wrote the gating rules the agents worked under. The project's rule is that a human runs every step that touches a live service: migrations, loads, evals, password rotation and deploys. [docs/how-it-was-built.md](docs/how-it-was-built.md) describes the workflow.

## Examples in these docs

Every example uses an invented town, Riverbend, and three invented topics: extended library hours, a curbside composting pilot and protected bike lanes.

## License

MIT. See [LICENSE](LICENSE).

## Contact

[CONTACT: to be added before the code release]

## Not done yet

- The code is not published. Nothing here can be installed or run.
- The sample corpus and the quickstart do not exist yet.
- Test counts and eval results are not published. They will be added with the code.
- The sources table, with its tiers, is in the schema but nothing loads it.
