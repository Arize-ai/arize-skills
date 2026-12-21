---
name: arize-ai-provider-integration
description: Creates, reads, updates, tests, and deletes Arize LLM integrations that store LLM provider credentials used by evaluators and other Arize features, via `ax integrations` (providers under `ax integrations create llm`, e.g. OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Vertex AI, Gemini, custom endpoints). Use when the user mentions AI integration, LLM provider credentials, create/list/update/delete integration, or connecting an LLM provider to Arize.
metadata:
  author: arize
  version: "1.0"
compatibility: Requires the ax CLI (≥ 0.45.0) and a configured Arize profile.
---

# Arize AI Integration Skill

> **`SPACE`** — `--space` flags accept a space **name** (e.g., `my-workspace`) or a base64 space **ID** (e.g., `U3BhY2U6...`). Resolve a known name with `ax spaces get NAME`; `ax spaces list` is for browsing when the name is unknown.
> **Note:** integrations are account-scoped: omit `--space` on `ax integrations create ...`. On `list`, `get`, `update`, and `delete`, `--space` is an optional visibility filter; `test` requires it.

## Concepts

- **LLM integration** = stored LLM provider credentials registered in Arize; used by evaluators to call a judge model and by other Arize features that invoke an LLM on the user's behalf
- **Integration type** = `LLM`, `AGENT` (a customer-hosted agent endpoint), or `EVALUATOR` (a remote evaluator endpoint). This skill centers on `LLM`.
- **Provider** = the LLM service backing an LLM integration. It is chosen by the `create llm <provider>` subcommand and cannot change afterwards.
- **Integration ID** = a base64-encoded global identifier (e.g., `TGxtSW50ZWdyYXRpb246MTI6YUJjRA==`); required for evaluator creation and other downstream operations
- **Scoping** = visibility rules controlling which spaces can use an integration (`--scopings`, a JSON array that replaces all existing scopings)

## Prerequisites

Proceed directly with the task — run the `ax` command you need. Do NOT check versions, env vars, or profiles upfront.

