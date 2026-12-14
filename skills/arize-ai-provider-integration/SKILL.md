---
name: arize-ai-provider-integration
description: Creates, reads, updates, and deletes Arize LLM integrations (`ax integrations`) that store LLM provider credentials used by evaluators and other Arize features. Covers the providers under `ax integrations create llm` (OpenAI, Anthropic, Azure OpenAI, Bedrock, Vertex AI, Gemini, and more). Use when the user mentions AI integration, LLM provider credentials, create or delete integration, update credentials, or connecting an LLM provider to Arize.
metadata:
  author: arize
  version: "1.0"
compatibility: Requires the ax CLI (≥ 0.44.0) and a configured Arize profile.
---

# Arize AI Integration Skill

> **`SPACE`** — `--space` flags accept a space **name** (e.g., `my-workspace`) or a base64 space **ID** (e.g., `U3BhY2U6...`). Resolve a known name with `ax spaces get NAME`; `ax spaces list` is for browsing when the name is unknown.
> **Note:** integrations are account-scoped, so `ax integrations create llm <provider>` takes no `--space`; restrict visibility with `--scopings` instead. `--space` is an optional visibility filter on `list`, `get`, `update`, and `delete`.

## Concepts

- **LLM integration** = stored LLM provider credentials registered in Arize; used by evaluators to call a judge model and by other Arize features that need to invoke an LLM on your behalf
- **Provider** = the LLM service backing the integration. On create and update it is a subcommand (`openai`, `aws-bedrock`, ...); on read it is `config.provider` (`OPEN_AI`, `AWS_BEDROCK`, ...)
- **Integration ID** = a base64-encoded global identifier (e.g., `TGxtSW50ZWdyYXRpb246MTI6YUJjRA==`); required for evaluator creation and other downstream operations
- **Type** = `LLM`, `AGENT`, or `EVALUATOR`. Names are unique only per type, so pass `--type LLM` to `get` and `delete` whenever addressing an integration by name
- **Scoping** = visibility rules (`organization_id` / `space_id` pairs) controlling which orgs or spaces can use an integration; empty means account-wide

## Prerequisites

Proceed directly with the task — run the `ax` command you need. Do NOT check versions, env vars, or profiles upfront.

