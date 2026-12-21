# Custom (OpenAI-compatible endpoint) Provider

Runnable `ax integrations create llm custom` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm custom \
  --name "My Custom Integration" \
  --base-url "https://my-llm-proxy.example.com/v1" \
  --api-key $CUSTOM_LLM_API_KEY \
  --model-name my-model
```

Gotchas:
- `--base-url` must implement the OpenAI API shape; the server validates it and requires a public address.
- Pass the endpoint's model names with `--model-name` (repeat for several), or `--enable-default-models`; one of them is required.
- Use `--api-key` or `--auth`, not both. `--auth` takes a JSON object discriminated by `auth_type`: `DEFAULT` (`api_key`) or `OAUTH2_CLIENT_CREDENTIALS` (`token_url`, `client_id`, `client_secret`, optional `headers`, `scopes`, `audience`). Use `--auth` when the endpoint needs OAuth2 client credentials; omit both when the endpoint needs no key.
