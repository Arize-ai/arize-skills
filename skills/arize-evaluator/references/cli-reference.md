# Arize Evaluator — CLI Contracts and Gotchas

Sequencing, input contracts, and silent-failure modes for integrations, evaluators, and tasks that `--help` does not explain. Referenced from `SKILL.md`. For flags, arguments, and accepted values, run the `--help` command named in each section.

### Integrations

Template and Decision Judge evaluators need an LLM integration holding the judge's provider credentials. Fetch a known integration directly with `ax integrations get NAME_OR_ID --type LLM`; `ax integrations list --type LLM` is for human browsing. When none exists, create one with the **arize-ai-provider-integration** skill. Pass the returned integration ID as `--ai-integration-id`.

Remote evaluators need an `EVALUATOR` integration instead, created with `ax integrations create evaluator` (see the **arize-integrations** skill). `ax integrations list` returns LLM and AGENT integrations by default; pass `--type EVALUATOR` to list evaluator integrations.

### Evaluators

Run `ax evaluators --help` for the subcommand list.

- `ax evaluators get NAME_OR_ID --space SPACE` is the direct lookup; `ax evaluators list` is for human browsing.
- Versions are immutable. `ax evaluators update` changes only name and description; change the prompt, model, or code with `ax evaluators create-evaluator-version <type> NAME_OR_ID`.
- `ax evaluators delete` removes every version permanently.

#### Template evaluators (LLM-as-judge)

The worked create command is in `SKILL.md` Workflow A, Step 4. Run `ax evaluators create-evaluator template --help` (or `create-evaluator-version template --help`) for flags. `--classification-choices` keys must match the label strings in the template exactly; omit it only for freeform (non-classification) output.

#### Code evaluators (deterministic, no LLM)

Code evaluators run without an AI integration — they use deterministic logic (regex, JSON checks, keyword matching, or custom Python). Use them for fast, low-cost checks that don't need language understanding. Run `ax evaluators create-evaluator code --help` for flags and the accepted `--managed-evaluator` values (pass them uppercase, exactly as listed); `create-evaluator-version code` takes the same code flags.

**Managed code evaluators** use built-in checks. `--variables` is a JSON array of the input column names the check reads (e.g. `'["output"]'`). Configuration the check needs — a regex pattern, a keyword list — goes through `--static-params`, not `--variables`:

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
>    Use it verbatim. A locally installed `arize` SDK may expose other module paths that
>    import fine locally but are absent on the platform, so a passing local test
>    does not prove the import resolves at run time. Put imports in `--imports`,
>    never inline in `--code`.
> 2. **Named parameters on `evaluate()`, not just `**kwargs`.** The platform builds the
>    list of mappable variables by introspecting the named keyword parameters of
>    `evaluate()`. `def evaluate(self, **kwargs)` exposes **zero** mappable variables, so
>    the task matches 0 rows and cancels immediately. Name every needed variable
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
> increments on the next run — that means the platform now reaches and invokes
> the evaluator (it may still skip rows for unrelated reasons, e.g. missing column data).

Static configuration (thresholds, keyword lists, regex patterns) that should NOT vary
per row goes through `--static-params` and is read inside `evaluate()` as `self.<name>`
— never declare these as named `evaluate()` parameters.

Write the import block and the class to their own files and pass each with `@filepath`.
Loading from files keeps the class readable and avoids shell-quoting mistakes in the
import block. Inline single-quoted blocks also work, for trivial evaluators only.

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

Run `ax tasks --help` for the subcommand list and `ax tasks <subcommand> --help` for flags. Worked `create-evaluation` and `trigger-run` commands for project and experiment tasks are in `SKILL.md` Workflows A and B.

- `PROJECT_NAME`, `DATASET_NAME`, task, and `evaluator_id` all accept a name or base64 ID. `ax tasks get TASK` is the direct lookup; `ax tasks list` is for human browsing.
- `ax tasks create` (generic) dispatches by `--task-type`; `create-evaluation` and `create-run-experiment` are dedicated forms with clearer flag validation.
- `--experiment-ids` takes base64 IDs from `ax experiments list --space SPACE -o json`.
- `trigger-run` rejects flags that do not match the task's type. For `run_experiment` tasks, `--experiment-name` is required.
- **Time format for trigger-run:** `2026-03-21T09:00:00` — no trailing `Z`.
- `ax tasks delete` is irreversible.

After triggering, follow a run with `ax tasks wait-for-run RUN_ID` (or `trigger-run --wait`), inspect it with `ax tasks get-run RUN_ID`, and stop it with `ax tasks cancel-run RUN_ID --force`.

**Run status guide:**

| Status | Meaning |
|--------|---------|
| `completed`, 0 spans | The eval index lags 1–2 hours — spans ingested recently may not be indexed yet. Shift the window to data at least 2 hours old, or widen the time range to cover more historical data. |
| `cancelled` ~1s | Integration credentials invalid |
| `cancelled` ~3min | Found spans but LLM call failed — check model name or key |
| `completed`, N > 0 | Success — check scores in UI |
