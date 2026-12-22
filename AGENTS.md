## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` lists outcomes by original workflow (Execution: Central or Local). Append `&view=json` to a badge URL for the exact `execution_repository`, `run_id`, `attempt`, `run_url` and, when available, `logs_url`. Append `&view=run` for the stored outcome/log directory or native execution. After cloning a template, verify the badge URL uses the new repository ID and confirm it in JSON when an outcome exists.
- **Logs:** central outcomes and logs live on the original repository's `workflow-outcomes` branch under `runs/<run-id>/<attempt>/` (primary) or `runs/1504479950/<run-id>/<attempt>/` (secondary). Use the JSON or terminal Check Run rather than guessing the path. Concatenate numbered ZIP parts if needed. Local CI logs remain in native Actions. A green hand-off tracker is not a green execution; a pending archive is not missing or failed.
- **Live reporting:** subscribe to the PR (`subscribe_pr_activity`) where available and use [the Worker progress stream](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions) for run/job lifecycle and archive updates. Reconnect with the last sequence; identify runs by execution repository, run ID and attempt. Never put bearer credentials in URLs. Do not poll, sleep, add a reporting workflow, or dispatch a duplicate run just to get results.
- **Execution:** ordinary CI stays in the target repository; the Worker directly dispatches eligible registered central workflows without a runner-bound gateway. The secondary account is CodeQL-only overflow, not another controller; do not copy central secrets or choose an executor in target workflow requests.
- **How automation works here:** workflows are centralized in `HereLiesAz/workflows` (public; you need no access to it and should not ask for it, everything you need is in this section). The files in `.github/workflows/` are trackers that only hand off. The real source lives in the controller's `registry/<repository-id>/`. A Worker (`workflows.hereliesaz.workers.dev`) receives this repo's webhooks, matches them to the registered triggers and dispatches the shared implementation. Results return as commit statuses and Check Runs on the commit. This repo's own CI (one workflow, the only one allowed to stay local; it reports with the `ci-report` action) runs in this repo, and its progress is on the controller's `ci-status` branch under `repositories/<repository-id>.json`.
- **Rules:** you MUST use the generalized workflows. Do not add a new workflow file here to get new automation: sync rejects an unregistered workflow file, and editing a tracker changes nothing that runs. Do not hard-code a repository name, copy a central secret, or choose an executor. At most one local CI per repository.
- **Setting up or changing a workflow:** submit the capability to `HereLiesAz/workflows` (use its "Generalized workflow submission" issue form, or a PR built from `templates/generalized-workflow.yml`). The workflow must declare `# workflow-policy: generalized-v1` and a generic `# workflow-purpose:`, take a required `target_repository` input, parameterize every repository-specific path, branch, package ID and artifact, declare each secret as `# required-secret: NAME | purpose` (reuse names from `policy/workflow-policy.json#secret_catalog`) and start with a `policy_secret_preflight` job. Scripts and composite actions that belong to this project stay here; the central run checks this repo out at the triggering SHA. After it merges, run "Sync repository workflows" (`sync-repository.yml`) for this repo. Full rules: https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_POLICY.md and https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md.
- **Where a failure is:** a central run executes in the controller's Actions (or the overflow `Azcamehere/workflows-overflow`), never here. Read its archived log on `workflow-outcomes` (above) before opening the controller. A failed sync is a `sync-repository` run in the controller.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# Agent Guidelines

This document provides guidelines for AI agents working on the BarBacker codebase.

## Coding Standards

*   **TypeScript**: Strict mode is enabled. No `any` types unless absolutely necessary.
*   **Components**: Functional components with hooks.
*   **Styling**: Tailwind CSS for layout and utilities. Material Web for core UI components.
*   **State**: Use local state for UI, Firestore for shared data.
*   **Imports**: Do not minify imports. Keep them readable. If an import statement has multiple named imports (more than 3-4), break them into multiple lines. Preserve existing import structures.

## Debugging

