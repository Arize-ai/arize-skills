---
name: arize-integrations
description: Looks up, creates, updates, and deletes Arize integrations of every type (LLM, AGENT, EVALUATOR) with `ax integrations`, and wires integration IDs into other commands such as remote evaluators. Covers agent integrations for customer-hosted HTTPS endpoints, evaluator integrations, scopings, and type-qualified name lookups. Use when the user mentions an agent integration, evaluator integration, remote evaluator endpoint, list integrations, integration scopings, or finding an integration ID.
metadata:
  author: arize
  version: "1.0"
compatibility: Requires the ax CLI (≥ 0.44.0) and a configured Arize profile.
---

# Arize Integrations

`ax integrations` manages every integration type in one command group. Integration types are `LLM` (provider credentials), `AGENT` (a customer-hosted agent behind an HTTPS endpoint), and `EVALUATOR` (a customer-hosted endpoint that remote evaluators call).

If `ax` is missing or older than 0.44.0, run `ax upgrade`, or install the `arize-ax-cli` package. If a command reports no active profile, create one with `ax profiles create`.

For creating or rotating LLM provider credentials (`ax integrations create llm <provider>` / `update llm <provider>`), use the **arize-ai-provider-integration** skill. This skill covers the cross-type commands and AGENT/EVALUATOR integrations.

## Look up an integration (scriptable path)

Use `get` whenever the name or ID is known; `list` is for human browsing.

- By ID: `ax integrations get INT_ID -o json` — the ID alone is enough.
- By name: `ax integrations get NAME --type AGENT -o json` (or `--type LLM` / `--type EVALUATOR`). Names are unique only per type, so always pass `--type` with a name. AGENT and EVALUATOR integrations share one name space, so a name used by one is unavailable to the other.
- `--space` on `get`, `list`, `delete`, and `update` is a visibility filter, not an address; it narrows to integrations scoped to that space. Omit it when the integration is account-wide and the lookup returns nothing with it.

The `-o json` record carries `id`, `type`, `name`, `description`, `scopings`, `config`, and timestamps. Read `id` to pass the integration to other commands.

## Browse with `list`

- Without `--type`, `list` returns one merged list of all types, each item carrying its `type`. Pass `--type` to restrict it.
- `--limit` defaults to 15; page with `--cursor`. An agent should filter (`--type`, `--name` substring, `--provider`) rather than page.
- `--provider` filters LLM integrations only. Azure OpenAI and the Decision Judge providers (TypeSafe AI, Perplexity, Cloudflare) appear only when `--provider` names them explicitly, so an unfiltered list can look as if they are missing.
- The `--type` help text mentions only LLM and AGENT, but `EVALUATOR` is accepted.

## Agent integrations

Run `ax integrations create agent --help` for the current flags. Sequencing and gotchas:

1. Write the request-body JSON Schema (Draft-07) to a file first; `--input-schema` accepts a JSON object or a file path. Arize calls the `--endpoint` (HTTPS) with bodies matching this schema when replaying.
2. `--request-presets` is a JSON array of `{"name", "description", "config"}` objects. `config` is a partial request body validated against the input schema with `required` dropped; preset names must be unique within the integration.
3. `--headers` takes a JSON object or file. Keep secrets out of the chat transcript: write the header file from an environment variable, or have the user run the command.

`ax integrations update agent NAME_OR_ID` changes only the flags passed. `--headers`, `--request-presets`, and `--scopings` replace the whole stored collection, so fetch the current record with `get -o json`, merge locally, then pass the full collection. Pass `--headers null` to clear headers. Presets in an update are matched by name.

## Evaluator integrations and remote evaluators

`ax evaluators create-evaluator remote --integration-id INT_ID` requires the ID of an existing `EVALUATOR` integration (Enterprise accounts). `ax integrations create` offers only `llm` and `agent` subcommands; the remote-evaluator help text mentions `ax integrations create --type EVALUATOR`, and that option is rejected. Find an existing one with `ax integrations get NAME --type EVALUATOR -o json`; when none exists, have the user create the evaluator integration in the Arize UI, then fetch its `id`. See the **arize-evaluator** skill for evaluator creation.

LLM-as-a-judge template evaluators take an LLM integration ID through `--ai-integration-id`; look it up with `--type LLM`.

## Scopings

`--scopings` (on create and update for both agent and LLM) is a JSON array of `{"organization_id", "space_id"}` objects with base64 IDs. A null `space_id` scopes to the whole organization; both null, or an empty array, means account-wide. Every write replaces all existing scopings, so include the ones to keep.

## Delete

`ax integrations delete NAME_OR_ID` is irreversible and prompts for confirmation, which blocks a non-interactive agent. Confirm the target with `get` first, confirm with the user, then pass `--force`. Pass `--type` when deleting by name. Check that no evaluator still references the integration ID before deleting it.

## Failure modes

| Symptom | Action |
|---|---|
| Name lookup fails or hits the wrong integration | Add `--type`; names are unique only per type |
| `get`/`list` returns nothing with `--space` | Retry without `--space`; the integration may be scoped elsewhere or account-wide |
| `update llm <provider>` says the integration uses a different provider | Run `ax integrations get NAME --type LLM -o json`, then use that provider's subcommand |
| `No such option: --type` on `create` | Choose the subcommand: `create agent` or `create llm <provider>` |
| Collection field lost after update | `--headers`/`--request-presets`/`--scopings` replace; resend the full set |

## Worked example: register an agent and confirm its ID

```bash
cat > /tmp/agent-schema.json <<'EOF'
{"$schema": "http://json-schema.org/draft-07/schema#", "type": "object",
 "properties": {"question": {"type": "string"}}, "required": ["question"]}
EOF
printf '{"Authorization": "Bearer %s"}' "$AGENT_TOKEN" > /tmp/agent-headers.json

ax integrations create agent \
  --name support-agent \
  --endpoint https://agent.example.com/invoke \
  --input-schema /tmp/agent-schema.json \
  --headers /tmp/agent-headers.json \
  --request-presets '[{"name": "smoke", "config": {"question": "ping"}}]' \
  -o json

ax integrations get support-agent --type AGENT -o json   # read .id
rm /tmp/agent-headers.json
```

## Related Skills

- **arize-ai-provider-integration**: create and rotate LLM provider credentials.
- **arize-evaluator**: create template and remote evaluators that consume integration IDs.
