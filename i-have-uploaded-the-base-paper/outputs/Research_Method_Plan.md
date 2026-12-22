# Research method plan

## Working title
**Adaptive Ordinal Negative Learning with Uncertainty-Aware Class-Balanced Selection for Ulcerative Colitis Severity Classification**

## Research question
Can an ordinal negative-learning approach improve UC severity classification when labels are noisy, while reducing bias toward common severity grades and limiting the influence of uncertain training examples?

## What the title commits the study to
The method must define and test three components: (1) an adaptive training or selection rule, (2) an uncertainty estimate that changes how examples are used, and (3) class-balanced selection. If any component is not implemented and isolated in ablations, remove it from the title.

## Study definition to lock before implementation
- **Input:** Specify whether cases are endoscopic images/videos, pathology, clinical variables, or multimodal data. Do not mix these without a stated model and rationale.
- **Target:** Name the exact UC grading system and version, ordered grades, and source of each label. Confirm whether grades represent endoscopic, histologic, or another severity construct.
- **Unit of split:** Patient. Keep all images, visits, and frames from a patient in one partition.
- **Noise evidence:** Document how disagreement, repeat readings, or adjudication establishes label uncertainty. If labels are only assumed noisy, describe that as a modeling assumption, not a measured fact.

## Proposed method
1. Train an ordinal classifier producing a probability distribution over ordered severity grades.
2. For each training example, compute (a) an ordinal negative-label target from the observed grade and the paper's Ord-NLL formulation, and (b) predictive uncertainty from a predeclared measure such as normalized predictive entropy. Consider an ensemble or repeated stochastic predictions if the dataset supports the added cost.
3. Define an adaptive selection score combining uncertainty and class frequency. At each training interval, select a controlled quota per grade, with higher uncertainty reducing an example's weight or selection probability. Preserve examples with plausible neighboring grades so ordinal structure is not discarded.
4. Optimize the selected examples with the Ord-NLL objective plus a clearly specified ordinal supervised term if required by the base method. State all coefficients, schedules, clipping, and warm-up rules before evaluation.
5. Tune selection and loss hyperparameters only on the validation set. Report the selection rate and effective sample count per grade so the mechanism is auditable.

**Critical design choice:** uncertainty can signal either label ambiguity (down-weight) or informative hard cases (retain). Decide which interpretation is intended and test it. Avoid a rule that automatically discards all difficult minority-grade examples.

## Comparisons and ablations
Use identical patient-level splits, encoders, augmentation, optimization budgets, and tuning effort for:
- Standard cross-entropy classifier.
- Ordinal classifier without negative learning.
- Base Ord-NLL reproduced as faithfully as possible.
- Ord-NLL + adaptive selection.
- Ord-NLL + uncertainty weighting only.
- Ord-NLL + class-balanced selection only.
- Full proposed method.

If possible, include a clinically established baseline or published UC severity model on a compatible dataset. Do not compare scores across incompatible datasets or label definitions as if they were direct head-to-head results.

## Evaluation
Primary metrics: mean absolute error (MAE) on ordered grades and quadratic weighted kappa (QWK). Also report macro-F1, balanced accuracy, per-grade sensitivity/precision, confusion matrix, and calibration (e.g., Brier score or expected calibration error) when probabilities drive selection. Report patient-level confidence intervals, preferably with bootstrap resampling, and results across multiple fixed seeds where feasible. Predefine the primary endpoint and subgroup analyses.

## Data and validity safeguards
- Use patient-level train/validation/test separation; keep the test set untouched during model and threshold selection.
- Report patient counts and class counts per split, missingness, label provenance, and exclusions.
- Check leakage from repeated visits, near-duplicate images, acquisition site, and clinician identity.
- If data are small, prioritize a simple model, nested/grouped validation, and uncertainty intervals; avoid claiming broad generalization from one split.
- State ethics approval, consent or waiver, de-identification, and data access constraints as applicable.

## Concrete deliverables, in order
1. A dataset and label inventory (patient counts, grade counts, source, noise/disagreement evidence, modality, sites).
2. A one-paragraph formal definition of the proposed adaptive class-balanced selection equation and uncertainty measure.
3. A reproducible baseline protocol for the base Ord-NLL paper and standard ordinal learning.
4. A locked evaluation protocol with patient-level splits, primary metrics, and ablations.
5. Results table, uncertainty intervals, error analysis, and limitations before finalizing the title.

## Information still needed to make this executable
The dataset/modality, grading scale, number of patients and cases per grade, label source and inter-reader agreement, and the exact base-paper loss/selection equations. The uploaded paper’s text could not be extracted in this environment, so the plan deliberately does not invent its formula or reported results. Verify the exact Ord-NLL details directly from the PDF before implementing the reproduction.
