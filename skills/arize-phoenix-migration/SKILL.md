---
name: arize-phoenix-migration
description: Migrate existing Phoenix (PX) traces, datasets, experiments, and stored evaluation results into Arize AX and verify the imported records. Use when users ask to move or copy historical Phoenix data to AX; not for adding live instrumentation or exporting AX data alone.
metadata:
  author: arize
  version: "1.0"
---

# Phoenix to AX migration

Migrate a Phoenix project to AX using the bundled helper. Handle setup and commands yourself; the user supplies only source and destination details.

Requires Python 3.10 or later, shell access, and network access to Phoenix and AX. Any coding agent works; the ax CLI and the AX Phoenix connector are optional.

At the start, before setup or tool calls, give the user this roadmap:

1. Inspect Phoenix and count the supported data.
2. Show the proposed AX organization, space, and fresh destination names.
3. Let the user choose all or part of the data and accept or rename the AX project.
4. Migrate and verify the selected records.
5. Return direct links to the new AX project, datasets, and experiments.

Close the roadmap with this timing expectation, and repeat it under `Timing` in the decision message: a typical small or medium migration takes about 5–20 minutes; upload can take several minutes, and AX indexing and verification can take 15 minutes or longer, more for large exports. Present it as an estimate with no fixed completion time.

Narrate only stage changes; keep routine interpreter, dependency, and endpoint investigation out of user-facing updates.

## Gather connection details and credentials

Reuse details from the request and configured environment: an explicitly provided configuration path and the current workspace's `.env`. Leave unrelated home-directory files alone. Ask the user only for values and choices that configuration, read-only APIs, or earlier messages cannot supply; handle commands, environment-variable names, AX space ID lookup, file creation, and implementation details yourself. When source or destination values are missing, collecting them is the first setup step and is ordinary missing input: request the Phoenix host URL and project name directly.

Collect secret keys only through local files. Accept the path to an existing local `.env`, or create a small owner-only credential-entry helper that prompts without echo and writes the local `.env`, and give the user one exact command to run in a separate terminal window. Chat and agent-controlled interactive tool sessions can record input in the transcript even behind `getpass` or a hidden prompt, so route every key through that separate terminal or file. If the user pastes a key anyway, treat it as exposed: keep using it rather than asking again, and advise rotating it after the migration. Refer to credentials by name only in commentary, confirmations, summaries, and reports, and load them through `--env-file` so literal keys stay out of displayed command arguments, CLI arguments, heredocs, patches, and generated scripts. Keep the environment file owner-only, excluded from version control, unprinted and unsourced, and in the migration working directory rather than the user's home directory. See [configuration and migration details](references/migration.md) for variable names and examples.

When connection values are missing, use this structure, keeping only the missing fields and the key-help link for each missing key:

```markdown
**ACTION REQUIRED**

Please provide these connection details:

- Phoenix URL:
- Phoenix project name:
- Phoenix API key: enter it with the secure command below; it is optional only for a self-hosted Phoenix deployment that has authentication disabled
- AX API key: enter it with the secure command below

Phoenix key help: https://arize.com/docs/phoenix/settings/api-keys
AX key help: https://arize.com/docs/ax/security-and-settings/api-keys

In a separate terminal window, run:

`<agent-created credential helper command>`

The command accepts the keys without displaying them and saves them in a local owner-only file. You can instead reply with the path to an existing local `.env`.
```

Show environment-variable names only when troubleshooting requires them.

## Inventory the source and destination

Create owner-only, Git-ignored trace and data manifests in a local working directory. Run the trace CLI `export` command and the data CLI `export` command independently, without destination uploads, so a failure in one inventory keeps the other result. Invoke the bundled CLIs for export rather than calling their Python functions from an ad hoc script. Build the inventory summary only from the safe counts in CLI output, and keep manifest contents out of the transcript: read them only through the bundled CLIs, never with `cat`, printing, or tools that emit raw rows. Source reads can take time on large projects. Preserve the manifests so the selected migration reuses the same fixed snapshots.

Inspect the AX destination with read-only requests before asking the user to choose:

