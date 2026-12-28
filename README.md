<div align="center">

# Towards Industrial Anomaly Cognition
### A Large-Scale Knowledge Benchmark, Challenges, and Baselines

**Submitted to IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)**

**Zekai Zhang · Qinghui Chen · Da Chen · Gang Li · Changlin Bian · Yunlong Liu · Tao Zhou · Cong Liu · Jinglin Zhang* · Cong Bai · Shengyong Chen · Laurent D. Cohen**

Shandong University · CEREMADE, University Paris Dauphine, PSL Research University, CNRS · Shandong Computer Science Center, Qilu University of Technology · NOVA Information Management School, Nova University of Lisbon · Zhejiang University of Technology · Tianjin University of Technology

<sub>* Corresponding author · Jinglin Zhang</sub>

[**Live demo ↗**](https://huggingface.co/spaces/ZZk12138/ADSeeker-OpenQA) &nbsp;|&nbsp; [Project page](https://hellozzk.github.io/MMIK-400K/) &nbsp;|&nbsp; <a href="https://huggingface.co/datasets/ZZk12138/MMIK-400K-IAC"><img src="assets/brand/huggingface.svg" width="18" height="17" alt="Hugging Face"> MMIK-400K-IAC dataset</a> &nbsp;|&nbsp; <a href="#model-weights"><img src="assets/brand/huggingface.svg" width="18" height="17" alt="Hugging Face"> Model weights</a> &nbsp;|&nbsp; [Visual examples](#visual-examples) &nbsp;|&nbsp; [Results](#results)

<p>
  <a href="https://huggingface.co/spaces/ZZk12138/ADSeeker-OpenQA"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Try%20ADSeeker-Live%20Demo-5262d8?style=for-the-badge" alt="Try ADSeeker live on Hugging Face"></a>
</p>

**Upload an image. Retrieve a normal reference. Explore the anomaly.**<br>
[**Launch the interactive demo →**](https://huggingface.co/spaces/ZZk12138/ADSeeker-OpenQA) · [How to use](#online-demo)

</div>

> **Training set correction** We previously uploaded the wrong training set. The corrected training counts match Table 3 of the paper. Please download the current indexes and image archives together. [Dataset and download instructions ↓](#mmik-400k-iac-dataset)
>
> **训练集更正** 此前误传的训练集已更正。三项任务的训练统计与论文表 3 一致。请重新下载配套索引和图片包。

> **重要使用声明**
> **使用本数据集发表论文或用于商业用途前，必须联系 [2673679261@qq.com](mailto:2673679261@qq.com) 并签署相关开源声明。未经许可使用者，我们将追究盗用责任。**
>
> **IMPORTANT USAGE NOTICE**
> **Before using this dataset in a research publication or for commercial purposes, you must contact [2673679261@qq.com](mailto:2673679261@qq.com) and sign the relevant open-source declaration. Unauthorized use may result in action to pursue liability for misappropriation.**

## MMIK-400K-IAC dataset

[Dataset card and loading examples](https://huggingface.co/datasets/ZZk12138/MMIK-400K-IAC) · [Browse files](https://huggingface.co/datasets/ZZk12138/MMIK-400K-IAC/tree/main) · [Archive checksums](https://huggingface.co/datasets/ZZk12138/MMIK-400K-IAC/blob/main/archives/manifest.json)

The public IAC subset covers **32 industrial product categories**. It contains **64,167 target image paths**, **7,722 masks** and **19,202 normal reference files**. The full benchmark also includes a separate SKU pretraining split.

| Task | Training | Test | Indexes |
| --- | ---: | ---: | --- |
| ClosedQA | 233,870 questions | 98,730 questions | `ClosedQA/Closed_train.json` · `ClosedQA/Closed_test.json` |
| OpenQA | 100,230 questions | 32,910 questions | `OpenQA/openqa_train.jsonl` · `OpenQA/openqa_test.jsonl` |
| Anomaly detection | 31,744 images | 8,791 images | `AnomalyDetection/train.json` · `AnomalyDetection/test.json` |

Both QA tasks use **33,410** training images and **10,970** test images. ClosedQA has seven questions per training image and nine per test image. OpenQA has three per image in both splits.

### Download and extract

Run these commands from a clean directory with Python 3.12 or later.

```bash
python -m pip install -U huggingface_hub pillow
hf download ZZk12138/MMIK-400K-IAC --repo-type dataset --local-dir MMIK-400K-IAC
cd MMIK-400K-IAC
```

```python
import tarfile
from pathlib import Path

for path in sorted(Path("archives").glob("*.tar")):
    with tarfile.open(path) as archive:
        archive.extractall(".", filter="data")
```

The 65 archives extract into `train/`, `test/` and `test_references/`. For Image-RAG, match each QA test image to `query_image` in `irag_test_candidates.jsonl`. Each row pairs eight `candidate_ids` with eight reference paths in `source_templates`, in order. The IDs start with `MMIK-400K-IAC__`.

### Evaluation

**ClosedQA.** Select the paper’s seven tasks by type. This yields **76,790** test questions. Compute accuracy for each type and take the mean of the seven accuracies.

```python
import json
from pathlib import Path

records = json.loads(Path("ClosedQA/Closed_test.json").read_text(encoding="utf-8"))
questions = [
    (image, q) for image, row in records.items() for q in row["conversation"]
    if q["type"] not in {"Object Structure", "Object Details"}
]
assert len(questions) == 76_790
```

In ClosedQA, the anomaly detection question has two choices in training and four in testing. Table 7 reports a 50% chance baseline for that task. Uniform guessing among the four published test choices gives 25%.

**Anomaly detection.** The public test index contains 3,845 normal and **4,946 anomalous** images. Table 3 lists 5,970 anomalous test images. Use the 8,791 records in `AnomalyDetection/test.json` when reporting results for this release.

## Online demo

### Try ADSeeker in your browser

**[Open the live demo on Hugging Face →](https://huggingface.co/spaces/ZZk12138/ADSeeker-OpenQA)** — no installation or local GPU required.

<p align="center"><a href="https://huggingface.co/spaces/ZZk12138/ADSeeker-OpenQA"><img src="assets/showcase/adseeker_live_demo.png" alt="English ADSeeker interface with image upload, normal reference, anomaly heatmap, and question answering" width="90%"></a></p>

1. **Choose an image.** Upload a PNG/JPG image (up to 20 MB), or click one of the 20 inspection examples.
2. **Select the object category.** Choose the category matching your image so Image-RAG can search its normal reference candidates. Selecting an example sets its category automatically.
3. **Ask a question.** Enter your question, or use **Normal appearance**, **Describe anomaly**, or **Impact & advice**.
4. **Click Analyze image.** The app retrieves a normal reference with **ColQwen + GMM**, generates an **ADAgent anomaly heatmap**, and supplies the reference, heatmap, and query image to the **OpenQA Qwen3-VL-4B model**.
5. **Explore the answer.** View the retrieved reference, heatmap overlay, and generated explanation. Change the question to inspect another aspect, or select **Clear** to start again.

**Example question** “Describe the visible anomaly and how it differs from a normal appearance.”

The live demo covers **32 product categories** and uses **eight normal candidates per category**. In the released benchmark, each test image has its own list of eight candidates in `irag_test_candidates.jsonl`.

**Availability.** Hugging Face ZeroGPU can put the Space to sleep after 48 hours of inactivity. Open the demo and wait for the controls to load. GPU queues, usage quotas and the first request for a category can add waiting time. The public Space contains the launcher. The inference engine and supporting resources remain private.

## Abstract

Industrial inspection is moving from detecting unusual regions to explaining anomalies and making informed decisions. Existing benchmarks often separate detection, closed questions, and open reasoning. Existing multimodal methods can also use normal references without checking whether they match the query. We introduce **MMIK-400K**, a benchmark that connects scene knowledge pretraining, anomaly understanding, and open-ended cognition, and **ADSeeker++**, a baseline that combines two complementary sources of evidence. **ADExpert++** learns normal-to-anomaly relations within the query image. **Image-RAG** selects a relevant normal image by modeling its similarity and distribution among the query's candidate references. A vision-language model brings those signals together to answer inspection questions.

<p align="center"><img src="assets/figures/paper_fig1_comparison.png" alt="Figure 1: MMIK-400K and ADSeeker++ compared with earlier benchmarks and methods" width="75%"></p>
<p align="center"><sub>Figure 1 · MMIK-400K connects inspection tasks. ADSeeker++ combines internal and external visual knowledge.</sub></p>

## Contributions

- **MMIK-400K** includes 432,367 industrial images across 429 anomaly categories, with 1,841,232 ClosedQA pairs and 133,140 OpenQA pairs. These totals include SKU pretraining.
- **ADSeeker++** combines two sources of evidence. ADExpert++ models normal-to-anomaly relations, while Image-RAG retrieves a query-relevant normal reference from the official candidate pool.
- **Evaluation.** We evaluate ClosedQA on MMAD and MMIK-400K, and OpenQA on MMIK-400K.

## Visual examples

Compare the broken bottle rim with the intact rim in the retrieved reference. The heatmap marks the region that ADAgent identifies as anomalous.

| Query · broken bottle rim | Image-RAG · selected normal reference | ADAgent · anomaly heatmap |
| :---: | :---: | :---: |
| <img src="assets/showcase/mmad_bottle_query.png" alt="Bottle with a broken rim" width="260"> | <img src="assets/showcase/mmad_bottle_irag_reference.png" alt="Retrieved normal bottle" width="260"> | <img src="assets/showcase/mmad_bottle_adagent_heatmap.png" alt="ADAgent heatmap of broken bottle" width="260"> |

<sub>Query and reference: [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The heatmap overlay was generated from the query image.</sub>

The [project page](https://hellozzk.github.io/MMIK-400K/) also includes an MMIK-400K asphalt-road example with a retrieved normal image and ADAgent heatmap.

## Method

**ADExpert++** learns how normal features relate to anomalous regions in the query image. It produces a pixel-level anomaly map and an image-level score.

**Image-RAG** uses ColQwen2 to score normal candidates against the query. A Bayesian Gaussian mixture model groups the similarity scores. Kernel density estimation weights the groups, and the most similar candidate in the highest-ranked group becomes the reference.

Qwen3-VL-4B-Instruct combines the question and query image with tokens encoding the reference, anomaly map and anomaly score. The online demo uses the name **ADAgent** for its detector and shows the heatmap as an image.

<p align="center"><img src="assets/figures/paper_fig7_adseeker_overview.png" alt="Figure 7: ADExpert++, Image-RAG, and vision-language reasoning in ADSeeker++" width="100%"></p>
<p align="center"><sub>Figure 7 · ADSeeker++ architecture. Open the image to inspect the high-resolution version.</sub></p>

## MMIK-400K benchmark

The full benchmark combines Scene Knowledge Understanding (SKU) for pretraining with Industrial Anomaly Cognition (IAC) for fine-tuning and evaluation. SKU contains 387,987 images across 334 anomaly categories. IAC covers 44,380 QA images across 95 anomaly categories.

| Paper split | Images | Anomaly categories | ClosedQA pairs | OpenQA pairs |
| --- | ---: | ---: | ---: | ---: |
| SKU | 387,987 | 334 | 1,530,572 | — |
| IAC (seven ClosedQA tasks) | 44,380 | 95 | 310,660 | 133,140 |
| **Full benchmark** | **432,367** | **429** | **1,841,232** | **133,140** |

<p align="center"><img src="assets/figures/paper_fig3_task_paradigms.png" alt="Figure 3: task paradigms of MMIK-400K and prior benchmarks" width="100%"></p>
<p align="center"><sub>Figure 3 · Selected examples of pretraining, ClosedQA and OpenQA tasks from the paper.</sub></p>

<details>
<summary><b>Representative categories and anomaly types</b></summary>

<p align="center"><img src="assets/figures/paper_fig4_mmiK_samples.png" alt="Figure 4: representative MMIK-400K categories and anomalies" width="90%"></p>
<p align="center"><sub>Figure 4 · Representative anomalies from the full MMIK-400K benchmark.</sub></p>

</details>

## Results

Table 10 compares four configurations of Qwen3-VL-4B-Instruct after supervised fine-tuning (SFT). Adding Image-RAG to ADExpert++ raises mean ClosedQA accuracy from 55.68% to 60.76% on MMIK-400K and from 71.34% to 79.69% on MMAD.

| Setting | MMAD ClosedQA | MMIK-400K ClosedQA | ROUGE-L F1 | BERTScore F1 | SBERT cosine | RFC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3-VL-4B (SFT) | 64.87 | 50.36 | 19.74 | 85.62 | 46.83 | 51.28 |
| Image-RAG only | 70.06 | 53.82 | 21.89 | 87.33 | 49.56 | 55.41 |
| ADExpert++ only | 71.34 | 55.68 | 22.38 | 86.84 | 50.65 | 54.82 |
| **Both (ADSeeker++)** | **79.69** | **60.76** | **26.71** | **89.19** | **57.43** | **61.29** |

ClosedQA reports mean accuracy over seven tasks. Each MMIK-400K OpenQA metric is the average across Normal Rule, Deviation and Evidence Decision. RFC stands for Reference Fact Consistency. All scores come from the original study. Values are percentages.

## Resources

| Resource | Availability |
| :--- | :--- |
| [Live demo](https://huggingface.co/spaces/ZZk12138/ADSeeker-OpenQA) | Available |
| [Project page](https://hellozzk.github.io/MMIK-400K/) | Available |
| <img src="assets/brand/huggingface.svg" width="18" height="17" alt="Hugging Face"> [MMIK-400K-IAC dataset](https://huggingface.co/datasets/ZZk12138/MMIK-400K-IAC) | Available |
| [MMAD ClosedQA model weights](https://huggingface.co/ZZk12138/ADSeeker-MMAD-Qwen3-VL-4B-LoRA) | Available |
| [MMIK-400K ClosedQA model weights](https://huggingface.co/ZZk12138/ADSeeker-MMIK-400K-ClosedQA-Qwen3-VL-4B-LoRA) | Available |
| [MMIK-400K OpenQA model weights](https://huggingface.co/ZZk12138/ADSeeker-MMIK-400K-OpenQA-Qwen3-VL-4B-LoRA) | Available |

### Model weights

Each model bundle contains the Qwen3-VL-4B-Instruct base, processor files, and its task-specific LoRA adapter. All three bundles are publicly available.

| Task | Hugging Face weights |
| :--- | :--- |
| MMAD ClosedQA | <img src="assets/brand/huggingface.svg" width="18" height="17" alt="Hugging Face"> [ADSeeker-MMAD-Qwen3-VL-4B-LoRA](https://huggingface.co/ZZk12138/ADSeeker-MMAD-Qwen3-VL-4B-LoRA) |
| MMIK-400K ClosedQA | <img src="assets/brand/huggingface.svg" width="18" height="17" alt="Hugging Face"> [ADSeeker-MMIK-400K-ClosedQA-Qwen3-VL-4B-LoRA](https://huggingface.co/ZZk12138/ADSeeker-MMIK-400K-ClosedQA-Qwen3-VL-4B-LoRA) |
| MMIK-400K OpenQA | <img src="assets/brand/huggingface.svg" width="18" height="17" alt="Hugging Face"> [ADSeeker-MMIK-400K-OpenQA-Qwen3-VL-4B-LoRA](https://huggingface.co/ZZk12138/ADSeeker-MMIK-400K-OpenQA-Qwen3-VL-4B-LoRA) |

See also [ADSeeker (CVPR 2026)](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_ADSeeker_A_Knowledge-Grounded_Reasoning_Framework_for_Industry_Anomaly_Detection_and_CVPR_2026_paper.html). This repository currently publishes research documentation and paper-derived figures. Commands for training and evaluation will be added with the code release.

## Citation

If you use MMIK-400K-IAC, please cite the project manuscript.

```bibtex
@misc{zhang2026towards,
  title={Towards Industrial Anomaly Cognition: A Large-Scale Knowledge Benchmark, Challenges, and Baselines},
  author={Zhang, Zekai and Chen, Qinghui and Chen, Da and Li, Gang and Bian, Changlin and Liu, Yunlong and Zhou, Tao and Liu, Cong and Zhang, Jinglin and Bai, Cong and Chen, Shengyong and Cohen, Laurent D.},
  year={2026}
}
```

### Prior work (CVPR 2026)

```bibtex
@InProceedings{Zhang_2026_CVPR,
  author={Zhang, Kai and Zhang, Zekai and Sun, Xihe and Wang, Anpeng and Nie, Jingmeng and Chen, Qinghui and Hao, Han and Guo, Jianyuan and Zhang, Jinglin},
  title={ADSeeker: A Knowledge-Grounded Reasoning Framework for Industry Anomaly Detection and Reasoning},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  month={June},
  year={2026},
  pages={21379--21388}
}
```

<sub>Figures 1, 3, 4, and 7 are cropped from the manuscript. For questions or corrections, open an [issue](https://github.com/hellozzk/MMIK-400K/issues).</sub>
