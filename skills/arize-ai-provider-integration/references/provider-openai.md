# OpenAI Provider

Runnable `ax integrations create llm openai` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm openai \
  --name "My OpenAI Integration" \
  --api-key $OPENAI_API_KEY
```

Pass only `--name` and `--api-key`; model selection is not part of this command.
