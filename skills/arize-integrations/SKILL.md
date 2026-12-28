---
name: arize-integrations
description: Creates, inspects, tests, updates, and deletes Arize integrations with `ax integrations` — LLM provider credentials, customer-hosted agent endpoints, and remote evaluator endpoints. Use when the user mentions ax integrations, an agent integration, a remote evaluator integration, an EVALUATOR integration ID, testing an LLM integration, or connecting an HTTPS endpoint to Arize.
metadata:
  author: arize
  version: "1.0"
compatibility: Requires the ax CLI (≥ 0.46.0) and a configured Arize profile.
---

# Arize Integrations Skill

`ax integrations` manages three integration types in one command group. Each type has its own `create` and `update` subcommand; `list`, `get`, `test`, and `delete` are shared.

## Prerequisites

Run the `ax` command the task needs directly; skip upfront version, env var, and profile checks. When a command fails:

- `command not found` or version error → see [references/ax-setup.md](references/ax-setup.md)
- `401 Unauthorized` or missing API key → run `ax profiles show`, then follow [references/ax-profiles.md](references/ax-profiles.md)
- Space unknown → see [Space](references/ax-profiles.md#space)
- **Security:** Never read `.env` files or search the filesystem for credentials, and never ask the user to paste secrets into chat. Reference secrets through shell variables (e.g. `--api-key "$OPENAI_API_KEY"`, or a `--headers` JSON file the user writes).

## Choosing the type

| Type | Create command | Use when |
|------|----------------|----------|
| `LLM` | `ax integrations create llm <provider>` | Arize needs model-provider credentials, e.g. for LLM-as-judge evaluators. Per-provider flags and auth options: see [arize-ai-provider-integration](../arize-ai-provider-integration/SKILL.md). |
| `AGENT` | `ax integrations create agent` | A customer-hosted agent at an HTTPS endpoint that Arize calls to replay requests. Requires a Draft-07 JSON Schema for the request body. |
| `EVALUATOR` | `ax integrations create evaluator` | A customer-hosted HTTPS endpoint that scores records, backing a remote evaluator (`ax evaluators create-evaluator remote --integration-id ID`, Enterprise only). |

Run `ax integrations create <type> --help` (and `ax integrations create llm --help` for the provider list) for flags. `--input-schema`, `--headers`, `--request-presets`, and `--scopings` accept inline JSON or a path to a JSON file; prefer a file for anything containing a secret so it stays out of shell history.

## Workflow: create → get → test

1. **Check for an existing one.** Integration names are unique per type within the account. With a known name, run `ax integrations get NAME --type TYPE -o json`; a not-found error means it is safe to create. `ax integrations list` is paginated and meant for human browsing.
2. **Create** with the type's subcommand and `-o json`; read the integration ID from the output. Create commands take no `--space`; restrict visibility with `--scopings`.
3. **Confirm** with `ax integrations get ID -o json`.
4. **Test (LLM only):** `ax integrations test ID --space SPACE --model MODEL`. It exits 1 when the provider call fails, so branch on the exit code in scripts. Agent and evaluator integrations have no `test`; verify them by running the feature that calls the endpoint.
5. **Wire it up:** pass the EVALUATOR integration ID to `ax evaluators create-evaluator remote --integration-id ID`; see [arize-evaluator](../arize-evaluator/SKILL.md).

## Gotchas

- **Name vs. ID:** `get` and `delete` need `--type` whenever the argument is a name, because names repeat across types. Pass the ID to skip it.
- **Evaluator integrations are hidden by default:** `list` returns LLM and AGENT integrations only; add `--type EVALUATOR` to see evaluator ones. Some LLM providers (Azure OpenAI, TypeSafe AI, Perplexity, Cloudflare) appear only with an explicit `--provider` filter; run `ax integrations list --help` for the enum.
- **Stale hint in `ax evaluators create-evaluator remote --help`:** it says to create the integration with `ax integrations create --type EVALUATOR`. That form fails with `No such option: --type`; use `ax integrations create evaluator`.
- **Update semantics:** `update` changes only the fields passed, but collection fields (`--headers`, `--request-presets`, `--scopings`) replace the whole existing value. Fetch the current value with `get -o json`, merge, then pass the full collection. Pass `--headers null` to clear headers; for evaluators, `--clear-description` removes the description.
- **Write-only API keys:** `--api-key` is write-only, so `get` cannot confirm the stored key. To rotate, run `update llm <provider> ID --api-key ...`; to confirm it works, run `test`.
- **Delete is irreversible** and prompts for confirmation. Add `--force` in non-interactive runs, and only after the user has confirmed the specific integration; check first whether a remote evaluator or other feature still references it.

## Related skills

- [arize-ai-provider-integration](../arize-ai-provider-integration/SKILL.md): per-provider LLM credential setup
- [arize-evaluator](../arize-evaluator/SKILL.md): remote and LLM-as-judge evaluators that consume integrations
