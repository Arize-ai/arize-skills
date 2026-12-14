# Fireworks AI Provider

`ax integrations create llm fireworks` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

Fireworks is a single hosted service, so the API key is the only credential. Arize resolves the models the key can reach, so `--model-name` is only needed for fine-tunes or dedicated deployments that cannot be listed automatically.

```bash
ax integrations create llm fireworks \
  --name "My Fireworks AI Integration" \
  --api-key $FIREWORKS_API_KEY
```