- When `ARIZE_SPACE_ID` is configured, resolve that exact space to its human-readable name and use it, without enumerating organizations or unrelated spaces.
- When the user supplies only a space name, resolve it through an already configured ax CLI (`ax spaces list -o json` or `ax spaces get "<space-name>" -o json`; run `ax spaces --help` if syntax differs; reuse the CLI's configured authentication) or through AX APIs. Ask the user to choose when multiple spaces match.
- When no space is configured, list the spaces available to the configured key and offer the names as numbered choices. Propose the space directly when only one is available.

Run trace preflight with the proposed fresh project name to prove the Phoenix project, AX key, AX space, endpoint configuration, and project-name availability. Check proposed dataset names in the same AX space with read-only SDK list calls and choose a different source-derived prefix if any collide. Limit pre-`go` work to local dependency setup and read-only discovery; create destination objects only after the user selects. Resolve the organization that owns the selected space for final UI links; the space determines where data is written, so access to multiple organizations needs no extra question. Keep questions to migration scope and destination; the separate AX button, feature flags, and browser tokens are out of scope.

## Get the migration selection

Present one compact, scannable decision after inventory, using these labels with bullets beneath them:

- `Found in Phoenix`: counts for each supported resource group. An inventory error means unknown, not zero; keep successful results and explain the failed group without exposing server response bodies.
- `Will write to AX`: the destination organization and space names (IDs only when useful for disambiguation), stating that traces, datasets, experiments, and evaluations all go to that space. Include a suggested fresh trace project name and dataset/experiment prefix derived from the source name when the request or environment does not provide them, and state that the user may rename the AX project.
- `Not included`: the exclusions listed under [Preserve and report](#preserve-and-report).
- `Timing`: the timing expectation from the roadmap.

Put all questions after the summary. Place every question on its own line in bold Markdown with no raw HTML, followed immediately by short numbered choices, a short fill-in template, or exact copyable replies, and end the message there. Ask at most three questions in one message, preferring one combined question:

```markdown
**What would you like me to migrate?**

1. All supported data listed above, using the suggested destinations — reply `go`
2. Traces only — reply `traces only, go`
3. Dataset/experiment data only — reply `datasets only, go`
4. A selection — name the trace IDs or datasets, then `go`
5. A different AX project name — reply `project: <name>, go`
```

The original migration request authorizes the work; this question collects the missing scope and destination. Interpret replies this way:

- `go`, `migrate all`, or an equivalent unqualified reply selects all supported discovered data with the stated destinations.
- A qualified reply such as `datasets only, go` selects that group.
- `project: <name>, go` selects another collision-checked project name and derives the dataset prefix from it unless the user supplies a separate prefix.
- When the original request already names resources, present them as the selected scope and ask the user to say `go` or correct it.

After the selection, proceed through import and verification without another confirmation. A read-only planning or dry-run request stops after discovery.

When the user selects individual traces or datasets, rerun the applicable export with repeated `--trace-id` or `--dataset` arguments into a new manifest and leave the all-source manifest as exported.

## Run the migration

Locate this installed skill's root and run its bundled commands by absolute path, so they work from any workspace. Confirm the chosen interpreter is Python 3.10 or later before creating an isolated environment or installing the [helper dependencies](scripts/requirements.txt); use an available compatible interpreter if the default is older.

1. Reuse the successful `scripts/migrate.py preflight` result from destination discovery. If the user changed the space or project name, rerun preflight and present the corrected destination briefly. Missing configuration returns `needs_input`; ask for those fields using the question format above.
2. For traces, reuse the applicable manifest and run `scripts/migrate.py import`, then `verify`. The export captured every page under a fixed snapshot boundary; for selected complete traces, use the filtered manifest.
3. For datasets and experiment evaluations, reuse the applicable manifest and run `scripts/migrate_data.py import`, then `verify`; for selected datasets, use the filtered manifest. Use `--prefix <value>` during import to avoid destination name collisions. Verification probes the SDK cache before using the Flight path and falls back to paginated REST reads when the cache is not writable.
4. Report a nonempty migration complete only when both applicable verification commands return `verified`. Keep original manifests for evidence and recovery. Report unsupported or differing records explicitly.

Pass `--env-file <path>` on each command when a local file is configured, and `--project <name>` to set the destination without modifying the environment. See the [migration reference](references/migration.md) for exit codes, resume, and troubleshooting.

While running, update the user at stage changes and during long waits, distinguishing dependency installation, export, upload, AX indexing wait, and readback verification. The verify command emits redacted progress JSON on stderr and final results on stdout. Report available elapsed time and found/expected counts; partial counts describe completed readback windows, not total indexed spans. Report only counts the helper emitted, and describe the state as unverified until verification succeeds. Keep waiting on slow verification rather than retrying uploads.

## Investigate unexpected behavior

If an API, SDK, endpoint, permission, or schema behaves differently from this workflow, stop destination mutations and preserve the manifests before investigating. Search current official [Phoenix documentation](https://arize.com/docs/phoenix), [AX documentation](https://arize.com/docs/ax), and the applicable official Arize GitHub repository. Check the installed dependency version and its local API signatures when documentation and runtime behavior differ. Search with only a sanitized error, operation name, and package version, keeping credentials, payloads, private hostnames, and resource IDs out of queries.

Use documentation to diagnose the failure while keeping the workflow's safety checks. Reconcile ambiguous writes through readback before any retry. Use only documented endpoints and supported schemas, and run only commands from official sources. Apply a documented read-only correction directly; if a correction changes destination writes, rerun the applicable preflight and collision checks first. Cite the official source in the user-facing explanation. If official documentation and installed source do not resolve the issue, retain the manifests and ask one short, clearly marked question for the missing information. See the [migration reference](references/migration.md#investigating-unexpected-behavior) for the failure checklist.

## Preserve and report

Preserve original span/trace IDs, parents, historical timestamps, span kinds, input/output, sessions, token counts, and attributes. The trace helper stores original attributes, events, and timestamp strings in AX metadata for preservation checks. Keep historical timestamps unchanged even when a recent-time UI filter hides the traces; the trace link's time range makes them visible.

The data helper preserves each Phoenix dataset revision as an AX dataset version, keeps nested example input/output/metadata as canonical JSON rather than flattening it, maps source example IDs to AX-assigned IDs, and imports historical experiment task outputs plus stored evaluation score, label, explanation, and provenance metadata. It imports stored results only, without rerunning evaluators or calling an LLM. Phoenix evaluator definitions, prompts, dataset/experiment tags, arbitrary attachments, span/trace/session annotations, dataset/version descriptions, and dataset/version/experiment metadata remain unmigrated because the applicable AX create APIs do not represent them. AX experiment creation does not accept a dataset-version ID, so an experiment linked to any Phoenix revision other than the imported latest version stops before destination writes rather than being attached to the wrong revision.

Call a migration verified only after verification returns `verified`; a successful upload alone is unverified. The helper does not guarantee server-side ingestion idempotency, so reconcile uncertain submissions through readback before any resubmission.

Summarize source and destination, exported/imported/verified counts, and any differences or unverified outcomes. Keep raw exports, manifests, and credentials local and ignored by version control. Report core fields stored in AX separately from values preserved only in metadata.

After a verified migration, end with a compact Markdown table linking to every created AX resource. Use the AX base URL resolved by the SDK configuration, the destination organization and space IDs, and the IDs recorded by trace preflight/readback and the data manifest state. Resolve the organization that owns the selected space through a direct space/organization relationship when available, an already configured ax CLI, or the AX organizations API; once a space ID has selected the destination, look up only its owner. If the owning organization cannot be resolved, say so briefly and provide the verified destination names and IDs.

Use these links:

- Trace project: `{base_url}/organizations/{org_id}/spaces/{space_id}/projects/{project_id}`. Add `selectedTab=llmTracing`, `envA=tracing`, `modelType=generative_llm`, and `startA`/`endA` epoch-millisecond query parameters covering the exported historical span range so migrated traces are visible immediately.
- Dataset examples and versions: `{base_url}/organizations/{org_id}/spaces/{space_id}/datasets/{dataset_id}?selectedTab=examples`.
- Experiments, runs, and stored evaluation results: `{base_url}/organizations/{org_id}/spaces/{space_id}/datasets/{dataset_id}?selectedTab=experiments`.

Use one row per created trace project and dataset. For a dataset, include separate Examples/versions and Experiments/evaluations rows when both were migrated. Label links with human-readable destination names rather than opaque IDs. Include verified counts and name stored evaluations when their names are available from safe CLI output. Describe them as imported stored results and link them through the dataset Experiments tab; evaluator definitions are not created, so the Evaluators page has no migrated entries.

Example:

| Migrated item | Destination | Verified |
|---|---|---:|
| Traces | [project-name](https://app.arize.com/organizations/.../projects/...?selectedTab=llmTracing&...) | 1,107 traces / 4,059 spans |
| Dataset examples and versions | [dataset-name](https://app.arize.com/organizations/.../datasets/...?selectedTab=examples) | 2 versions / 5 examples |
| Experiments and evaluations | [dataset-name — Experiments](https://app.arize.com/organizations/.../datasets/...?selectedTab=experiments) | 1 experiment / 3 runs / 3 `exact_match` results |
