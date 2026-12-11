# CircleCI retirement and end of life dates

Every dated retirement, removal and end of life for CircleCI that [Since.dev](https://since.dev) tracks, as of Dec 11, 2026. Each date has its own page on [since.dev](https://since.dev/calendar), linked from "What". The same data as JSON is in [`circleci.json`](circleci.json).

## Coming up

| Date | What | Platform | Replacement | Source |
| --- | --- | --- | --- | --- |
| Dec 14, 2026 | [CircleCI: Config validation warnings blocking pipelines (behavior change)](https://since.dev/calendar/circleci/config-validation-warnings-blocking-pipelines) |  | `Fix the underlying .circleci/config.yml or orb issues flagged by config validation warnings, and check recent pipelines for warnings. Agents and the local CLI command 'circleci config validate --next' can help apply the fixes.` | [source](https://circleci.com/changelog/config-validation-warnings-will-block-pipelines-on-december-14-2026/) |
| Feb 1, 2027 | [CircleCI: v1 and v1.1 trigger and rerun API endpoints deprecated](https://since.dev/calendar/circleci/v1-and-v1.1-trigger-and-rerun-api-endpoints) |  | `To trigger a pipeline, use POST /api/v3/runs (API v3) or POST /api/v2/project/:provider/:organization/:project/pipeline/run (API v2 - Cloud) or POST /api/v2/project/:provider/:organization/:project/pipeline (API v2 - Server & Cloud). …` | [source](https://circleci.com/changelog/deprecation-of-v1-and-v1-1-trigger-and-rerun-apis-february-1-2027/) |

## Passed

| Date | What | Platform | Replacement | Source |
| --- | --- | --- | --- | --- |
| Dec 7, 2026 | [CircleCI: shallow and skip-branches query parameters removed](https://since.dev/calendar/circleci/shallow-and-skip-branches-query-parameters) |  | `Use the new responses from ?shallow=true on the projects endpoints or ?skip-branches=true on the settings endpoints.` | [source](https://circleci.com/changelog/deprecation-of-branches-data-in-the-v1-and-v1-1-project-and-settings-apis/) |
| Dec 7, 2026 | [CircleCI: branches field from v1.1 project settings endpoint removed](https://since.dev/calendar/circleci/branches-field-from-v1.1-project-settings-endpoint) |  | `Use API v3 to get project and project settings information.` | [source](https://circleci.com/changelog/deprecation-of-branches-data-in-the-v1-and-v1-1-project-and-settings-apis/) |
| Dec 7, 2026 | [CircleCI: branches field from v1 project settings endpoint removed](https://since.dev/calendar/circleci/branches-field-from-v1-project-settings-endpoint) |  | `Use API v3 to get project and project settings information.` | [source](https://circleci.com/changelog/deprecation-of-branches-data-in-the-v1-and-v1-1-project-and-settings-apis/) |
| Dec 7, 2026 | [CircleCI: branches field from v1.1 projects endpoint removed](https://since.dev/calendar/circleci/branches-field-from-v1.1-projects-endpoint) |  | `Use API v3 to get project and project settings information. Use GET /api/v3/projects?filter[org_id]=<org-id> to list the projects in an organization.` | [source](https://circleci.com/changelog/deprecation-of-branches-data-in-the-v1-and-v1-1-project-and-settings-apis/) |
| Dec 7, 2026 | [CircleCI: branches field from v1 projects endpoint removed](https://since.dev/calendar/circleci/branches-field-from-v1-projects-endpoint) |  | `Use API v3 to get project and project settings information. Use GET /api/v3/projects?filter[org_id]=<org-id> to list the projects in an organization.` | [source](https://circleci.com/changelog/deprecation-of-branches-data-in-the-v1-and-v1-1-project-and-settings-apis/) |
| Dec 7, 2026 | [CircleCI: Xcode 16.2.0 and 26.2.0 images removed](https://since.dev/calendar/circleci/xcode-16.2.0-and-26.2.0-images) |  | `Update the xcode: version in your config to a currently supported image, such as a current Xcode 26 release or later.` | [source](https://circleci.com/changelog/re-announcing-the-deprecation-of-xcode-16-2-0-and-26-2-0/) |
| Nov 12, 2026 | [CircleCI: SSH access via bitbucket.org for Bitbucket Cloud removed](https://since.dev/calendar/circleci/ssh-access-via-bitbucket.org-for-bitbucket-cloud) |  | `ssh.bitbucket.org` | [source](https://circleci.com/changelog/self-hosted-runner-bitbucket-cloud-is-retiring-ssh-access-via-bitbucket-org/) |
| Oct 30, 2026 | [CircleCI: Xcode 14.3.1, 26.3.0, 26.2.0, and 26.1.1 images deprecated](https://since.dev/calendar/circleci/xcode-14.3.1-26.3.0-26.2.0-and-26.1.1-images) |  |  | [source](https://circleci.com/changelog/deprecation-of-xcode-14-3-1-26-3-0-26-2-0-and-26-1-1/) |
