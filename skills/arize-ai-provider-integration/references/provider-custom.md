# Custom (OpenAI-compatible endpoint) Provider

`ax integrations create llm custom` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm custom \
  --name "My Custom Integration" \
  --base-url "https://my-llm-proxy.example.com/v1" \
  --api-key $CUSTOM_LLM_API_KEY \
  --model-name my-model
```

`--base-url` is required and must implement the OpenAI API shape; the server validates it and requires a public address. Pass the endpoint's model names with `--model-name` (repeat for several), or `--enable-default-models`. `--api-key` is optional if the endpoint needs no key.

For OAuth 2.0 client credentials, pass `--auth` instead of `--api-key`:

```json
{"auth_type": "OAUTH2_CLIENT_CREDENTIALS", "token_url": "https://auth.example.com/oauth/token", "client_id": "<id>", "client_secret": "<secret>"}
```

Optional fields: `"scopes"` (space-separated) and `"audience"`. `--auth` accepts a path to a JSON file, which keeps the secret out of shell history. On update, `--auth` replaces all stored auth; `--clear-api-key` removes a stored key.
