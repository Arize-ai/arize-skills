# Arize Evaluator — CLI Command Reference

Full CRUD reference for AI integrations, evaluators (template and code), and tasks. Referenced from `SKILL.md`.


### AI Integrations

AI integrations store the LLM provider credentials the evaluator uses. Check for an existing integration first with `ax ai-integrations list --space SPACE`. If none exists, use the **arize-ai-provider-integration** skill to create one for the needed provider (OpenAI, Anthropic, Azure, Bedrock, Vertex, Gemini, NVIDIA NIM, LiteLLM, Fireworks AI, Together AI, DeepSeek, or custom).

Copy the returned integration ID — it is required for `ax evaluators create-evaluator template --ai-integration-id`.

### Evaluators

```bash
# Get directly by name or ID (--space is required with a name)
ax evaluators get NAME_OR_ID --space SPACE -o json
# Browse (for humans; --name is a substring filter)
ax evaluators list --space SPACE --name "Hallucination"
ax evaluators list-versions NAME_OR_ID --space SPACE
ax evaluators get-version VERSION_ID

# Update metadata only (name, description — not prompt/code)
ax evaluators update NAME_OR_ID \
  --name "New Name" \
  --description "Updated description"

# Delete (permanent — removes all versions)
ax evaluators delete NAME_OR_ID --space SPACE --force
```

#### Template evaluators (LLM-as-judge)

```bash
# Create a template evaluator (LLM-as-judge)
ax evaluators create-evaluator template \
  --name "Answer Correctness" \
  --space SPACE \
  --description "Judges if the model answer is correct" \
  --template-name "correctness" \
  --commit-message "Initial version" \
  --ai-integration-id INT_ID \
  --model-name "gpt-4o" \
  --include-explanations \
  --use-function-calling \
  --classification-choices '{"correct": 1, "incorrect": 0}' \
  --template 'Judge if the response answers the question. Question: {input} Response: {output} Labels: correct, incorrect'

# Create a new template version (for prompt or model changes — versions are immutable)
ax evaluators create-evaluator-version template NAME_OR_ID \
  --space SPACE \
  --commit-message "Added context grounding" \
  --template-name "correctness" \
  --ai-integration-id INT_ID \
  --model-name "gpt-4o" \
  --include-explanations \
  --classification-choices '{"correct": 1, "incorrect": 0}' \
  --template 'Updated prompt with {input}, {output}, {context}'
```

Run `ax evaluators create-evaluator template --help` for the full flag list. `--classification-choices` is optional: omit it only for freeform (non-classification) output.

`ax evaluators list-templates` lists the built-in LLM-as-judge templates. Run it before writing a prompt from scratch for a common metric (hallucination, relevance, correctness) and adapt the closest template's text into `--template`.

#### Code evaluators (deterministic, no LLM)

Code evaluators run without an AI integration — they use deterministic logic (regex, JSON checks, keyword matching, or custom Python). Use them for fast, low-cost checks that don't need language understanding.

**Managed code evaluators** use built-in patterns:

`--variables` is a JSON array of the input column names the check reads (e.g.
`'["output"]'`). Any configuration the managed check needs — a regex pattern, a keyword
list — goes through `--static-params`, not `--variables`.

```bash
# Managed: check output is valid JSON
ax evaluators create-evaluator code \
  --name "JSON Format Check" \
  --space SPACE \
  --commit-message "Initial version" \
  --code-type managed \
  --code-name "json_check" \
  --managed-evaluator JSON_PARSEABLE \
  --variables '["output"]'

# Managed: check output contains required keywords
ax evaluators create-evaluator code \
  --name "Safety Keywords" \
  --space SPACE \
  --commit-message "Initial version" \
  --code-type managed \
  --code-name "safety_keywords" \
  --managed-evaluator CONTAINS_ANY_KEYWORD \
  --variables '["output"]' \
  --static-params '[{"name": "keywords", "type": "STRING_ARRAY", "default_value": ["unsafe", "harmful", "illegal"]}]'
```