If an `ax` command fails, troubleshoot based on the error:
- `command not found` or version error → see [references/ax-setup.md](references/ax-setup.md)
- `401 Unauthorized` / missing API key → run `ax profiles show` to inspect the current profile. If the profile is missing or the API key is wrong, follow [references/ax-profiles.md](references/ax-profiles.md) to create/update it. If the user doesn't have their key, direct them to https://app.arize.com/admin > API Keys
- Space unknown → see [Space](references/ax-profiles.md#space)
- LLM provider call fails (missing provider credentials) → run `ax integrations list --type LLM --space SPACE` to check for platform-managed credentials. If none exist:
  - **Preferred:** Give the user the exact `ax integrations create llm <provider>` command from that provider's file below (reference env var names like `$OPENAI_API_KEY`, never raw values). Ask them to export the provider key in **their own terminal** and run the command there — never paste the key into chat. Run the create command yourself only when the var is already exported in **this** terminal session.
- **Security:** Never read `.env` files or search the filesystem for credentials. Exception: the non-secret `ARIZE_SPACE_ID` line (see [Space](references/ax-profiles.md#space)). Use `ax profiles` for Arize credentials and `ax integrations` for LLM provider keys. Never ask the user to paste secrets into chat. For missing credentials, see [references/ax-profiles.md](references/ax-profiles.md).

---

## Find an Integration

When the integration name or ID is known, fetch it directly:

```bash
ax integrations get NAME_OR_ID --type LLM -o json
```

`--type` is required when passing a name (names are unique only per type); an ID works without it.

To browse when the name is unknown:

```bash
ax integrations list --type LLM --space SPACE --name "openai" -o json
```

`list` is for browsing; run `ax integrations list --help` for pagination and filters. Gotchas:
- The default list (no `--type`) merges LLM and AGENT integrations; `EVALUATOR` integrations appear only with `--type EVALUATOR`.
- Azure OpenAI integrations appear only with an explicit `--provider azure_open_ai`. The `--provider` enum is lowercase snake case (`open_ai`, `aws_bedrock`, `deep_seek`, ...), unlike the kebab-case `create llm` subcommands.

**Response shape:** top-level `id`, `type`, `name`, `scopings`, plus a provider-specific `config` object (`config.provider`, `config.has_api_key`, and provider settings such as models and base URL).

---

## Create an LLM Integration

Before creating, check for an existing integration (see above) — the user may already have a suitable one. Include `--provider azure_open_ai` in that check when the user wants Azure.

The provider is a subcommand: `ax integrations create llm <provider> --name NAME <provider flags>`. Run `ax integrations create llm --help` for the provider list and `ax integrations create llm <provider> --help` for that provider's flags before building the command.

**Model source:** for `azure-openai`, `aws-bedrock`, `custom`, and `nvidia-nim`, pass `--enable-default-models` and/or one or more `--model-name`; without either the server rejects the create with `400: An integration must have at least one model available`. Providers whose create `--help` lists no model flags (`openai`, `anthropic`, `gemini`, `vertex-ai`) need none. For `litellm`, `fireworks`, `together-ai`, and `deepseek`, Arize resolves models from the key or proxy, so `--model-name` is optional.

For a provider's runnable example and gotchas (auth JSON, base URLs, model names), open only that provider's file:

| Provider subcommand | Details |
|---------------------|---------|
| `openai` | [provider-openai.md](references/provider-openai.md) |
| `anthropic` | [provider-anthropic.md](references/provider-anthropic.md) |
| `azure-openai` | [provider-azure-openai.md](references/provider-azure-openai.md) |
| `aws-bedrock` | [provider-aws-bedrock.md](references/provider-aws-bedrock.md) |
| `vertex-ai` | [provider-vertex-ai.md](references/provider-vertex-ai.md) |
| `gemini` | [provider-gemini.md](references/provider-gemini.md) |
| `nvidia-nim` | [provider-nvidia-nim.md](references/provider-nvidia-nim.md) |
| `custom` | [provider-custom.md](references/provider-custom.md) |
| `litellm` | [provider-litellm.md](references/provider-litellm.md) |
| `fireworks` | [provider-fireworks.md](references/provider-fireworks.md) |
| `together-ai` | [provider-together-ai.md](references/provider-together-ai.md) |
| `deepseek` | [provider-deepseek.md](references/provider-deepseek.md) |

`typesafe-ai`, `perplexity`, and `cloudflare` integrations serve only Decision Judge evaluators; use them only when the user asks for one, and run that subcommand's `--help` for its flags.

### After creation

Capture the returned integration ID — it is needed for evaluator creation and other downstream commands. If it was missed, fetch it with `ax integrations get NAME --type LLM -o json`.

Then verify the credentials work against a real model:

```bash
ax integrations test NAME_OR_ID --space SPACE --model MODEL_NAME
```

`test` exits 1 when the provider call fails, so it can gate a script.

---

## Update an LLM Integration

`ax integrations update llm <provider> NAME_OR_ID` is a partial update: only the flags passed change. Use the same provider subcommand the integration was created with, and run `ax integrations update llm <provider> --help` for the flags it accepts.

```bash
ax integrations update llm openai NAME_OR_ID --api-key $OPENAI_API_KEY
```

Gotchas:
- **Provider is immutable.** A provider subcommand that does not match the stored integration fails with `provider is immutable`. To switch providers, create the new integration, repoint consumers, then delete the old one.
- `--model-name` and `--scopings` replace the stored list rather than appending; pass the full set.
- `--scopings` takes space global IDs; get them with `ax spaces get NAME -o json`.

---

## Delete an Integration

**Warning:** Deletion is permanent. Evaluators that reference this integration will no longer be able to run.

```bash
ax integrations delete NAME_OR_ID --type LLM --force
```

`--type` is required when passing a name; an ID works without it. Omit `--force` to get a confirmation prompt instead of deleting immediately.

---

## Agent and Evaluator Integrations

`ax integrations create agent` registers a customer-hosted agent endpoint, and `ax integrations create evaluator` registers a remote evaluator endpoint; `update agent` and `update evaluator` change them. Run each subcommand's `--help` for flags. Pass `--type AGENT` or `--type EVALUATOR` to `get`, `list`, and `delete` for these.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ax: command not found` | See [references/ax-setup.md](references/ax-setup.md) |
| `No such command 'ai-integrations'` | Use `ax integrations`; the old group was removed in ax 0.44.0 |
| `401 Unauthorized` | API key may not have access to this space. Verify key and space ID at https://app.arize.com/admin > API Keys |
| `No profile found` | Run `ax profiles show --expand`; set `ARIZE_API_KEY` env var or write `~/.arize/config.toml` |
| `Integration not found` | Fetch by ID, or by name with the matching `--type`. For Azure, browse with `ax integrations list --provider azure_open_ai` |
| `config.has_api_key: false` after create | Credentials were not saved — re-run `ax integrations update llm <provider> NAME_OR_ID` with the provider's credential flag (`--api-key`, or `--auth` for Bedrock) |
| Evaluator runs fail with LLM errors | Run `ax integrations test INT_ID --space SPACE --model MODEL_NAME`; rotate the credentials with `update llm` if it fails |
| `An integration must have at least one model available` | Add `--enable-default-models` or at least one `--model-name` (required for `azure-openai`, `aws-bedrock`, `custom`, `nvidia-nim`) |
| `provider is immutable` | The `update llm` provider subcommand must match the stored provider; to change providers, create a new integration and delete the old one |

---

## Related Skills

- **arize-evaluator**: Create LLM-as-judge evaluators that use an LLM integration → use `arize-evaluator`
- **arize-experiment**: Run experiments that use evaluators backed by an LLM integration → use `arize-experiment`

---

## Save Credentials for Future Use

See [references/ax-profiles.md](references/ax-profiles.md) § Save Credentials for Future Use.
