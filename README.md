# Causal Pre-Training for Clinical Sequence Models: Embedding Multi-Outcome Target Trial Emulation in Autoregressive Transformers

**Christopher Sainsbury**<sup>1</sup> · **Andreas Karwath**<sup>2</sup> · **Feng Dong**<sup>3</sup>

<sup>1</sup>University of Glasgow (Honorary) · <sup>2</sup>University of Birmingham · <sup>3</sup>University of Strathclyde

*Working preprint — March 2026*

---

## Abstract

Autoregressive models trained on electronic health records learn statistical associations between treatments and outcomes from observational data. Because treatments are not randomly assigned—sicker patients receive more aggressive therapy—these learned associations conflate treatment effects with confounding by indication. Existing approaches to causal inference from EHR data apply deconfounding methods at analysis time (inverse probability weighting, marginal structural models, target trial emulation), but the generative model itself remains trained on confounded data.

We propose a three-level causal learning curriculum that progressively embeds causal reasoning into the training process of an autoregressive clinical event sequence model. Level 1 applies post-hoc target trial emulation as evaluation, revealing that a standard model trained on a domain-specific population-level diabetes dataset has learned partially correct causal structure (2/3 therapeutic directions correct: GLP-1RA OR=0.93, *p*=0.027; insulin OR=0.92, *p*=0.012; SGLT2I null). Level 2 introduces architectural priors—value-factored embeddings and ordinal earth mover's distance loss—that improve the model's causal structure to 3/3 correct therapeutic directions (including SGLT2I OR=0.96, previously null) without any explicit causal training signal, demonstrating that representation structure is a key determinant of causal reasoning capacity. Level 3 embeds full target trial emulation directly in the training loop: the model generates paired counterfactual trajectories at medication decision points, extracts outcome profiles, and receives a pharmacological reward signal via direct preference optimisation (DPO).

We implemented and empirically tested Level 3 DPO with surrogate-based reward on the Level 2 model. The result is a *negative finding* with important methodological implications: the approach is fundamentally circular when reward and evaluation both measure surrogate biomarker token distributions. Rather than learning causal mechanisms, the model learns to manipulate token frequencies in treatment arms, destroying the pre-existing correct causal structure (0/3 correct post-DPO, down from 3/3). This circularity is structural, not parametric—no hyperparameter adjustment can resolve it. We present this as a key contribution: breaking the circularity requires *training on surrogates while evaluating on hard clinical endpoints*, motivating vocabulary expansion with diagnostic outcome tokens.

We then demonstrate cross-dataset generalisation by training on a primary care data derived dataset (~490K patients, 111-token vocabulary with 14 diagnosis codes). A 30× computational speedup—achieved through CUDA kernel fusion and batched generation—enables large-scale multi-outcome trial emulation (100 patients, 500–1000 samples per arm). The resulting model produces pharmacologically coherent treatment effects across four mechanistically distinct outcomes: glycaemia (HbA1c), body weight (BMI), blood pressure (SBP), and all-cause mortality. GLP1RA shows consistent protection across all four outcomes (ORs 0.81–0.93, all *p*<0.0001), with the mortality effect (OR=0.810) closely matching the LEADER trial's cardiovascular death hazard ratio of 0.78. SGLT2I shows significant multi-system protection (ORs 0.90–0.97, all *p*<0.01), while insulin and statin show pharmacologically correct null patterns. The mortality finding is particularly significant: as a hard endpoint mechanistically independent of the surrogate biomarkers, it demonstrates that the model has internalised genuine pharmacological mechanisms rather than merely learning to manipulate surrogate token distributions. Individual-level mortality calibration further validates the model: unconditional generation from 50-token prompts produces predicted death probabilities with AUC-ROC=0.882 against actual outcomes, with zero deaths in the lowest-risk tercile and 91% of deaths concentrated in the highest-risk tercile.

To our knowledge, this is the first framework to use formal target trial emulation methodology as a training signal for generative clinical sequence models, the first to empirically characterise the surrogate circularity problem in preference-based causal training, and the first to demonstrate statistically significant multi-outcome treatment effect recovery—including mortality—from generated clinical trajectories.

**Keywords:** target trial emulation, causal pre-training, clinical event sequences, autoregressive generation, electronic health records, counterfactual trajectories, reward circularity, direct preference optimisation, marginal structural models

---

## Document

The full preprint is available as [ascend_flat_working.pdf](./ascend_flat_working.pdf).

---

## Citation

If you use this work, please cite:

```
Sainsbury C, Karwath A, Dong F. Causal Pre-Training for Clinical Sequence Models:
Embedding Multi-Outcome Target Trial Emulation in Autoregressive Transformers.
Working preprint, March 2026. https://github.com/csainsbury/[repo-name]
```
