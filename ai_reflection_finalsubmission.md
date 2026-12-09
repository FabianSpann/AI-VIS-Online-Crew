## Reflection: Phase II with GenAI

**AI-aided pair (Phase II):**
- Fabian Spann (k12122592)
- Ronald Pohl (k12105567)

**Human-only pair (Phase II):**Muhammad Ejaz Habib Dar (k12443138), Muhammad Abdullah (k12443710)

---

### 1. How we used GenAI
We used ChatGPT as an active investigation partner throughout the technical and methodological development of Phase II. It helped us understand unfamiliar concepts, explore ways of accessing internal model representations, develop implementation approaches and troubleshoot technical problems. We also used it to understand Wilson confidence intervals and investigate whether Google Colab and quantization could make the model accessible with limited GPU memory.

### 2. What GenAI changed in our process
- **Speed and flexibility:** AI helped us move from methodological questions to concrete implementation approaches without having to consult multiple resources for every individual step. This made it easier to explore alternatives and focus on the investigation itself.
- **Technical understanding:** Explanations of statistical methods and model-loading configurations helped us understand why particular approaches might be suitable rather than simply copying code.
- **Broader investigation:** AI made it easier to consider additional analysis directions, such as comparing representations across layers, examining image and text tokens separately, and visualizing differences between correct predictions and hallucinations.

**What went well**
AI was particularly useful when we had a specific technical question or an error message. It helped us identify potential causes, explore alternative configurations and understand the trade-offs between memory consumption and model accessibility. Its ability to explain individual code components also made unfamiliar implementations more approachable.

Another strength was the opportunity to explore different visualization designs quickly. For example, layer-wise line charts, attention heatmaps and two-dimensional projections could provide complementary perspectives on internal model representations. AI assistance reduced the effort required to consider these alternatives, although their usefulness still depends on the actual results and research question.

### 3. Failure patterns
The main concrete technical difficulty was loading the quantized LLaVA model with limited GPU memory. The attempted configuration resulted in a CPU/disk dispatch error. This showed that a plausible implementation is not necessarily executable in the available environment. We needed to investigate hardware limitations and alternative execution environments rather than assume that the suggested configuration would work.

The following are additional realistic failure scenarios for this investigation that should be verified before presenting them as observed experiences:
- **Model internals:** AI-generated code could incorrectly assume a particular hidden-state or attention tensor shape, or select the wrong image or text tokens. Human inspection of tensor dimensions and token positions would be essential.
- **Visualization design:** Automatically scaled heatmaps could make attention values across layers appear more different than they actually are. Consistent scales and clearly labelled axes would improve comparability.
- **Interpretation:** AI could interpret high attention weights or separated clusters in a projection as proof of the cause of hallucinations. Such visual patterns may support hypotheses, but do not establish causality.
- **Statistical analysis:** AI could overlook small subgroup sizes or dependencies between observations. Confidence intervals and appropriate sampling assumptions should therefore be checked independently.

### 4. Emerging best practices
1. Provide explicit hardware and software constraints.
2. Test generated code incrementally.
3. Inspect intermediate model outputs.
4. Independently verify statistical interpretations.
5. Use AI to explore different analytical and visualization approaches, rather than automatically accepting its first suggestion.

### 5. Comparison with the human-only pair

- **Research focus & methods:** The human-only pair examined co-occurrence hallucinations on 76 POPE examples (28 correct yes, 25 hallucination, 23 resisted / correct no on high co-occurrence) using `LLAVA-1.5-7B (4-bit)` on a Colab T4, comparing **attention maps** (across 576 image tokens, averaging layers 14, 15, 17, 21, and 24) and **occlusion saliency / region greying-out** (including a 336-px centre crop where 14 of 90 sampled examples were dropped). In contrast, our Phase II pipeline sampled 200 POPE items (50 per outcome: TP, FP, TN, FN from a 3,000-question stratified sample across `random`, `popular`, and `adversarial`) using `llava-hf/llava-1.5-7b-hf` (`USE_4BIT=True`, eager attention), extracting visual vs. text attention totals/per-token averages, visual patch vectors (576), and hidden states (4096) across layers `[1, 8, 16, 24, 32]`, alongside log-probability margins (`log P(Yes) - log P(No)`) and COCO co-occurrence/frequency features.
- **Technical bottlenecks & edge cases:** Both teams ran into practical execution constraints on T4 hardware and POPE/COCO data—for example, switching to eager attention to access attention weights, accounting for missing/unannotated objects or label gaps, and handling sample exclusions or minor outcome shifts. However, the human-only pair specifically focused on isolated high-attention patches, 336-px centre-crop boundary losses (14/90 examples), and greying out triggers vs. small 56-px occlusion cells, whereas our setup replicated LLaVA-1.5 mean-colour square padding to avoid border cropping, cached 3,000 POPE forward passes, and logged outcome shifts (`2 of 200`) when re-evaluating internals.
- **Role of AI and collaboration style:** The human-only pair worked together (~2 hours in one session, 50/50 split), writing their pipeline from library documentation and using AI only for code refinement while keeping technique selection, analysis, and conclusions independent (contrasting this with Phase I, where AI generated their full pipeline). Our pair used ChatGPT continuously as an investigation partner across Phase II to navigate concepts, model-loading/quantization trade-offs, internal extraction, and visualization options, while pairing AI assistance with explicit sanity assertions and independent checks.

### 6. Key Phase II findings (AI pair)

1. From our Phase II run on POPE (3,000 questions across 500 COCO val2014 images with llava-hf/llava-1.5-7b-hf in 4-bit on a T4) and the 200-sample internal extraction (50 per original TP, FP, TN, FN across layers [1, 8, 16, 24, 32]):
2. Binary answer reliability: Yes/No is the arg-max token in 100.0% of the 3,000 POPE questions (median P(Yes) + P(No) = 1.000), yielding 1,207 TP, 1,400 TN, 293 FN, and 100 FP (COCO join check: gt_present = 0.8944 on POPE-present vs. 0.0000 on POPE-absent).
3. Outcome stability under single-item extraction: Re-running the 200 sampled items with eager attention and hidden states produced 50 TP, 48 FP, 52 TN, and 50 FN, with only 2 outcome changes out of 200 relative to Phase I.
4. Layer-wise visual vs. text attention: From the final prompt token across layers [1, 8, 16, 24, 32], aggregate visual attention starts high in Layer 1 (~0.67, e.g., 0.6687 on sample 0) vs. text attention (~0.33), drops in middle layers, and rebounds by Layer 32 (~0.10–0.14), whereas per-token attention stays higher on individual text tokens (~0.0104) than individual visual patches (~0.0012 across 576 patches).
5. Cached internals for comparison: Extracted hidden (200, 5, 4096) and visual patches (200, 5, 576) across the five layers alongside attention metrics, p_yes / margin, and cooc_max / lift_max to compare FP hallucinations against TP, TN, and FN.