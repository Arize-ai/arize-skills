# DeepSeek Provider

Runnable `ax integrations create llm deepseek` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

DeepSeek stores and processes data in the People's Republic of China; tell the user before creating the integration.

```bash
ax integrations create llm deepseek \
  --name "My DeepSeek Integration" \
  --api-key $DEEPSEEK_API_KEY
```

DeepSeek is a single hosted service, so the API key is the only credential. Arize resolves the models the key can reach, so `--model-name` is optional.
