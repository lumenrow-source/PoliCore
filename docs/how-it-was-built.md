# How it was built

AI coding agents wrote PoliCore's code. The owner set the design, reviewed the work and wrote the gating rules the agents worked under. The project's rule is that a human runs every step that touches a live service.

This page describes that workflow so another team can adopt it. Some of it is enforced in code and some of it is process. Each section says which.

## Roles

Design, build and review were kept separate.

- **Design.** The owner decided what to build and wrote the instructions for each session. An instruction set says what to change, which files are in scope, what the agent must not touch and when it must stop.
- **Build.** A coding agent made the change inside those limits, then ran the tests.
- **Review.** A separate review pass read the change before it was accepted.

This is process, not code. Nothing in the repository checks who wrote a change.

## Builds run against throwaway services

Agents never built against the real database.

- The database tests need a disposable Postgres server with pgvector. Each test module creates its own scratch database, applies every migration to it and drops it at the end.
- CI starts two throwaway pgvector containers for these tests. Two are needed because some tests stand in for two separate database branches, each with its own roles.
- Without a test database the database tests are reported as skipped, with a reason. They are not counted as passed.

## External services are mocked

- The web tests replace the database, the embedding API and the language model with in-process test doubles.
- The answer-eval tool is tested against a fake server, not a deployed app.
- The CI workflow needs no secrets and no accounts. It never reaches the hosted database, the model providers or the hosting platform.
- Tests that need the private corpus skip when it is absent, so CI runs without it.

## Agents do not get secrets

- A test fixture runs before every test. It points the env-file setting at a file that does not exist and unsets the database URL variables. A test cannot fall through to the real env file and reach a live database.
- The loader's offline dry run plans a load from the files alone. It opens no database connection and does not read the env file.
- The operator tools print the target, host and database name. They never print a connection string or a password.
- The CI workflow is set up to run a secret scanner over the full git history on every push and pull request.

The rest is process: secrets lived in a local env file that agents were told never to open. The code enforces part of this. The process covers the rest.

## Humans run deploys and live steps

Commands that write to a database need an explicit target, either the sandbox or production. Read-only commands default to the sandbox. Writing to production needs the production hostname typed at the prompt, even when a "yes to everything" flag is passed.

The project's rule is that a human runs every step that touches a live service. Those steps are:

- applying migrations
- loading the corpus, which calls the embedding API
- the retrieval eval and the answer eval
- rotating database passwords
- creating and revoking invites
- deploying the web app

The test suite and CI run none of these.

## Stop reports

Each agent session ended with a written report and then stopped. A report listed what changed, the check results, anything skipped or unsure, and any open question for the owner. The owner read it before accepting the work.

This is process, not code.

## Adopting it

The parts that carry over to another team:

1. Write each session's instructions as a bounded task with explicit stop conditions.
2. Give the builder no credentials. Make the test suite refuse to find them.
3. Run database tests against containers created and destroyed by the tests.
4. Put test doubles behind the same interfaces the app uses for its database and model calls.
5. Make every write command name its target, and make production need a typed confirmation.
6. Keep review separate from building.
7. End every session with a report a human reads before the next one starts.

## Not done yet

- None of the process rules (roles, stop reports, no secrets for agents) are enforced by tooling in this repository. They depend on the people running the sessions.
- The CI workflow uses version tags for its third-party actions, not pinned commit SHAs. Pin them before relying on CI for anything sensitive.
- No session instructions or stop reports are published here.