Run `ax evaluators create-evaluator code --help` for the accepted `--managed-evaluator` values; pass the value exactly as listed (uppercase).

**Custom Python code evaluators:**

> **CRITICAL — the class contract, not a bare function.** Custom code evaluators run
> server-side as a Python **class that subclasses `CodeEvaluator`** — not a standalone
> `def evaluate(...):` function. Get any of the three things below wrong and the task
> run **cancels in ~3 seconds with `num_successes=0`, `num_errors=0`, `num_skipped=0`** —
> no error is surfaced, it just silently scores nothing.
>
> 1. **Import path.** The sandbox that executes the evaluator requires exactly this
>    import — it is the only path the platform runtime exposes:
>    ```python
>    from arize.experimental.datasets.experiments.evaluators.base import (
>        EvaluationResult,
>        CodeEvaluator,
>    )
>    ```
>    Use it verbatim. A locally-installed `arize` SDK may expose other module paths that
>    import fine on your machine but are absent on the platform, so passing a local test
>    is not proof the import will resolve at run time. Always put imports in `--imports`,
>    never inline in `--code`.
> 2. **Named parameters on `evaluate()`, not just `**kwargs`.** The platform builds the
>    list of mappable variables by introspecting the named keyword parameters of
>    `evaluate()`. `def evaluate(self, **kwargs)` exposes **zero** mappable variables, so
>    the task matches 0 rows and cancels immediately. Name every variable you need
>    explicitly, with a default:
>    ```python
>    def evaluate(self, *, prediction=None, actual=None, **kwargs) -> EvaluationResult:
>        ...
>        return EvaluationResult(label=..., score=..., explanation=...)
>    ```
>    Return `EvaluationResult`, not a bare `dict`. Each named parameter must exactly
>    match an entry in `--variables` and, at the task level, a `column_mappings` key.
> 3. **`--imports` and `--code` are separate.** `--code` must contain **only the class
>    definition** (no `import` statements inside it); all imports go in `--imports`.
>
> If a run still cancels at `0/0/0` after fixing the contract, confirm `num_skipped`
> increments on the next run — that means the platform is now reaching and invoking
> your evaluator (it may still skip rows for unrelated reasons, e.g. missing column data).

Static configuration (thresholds, keyword lists, regex patterns) that should NOT vary
per row goes through `--static-params` and is read inside `evaluate()` as `self.<name>`
— never declare these as named `evaluate()` parameters.

Write the import block and the class to their own files and pass each with `@filepath`.
Loading from files keeps the class readable and avoids shell-quoting mistakes in the
import block — prefer this for anything beyond a trivial evaluator.

`my_evaluator_imports.py`:

```python
import json

from arize.experimental.datasets.experiments.evaluators.base import (
    EvaluationResult,
    CodeEvaluator,
)
```

`my_evaluator.py` (class definition only — no imports):

```python
class JSONSchemaEval(CodeEvaluator):
    def evaluate(self, *, prediction=None, **kwargs) -> EvaluationResult:
        # required_keys is a STRING_ARRAY static param -> a Python list
        required_keys = self.required_keys or []
        try:
            parsed = json.loads(prediction or "")
        except (TypeError, ValueError) as exc:
            return EvaluationResult(
                label="fail",
                score=0.0,
                explanation=f"output is not valid JSON: {exc}",
            )
        if not isinstance(parsed, dict):
            return EvaluationResult(
                label="fail",
                score=0.0,
                explanation="output JSON is not an object",
            )
        missing = [key for key in required_keys if key not in parsed]
        passed = not missing
        return EvaluationResult(
            label="pass" if passed else "fail",
            score=float(passed),
            explanation=(
                "all required keys present"
                if passed
                else f"missing keys: {', '.join(missing)}"
            ),
        )
```