If an `ax` command fails, troubleshoot based on the error:
- `command not found`, `No such command 'integrations'`, or version error → see [references/ax-setup.md](references/ax-setup.md)
- `401 Unauthorized` / missing API key → run `ax profiles show` to inspect the current profile. If the profile is missing or the API key is wrong, follow [references/ax-profiles.md](references/ax-profiles.md) to create/update it. If the user doesn't have their key, direct them to https://app.arize.com/admin > API Keys
- Space unknown → see [Space](references/ax-profiles.md#space)
- LLM provider call fails (missing provider credentials) → run `ax integrations list --type LLM --space SPACE` to check for platform-managed credentials. If none exist:
  - **Preferred:** Give the user the exact `ax integrations create llm <provider>` command from Supported Providers below (reference env var names like `$OPENAI_API_KEY`, never raw values). Ask them to export the provider key in **their own terminal** and run the command there — never paste the key into chat. Run the create command yourself only when the var is already exported in **this** terminal session.
  - **Bedrock/Vertex:** use the provider's dedicated flags instead of `--api-key` (see Supported Providers below).
- **Security:** Never read `.env` files or search the filesystem for credentials. Exception: the non-secret `ARIZE_SPACE_ID` line (see [Space](references/ax-profiles.md#space)). Use `ax profiles` for Arize credentials and `ax integrations` for LLM provider keys. Never ask the user to paste secrets into chat. For missing credentials, see [references/ax-profiles.md](references/ax-profiles.md).

---

## Get a Specific Integration

When the integration name or ID is known, fetch it directly:

```bash
ax integrations get NAME_OR_ID --type LLM -o json
ax integrations get NAME_OR_ID --type LLM --space SPACE -o json   # limit the lookup to integrations visible in SPACE
```

`--type LLM` is required with a name and harmless with an ID. Use this to inspect an integration's full configuration or to confirm its ID after creation.

**Response fields** (`-o json`):

| Field | Description |
|-------|-------------|
| `id` | Base64 integration ID — copy this for downstream commands |
| `type` | `LLM` for provider integrations |
| `scopings` | Visibility rules; empty list means account-wide |
| `config.provider` | Provider enum, e.g. `OPEN_AI`, `AZURE_OPEN_AI`, `AWS_BEDROCK` |
| `config.has_api_key` | `true` if an API key is stored (the key itself is never returned) |
| `config.model_names` | Custom model names; empty when none |
| `config.is_default_models_enabled` | Whether Arize's default model catalog is enabled (providers that accept `--enable-default-models`) |
| `config.is_function_calling_enabled` | Whether tool/function calling is enabled |
| `config.header_names` | Names of stored custom headers (values are never returned) |

---

## List Integrations

`list` is for human browsing or for finding a name that is not yet known. It returns every type merged unless filtered:

```bash
ax integrations list --type LLM --space SPACE
ax integrations list --type LLM --name "openai" -o json            # case-insensitive substring
ax integrations list --type LLM --provider open_ai -o json
ax integrations list --type LLM --limit 20 --cursor CURSOR_TOKEN -o json   # next page
```

Azure OpenAI integrations appear only with an explicit `--provider azure_open_ai` filter (likewise `type_safe_ai`, `perplexity`, `cloudflare`). Run `ax integrations list --help` for all flags.

---

## Create an LLM Integration

Before creating, check for a suitable existing integration: `ax integrations get NAME --type LLM` when a name is expected, otherwise `ax integrations list --type LLM --space SPACE`.

The provider is a subcommand; each provider has its own flags:

```bash
ax integrations create llm openai \
  --name "My OpenAI Integration" \
  --api-key $OPENAI_API_KEY
```

Names must be unique within the account. Add `--scopings '[{"space_id": "SPACE_GLOBAL_ID"}]'` to restrict visibility at create time (`ax spaces get SPACE -o json` gives the space ID). Run `ax integrations create llm <provider> --help` for optional flags.

Azure OpenAI, AWS Bedrock, Custom and NVIDIA NIM need a model source: one or more `--model-name` flags and/or `--enable-default-models`. Without either, the server rejects the create with `400: An integration must have at least one model available`.

For a provider's full example and notes (Bedrock auth JSON, base URLs, model names), open only that provider's file from the **Details** column below.

### Supported Providers

Run `ax integrations create llm --help` for the full provider list; it also includes `cloudflare`, `perplexity` and `typesafe-ai`, whose flags come from their own `--help`.

| Subcommand | Required flags ("model source" = `--model-name` or `--enable-default-models`) | Key env var | Details |
|----------|---------------------|-------------|---------|
| `openai` | `--api-key` | `$OPENAI_API_KEY` | [provider-openai.md](references/provider-openai.md) |
| `anthropic` | `--api-key` | `$ANTHROPIC_API_KEY` | [provider-anthropic.md](references/provider-anthropic.md) |
| `azure-openai` | `--base-url <azure-endpoint>`, model source; `--api-key` optional | `$AZURE_OPENAI_API_KEY` | [provider-azure-openai.md](references/provider-azure-openai.md) |
| `aws-bedrock` | `--auth '<json>'` (role ARN, bearer token, or proxy), model source | — | [provider-aws-bedrock.md](references/provider-aws-bedrock.md) |
| `vertex-ai` | `--gcp-project-id`, `--gcp-location`, `--project-access-label` (no API key) | — | [provider-vertex-ai.md](references/provider-vertex-ai.md) |
| `gemini` | `--api-key` | `$GEMINI_API_KEY` | [provider-gemini.md](references/provider-gemini.md) |
| `nvidia-nim` | model source; `--api-key` and `--base-url` optional (default: NVIDIA hosted) | `$NVIDIA_API_KEY` | [provider-nvidia-nim.md](references/provider-nvidia-nim.md) |
| `custom` | `--base-url <endpoint>`, model source; `--api-key` or `--auth` | `$CUSTOM_LLM_API_KEY` | [provider-custom.md](references/provider-custom.md) |
| `litellm` | `--base-url <endpoint>`, `--api-key` | `$LITELLM_API_KEY` | [provider-litellm.md](references/provider-litellm.md) |
| `fireworks` | `--api-key` | `$FIREWORKS_API_KEY` | [provider-fireworks.md](references/provider-fireworks.md) |
| `together-ai` | `--api-key` | `$TOGETHER_API_KEY` | [provider-together-ai.md](references/provider-together-ai.md) |
| `deepseek` | `--api-key` | `$DEEPSEEK_API_KEY` | [provider-deepseek.md](references/provider-deepseek.md) |

Use `--headers` when the provider sits behind a proxy that needs custom request headers (offered by `azure-openai`, `custom`, `nvidia-nim`, `litellm`).

### After creation

Capture the returned integration ID (e.g., `TGxtSW50ZWdyYXRpb246MTI6YUJjRA==`) — it is needed for evaluator creation and other downstream commands. When the ID was not captured, retrieve it with `ax integrations get NAME --type LLM -o json` (see Get a Specific Integration).

### Agent integrations

Use `ax integrations create agent` to register an agent endpoint and `ax integrations update agent` to change one; run their `--help` for flags.

---

## Update an LLM Integration

`ax integrations update llm <provider> NAME_OR_ID` is a partial update — only the flags passed change. Use the subcommand matching the integration's current `config.provider`; run `ax integrations update llm <provider> --help` for its flags.

```bash
# Rename
ax integrations update llm openai NAME_OR_ID --name "New Name"

# Rotate the API key
ax integrations update llm openai NAME_OR_ID --api-key $OPENAI_API_KEY

# Replace the model list (providers with --model-name)
ax integrations update llm azure-openai NAME_OR_ID --model-name gpt-4o --model-name gpt-4o-mini

# Restrict visibility to specific spaces (full replace)
ax integrations update llm openai NAME_OR_ID \
  --scopings '[{"space_id": "SPACE_GLOBAL_ID"}]'
```

- `--scopings` replaces all existing scopings; list every org/space that should keep access.
- `aws-bedrock --auth` and `custom --auth` replace the stored auth wholesale; fields of the previous auth mode are cleared.
- The provider cannot change on update. To switch providers, delete the integration and create a new one with the new provider subcommand.

---

## Delete an Integration

**Warning:** Deletion is permanent. Evaluators that reference this integration will no longer be able to run.

```bash
ax integrations delete NAME_OR_ID --type LLM --force
```

Omit `--force` to get a confirmation prompt instead of deleting immediately.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ax: command not found` or `No such command 'integrations'` | Install or upgrade the ax CLI — see [references/ax-setup.md](references/ax-setup.md) |
| `401 Unauthorized` | API key may not have access to this space. Verify key and space ID at https://app.arize.com/admin > API Keys |
| `No profile found` | Run `ax profiles show --expand`; set `ARIZE_API_KEY` env var or write `~/.arize/config.toml` |
| `Integration not found` / name lookup fails | Add `--type LLM` when using a name; to browse for the right name, run `ax integrations list --type LLM --name TEXT` (add `--provider azure_open_ai` for Azure) |
| `has_api_key: false` after create | Credentials were not saved — re-run `update llm <provider>` with the correct `--api-key` (or `--auth` for Bedrock/Custom) |
| Evaluator runs fail with LLM errors | Check the integration with `ax integrations get INT_ID -o json`; rotate the API key if needed |
| `No such command` for a provider subcommand | Run `ax integrations create llm --help` for the exact names (e.g. `azure-openai`, `aws-bedrock`, `together-ai`); upgrade the ax CLI if the provider is missing |
| `An integration must have at least one model available` | Add `--enable-default-models` or at least one `--model-name` (Azure OpenAI, AWS Bedrock, Custom, NVIDIA NIM) |
| Integration has the wrong provider | Delete it with `ax integrations delete NAME_OR_ID --type LLM --force` and create a new one with the correct provider subcommand |

---

## Related Skills

- **arize-evaluator**: Create LLM-as-judge evaluators that use an AI integration → use `arize-evaluator`
- **arize-experiment**: Run experiments that use evaluators backed by an AI integration → use `arize-experiment`

---

## Save Credentials for Future Use

See [references/ax-profiles.md](references/ax-profiles.md) § Save Credentials for Future Use.
