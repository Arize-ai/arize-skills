---
name: arize-integrations
description: Lists, inspects, creates, updates, and deletes Arize integrations of every type (LLM provider, agent endpoint, evaluator) with the `ax integrations` command group. Use when the user mentions agent integration, registering a customer-hosted agent endpoint, request presets, input schema for replay, integration scopings, or needs one command to list every integration type together.
metadata:
  author: arize
  version: "1.0"
compatibility: Requires the ax CLI (≥ 0.39.0) and a configured Arize profile.
---

# Arize Integrations Skill

Setup and profile problems: [ax-setup](references/ax-setup.md), [ax-profiles](references/ax-profiles.md).

> **`SPACE`**: `--space` accepts a space **name** or base64 space **ID**. Here it is an optional visibility filter. Resolve a known name with `ax spaces get NAME`; `ax spaces list` is for human browsing.

## Choosing the command group

- LLM provider credentials for evaluators and playground: follow [arize-ai-provider-integration](../arize-ai-provider-integration/SKILL.md). It documents both `ax ai-integrations` and `ax integrations create|update llm`.
- Agent endpoints that Arize calls for replay: use `ax integrations create agent` (this skill).
- Cross-type inventory: `ax integrations list` returns every type merged, each item carrying its type.

Run `ax integrations <sub> --help` (and `ax integrations create agent --help`) for flags.

## Inspecting

```bash
ax integrations list --type AGENT -o json
ax integrations get NAME_OR_ID --type AGENT
```

- Pass `--type` with a name: names are unique only per type. An ID works without it.
- `--type` accepts `LLM`, `AGENT`, `EVALUATOR`. Remote evaluators take an existing `EVALUATOR` integration ID as `--integration-id`.
- For an agent with a known name, `get` is the direct path; `list` pages 15 items by default and is for browsing.

## Registering an agent endpoint

Required inputs: `--name`, `--endpoint` (HTTPS), `--input-schema` (JSON Schema Draft-07 for the request body, inline JSON or a file path).

```bash
ax integrations create agent --name my-agent --endpoint https://agent.example.com/run \
  --input-schema ./schema.json --request-presets ./presets.json
```

- Pass secrets through `--headers` as a JSON object or file; `--headers null` clears them on update.
- Presets are named sample requests, supplied as a JSON array or file.

## Updating

`ax integrations update agent NAME_OR_ID ...` changes only the flags passed. Collection fields (`--headers`, `--request-presets`, `--scopings`) replace the whole existing value, so send the full desired set. Request presets match by name.

## Deleting

`ax integrations delete` is irreversible. Confirm the target with `get` first and pass `--force` only for non-interactive runs.