*   **Automatic Diagnostics**: The application `ErrorBoundary` (`src/components/ErrorBoundary.tsx`) includes an automatic diagnostic tool (`src/utils/debug.ts`).
*   **Usage**: If users report runtime errors, ask them to copy the debug info using the button on the error screen.
*   **Extension**: When adding new critical infrastructure (e.g., new env vars, storage requirements), update `src/utils/debug.ts` to include them in the report.

## Project Structure

*   **`src/components/`**: Place new reusable components here. See [docs/COMPONENTS.md](docs/COMPONENTS.md) for the current inventory.
*   **`src/hooks/`**: Shared/async logic (Firestore listeners + the actions that write to them) belongs in a hook here, not inline in `App.tsx` — this is the established pattern for every feature area (chat, calendar, POS, drag-and-drop, push notifications, usage batching, ...). One hook per concern; see [docs/COMPONENTS.md](docs/COMPONENTS.md) for the current list.
*   **`src/types.ts`**: All shared interfaces must be defined here. This file is close to a literal schema doc — see [docs/DATA_MODEL.md](docs/DATA_MODEL.md), which is generated from it plus `firestore.rules`.
*   **`src/constants.ts`**: hardcoded values like job titles, default buttons, notification defaults, and the POS provider list.
*   **`functions/src/`**: the Cloud Functions backend — a separate TypeScript project/build from the client (own `package.json`, own `tsconfig`). Organized by trigger type at the top level, with `pos/` and `calendar/` subdirectories for those integrations and `shared/` for cross-cutting helpers (KMS encryption, authz). See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full function inventory.
*   **`scripts/`**: plain Node.js scripts for build-time codegen and scheduled maintenance jobs — distinct from `functions/`. See [docs/SCRIPTS.md](docs/SCRIPTS.md).

## Testing

*   **Client**: Vitest + React Testing Library (`npm test`). All new features must have accompanying tests.
*   **Cloud Functions**: Vitest, run from `functions/` (`cd functions && npm test`). Prefer testing pure exported helpers over the trigger wiring itself — mocking the Admin SDK/Firebase Functions SDK for a full trigger is usually not worth it; the pattern used throughout `functions/src/__tests__/` is to extract the interesting logic into a small exported function and test that directly.
*   **Firestore/Storage security rules**: `npm run test:rules` (spins up the Firebase emulator, requires `firebase-tools`; also runs in CI via the centrally-managed `rules-tests.yml` — see "CI Overview" in [DEPLOYMENT.md](docs/DEPLOYMENT.md), it's not a file in this repo). Every rules change should come with both a positive test (the intended write still succeeds) and a negative one (the specific thing being closed off is actually rejected) — see `src/test/rules/` for the existing convention, especially `privilegeEscalation.test.ts` for the style of "one test per closed exploit."

## Firebase

*   Use the exported `db`, `auth`, and `storage` instances from `src/firebase.ts`.
*   Any new Firestore/Storage field, collection, or write path needs a corresponding `firestore.rules`/`storage.rules` change — the rules are the actual security boundary, not client-side checks. Never assume a field is safe just because the UI doesn't expose a way to set it maliciously.
*   Role (`Staff`/`Manager`/`Owner`, the privilege tier) and job title (`Bartender`/`Barback`/etc., cosmetic/notification routing) are separate fields — don't conflate them. See [docs/DATA_MODEL.md](docs/DATA_MODEL.md).
*   When adding a listener (`onSnapshot`) that depends on `user`/`barId`, reset every piece of state that effect owns *before* an early-return guard, not just skip the subscribe — otherwise a sign-out or bar switch leaves stale data rendered on a shared device. This is the single most common class of bug found in this codebase's audit history.

## Material Web

*   This project uses Material Web (Web Components).
*   Custom elements (e.g., `md-filled-button`) are declared in `src/vite-env.d.ts`.
*   When adding new Material Web components, ensure they are imported in `App.tsx` or the relevant file to register the custom element.
