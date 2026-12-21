# Gemini Provider

Runnable `ax integrations create llm gemini` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm gemini \
  --name "My Gemini Integration" \
  --api-key $GEMINI_API_KEY
```

This provider calls the Gemini API with an API key. For Gemini models through a GCP project, use `vertex-ai` instead.