```bash
# Custom Python (recommended): load imports + class from files
ax evaluators create-evaluator code \
  --name "JSON Schema Check" \
  --space SPACE \
  --commit-message "Initial version" \
  --code-type custom \
  --code-name "json_schema_eval" \
  --variables '["prediction"]' \
  --static-params '[{"name": "required_keys", "type": "STRING_ARRAY", "default_value": ["answer", "confidence"]}]' \
  --imports @./my_evaluator_imports.py \
  --code @./my_evaluator.py
```

You *can* inline both blocks instead, single-quoting each so the shell does not
interpolate the Python — but for anything with its own imports or multiple branches
like this, the file-based form above is easier to read and less error-prone:

```bash
# Custom Python (inline): workable, but harder to maintain than the file form
ax evaluators create-evaluator code \
  --name "JSON Schema Check" \
  --space SPACE \
  --commit-message "Initial version" \
  --code-type custom \
  --code-name "json_schema_eval" \
  --variables '["prediction"]' \
  --static-params '[{"name": "required_keys", "type": "STRING_ARRAY", "default_value": ["answer", "confidence"]}]' \
  --imports 'import json

from arize.experimental.datasets.experiments.evaluators.base import (
    EvaluationResult,
    CodeEvaluator,
)' \
  --code 'class JSONSchemaEval(CodeEvaluator):
    def evaluate(self, *, prediction=None, **kwargs) -> EvaluationResult:
        required_keys = self.required_keys or []
        try:
            parsed = json.loads(prediction or "")
        except (TypeError, ValueError) as exc:
            return EvaluationResult(
                label="fail",
                score=0.0,
                explanation=f"output is not valid JSON: {exc}",
            )
        if not isinstance(parsed, dict):
            return EvaluationResult(
                label="fail",
                score=0.0,
                explanation="output JSON is not an object",
            )
        missing = [key for key in required_keys if key not in parsed]
        passed = not missing
        return EvaluationResult(
            label="pass" if passed else "fail",
            score=float(passed),
            explanation=(
                "all required keys present"
                if passed
                else f"missing keys: {', '.join(missing)}"
            ),
        )'
```

```bash
# Create a new version of a code evaluator
ax evaluators create-evaluator-version code NAME_OR_ID \
  --space SPACE \
  --commit-message "Updated regex pattern" \
  --code-type managed \
  --code-name "regex_check" \
  --managed-evaluator MATCHES_REGEX \
  --variables '["output"]' \
  --static-params '[{"name": "pattern", "type": "REGEX", "default_value": "^[A-Z]"}]'
```

Run `ax evaluators create-evaluator code --help` for the full flag list.

#### Decision Judge evaluators

Use `ax evaluators create-evaluator decision-judge` when one span needs several typed judgments (each question is `BOOLEAN`, `CHOICE`, or `SCORE`) instead of one label. Gotchas:

- Spans only, and the feature must be enabled for the account. The task uses `--task-type DECISION_JUDGE_EVALUATION` and requires `--project` (no `--dataset` / `--experiment-ids`).
- `--ai-integration-id` must be an integration whose provider supports Decision Judge. Find one with `ax integrations list --type LLM --provider <provider>`; some Decision Judge providers appear only when `--provider` is set.
- `--state-template` takes `{variable}` placeholders filled from span attributes; `--questions` is a JSON array of 1–64 questions. Both accept `@path` to a file; prefer files over inline JSON.
- `ax evaluators create-evaluator-version decision-judge` replaces the whole configuration, so pass every question the new version should ask, not only the changed ones.

Run `ax evaluators create-evaluator decision-judge --help` for the question schema and flags.

#### Remote evaluators

`ax evaluators create-evaluator remote` and `create-evaluator-version remote` take `--integration-id` for an existing `EVALUATOR` integration (Enterprise accounts). The integration is shared across versions, so changing it affects every version that references it. Run each command's `--help` for flags.

### Tasks

> `PROJECT_NAME`, `DATASET_NAME`, and `evaluator_id` all accept a name or base64 ID.

