# AI-VIS-Online-Crew

**Group:** Online Crew — AI and Visualization Lab, JKU Linz, WS 2026/27

Exploring why large vision-language models hallucinate visual details that aren't present in images.

## Task
Investigate why large vision-language models (VLMs) hallucinate objects that are not in an image (for example, describing an object in the background that does not exist).

- **Phase I – How does the model behave?** Treat the model as a black box: probe it with images and questions, and find systematic patterns in *when* and *which* objects it hallucinates.
- **Phase II – What did the model learn?** Open the model (attention, representations, saliency) to explain the behaviours found in Phase I.

## Model
- **LLaVA-1.5-7B** ([project page](https://llava-vl.github.io/), Hugging Face: [`llava-hf/llava-1.5-7b-hf`](https://huggingface.co/llava-hf/llava-1.5-7b-hf)): a CLIP ViT-L/14 image encoder connected to a Vicuna-7B language model.
- Run in 4-bit (NF4) on a free Google Colab T4 GPU.
- Helper model for the image map: CLIP ViT-B/32 (`openai/clip-vit-base-patch32`), used only to embed images, independently of LLaVA.

## Datasets
- **POPE** (Li et al., 2023, [paper](https://arxiv.org/abs/2305.10355), Hugging Face: [`lmms-lab/POPE`](https://huggingface.co/datasets/lmms-lab/POPE)): 500 COCO val2014 images and 9,000 yes/no questions of the form *"Is there a {object} in the image?"*, balanced 50/50 between present and absent objects. It has three splits of 3,000 questions each, which differ in how the absent objects are chosen:
  - *random*: any COCO object
  - *popular*: the most frequent COCO objects
  - *adversarial*: objects that frequently co-occur with the objects in the image
- **COCO 2014 annotations** ([cocodataset.org](https://cocodataset.org)):
  - *val2014*: ground-truth objects, their sizes, and scene clutter for the 500 test images
  - *train2014*: object frequency and co-occurrence statistics

## Repository structure
| Path | Content |
| --- | --- |
| `ai-interactions/` |
| `phase1_ai_pair_log.md` | Pair 1 GenAI Prompts |
| `phase2_ai_pair_log.md` | Pair 2 GenAI Prompts |
| `pair1/` | Pair 1 (Muhammad Ejaz Habib Dar, Muhammad Abdullah) |
| `pair1/phase1_llava_pope.ipynb` | Phase I, **with GenAI**: POPE probing, co-occurrence, confidence, image map, captions |
| `pair1/outputs/` | Phase I results: `summary.json`, per-question results, interactive (HTML) and static (PNG) figures |
| `pair1/phase2_llava_human.ipynb` | Phase II, **without GenAI**: attention maps and occlusion saliency on 76 POPE examples (correct yes, hallucinations, correct no on high co-occurrence), plus a trigger-removal check |
| `pair2/` | Pair 2 (Fabian Spann, Ronald Pohl) |
| `pair2/Phase1_Pair2_Without.ipynb` | Phase I, **without GenAI**: stratified POPE sample, error types, calibration, per-object analysis, frequency vs. co-occurrence regression |
| `pair2/Phase2_Pair2_WithAI.ipynb` | Phase II, **with GenAI**: attention, hidden-state (PCA, cosine similarity) and occlusion analysis of hallucinations (FP) vs. correct answers (TP/TN), with statistical tests |
| `ai-interactions/` | Records of our interactions with GenAI (Phase I: Pair 1; Phase II: Pair 2) |
| `ai_reflection_finalsubmission.md` | Phase II reflection on working with GenAI |
| `ai_reflection_midpoint.md` | Phase I reflection on working with GenAI |
| `team-info.json`, `workload.json` | Course metadata |

## How to run our notebooks

All notebooks run on a free Google Colab T4 GPU (**Runtime → Change runtime type → T4 GPU**), then **Run all**.

### Pair 1

**Phase I (`pair1/phase1_llava_pope.ipynb`)**
1. Optional: set `N_IMAGES = 10` for a quick test run, then set it back to `None`.
2. Run all cells. Results are checkpointed to Google Drive. A full run takes about 1 hour.

**Phase II (`pair1/phase2_llava_human.ipynb`)**

Needs `pair1/outputs/pope_llava_results.csv` from Phase I to pick the example groups. A full run takes about 41 minutes.

### Pair 2

**Phase I (`pair2/Phase1_Pair2_Without.ipynb`)**

Runs on its own, and no files need to be prepared: the model, the POPE data and the COCO annotations are downloaded automatically.
Results and plots are saved only on Colab's local disk (`llava_halluc_cache/`), so they are lost when the runtime ends or restarts. To keep them, mount Google Drive and point `WORKDIR` to a Drive folder, or download the folder before closing the session.

**Phase II (`pair2/Phase2_Pair2_WithAI.ipynb`)**

Runs on its own and does not need any output from Phase I. It repeats the POPE scoring, so no files have to be prepared in advance. Everything is downloaded automatically.
Outputs are written to `phase2_outputs/` on Colab's local disk (same caveat as above: mount Drive or download before the session ends).
The first run takes longer because the model weights (~14 GB) have to be downloaded and quantized. Expect roughly 20-60 minutes depending on how much is already cached.



Final Video around 10mins:
https://drive.google.com/file/d/1Xly_T-9Zo8CDbAEjbyJJN8AkDZtv_cAE/view?usp=drive_link
