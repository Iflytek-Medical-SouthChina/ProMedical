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

### How the training split was built

The converter reads three source streams in order, with 15,000, 18,000 and 17,803 rows. In these streams the field names for bonus and veto were reversed. We checked the mapping against a second export of the first 15,000 questions and the content of the criteria in all three streams. The converter also resolves spelling variants in proficiency keys and dimensions, and parses numeric strings as weights.

| Step | Rows removed |
|---|---:|
| Match a benchmark question after normalization | 757 |
| Additional near matches to benchmark questions | 3 |
| Possible personal identifiers, signatures or personal links | 279 |
| Duplicate normalized training questions | 152 |
| Invalid proficiency weights or outlying weight sums | 69 |
| **Total removed from 50,803 candidates** | **1,260** |

For duplicate detection only, we normalize Unicode (NFKC), fold case, keep alphanumeric characters and remove a common fixed consultation prompt. The query retains its original wording apart from surrounding whitespace. We compare against the original benchmark before masking names. We also reviewed similar questions to catch minor edits. Automated and manual checks can miss sensitive information or paraphrases.

The training set has 218,322 bonus, 975,351 proficiency and 474,154 veto criteria. The release filters require each weight to be in (0, 1] and the per-question sum to be in [0.85, 1.15]. Retained weights are unchanged. Across 6,902 questions the sum differs from one by more than 1e-7. The observed range is 0.87 to 1.11. Use a weighted mean if a unit scale is required.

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

### Release notes

- The two source answers and their evaluations keep their original pairing. The converter standardizes spelling and capitalization of adherence labels, and masks potential names consistently across fields in 16 cases.
- In 55 cases, both the bonus and veto lists were empty in the source rubric. We recovered these lists from the judgments. Where one answer covered more criteria, its list contained all criteria from the other answer.
- A quotation mark error in the rejected answer’s proficiency rationale for ID 609 prevented that evaluation block from parsing. Escaping the inner quotes preserves the wording and recovers six additional comparisons with different labels.
- Section 4.4 reports 3,625 proficiency, 1,650 bonus and 230 veto comparisons (5,505 total). Matching exact criterion text and comparing the parsed labels here yields 3,631, 1,650 and 230 (5,511 total). Omitting only the recovered proficiency block gives the published counts. The release does not identify the original expanded index set.

## Verify the data

Run from the repository root with Python 3.9 or later.

```sh
python scripts/validate_test.py
python scripts/validate_train.py --expected 49543 --expected-test 795
```

[`SHA256SUMS`](SHA256SUMS) lists file digests relative to this directory. On systems with GNU coreutils, run `sha256sum -c SHA256SUMS` inside `data/`.

The conversion scripts are for maintainers with the original exports. The [exclusion list](../scripts/exclusions.txt) uses one-based row numbers across the original three streams in order. Readers can use the published JSONL files directly.

```sh
python scripts/build_test.py /path/to/promedical_bench.jsonl rebuilt/test.jsonl
python scripts/build_train.py --archive /path/to/s2.zip --benchmark /path/to/promedical_bench.jsonl --out rebuilt/train
```

## Intended use

These data support research on medical language models and reward modeling. Candidate answers include incorrect and potentially unsafe material. Do not use them for patient care or attempt to identify individuals. If you find a privacy concern, report only the case ID or shard and line number, without quoting sensitive text.
