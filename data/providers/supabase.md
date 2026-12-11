# Supabase retirement and end of life dates

Every dated retirement, removal and end of life for Supabase that [Since.dev](https://since.dev) tracks, as of Dec 11, 2026. Each date has its own page on [since.dev](https://since.dev/calendar), linked from "What". The same data as JSON is in [`supabase.json`](supabase.json).

## Coming up

No dates ahead are listed right now.

## Passed

| Date | What | Platform | Replacement | Source |
| --- | --- | --- | --- | --- |
| Nov 12, 2026 | [Supabase: Branch merges require Production Branches read-write token (behavior change)](https://since.dev/calendar/supabase/branch-merges-require-production-branches-read-write-token) |  | `Use a scoped personal access token with Production Branches read-write for the merge step, created in Account > Access Tokens.` | [source](https://github.com/orgs/supabase/discussions/53685) |
| Nov 10, 2026 | [Supabase: Four CBC-mode TLS 1.2 cipher suites on HTTP APIs removed](https://since.dev/calendar/supabase/four-cbc-mode-tls-1.2-cipher-suites-on-http-apis) |  | `Use one of the listed GCM or CHACHA20-POLY1305 TLS 1.2 cipher suites, or TLS 1.3` | [source](https://github.com/orgs/supabase/discussions/51553) |
| Oct 30, 2026 | [Supabase: Explicit grants required for new public tables on existing projects (configuration change)](https://since.dev/calendar/supabase/explicit-grants-required-for-new-public-tables-on-existing-projects) |  | `Add explicit GRANT statements alongside ENABLE ROW LEVEL SECURITY and policy statements, or run the provided ALTER DEFAULT PRIVILEGES revoke statements to opt in early.` | [source](https://github.com/orgs/supabase/discussions/45329) |
| Sep 23, 2026 | [Supabase API: GET /analytics/endpoints/logs.all removed](https://since.dev/calendar/supabase/api.supabase.com/get-analytics-endpoints-logs.all) |  | `The new ClickHouse-backed logs endpoint at analytics/endpoints/logs, which accepts ClickHouse SQL only and reads all sources through a single logs table filtered by source_name.` | [source](https://github.com/orgs/supabase/discussions/48235) |
| Aug 5, 2026 | [Supabase: Explicit extension version clause ignored for non-superusers (behavior change)](https://since.dev/calendar/supabase/explicit-extension-version-clause-ignored-for-non-superusers) |  | `Remove VERSION '...' and UPDATE TO '...' clauses from migrations, scripts, and tooling.` | [source](https://github.com/orgs/supabase/discussions/48250) |
| Jul 9, 2026 | [Supabase: log_connections default for new and Free/Pro projects (new default)](https://since.dev/calendar/supabase/log-connections-default-for-new-and-free-pro-projects) |  | `Re-enable log_connections via the dashboard under Database > Settings, or programmatically via the Update postgres config Management API route.` | [source](https://github.com/orgs/supabase/discussions/47197) |
| May 30, 2026 | [Supabase: New public tables not exposed to Data API (new default)](https://since.dev/calendar/supabase/new-public-tables-not-exposed-to-data-api) |  | `Add explicit Postgres GRANT statements for new tables in the public schema before the Data API can see them.` | [source](https://github.com/orgs/supabase/discussions/45329) |
| May 18, 2026 | [Supabase: pg_graphql no longer enabled by default (new default)](https://since.dev/calendar/supabase/pg-graphql-no-longer-enabled-by-default) |  |  | [source](https://github.com/orgs/supabase/discussions/45329) |
