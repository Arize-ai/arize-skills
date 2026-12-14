# Azure OpenAI Provider

`ax integrations create llm azure-openai` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm azure-openai \
  --name "My Azure OpenAI Integration" \
  --api-key $AZURE_OPENAI_API_KEY \
  --base-url "https://my-resource.openai.azure.com/" \
  --model-name my-gpt-4o-deployment
```

Azure models are your own deployments, so pass each deployment name with `--model-name` (repeat for several). `--enable-default-models` also satisfies the model-source requirement, but only matches deployments named after the default models. Use your real resource URL: the server resolves the host on create and rejects one that does not exist (`DNS resolution failed`). Azure integrations appear in `ax integrations list` only with `--provider azure_open_ai`.