```bash
# Get directly by name or ID
ax tasks get TASK_ID
# Browse (for humans)
ax tasks list --space SPACE
ax tasks list --project PROJECT_NAME --space SPACE
ax tasks list --dataset DATASET_NAME --space SPACE
ax tasks list --task-type TEMPLATE_EVALUATION   # accepted types: see `ax tasks list --help`

# Create evaluation task (project — continuous)
ax tasks create-evaluation \
  --name "Correctness Monitor" \
  --task-type TEMPLATE_EVALUATION \
  --project PROJECT_NAME --space SPACE \
  --evaluators '[{"evaluator_id": "EVAL_ID", "column_mappings": {"input": "attributes.input.value", "output": "attributes.output.value"}}]' \
  --is-continuous \
  --sampling-rate 0.1

# Create evaluation task (project — one-time / backfill)
ax tasks create-evaluation \
  --name "Correctness Backfill" \
  --task-type TEMPLATE_EVALUATION \
  --project PROJECT_NAME --space SPACE \
  --evaluators '[{"evaluator_id": "EVAL_ID", "column_mappings": {"input": "attributes.input.value", "output": "attributes.output.value"}}]' \
  --no-continuous

# Create evaluation task (experiment / dataset)
# --experiment-ids takes base64 IDs: `ax experiments get EXP_NAME --dataset DATASET_NAME --space SPACE -o json`
ax tasks create-evaluation \
  --name "Experiment Scoring" \
  --task-type TEMPLATE_EVALUATION \
  --dataset DATASET_NAME --space SPACE \
  --experiment-ids "EXP_ID_1,EXP_ID_2" \
  --evaluators '[{"evaluator_id": "EVAL_ID", "column_mappings": {"output": "output"}}]' \
  --no-continuous

# Create run-experiment task (runs an experiment via a task)
ax tasks create-run-experiment \
  --name "GPT-4o Baseline Run" \
  --dataset DATASET_NAME \
  --run-configuration '{"experiment_type": "LLM_GENERATION", "ai_integration_id": "AI_INTEGRATION_ID", "model_name": "gpt-4o", "messages": [{"role": "USER", "content": "{{input}}"}]}' \
  --space SPACE

# Update a task (mutable fields only)
ax tasks update TASK \
  --name "New Task Name" \
  --sampling-rate 0.2 \
  --is-continuous \
  --query-filter "attributes.openinference.span.kind = 'LLM'" \
  --evaluators '[{"evaluator_id": "EVAL_ID", "column_mappings": {"output": "output"}}]'

# Delete a task (irreversible)
ax tasks delete TASK --force

# Trigger a run (project task — use data window)
ax tasks trigger-run TASK_ID \
  --data-start-time "2026-03-20T00:00:00" \
  --data-end-time "2026-03-21T23:59:59" \
  --wait

# Trigger a run (experiment task — use experiment IDs from `ax experiments get`)
ax tasks trigger-run TASK_ID \
  --experiment-ids "EXP_ID_1" \
  --wait

# Monitor
ax tasks list-runs TASK_ID
ax tasks get-run RUN_ID
ax tasks wait-for-run RUN_ID --timeout 300
ax tasks cancel-run RUN_ID --force
```

> **Note:** `ax tasks create` (generic) also works and dispatches by `--task-type`. `create-evaluation` and `create-run-experiment` are dedicated shortcuts with clearer flag validation.

**Time format for trigger-run:** `2026-03-21T09:00:00` — no trailing `Z`.

Run `ax tasks trigger-run --help` for the flag list; flags are task-type specific, and a flag invalid for the task's type raises an error. `ax tasks wait-for-run --help` covers waiting on an existing run.

**Run status guide:**

| Status | Meaning |
|--------|---------|
| `completed`, 0 spans | The eval index lags 1–2 hours — spans ingested recently may not be indexed yet. Shift the window to data at least 2 hours old, or widen the time range to cover more historical data. |
| `cancelled` ~1s | Integration credentials invalid |
| `cancelled` ~3min | Found spans but LLM call failed — check model name or key |
| `completed`, N > 0 | Success — check scores in UI |
