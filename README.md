# RealWorldCounting

**A challenging benchmark for question-conditioned counting in real-world images.**

[简体中文](README.zh-CN.md) · [Overview](#overview) · [Results](#results) · [Examples](#examples) · [Dataset](#dataset-at-a-glance) · [Evaluation](#evaluation-protocol)

> **Pre-release:** This repository draft introduces the complete 1,541-question benchmark. The dataset download, standalone evaluation package, paper link, and licenses will be announced with the public release. The images below are documentation previews, not an evaluation image archive.

For dataset access, evaluation materials, or other questions, please email [2864147900@qq.com](mailto:2864147900@qq.com).

## Overview

RealWorldCounting evaluates whether a vision-language model can identify **what a question asks it to count**, distinguish the relevant instances in a real image, and return the **exact count**.

The task is often more demanding than recognizing a category and estimating its abundance. A question may specify a color or material, restrict attention to a particular part of an image, identify objects relative to another object, or exclude visually similar distractors. The model must satisfy those conditions while avoiding missed instances and double counting.

The benchmark contains **1,541 image–question pairs**, with one image per question and an integer reference answer. Questions are in Chinese and English. Images include everyday objects, jewelry, food, people, animals, street scenes, buildings, and road structures. These are examples of the visual content, not an annotated category taxonomy.

RealWorldCounting is intended for studying:

- **Exact visual enumeration:** locating and counting individual instances rather than estimating a quantity.
- **Conditional counting:** following appearance, region, relation, and exclusion constraints in the question.
- **Fine-grained perception:** resolving small objects and repeated visual patterns.
- **Counting reliability:** understanding omissions, duplicates, and confusion about the unit being counted.

![Eight examples of counting units, target selection, and visual conditions in RealWorldCounting](assets/taxonomy.png)

## Results

The table shows [exact-count accuracy](#evaluation-protocol) on RealWorldCounting for 13 frontier vision-language models, ordered from highest to lowest.

| Model | Accuracy (%) |
|---|---:|
| **Doubao-Seed-2.0-mini** | **37.9** |
| Qwen3.5-Plus | 35.4 |
| Gemini-3-Flash | 34.6 |
| Qwen3.5-Flash | 22.0 |
| Gemini-2.5-Pro | 19.2 |
| Grok-4.5 | 19.0 |
| Claude-Opus-4.8 | 17.8 |
| Grok-4.3 | 14.9 |
| Claude-Opus-4.6 | 13.8 |
| Kimi-K2.5 | 13.4 |
| Claude-Opus-4.7 | 13.4 |
| Kimi-K2.6 | 12.9 |
| DeepSeek-V4-Flash-Vision | 11.2 |

## Why this benchmark is challenging

| Challenge | What a model needs to do |
|---|---|
| Small or crowded targets | Separate nearby instances and retain small details during image processing. |
| Similar-looking distractors | Count only objects matching the requested properties. |
| Spatially restricted questions | Select a row, region, side, or interval relative to an anchor before counting. |
| Part–whole ambiguity | Distinguish beads from bracelets, individual panels from a whole door, or structures from their components. |
| Occlusion and image boundaries | Interpret the requested visibility criterion consistently. |
| Repetition | Keep track of already counted instances without skipping or counting one twice. |

These challenge types describe observed questions; the current benchmark does not provide per-question challenge labels.

## Examples

The examples below are actual records from the full benchmark. Answers are the reference labels. Documentation previews are resized without cropping; evaluation should use the released evaluation images.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/attribute_and_region.jpg" width="430" alt="Bracelet with beads of different colors, illustrating attribute and region-conditioned counting." />
      <p><strong>Attribute + region selection</strong><br />
      How many dark-toned beads (ranging from grey to black) are situated on the lower arc of the bracelet between the two translucent yellow beads?<br />
      <strong>Answer: 8</strong></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/small_objects.jpg" width="430" alt="Small insect bodies on a light-colored floor, illustrating small-object counting." />
      <p><strong>Small objects</strong><br />
      How many individual insect bodies are visible on the light-colored floor surface?<br />
      <strong>Answer: 12</strong></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/scene_structures.jpg" width="430" alt="A glass-roofed entrance with inclined white support columns." />
      <p><strong>Structures in a scene</strong><br />
      图中可以看到多少根倾斜的支撑玻璃顶的白色支撑柱？<br />
      <em>English translation for this README:</em> How many inclined white columns supporting the glass roof are visible in the image?<br />
      <strong>Answer: 8</strong></p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/spatial_selection.jpg" width="430" alt="A group photograph with a commemorative banner, illustrating counting within a specified row and region." />
      <p><strong>Spatial selection</strong><br />
      How many individuals are standing in the front-most row to the left of the large commemorative banner?<br />
      <strong>Answer: 5</strong></p>
    </td>
  </tr>
</table>

## Dataset at a glance

The following statistics were computed from the current complete evaluation file.

| Property | Value |
|---|---:|
| Image–question pairs | **1,541** |
| Distinct question IDs | 1,541 |
| Images per question | 1 |
| Distinct image references | 1,541 |
| Chinese questions | 839 (54.45%) |
| English questions | 702 (45.55%) |
| Reference answer type | Integer |
| Minimum / maximum reference count | 1 / 36 |
| Median reference count | 7 |
| Mean reference count | 8.61 |
| Multiple-choice options | None |
| Object boxes, points, or masks in the evaluation records | Not provided |

Language counts use the preparation pipeline's convention: questions containing Chinese characters are grouped as Chinese; the remaining questions are grouped as English. The benchmark is not a collection of paired translations. Distinct image references do not imply a verified absence of visually similar scenes.

### Count distribution

| Reference count | Questions | Share |
|---|---:|---:|
| 1–5 | 501 | 32.51% |
| 6–10 | 607 | 39.39% |
| 11–15 | 268 | 17.39% |
| 16–20 | 114 | 7.40% |
| 21–36 | 51 | 3.31% |
| **Total** | **1,541** | **100.00%** |

The full count histogram and example metadata are in [dataset_statistics.json](dataset_statistics.json).

## Dataset construction

The available preparation code and archived screening records establish the following workflow:

1. **Human review of counting QA.** The annotation workflow lets reviewers accept a question–answer pair, revise its question and answer, or invalidate it. Conversion code uses the revised fields when a correction is recorded and omits invalidated items.
2. **Image cleanup and task formatting.** Preparation code includes perceptual-hash image deduplication and converts reviewed items to an image-plus-question format with an integer answer. It adds a language-appropriate instruction requesting a final answer in `\boxed{}`.
3. **Difficulty screening.** The archived screening pool contains 7,486 items, each with eight recorded candidate responses. The 1,541 benchmark items exactly match the items with zero recorded screening accuracy in that pool.
4. **Evaluation packaging.** The selected items are represented by stable question IDs, image references, question text, and reference answers, using the `realworld_counting` task identifier.

**What the screening result means:** these items were difficult for the particular screening run. It does not mean that every model fails on them or that zero accuracy is an expected benchmark result. The screening model identifier, generation settings, and final selection provenance will be documented with the release.

The benchmark deliberately emphasizes hard cases. Its accuracy should not be interpreted as an unbiased estimate of counting performance on all natural images.

## Task definition

For image $I$ and question $q$, a model predicts an integer count $\hat n$ to match the reference count $n$.

The model must follow the **unit and scope specified in the question**. For example, counting individual beads is different from counting bracelets, and counting people in a specified row is different from counting everyone in the image. Do not infer the answer by counting all objects from a broad category while ignoring the question's constraints.

### Prompt and answer format

Preserve the benchmark's original question language and evaluation prompt. The supplied instruction requests the final count in a LaTeX box:

```text
Please reason step by step and put the final answer in \boxed{}
```

The corresponding Chinese instruction is:

```text
请逐步推理，并将最终答案置于 \boxed{} 中。
```

An unambiguous final response is:

```text
\boxed{8}
```

The answer metric evaluates the final count. It does not award points for explanation length or the visual quality of intermediate annotations.

## Data format

The evaluation file uses JSON Lines with one question per line. The example below uses a placeholder ID and a relative image path.

```json
{
  "question_id": "example",
  "task": "realworld_counting",
  "tags": "realworld_counting",
  "prompt": [
    [
      {"image": "images/example.png"},
      {"text": "图中可以看到多少根倾斜的支撑玻璃顶的白色支撑柱？请逐步推理，并将最终答案置于 \\boxed{} 中。"}
    ]
  ],
  "annotation": {
    "index": "example",
    "answer": "8",
    "question": "图中可以看到多少根倾斜的支撑玻璃顶的白色支撑柱？",
    "objects": [],
    "categories": [],
    "is_focused": false
  },
  "source": "realworld_counting"
}
```

| Field | Meaning |
|---|---|
| `question_id` | Identifier used to align questions and predictions. Treat it as an opaque ID. |
| `task` | Evaluation task identifier: `realworld_counting`. |
| `prompt` | List of turns; each turn contains image and text parts. Use this prompt for evaluation. |
| `annotation.answer` | Reference integer, stored as a string. Keep this out of model input. |
| `annotation.question` | Question metadata; in some records it also retains the answer-format suffix. |
| `annotation.objects`, `annotation.categories` | Empty compatibility fields in this snapshot, not instance or category annotations. |
| `annotation.is_focused` | Compatibility field, uniformly `false` in this snapshot; it is not a difficulty label. |
| `tags`, `source` | Dataset routing metadata. |

**RealWorldCounting and CountQA are separate datasets** that share a counting scorer.

### Reading a release file

After the dataset is released, the following standard-library snippet can read its evaluation JSONL. `data/realworld_counting.jsonl` is an illustrative local filename; use the path of the downloaded release.

```python
import json
from pathlib import Path

dataset_path = Path("data/realworld_counting.jsonl")
with dataset_path.open(encoding="utf-8") as f:
    samples = [json.loads(line) for line in f if line.strip()]

assert len(samples) == 1541
assert len({sample["question_id"] for sample in samples}) == 1541

sample = samples[0]
parts = sample["prompt"][0]
image_ref = next(part["image"] for part in parts if "image" in part)
question = "\n".join(part["text"] for part in parts if "text" in part)

print(sample["question_id"])
print(image_ref)
print(question)
# Send only the image and prompt text to the model, not sample["annotation"].
```

This draft does not include a public dataset archive or a standalone evaluator. Download and evaluation commands will be added when those artifacts are available.

## Evaluation protocol

### Primary metric: exact-count accuracy

Each question receives a binary score $s_i$. The overall metric is:

$$
\mathrm{Accuracy}(\%) = \frac{100}{1541}\sum_{i=1}^{1541}s_i.
$$

For a parsed integer answer, $s_i=\mathbf{1}[\hat n_i=n_i]$. An off-by-one count is incorrect; there is no numerical tolerance or partial credit. In the compatibility scoring path, unresolved natural-language answers can instead be interpreted by a text judge as described below.

### Current answer extraction and scoring

The checked-in research evaluator registers `realworld_counting` with the `CountQA` scorer, version 2. Its actual control flow is:

1. **Boxed integer.** Extract the last matching `\boxed{integer}`. Compare it with the reference and finish scoring, whether correct or incorrect. A wrong boxed integer is **not** sent to the fallback judge.
2. **Exact text match.** If there is no boxed integer, an exact match between the stripped response and reference answer is accepted.
3. **Last-integer match.** Otherwise, a last integer equal to the reference is accepted.
4. **Text-judge fallback.** Remaining responses are judged using the question, reference count, and response. The judge must decide whether the concluded count is exactly correct. The implementation's default judge is `qwen-flash`, which can be overridden by configuration. It does not inspect the image to recount objects.

Correct responses score 1; incorrect and not-attempted responses score 0. Judge API failures, exceptions, and unrecognized judge labels also produce 0 in the current implementation. Report those failures separately so service reliability is not confused with model counting ability.

The current scorer initializes a judge service even when some responses can be scored by rules. Consequently, the existing research evaluation path is **not an API-free standalone package**. A rule-only evaluator, if released, must be identified separately rather than assumed to reproduce every historical score from the judge-assisted path.

### Recommended reporting

Evaluate the complete 1,541-question file and report:

- Model name, checkpoint or API version, and evaluation date.
- Overall accuracy and the evaluated question count.
- Image preprocessing, resolution limits, and any resizing or tiling.
- Prompt changes, decoding settings, output-token budget, and number of attempts per question.
- Evaluator version and whether the text-judge fallback is enabled; include judge identity when applicable.
- Missing predictions, inference failures, and judge failures.
- Any external tools or extra model calls used during inference.

Use a single prediction per question for a single-attempt result. Report voting, repeated sampling, or other inference changes as separate settings. Do not drop failed questions from the denominator to improve the reported score.

### Optional diagnostic breakdowns

Alongside overall accuracy, language and reference-count bins can help identify weaknesses. Useful error analyses include undercounting versus overcounting, off-by-one errors, incorrect target selection, and ignored spatial constraints. These are suggested analyses, not additional official annotated categories.

## Scope and limitations

- **Hard-case selection:** the benchmark is conditioned on a screening model's failures and therefore has a selection bias.
- **Counts are bounded in this snapshot:** reference answers range from 1 to 36. There are no zero-count questions, so this benchmark does not measure absence detection.
- **Count supervision:** the evaluation records provide final counts, not object-level boxes, points, masks, or density maps. A correct answer alone does not establish that every target was individually grounded.
- **Mixed-language questions:** Chinese and English questions are not translations of an identical item set. Differences in language-group accuracy can also reflect differences in image and question content.
- **Answer extraction matters:** free-form outputs and the fallback judge can affect measured accuracy. Preserve the boxed-answer instruction and report the scorer configuration.
- **Image identity:** one distinct image reference per question does not guarantee that related frames or similar scenes are absent. The release metadata should document the applicable deduplication procedure.

## Release status

| Component | Status |
|---|---|
| Benchmark introduction and verified snapshot statistics | Included in this draft |
| Representative examples | Included as resized previews |
| Full image and annotation download | To be announced |
| Standalone public evaluation package | To be announced |
| Frontier model results | [Accuracy for 13 models](#results) |
| Baseline reproduction details | To accompany the versioned release |
| Paper and citation | To be announced |
| Dataset, image, and code licensing | To be finalized for release |

## Reporting dataset issues

When reporting a possible label or question issue, include the question ID, the disputed count or phrase, and an explanation of the instances you believe should be included or excluded. An annotated image can help explain a disagreement. Corrections should be versioned so results remain attributable to a specific benchmark release.

## Citation and licensing

The paper link, BibTeX entry, and applicable licenses will be added with the public release. This draft does not assign a license to third-party images or grant redistribution rights. Image provenance and any source-specific attribution will be documented in the released data materials.
