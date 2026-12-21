# LiteLLM Provider

Runnable `ax integrations create llm litellm` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm litellm \
  --name "My LiteLLM Integration" \
  --base-url "https://my-litellm-proxy.example.com" \
  --api-key $LITELLM_API_KEY
```

LiteLLM is self-hosted, so there is no default endpoint, and the virtual key scopes which models Arize can resolve from the proxy. `--model-name` is needed only for models the proxy does not list.
