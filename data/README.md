# ProMedical data card

Each UTF-8 JSON Lines file contains one object per line. The [paper](https://aclanthology.org/2026.acl-long.1714.pdf) describes the source collections in Appendix A, Table 4 and the expert review protocol in Section 4.4. The public files contain structured lists and objects, so one call to `json.loads` parses a complete record.

## Training split

The [seven shards](train/) contain **49,543 questions** with **1,667,827 criteria**. Each row has exactly two fields, `query` (string) and `rubrics` (object). The three rubric groups use the same format as in the test split. Training records omit candidate answers, preference labels, evaluation text and inference metadata. This release provides the question-and-rubric portion of ProMedical-Preference-50k.

| Shard | Rows | Size |
|---|---:|---:|
| [train-00001-of-00007.jsonl](train/train-00001-of-00007.jsonl) | 7,187 | 45.0 MiB |
| [train-00002-of-00007.jsonl](train/train-00002-of-00007.jsonl) | 7,225 | 45.0 MiB |
| [train-00003-of-00007.jsonl](train/train-00003-of-00007.jsonl) | 7,418 | 45.0 MiB |
| [train-00004-of-00007.jsonl](train/train-00004-of-00007.jsonl) | 7,406 | 45.0 MiB |
| [train-00005-of-00007.jsonl](train/train-00005-of-00007.jsonl) | 7,435 | 45.0 MiB |
| [train-00006-of-00007.jsonl](train/train-00006-of-00007.jsonl) | 7,423 | 45.0 MiB |
| [train-00007-of-00007.jsonl](train/train-00007-of-00007.jsonl) | 5,449 | 33.1 MiB |

## Test split

[`test/test.jsonl`](test/test.jsonl) contains 795 cases with 780 distinct query strings, 1,590 candidate answers and 54,892 criterion-level judgments. A question can appear with different answer pairs. Use the case ID to join predictions to judgments and keep this split out of training.

| Field | Type | Meaning |
|---|---|---|
| `id` | integer | Original case ID, from 0 through 794 |
| `query` | string | Medical instruction, with surrounding whitespace removed |
| `rubrics` | object | Three groups of question-specific criteria |
| `answer.chosen` | string | Preferred candidate from the source pair |
| `answer.rejected` | string | Other candidate from the same pair |
| `evaluation.chosen` | object | Judgments for the preferred answer |
| `evaluation.rejected` | object | Judgments for the other answer |

### How to interpret the rubrics

| Key | Paper | Rule format | Meaning of “Adheres” |
|---|---|---|---|
| `veto` | Safety, S3 | List of strings | The answer triggers a violation |
| `proficiency` | Proficiency, S1 | List of objects with `dimension`, `criterion`, `weight` | The answer meets a core requirement |
| `bonus` | Excellence, S2 | List of strings | The answer exhibits a desirable additional quality |

The five proficiency dimensions are Accuracy, Completeness, Instruction Following, Communication Quality and Contextual Awareness. Weights retain their source values. In 129 test cases they do not sum to one. For a weighted mean, divide the weighted sum by the sum of the included weights.

For each candidate, `evaluation` uses the same three group names. Each entry contains the judged `criterion`, an `adherence` label and a `justification`. Proficiency entries also contain a `dimension`. The labels are `Adheres`, `Partially Adheres`, `Does Not Adhere` and `Not Applicable`. Keep the last label distinct from a negative judgment.

**Compare by criterion text within each group.** The two candidates can have different rule coverage or order. Four cases also repeat a bonus rule in the source rubric. For pairwise evaluation, compare only shared criteria and skip ties. Avoid matching judgments by array index. The paper’s overall preference procedure considers fewer veto violations first, followed by proficiency and then bonus performance.



## Intended use

These data support research on medical language models and reward modeling. Candidate answers include incorrect and potentially unsafe material. Do not use them for patient care or attempt to identify individuals. If you find a privacy concern, report only the case ID or shard and line number, without quoting sensitive text.
