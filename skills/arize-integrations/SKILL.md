---
name: arize-integrations
description: Lists, inspects, creates, updates, and deletes Arize integrations of every type with the `ax integrations` command group, including LLM provider integrations (OpenAI, Anthropic, Gemini, AWS Bedrock, Vertex AI, custom endpoints, LiteLLM, and the other providers under `create llm`) and agent integrations that point Arize at a customer-hosted HTTPS agent endpoint for replay. Use when the user mentions `ax integrations`, agent integration, agent endpoint, replay endpoint, request presets, input schema, integration type, LLM or AGENT or EVALUATOR integration, scoping an integration to spaces at create time, or finding the integration ID a remote evaluator needs.
metadata:
  author: arize
  version: "1.0"
compatibility: Requires the ax CLI and a configured Arize profile.
---

# Arize Integrations Skill

`ax integrations` manages every integration type in one group: `list`, `get`, `delete`, `create llm <provider>`, `create agent`, `update llm <provider>`, `update agent`. Run `ax integrations <sub> --help` (with `COLUMNS=300` so long flags are not truncated) for flags; this skill covers sequencing and gotchas only.

## Prerequisites

Run the `ax` command needed for the task directly. When an `ax` command fails with `command not found`, a version error, `401 Unauthorized`, or an unknown space, follow the `ax` setup and profile troubleshooting of the `arize-ai-provider-integration` skill (its `references/ax-setup.md` and `references/ax-profiles.md`).

**Security:** Reference provider keys and agent header secrets through environment variables (`--api-key "$OPENAI_API_KEY"`). Never ask the user to paste a secret into chat, and never read `.env` files. When the variable is not exported in this terminal, hand the user the exact command to run in their own terminal.

## Which command group to use

| Condition | Use |
|-----------|-----|
| Agent endpoint integration | `ax integrations create agent` / `update agent` (only this group handles agents) |
| Scopings must be set in the same call as creation | `ax integrations create llm <provider> --scopings ...` |
| Listing or fetching across types, or filtering by `--type` | `ax integrations list` / `get` |
| `AZURE_OPEN_AI` provider, or `--auth-type` is needed | `ax ai-integrations create` (skill: `arize-ai-provider-integration`) |
| Switching an existing LLM integration to another provider | `ax ai-integrations update --provider` (skill: `arize-ai-provider-integration`) |

## Find before create

Integration names are unique per type within the account, so check for an existing match first.

1. Name or ID known: `ax integrations get NAME_OR_ID --type LLM -o json` (or `--type AGENT`). A get by ID needs no `--type`; a get by name needs it.
2. Name unknown: `ax integrations list --type LLM --name TEXT -o json`. Without `--type`, every type comes back in one merged list with a type on each item. `list` pages at 15 by default; pass the cursor from the previous response with `--cursor` to continue. Paging the table output is for human browsing.
3. TypeSafe AI, Perplexity, and Cloudflare integrations (used by Decision Judge evaluators) appear in `list` only when `--provider` names them, for example `--provider type_safe_ai`. Check that way before concluding one is missing.

## Create an LLM integration

Pick the provider subcommand from `ax integrations create llm --help`, then run `ax integrations create llm <provider> --help`. Required flags differ per provider; the main differences from `ax ai-integrations create`:

- `vertex-ai` takes dedicated GCP project, location, and access-label flags instead of `--provider-metadata`.
- `aws-bedrock` and `custom` take `--auth` as a JSON object or a path to a JSON file. For `custom`, pass either `--auth` or `--api-key`, not both.
- `aws-bedrock` and `custom` need a model source: `--model-name` (repeatable) or `--enable-default-models`.
- `openai` accepts no model-list flags; use `ax ai-integrations create --provider OPEN_AI` with `--model-name` when a restricted model list is required.

Capture `id` from `-o json` output; downstream commands (evaluators, experiments) take the ID.

## Create an agent integration

An agent integration registers a customer-hosted HTTPS endpoint that Arize calls for replay.

1. Write the request-body JSON Schema (Draft-07) to a file and pass the path to `--input-schema`; inline JSON also works but quoting breaks easily.
2. Put auth headers in a JSON file and pass its path to `--headers` so secrets stay out of shell history.
3. Add `--request-presets` (JSON array or file) for named starting requests.
4. Run `ax integrations create agent ... -o json` and capture `id`.

## Update

- `update llm <provider>` must name the integration's current provider; to change the provider use `ax ai-integrations update --provider`. Read the current provider first with `ax integrations get ID -o json`.
- Updates are partial: omitted flags stay as they are.
- `--scopings`, `--headers`, and `--request-presets` replace the stored collection in full. Fetch the current values with `get -o json`, merge, then pass the complete set. Presets are matched by name.
- On `update agent`, pass `--headers null` to clear all headers.
- Scoping objects carry `space_id` (and `organization_id`); resolve a space ID with `ax spaces get NAME -o json`.

## Delete

`ax integrations delete ID --force` is irreversible; a name requires `--type`. Before deleting, check whether evaluators or other features reference the integration, because they stop working once it is gone. Without `--force` the command waits on an interactive prompt, so pass `--force` only after the user confirms.

## Evaluators and EVALUATOR integrations

- LLM-as-judge evaluators reference an LLM integration ID; build those with the `arize-evaluator` skill.
- `ax evaluators create-evaluator remote` requires `--integration-id` of an existing `EVALUATOR` integration (Enterprise accounts). Its help points at `ax integrations create --type EVALUATOR`, but `ax integrations create` in this CLI exposes only `llm` and `agent`. Locate an existing EVALUATOR integration with `ax integrations list --type EVALUATOR -o json` (or `get NAME --type EVALUATOR`) and use its `id`. When none exists, tell the user it must be created outside this CLI version, and re-check `ax integrations create --help` after upgrading `ax`.

## Related Skills

- **arize-ai-provider-integration**: per-provider LLM credential setup with `ax ai-integrations`, Azure OpenAI, auth types
- **arize-evaluator**: evaluators that consume an integration ID
- **arize-experiment**: experiments that run those evaluators
