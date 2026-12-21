# Azure OpenAI Provider

Runnable `ax integrations create llm azure-openai` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm azure-openai \
  --name "My Azure OpenAI Integration" \
  --api-key $AZURE_OPENAI_API_KEY \
  --base-url "https://my-resource.openai.azure.com/" \
  --model-name my-gpt-4o-deployment
```

Gotchas:
- Azure models are the user's own deployments, so pass each deployment name with `--model-name` (repeat for several). `--enable-default-models` also satisfies the model-source requirement, but only matches deployments named after the default models.
- Use the real resource URL: the server resolves the host on create and rejects one that does not exist (`DNS resolution failed`).
- Azure integrations are hidden from the default `ax integrations list`; find them with `--provider azure_open_ai`.
