# GenAI Interaction Log – Phase II

**AI tool:** ChatGPT

**Task:** White-box analysis of object hallucinations in LLaVA-1.5-7B

## 1. Implementation and methodology

**Prompt:** How can we investigate the internal representations of LLaVA to better understand object hallucinations?

GenAI supported the discussion of attention extraction, PCA, cosine similarity, and occlusion analysis. These methods were used to investigate how visual information is processed across different model layers.

## 2. Visualization and statistical analysis

**Prompt:** Which visualizations and statistical methods are appropriate for comparing hallucinations with correct predictions?

We discussed layer-wise attention plots, spatial heatmaps, hidden-state projections, and occlusion sensitivity. Statistical tests were used to evaluate the observed differences.

## 3. Methodological review

**Prompt:** Is the cosine similarity analysis needed?

ChatGPT recommended keeping the same-object FP–TP and FP–TN comparison while identifying the general similarity heatmaps as less informative.

## 4. Documentation and interpretation

**Prompt:** Create a short explanation and relevant code snippet for each chapter. Explain the resulting visualizations, their purpose, and what can be learned from them.

GenAI helped document the implemented methods, interpret the experimental results, and identify methodological limitations. The conclusions were based on the actual model outputs.

*Note: The prompts are summarized or reconstructed rather than reproduced as a verbatim transcript.*
