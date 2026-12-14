# AWS Bedrock Provider

`ax integrations create llm aws-bedrock` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

`--auth` takes a JSON object (or a path to a JSON file) discriminated by `auth_type`:

- `{"auth_type": "DEFAULT", "role_arn": "<arn>"}` — IAM role Arize assumes; add `"external_id"` when the role's trust policy requires one.
- `{"auth_type": "BEARER_TOKEN", "api_key": "<token>"}` — Bedrock bearer token; pass `--auth` a JSON file path so the token stays out of shell history.
- `{"auth_type": "PROXY_WITH_HEADERS", "base_url": "<https-proxy>", "headers": {...}}` — requests go through a proxy.

`DEFAULT` and `BEARER_TOKEN` also accept an optional `"base_url"` for a custom Bedrock endpoint.

```bash
ax integrations create llm aws-bedrock \
  --name "My Bedrock Integration" \
  --auth '{"auth_type": "DEFAULT", "role_arn": "arn:aws:iam::123456789012:role/ArizeBedrockRole"}' \
  --enable-default-models
```

On `ax integrations update llm aws-bedrock`, `--auth` replaces the stored auth wholesale (the auth mode may change); pass every field the new mode needs.
