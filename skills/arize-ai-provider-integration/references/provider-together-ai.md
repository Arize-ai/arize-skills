# Together AI Provider

Runnable `ax integrations create llm together-ai` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm together-ai \
  --name "My Together AI Integration" \
  --api-key $TOGETHER_API_KEY
```

Together AI is a single hosted service, so the API key is the only credential. Arize resolves the models the key can reach, so `--model-name` is optional.
