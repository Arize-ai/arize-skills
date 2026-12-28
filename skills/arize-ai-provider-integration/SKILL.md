---
name: arize-ai-provider-integration
description: Creates, reads, updates, tests, and deletes Arize LLM integrations that store model-provider credentials used by evaluators and other Arize features. Covers every provider under `ax integrations create llm` (OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Vertex AI, Gemini, custom endpoints, and more). Use when the user mentions AI integration, LLM provider credentials, rotating credentials, or connecting an LLM provider to Arize.
metadata:
  author: arize
  version: "1.1"
compatibility: Requires the ax CLI (≥ 0.46.0) and a configured Arize profile.
---

# Arize LLM Provider Integration Skill

LLM provider credentials live in `ax integrations` as integrations of type `LLM`. Create and update are split per provider: `ax integrations create llm <provider>` and `ax integrations update llm <provider>`. `get`, `test`, and `delete` are shared across providers. For agent and remote-evaluator integrations, use [arize-integrations](../arize-integrations/SKILL.md).

> **`SPACE`** — `--space` flags accept a space **name** (e.g., `my-workspace`) or a base64 space **ID** (e.g., `U3BhY2U6...`). Resolve a known name with `ax spaces get NAME`; `ax spaces list` is for browsing when the name is unknown.
> **Scope:** integrations are account-scoped, so `create llm <provider>` takes no `--space`; restrict visibility with `--scopings`. `test` requires `--space`; on `list`, `get`, `update`, and `delete` it is an optional visibility filter.

## Concepts

- **LLM integration** = stored provider credentials registered in Arize; used by evaluators to call a judge model and by other Arize features that invoke an LLM
- **Provider** = the subcommand under `create llm` / `update llm` (e.g. `openai`, `aws-bedrock`); fixed at creation
- **Integration ID** = base64 global identifier (e.g., `TGxtSW50ZWdyYXRpb246MTI6YUJjRA==`); required for evaluator creation and other downstream operations
- **Scoping** = visibility rules (`organization_id` / `space_id` pairs) controlling which organizations or spaces can use an integration; empty means account-wide

## Prerequisites

Run the `ax` command the task needs directly; skip upfront version, env var, and profile checks.

