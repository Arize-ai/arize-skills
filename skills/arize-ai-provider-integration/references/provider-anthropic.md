# Anthropic Provider

Runnable `ax integrations create llm anthropic` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm anthropic \
  --name "My Anthropic Integration" \
  --api-key $ANTHROPIC_API_KEY
```

Omit `--base-url` to use the public Anthropic API; set it only for a proxy or gateway in front of Anthropic. Pass only `--name` and the key; model selection is not part of this command.
