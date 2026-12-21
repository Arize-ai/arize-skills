# NVIDIA NIM Provider

Runnable `ax integrations create llm nvidia-nim` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm nvidia-nim \
  --name "My NVIDIA NIM Integration" \
  --api-key $NVIDIA_API_KEY \
  --enable-default-models
```

Omit `--base-url` to use NVIDIA's hosted endpoint; set it to a self-hosted NIM endpoint (e.g. `https://my-nim.example.com/v1`) otherwise. `--api-key` is optional for a self-hosted endpoint that needs no key. A model source (`--enable-default-models` or `--model-name`) is required.
