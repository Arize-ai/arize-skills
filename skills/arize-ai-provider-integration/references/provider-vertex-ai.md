# Vertex AI Provider

`ax integrations create llm vertex-ai` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

Vertex AI uses GCP service account credentials. Provide the GCP project, region, and project-access label:

```bash
ax integrations create llm vertex-ai \
  --name "My Vertex AI Integration" \
  --gcp-project-id my-gcp-project \
  --gcp-location us-central1 \
  --project-access-label my-access-label
```

All three flags are required. No `--api-key` is used.
