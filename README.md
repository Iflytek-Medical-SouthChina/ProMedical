<h1 align="center">ProMedical</h1>

<p align="center"><strong>Hierarchical Fine-Grained Criteria Modeling for Medical LLM Alignment via Explicit Injection</strong></p>
<p align="center">He Geng*, Yangmin Huang*†, Lixian Lai, Qianyun Du†, Hui Chu, Zhiyang He, Jiaxue Hu, Xiaodong Tao<br>
Xunfei Healthcare Technology Co., Ltd.<br>
<sub>* Equal contribution &nbsp; † Corresponding authors</sub></p>

<p align="center">
  <a href="https://aclanthology.org/2026.acl-long.1714/"><img alt="ACL 2026 Long Paper" src="https://img.shields.io/badge/ACL_2026-Long_Paper-244875"></a>
  <a href="https://aclanthology.org/2026.acl-long.1714.pdf"><img alt="Paper PDF" src="https://img.shields.io/badge/Paper-PDF-b13a37"></a>
  <a href="data/train/"><img alt="Training, 49,543 questions" src="https://img.shields.io/badge/Train-49%2C543_questions-4267a0"></a>
  <a href="data/test/"><img alt="ProMedical-Bench, 795 pairs" src="https://img.shields.io/badge/ProMedical--Bench-795_pairs-00796b"></a>
</p>

[![ProMedical overview. A medical instruction has three levels of criteria. Experts adjudicate paired answers against individual criteria.](assets/promedical.png)](https://aclanthology.org/2026.acl-long.1714.pdf#page=1)

**Which answer is better, and why?** ProMedical evaluates medical answers against question-specific criteria. It prioritizes safety, then clinical proficiency, then additional qualities that make an answer especially helpful. Figure 1 above illustrates the framework from the [ACL 2026 paper](https://aclanthology.org/2026.acl-long.1714/).

## Data

| Split | Records | Contents |
|---|---:|---|
| [ProMedical · train](data/train/) | 49,543 | Questions and three groups of rubrics, in seven JSONL shards |
| [ProMedical-Bench · test](data/test/) | 795 | Questions, rubrics, paired answers and expert judgments with rationales |

[Training shards](data/train/) · [Download the test JSONL](https://raw.githubusercontent.com/Iflytek-Medical-SouthChina/ProMedical/main/data/test/test.jsonl) · [Data card](data/README.md) · [Conversion and validation scripts](scripts/) · [Checksums](data/SHA256SUMS)

## Load the data

From the repository root, use Python 3.9 or later. The scripts use the standard library.

```python
import json
from pathlib import Path

def training_examples():
    for path in sorted(Path("data/train").glob("train-*.jsonl")):
        with path.open(encoding="utf-8") as f:
            for line in f:
                yield json.loads(line)

example = next(training_examples())
print(example["query"], example["rubrics"]["bonus"])

with Path("data/test/test.jsonl").open(encoding="utf-8") as f:
    case = json.loads(next(f))

print(case["query"])
for side in ("chosen", "rejected"):
    print(case["answer"][side])
    item = case["evaluation"][side]["proficiency"][0]
    print(item["criterion"], item["adherence"], item["justification"])
```

For blind comparisons, randomize answer order and hide the preference keys and judgments from the model. For a veto rule, **Adheres** means the answer exhibits the prohibited behavior.

## ProMedical-Bench results

Selected accuracies (%) from [Table 1](https://aclanthology.org/2026.acl-long.1714.pdf#page=7). The first three columns measure pairwise choices for individual criteria. Overall accuracy measures the final answer preference.

| Model | Proficiency | Excellence | Safety | Overall |
|---|---:|---:|---:|---:|
| ProMedical-RM-8B (Qwen3) | 90.26 | 92.06 | 87.39 | **86.55** |
| ProMedical-RM-8B (Llama) | 89.65 | 91.25 | 86.10 | 85.40 |
| DeepSeek-R1 | 90.84 | 89.09 | 80.00 | 78.55 |
| GPT-5 | 92.06 | 91.94 | 77.39 | 76.42 |
| Qwen3-8B | 49.74 | 52.24 | 65.64 | 64.30 |

The [data card](data/README.md) explains the difference between the paper’s 5,505 comparisons and the judgments recoverable from this release.

## Citation

If you use these data, please cite the [ACL Anthology publication](https://aclanthology.org/2026.acl-long.1714/).

```bibtex
@inproceedings{geng-etal-2026-promedical,
  title = "{P}ro{M}edical: Hierarchical Fine-Grained Criteria Modeling for Medical {LLM} Alignment via Explicit Injection",
  author = "Geng, He and Huang, Yangmin and Lai, Lixian and Du, Qianyun and Chu, Hui and He, Zhiyang and Hu, Jiaxue and Tao, Xiaodong",
  booktitle = "Proceedings of the 64th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)",
  year = "2026",
  pages = "36955--36994",
  publisher = "Association for Computational Linguistics",
  doi = "10.18653/v1/2026.acl-long.1714",
  url = "https://aclanthology.org/2026.acl-long.1714/"
}
```

**Research use only.** The answers can contain clinical errors. Seek qualified medical advice for decisions about individual care.
