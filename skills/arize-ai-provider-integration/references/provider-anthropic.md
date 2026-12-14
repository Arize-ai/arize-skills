# Anthropic Provider

`ax integrations create llm anthropic` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm anthropic \
  --name "My Anthropic Integration" \
  --api-key $ANTHROPIC_API_KEY
```

`--base-url` is optional; omit it to use the public Anthropic API.
