# ProMedical data card

Each UTF-8 JSON Lines file contains one object per line. The [paper](https://aclanthology.org/2026.acl-long.1714.pdf) describes the source collections in Appendix A, Table 4 and the expert review protocol in Section 4.4. The public files contain structured lists and objects, so one call to `json.loads` parses a complete record.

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
```

[`SHA256SUMS`](SHA256SUMS) lists file digests relative to this directory. On systems with GNU coreutils, run `sha256sum -c SHA256SUMS` inside `data/`.

The converter is provided for maintainers with the original export. Readers can use the published JSONL directly.

```sh
python scripts/build_test.py /path/to/promedical_bench.jsonl rebuilt/test.jsonl
```

## Intended use

These data support research on medical language models and reward modeling. Candidate answers include incorrect and potentially unsafe material. Do not use them for patient care or attempt to identify individuals. If you find a privacy concern, report only the case ID or shard and line number, without quoting sensitive text.
