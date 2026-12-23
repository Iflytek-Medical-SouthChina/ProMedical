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

ProMedical evaluates medical answers using question-specific rubrics for safety, clinical proficiency, and excellence.

## Datasets

| Split | Records | Contents |
|---|---:|---|
| [ProMedical-Preference-50k · Train](data/train/) | 49,543 questions | 1,667,827 criteria across seven JSONL files |
| [ProMedical-Bench · Test](data/test/) | 795 answer pairs | 1,590 answers and 54,892 criterion-level judgments with rationales |

[Browse training files](data/train/) · [Download the test set](https://raw.githubusercontent.com/Iflytek-Medical-SouthChina/ProMedical/main/data/test/test.jsonl) · [Field definitions and evaluation examples](data/README.md)

## Quickstart

Clone the repository and run the Python example from its root directory.

```sh
git clone https://github.com/Iflytek-Medical-SouthChina/ProMedical.git
cd ProMedical
```

Each line is a UTF-8 JSON object. The following Python 3 example reads one record at a time using the standard library.

```python
import json
from pathlib import Path

def read_split(split):
    for path in sorted((Path("data") / split).glob("*.jsonl")):
        with path.open(encoding="utf-8") as rows:
            for line in rows:
                yield json.loads(line)

example = next(read_split("train"))
print(example["query"])
for group, rules in example["rubrics"].items():
    print(group, len(rules))

case = next(read_split("test"))
print(case["id"], case["query"])
for side in ("chosen", "rejected"):
    print(side, case["answer"][side])
```

Use `read_split("train")` to iterate over all seven files. For blind evaluation, randomize the order of the two answers and keep the preference labels and judgments hidden from the model.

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

**Research use only.**
