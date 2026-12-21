# AWS Bedrock Provider

Runnable `ax integrations create llm aws-bedrock` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

`--auth` takes a JSON object (or a path to a JSON file) discriminated by `auth_type`:
- `DEFAULT` — IAM role assumption: `role_arn` (required), `external_id` when the role's trust policy requires one, optional `base_url`
- `BEARER_TOKEN` — a Bedrock API key: `api_key`, optional `base_url`
- `PROXY_WITH_HEADERS` — a proxy in front of Bedrock: `base_url`, `headers`

```bash
ax integrations create llm aws-bedrock \
  --name "My Bedrock Integration" \
  --auth '{"auth_type": "DEFAULT", "role_arn": "arn:aws:iam::123456789012:role/ArizeBedrockRole"}' \
  --enable-default-models
```

A model source (`--enable-default-models` or `--model-name`) is required. On `update llm aws-bedrock`, `--auth` replaces the stored auth wholesale, so pass every field of the chosen mode.
