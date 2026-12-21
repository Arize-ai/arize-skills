# Arize Evaluator — CLI Gotchas and Contracts

Behavior that `--help` does not cover for integrations, evaluators, and tasks. Referenced from `SKILL.md`. For flags, run `ax evaluators <sub> --help`, `ax evaluators create-evaluator <template|code|remote|decision-judge> --help`, and `ax tasks <sub> --help`.

### Integrations

LLM-as-judge evaluators use an LLM integration's credentials. Check for one with `ax integrations list --type LLM --space SPACE -o json` (the default list mixes LLM and AGENT integrations; remote evaluator integrations appear only with `--type EVALUATOR`). If none exists, use the **arize-ai-provider-integration** skill to create one.

Copy the returned integration ID — it is required for `ax evaluators create-evaluator template --ai-integration-id`.

### Evaluators

- `ax evaluators get NAME_OR_ID --space SPACE -o json` fetches directly; `--space` is required with a name. `ax evaluators list` is for human browsing.
- `ax evaluators update` changes only name and description. Prompt, model, or code changes go through `ax evaluators create-evaluator-version <template|code>`, which creates a new immutable version.
- `ax evaluators delete` removes every version.

#### Code evaluators (deterministic, no LLM)

Code evaluators run without an AI integration — they use deterministic logic (regex, JSON checks, keyword matching, or custom Python). Use them for fast, low-cost checks that don't need language understanding. Run them with a task of `--task-type CODE_EVALUATION`.

`--variables` is a JSON array of the input column names the check reads (e.g.
`'["output"]'`). Any configuration the check needs — a regex pattern, a keyword
list, a threshold — goes through `--static-params`, not `--variables`:

```bash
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
import block. When inlining instead, single-quote each block so the shell does not
interpolate the Python.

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

### Tasks

- `--project`, `--dataset`, and `evaluator_id` accept a name or base64 ID; `--experiment-ids` takes base64 IDs from `ax experiments list --space SPACE -o json`.
- Match `--task-type` to the evaluators in the task: `TEMPLATE_EVALUATION` for template evaluators, `CODE_EVALUATION` for code evaluators, `DECISION_JUDGE_EVALUATION` for Decision Judge evaluators (project tasks only).
- Span-shape tasks filter with `--query-filter` and map variables with `column_mappings`. Trace/session tasks can instead declare `--query-filters` (1–5 named filters, mutually exclusive with `--query-filter`) plus `--expression` over their ids (e.g. `"A AND B"`, required once two or more filters are declared); each evaluator entry then maps variables with `query_mappings` instead of `column_mappings`. `ax tasks create-evaluation --help` shows both JSON shapes.
- `ax tasks create` (generic) dispatches by `--task-type`; `create-evaluation` and `create-run-experiment` are dedicated shortcuts with clearer flag validation. For `run_experiment` tasks, `trigger-run` requires `--experiment-name`.
- `ax tasks update` changes only mutable fields; `ax tasks delete` is irreversible.
- **Time format for trigger-run:** `2026-03-21T09:00:00` — no trailing `Z`.
- Monitor with `ax tasks list-runs TASK_ID`, `ax tasks get-run RUN_ID`, or block with `ax tasks wait-for-run RUN_ID`; stop a pending/running run with `ax tasks cancel-run RUN_ID --force`.

**Run status guide:**

| Status | Meaning |
|--------|---------|
| `completed`, 0 spans | The eval index lags 1–2 hours — spans ingested recently may not be indexed yet. Shift the window to data at least 2 hours old, or widen the time range to cover more historical data. |
| `cancelled` ~1s | Integration credentials invalid |
| `cancelled` ~3min | Found spans but LLM call failed — check model name or key |
| `completed`, N > 0 | Success — check scores in UI |
