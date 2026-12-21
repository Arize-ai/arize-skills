# Fireworks AI Provider

Runnable `ax integrations create llm fireworks` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm fireworks \
  --name "My Fireworks AI Integration" \
  --api-key $FIREWORKS_API_KEY
```

Fireworks is a single hosted service, so the API key is the only credential. Arize resolves the models the key can reach; add `--model-name` only for fine-tunes or dedicated deployments that cannot be listed automatically.