When an `ax` command fails, troubleshoot based on the error:
- `command not found` or version error → see [references/ax-setup.md](references/ax-setup.md)
- `401 Unauthorized` / missing API key → run `ax profiles show` to inspect the current profile. If the profile is missing or the API key is wrong, follow [references/ax-profiles.md](references/ax-profiles.md) to create/update it. If the user doesn't have their key, direct them to https://app.arize.com/admin > API Keys
- Space unknown → see [Space](references/ax-profiles.md#space)
- LLM provider call fails (missing provider credentials) → run `ax integrations list --type LLM` to check for platform-managed credentials. If none exist:
  - **Preferred:** give the user the exact `ax integrations create llm <provider>` command (reference env var names like `$OPENAI_API_KEY`, never raw values). Ask them to export the provider key in **their own terminal** and run the command there. Run the create command yourself only when the var is already exported in **this** terminal session.
  - **Bedrock/Vertex AI:** these take role or project credentials instead of `--api-key` (see Provider notes below).
- **Security:** Read credentials only through `ax profiles` (Arize) and `ax integrations` (LLM providers); leave `.env` files and the filesystem unsearched. Exception: the non-secret `ARIZE_SPACE_ID` line (see [Space](references/ax-profiles.md#space)). Keep secrets out of chat: ask the user to export them in their own terminal. For missing credentials, see [references/ax-profiles.md](references/ax-profiles.md).

---

## Find an Integration

With a known name or ID, fetch it directly:

```bash
ax integrations get INT_ID -o json
ax integrations get NAME --type LLM -o json   # names are unique only per type, so a name needs --type
```

`ax integrations list` is paginated and meant for human browsing; use it only when the name is unknown (`--name TEXT` filters by substring, `--type LLM` drops agent integrations). Azure OpenAI, TypeSafe AI, Perplexity, and Cloudflare integrations appear only with an explicit `--provider` filter (lowercase enum, e.g. `--provider azure_open_ai`). Run `ax integrations list --help` for the enum and pagination flags.

**Response fields (`-o json`):** top level holds `id`, `type`, `name`, `scopings`, `created_at`, `updated_at`, `created_by_user_id`, and `config`. `config` is provider-specific: `config.provider` names the provider, `has_api_key` reports whether a key is stored (the key itself is never returned), and providers with model lists expose `model_names` and `is_default_models_enabled`. Header values are write-only; only `header_names` is returned.

---

## Create an LLM Integration

1. **Check for an existing one** with `ax integrations get NAME --type LLM`; a not-found error means it is safe to create.
2. **Create** with the provider's subcommand. Run `ax integrations create llm --help` for the provider list and `ax integrations create llm <provider> --help` for that provider's flags.

   ```bash
   ax integrations create llm openai \
     --name "My OpenAI Integration" \
     --api-key $OPENAI_API_KEY \
     -o json
   ```

3. **Capture the integration ID** from the output; evaluator creation and other downstream commands need it. If it was missed, run `ax integrations get NAME --type LLM -o json`.
4. **Test** the stored credentials (see Test an Integration below).

`--scopings`, `--headers`, and `--auth` accept inline JSON or a path to a JSON file. Use a file for anything containing a secret so it stays out of shell history.

### Provider notes

Credential facts and gotchas that `--help` does not state. The key env var column is the conventional name to reference in commands.

| Provider subcommand | Credentials and gotchas | Key env var |
|---------------------|-------------------------|-------------|
| `openai`, `anthropic`, `gemini` | API key only. `anthropic` also accepts `--base-url`; omit it for the public Anthropic API. | `$OPENAI_API_KEY`, `$ANTHROPIC_API_KEY`, `$GEMINI_API_KEY` |
| `azure-openai` | `--base-url` (the Azure resource endpoint) is required; `--api-key` is optional. Models are the user's own deployments: pass each deployment name with `--model-name` (repeat for several). `--enable-default-models` only matches deployments named after the default models. The server resolves the host on create and rejects a non-existent one (`DNS resolution failed`), so use the real resource URL. | `$AZURE_OPENAI_API_KEY` |
| `aws-bedrock` | No API key: credentials go in `--auth` JSON (see Auth JSON below). Needs a model source (`--model-name` or `--enable-default-models`). | — |
| `vertex-ai` | No API key; authenticates with GCP project settings (run `ax integrations create llm vertex-ai --help` for the required flags). | — |
| `custom` | Any OpenAI-compatible endpoint. `--base-url` is required; the server validates it and requires a public address. Authenticate with either `--api-key` or `--auth` JSON, not both; both are optional when the endpoint needs no key. Needs a model source. | `$CUSTOM_LLM_API_KEY` |
| `nvidia-nim` | `--base-url` and `--api-key` are optional: omit `--base-url` for NVIDIA's hosted endpoint, or set it to a self-hosted NIM endpoint. Needs a model source. | `$NVIDIA_API_KEY` |
| `litellm` | `--base-url` and `--api-key` are both required: LiteLLM is self-hosted, so there is no default endpoint, and the virtual key scopes which models Arize can resolve. Arize resolves models from the proxy, so `--model-name` is optional. | `$LITELLM_API_KEY` |
| `fireworks`, `together-ai` | Single hosted service; the API key is the only credential. Arize resolves the models the key can reach, so `--model-name` is needed only for Fireworks fine-tunes or dedicated deployments that cannot be listed automatically. | `$FIREWORKS_API_KEY`, `$TOGETHER_API_KEY` |
| `deepseek` | API key only; `--model-name` is optional. DeepSeek stores and processes data in the People's Republic of China; tell the user before creating the integration. | `$DEEPSEEK_API_KEY` |
| `typesafe-ai`, `perplexity`, `cloudflare` | Used by Decision Judge evaluators. API key only, except `cloudflare`, which also needs an account ID. Hidden from `list` without an explicit `--provider` filter. | — |

### Auth JSON (`aws-bedrock`, `custom`)

`--auth` takes one JSON object discriminated by `auth_type`. On update it replaces the stored auth wholesale: fields from the previous auth mode are cleared, so resend every field to keep.

| Provider | `auth_type` | Fields |
|----------|-------------|--------|
| `aws-bedrock` | `DEFAULT` | `role_arn` (IAM role Arize assumes), optional `external_id` (when the role's trust policy requires one), optional `base_url` |
| `aws-bedrock` | `BEARER_TOKEN` | `api_key` (Bedrock bearer token), optional `base_url` |
| `aws-bedrock` | `PROXY_WITH_HEADERS` | `base_url` (proxy URL, HTTPS), optional `headers` (name-to-value map) |
| `custom` | `DEFAULT` | optional `api_key` |
| `custom` | `OAUTH2_CLIENT_CREDENTIALS` | `token_url` (HTTPS, public address), `client_id` (no colons), `client_secret` |

```bash
ax integrations create llm aws-bedrock \
  --name "My Bedrock Integration" \
  --auth '{"auth_type": "DEFAULT", "role_arn": "arn:aws:iam::123456789012:role/ArizeBedrockRole"}' \
  --enable-default-models \
  -o json
```

---

## Test an Integration

```bash
ax integrations test INT_ID --space SPACE --model MODEL
```

`test` makes a real call to the provider with the stored credentials and exits 1 when it fails, so branch on the exit code in scripts. Pick `MODEL` from the integration's `model_names` or a model the provider key can reach. API keys are write-only, so `test` is the way to confirm a stored or rotated key works.

---

## Update an Integration

Use the update subcommand for the integration's existing provider: `ax integrations update llm <provider> NAME_OR_ID [flags]`. Run `ax integrations update llm <provider> --help` for the flags each provider accepts.

`update` is a partial update: only the flags passed change. Two exceptions replace the whole stored value:
- `--scopings` replaces all existing scopings. Fetch the current list with `get -o json`, merge, and pass the full array. Find space IDs with `ax spaces get NAME -o json`.
- `--auth` and `--headers` replace the stored auth/headers wholesale (pass `--headers null` to clear headers).

```bash
# Rotate the API key, then confirm it works
ax integrations update llm openai INT_ID --api-key $OPENAI_API_KEY
# then re-run the test from "Test an Integration"

# Restrict visibility to one space
ax integrations update llm openai INT_ID --scopings '[{"space_id": "SPACE_GLOBAL_ID"}]'
```


The provider is fixed at creation. To move an integration to a different provider, delete it and create a new one with the new provider's subcommand.

---

## Delete an Integration

Deletion is permanent. Evaluators that reference the integration stop running. Confirm the specific integration with the user first.

```bash
ax integrations delete INT_ID --force
ax integrations delete NAME --type LLM --force   # a name needs --type
```

Without `--force`, `delete` prompts for confirmation; add `--force` in non-interactive runs.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ax: command not found` | See [references/ax-setup.md](references/ax-setup.md) |
| `No such command 'ai-integrations'` | The group is `ax integrations`; create and update are `ax integrations create llm <provider>` / `update llm <provider>` |
| `No such command '<provider>'` under `create llm` | The installed ax CLI predates that provider; upgrade it (see [references/ax-setup.md](references/ax-setup.md)) and rerun `ax integrations create llm --help` |
| `401 Unauthorized` | The Arize API key may lack access to this space. Verify key and space at https://app.arize.com/admin > API Keys |
| `No profile found` | Run `ax profiles show --expand`; set `ARIZE_API_KEY` env var or write `~/.arize/config.toml` |
| `Integration not found` by name | Add `--type LLM` (names are unique only per type), or pass the ID. Browse with `ax integrations list --type LLM --name TEXT` only when the name is unknown |
| Integration missing from `list` | Azure OpenAI, TypeSafe AI, Perplexity, and Cloudflare integrations need an explicit `--provider` filter |
| `An integration must have at least one model available` | Pass `--enable-default-models` or at least one `--model-name` (applies to providers whose `--help` asks for a model source: `azure-openai`, `aws-bedrock`, `custom`, `nvidia-nim`) |
| `config.has_api_key: false` after create | Credentials were not saved; rerun `update llm <provider>` with `--api-key` (or `--auth` for Bedrock/custom) |
| Evaluator runs fail with LLM errors | Run `ax integrations test INT_ID --space SPACE --model MODEL`; on failure, rotate the key with `update llm <provider>` and test again |
| Integration has the wrong provider | Delete it and recreate with the correct `create llm <provider>` subcommand |

---

## Related Skills

- [arize-integrations](../arize-integrations/SKILL.md): the whole `ax integrations` group, including agent and remote-evaluator integrations
- [arize-evaluator](../arize-evaluator/SKILL.md): create LLM-as-judge evaluators that use an LLM integration
- [arize-experiment](../arize-experiment/SKILL.md): run experiments that use evaluators backed by an LLM integration

---

## Save Credentials for Future Use

See [references/ax-profiles.md](references/ax-profiles.md) § Save Credentials for Future Use.
