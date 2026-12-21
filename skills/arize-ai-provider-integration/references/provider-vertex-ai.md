# Vertex AI Provider

Runnable `ax integrations create llm vertex-ai` example. Referenced from `SKILL.md`.

```bash
ax integrations create llm vertex-ai \
  --name "My Vertex AI Integration" \
  --gcp-project-id my-gcp-project \
  --gcp-location us-central1 \
  --project-access-label my-access-label
```

Vertex AI authenticates through GCP project access rather than an API key, so pass the three required GCP flags in place of a key; model selection is not part of this command.
