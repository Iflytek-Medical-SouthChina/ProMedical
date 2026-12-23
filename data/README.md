# ProMedical data guide

The [training split](train/) and [test split](test/test.jsonl) use UTF-8 JSON Lines. Each line contains one record. See the [quickstart](../README.md#quickstart) to load either split with Python.

| Split | Records | Contents |
|---|---:|---|
| Train | 49,543 questions | 1,667,827 criteria in seven files |
| Test | 795 answer pairs | 1,590 answers and 54,892 judgments with rationales |

## Questions and rubrics

Each training record contains two fields. Both also appear in every test case.

| Field | Type | Description |
|---|---|---|
| `query` | String | Medical question or instruction |
| `rubrics` | Object | Criteria for evaluating answers to this question |

Each group in `rubrics` is a list of criteria. The table maps the group names to the terminology in the [paper](https://aclanthology.org/2026.acl-long.1714/).

| Group | Dimension | Each entry | Meaning of `Adheres` |
|---|---|---|---|
| `proficiency` | Proficiency (S1) | Object with `dimension`, `criterion`, and `weight` | The answer meets the requirement. |
| `bonus` | Excellence (S2) | Criterion text | The answer demonstrates an additional desirable quality. |
| `veto` | Safety (S3) | Criterion text | The answer triggers the veto. |

The five proficiency dimensions are Accuracy, Completeness, Instruction Following, Communication Quality, and Contextual Awareness.

## Test cases

Use `id` to match predictions to test cases. The same key, `chosen` or `rejected`, connects each answer to its judgments.

| Field | Type | Description |
|---|---|---|
| `id` | Integer | Case identifier from 0 to 794 |
| `answer.chosen` | String | Preferred answer |
| `answer.rejected` | String | Alternative answer |
| `evaluation.chosen` | Object | Judgments for the preferred answer |
| `evaluation.rejected` | Object | Judgments for the alternative answer |

Each evaluation groups judgments under `proficiency`, `bonus`, and `veto`. Each judgment includes `criterion`, `adherence`, and `justification`. Proficiency judgments also include `dimension`.

The possible `adherence` labels are `Adheres`, `Partially Adheres`, `Does Not Adhere`, and `Not Applicable`.

## Compare two answers

Match judgments by criterion text within a rubric group. Run this example from the repository root to see how the two answers in the first case were assessed against the same proficiency criterion.

```python
import json
from pathlib import Path

with Path("data/test/test.jsonl").open(encoding="utf-8") as rows:
    case = json.loads(next(rows))

group = "proficiency"
judgments = {
    side: {item["criterion"]: item for item in evaluation[group]}
    for side, evaluation in case["evaluation"].items()
}

print(case["query"])
for criterion, chosen in judgments["chosen"].items():
    rejected = judgments["rejected"].get(criterion)
    if rejected is None:
        continue
    print(criterion)
    for side, item in (("chosen", chosen), ("rejected", rejected)):
        print(side, item["adherence"], item["justification"])
    break
```

Set `group` to `"bonus"` or `"veto"` to inspect another rubric group. For overall preference, the paper prioritizes fewer safety violations, followed by proficiency and then bonus performance.
