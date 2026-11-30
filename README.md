# heimdall-migrations

A deterministic CI guard for SQL migrations, written in Rust and shipped as a GitHub Action.

It parses every statement in the migrations a pull request adds and blocks the ones that change existing tables, according to rules in a config file. No human review and no AI are involved: the same input always gives the same verdict.

## Scope: plain `.sql` files first

The first version deliberately supports one thing: **plain SQL migration files committed to the repo**, for **PostgreSQL**.

- Your migrations are `.sql` files matched by a glob, such as `db/migrations/**/*.sql`.
- Heimdall reads them as text. It doesn't connect to a database or run your app or migration tool.
- No language runtime is needed in CI. Heimdall is a single static binary.

Frameworks that generate or run migrations from code (Laravel, Prisma, Drizzle, Rails, Django, …) are **out of scope for now**. See [Later](#later-frameworks-via-query-logs) for the plan.

## How it works

1. Load the policy from the **base branch**. A PR can't loosen the guard that judges it.
2. Work out which tables already exist by replaying the base branch's migrations in order.
3. Find the migration files the PR adds. Editing or deleting an already-merged migration is blocked.
4. Parse each statement with the real Postgres grammar and split it into operations (`add_column`, `drop_table`, …).
5. Give each operation a verdict, `allow`, `warn` or `block`, from the most specific matching rule.
6. Report the results as PR annotations and a job summary. The job fails if anything is blocked.

Anything Heimdall can't parse or classify, such as `DO $$ … $$` blocks or dynamic SQL, is **blocked by default**. Unknown input never passes silently.

## Configuration

```yaml
# .github/heimdall.yml
version: 1
dialect: postgres
migrations: "db/migrations/**/*.sql"
default_schema: public

existing_tables:
  source: migrations        # replay base-branch migrations; or `snapshot` + `path: db/schema.sql`

rules:                      # most specific match wins; file order doesn't matter
  - match: "*"              # required catch-all
    ddl: block
    dml: warn
    new_tables: allow       # tables created in this PR are free to change
    add_column: allow
    drop_column: block
    create_index: warn
  - match: "public.users"   # exact table
    add_column: block
  - match: "sandbox.*"      # prefix
    ddl: allow
```

Patterns are either an exact `schema.table` or a prefix ending in `*`. Every pattern that matches a table is a prefix of its name, so matches always nest and two rules never conflict. Within each rule, a key for the exact operation beats its `ddl`/`dml` category, and the most specific rule that sets either one decides. The full rules are in [docs/design.md §6](docs/design.md#6-policy-one-rules-list-nginx-style-matching).

## Usage (planned)

```yaml
# .github/workflows/migrations.yml
on: pull_request
jobs:
  guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: lunaLabsCo/heimdall-migrations@v1
```

The same binary runs locally:

```bash
heimdall check --base origin/main --head HEAD
```

## Later: frameworks via query logs

Instead of parsing each framework's migration code, a later version will run your own migrate command against a throwaway database of your choice and collect the statements it receives from the database's query log (`log_statement = 'all'` on Postgres, the general log on MySQL):

1. Run the base branch's migrations and mark a baseline.
2. Run the PR's migrations.
3. Judge the statements logged after the baseline with the same rules as above.

That covers any framework without framework-specific parsing. It does run PR code inside the guard job, so it suits catching mistakes rather than stopping deliberate bypasses. Plain-SQL mode stays the strict option.

## License

[MIT](LICENSE)
