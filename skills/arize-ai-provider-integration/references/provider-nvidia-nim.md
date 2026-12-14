# NVIDIA NIM Provider

`ax integrations create llm nvidia-nim` example. Referenced from `SKILL.md`. Reference env var names, never raw key values.

```bash
ax integrations create llm nvidia-nim \
  --name "My NVIDIA NIM Integration" \
  --api-key $NVIDIA_API_KEY \
  --enable-default-models
```

`--base-url` and `--api-key` are both optional: omit `--base-url` to use NVIDIA's hosted endpoint, or set it to a self-hosted NIM endpoint (e.g. `--base-url "https://my-nim.example.com/v1"`).
