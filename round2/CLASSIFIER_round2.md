# Round 2: classifier plan

Status: **not preregistered.** This plan completes section 9 of `DESIGN_round2.md`. It is committed to the repository with a dated tag before the training comments are drawn and before any round 2 classifier is trained. The draw notebook (`round2_train_draw.ipynb`) refuses to run until the tag of that commit is entered, and it writes the tag into `train_draw_info.json`. Changes made after the tag are listed at the end with date and reason.

## 1. Purpose

The registered classifier (RobBERT-2023 base trained on L, seed 1) missed the criterion in round 1. The diagnostics pointed to the training and validation data:
- L held 30 delegitimization positives among 10,000 comments;
- thresholds were chosen on 300 validation comments with 27 intolerance and 2 delegitimization positives;
- the classifier flagged most comments that mention a protected group without being intolerant (false-positive rate .71 for L, against .175 for the v6 ensemble).

Round 2 keeps the teacher (the frozen v6 ensemble) and the training recipe. It adds v6-labeled training comments oversampled with the round 2 dictionaries, and a larger validation set drawn like the test sample. It compares a fixed set of variants and chooses one on validation data only.

## 2. Fixed inputs

| Input | Identifier |
|---|---|
| Teacher: v6 open ensemble | prompt v6 (`prompt_v6.txt`, SHA-256 `77933bec62357e88ceaa2fca53b6394827af34990b9bf683e7f90b86cae8868f`); Qwen/Qwen3.8-27B @ 1d4bf0f2, google/gemma-4-31B-it @ 842da379, meta-models/Muse-Glimmer-30B @ cec94fcf; majority vote, ties 0 |
| Registered fine-tuning notebook (training recipe) | `finetune_robbert_v6_prereg.ipynb`, SHA-256 `89f1b24cad6bc62465728a8f634ac0447a2de9371aedbe7575c66433231dca36` |
| Round 1 training data | `train_L.csv` (10,000 comments with v6 labels), as used in round 1 |
| Synthetic data | `synthetic.csv`, SHA-256 `c2c6f5aac7a98a80fbe4a143904305874db55fd4669d26fe49edb726b53ef132` (1,500 comments, generator prompt g1) |
| Dictionaries | r2-dict-0.2, SHA-256 `a9c740539bc77bdb23ded95997ebe54b8614a5cdde1539964845f0a47220d937` |
| Test sample | `test_round2_key.csv`, SHA-256 `ae18702f915aae41889177c055ec56fde169acdd98b0376db16cecfd6254304c` |
| Training and validation draw | `round2_train_draw.ipynb`, SHA-256 `392fa02c96099908875178fd112c6e741eb7ff3fb694f07bb868b8f5a52776aa` (as committed; `PLAN_TAG` is the only setting changed to run it) |
| v6 labels for the draw | `round2_train_label_v6_open.ipynb`, SHA-256 `94c5a337c5481ad2280bd58acb631b7ac2efd38b67eb13ff95bbadcb485a2785` (the test-set notebook's registered cells, unchanged; only the input differs) |

## 3. Training data

**L (round 1).** The 10,000 comments of round 1 with their v6 labels, unchanged.

**R2 (new).** 10,000 texts drawn from the same population, filters and strata as the test sample (section 4 of `DESIGN_round2.md`):
- sizes: delegit 4,000, intol 4,000, rest 2,000;
- seed 20261206; one key per unique text (first 8 bytes of BLAKE2b(`seed:text_hash`) / 2^64), so repeated texts get no extra chance;
- excluded: the round 1 hand-coded comments, the 30 October training sample, round 1's v6 training sample (L and its validation set), the round 2 pilot and the round 2 test sample;
- labeled by the frozen v6 ensemble with the registered pipeline (`round2_train_label_v6_open.ipynb`);
- the inclusion probability and sample weight of every text are stored. Training is unweighted, as in round 1.

**Synthetic.** The 1,500 comments of `synthetic.csv` with their v6 labels, as in round 1.

**Near-duplicates.** Before any training, every training comment (L, R2 and synthetic) whose character 5-grams overlap with a test, pilot or validation (V2) comment at a Jaccard similarity of .8 or more is dropped. The draw notebook already removes such R2 texts; the fine-tuning notebook applies the same check to L and the synthetic comments. Dropped comments are counted and reported, not replaced.

## 4. Validation

**V2 (new).** 2,000 texts drawn like the test sample: delegit 400, intol 600, rest 1,000 (seed 20261207), in the same draw as R2 and never overlapping with it. V2 texts that are near-duplicates of a test or pilot text are dropped. V2 is labeled by the v6 ensemble. It replaces round 1's 300 validation comments, which are not used. V2 is used for the best epoch, the thresholds and the choice of classifier.

**The pilot (human check).** The 200 pilot comments, coded by the first author with the full v0.3 scheme, are scored for every variant and reported. They are not used to choose epochs, thresholds or the classifier. This is how section 9 of the design ("validation set (including the pilot)") is implemented: V2 decides, and the pilot shows how each choice looks against a human coder.

## 5. Variants

All variants use the same V2, the same recipe (section 6) and seeds 1 to 5.

| Variant | Training data | Encoder |
|---|---|---|
| A | L | RobBERT-2023 base |
| B | L + R2 | RobBERT-2023 base |
| C | L + R2 + synthetic | RobBERT-2023 base |
| D | L + R2 + synthetic, with the incivility loss masked for the synthetic comments | RobBERT-2023 base |
| E | the training data of whichever of A–D scores best on V2 (section 8) | RobBERT-2023 large (`DTAI-KULeuven/robbert-2023-dutch-large`) |

Variant A differs from the registered L condition only in its validation set, so it shows what the larger validation set alone changes. In D, the synthetic comments still count for intolerance toward people and delegitimization, which they were written for; their incivility labels are ignored, because adding them lowered incivility agreement in round 1 (S+syn against A: −.085).

## 6. Training recipe

As in the registered fine-tuning notebook: maximum 256 tokens; at most 5 epochs, keeping the epoch with the highest macro F1 on V2; learning rate 2e-5; batch size 32; warmup 10%; weight decay 0.01; binary cross-entropy per label with `pos_weight` = negatives / positives in the training data, capped at 10; bf16 on a Colab G4. Package versions are pinned once and recorded.

## 7. Thresholds and seed averaging

- **Seed-averaged classifier.** For each variant, the predicted probabilities of its five seeds are averaged per comment and label. This average is the variant's classifier; single seeds are also reported (mean and standard deviation).
- **Thresholds.** Each label's threshold is chosen on V2 by the registered rule: the value on the grid 0.10, 0.15, …, 0.90 with the highest F1 against the v6 vote. Thresholds are chosen separately for the seed-averaged classifier and for each single seed.

## 8. Choosing the round 2 classifier

- **Score.** For each of A–D, the mean over the three coded labels of Krippendorff's α between the seed-averaged classifier (with its V2 thresholds) and the v6 vote on V2, unweighted.
- **E's training data.** E is trained on the data of the best of A–D by this score.
- **The round 2 classifier.** The variant among A–E with the highest score. Scores within .005 of each other count as tied, and a tie goes to the simpler variant, in the order A, B, C, D, E.
- **Recorded before the test set is scored.** The scores, the chosen variant and its thresholds are written to `selection_round2.json`. Its SHA-256 is entered in the log below and committed before the test set is scored.

V2's thresholds are tuned and scored on the same comments, which flatters every variant to the same degree; the choice is relative, and the test set gives the real number.

## 9. The test set

After the selection is committed and `gold_round2.csv` exists, every variant (seed-averaged and single seeds) is scored once on the 1,000 test comments. All results are reported. The chosen variant is "the round 2 classifier", judged by the criterion in section 8 of `DESIGN_round2.md`:
- α ≥ .667 on the point estimate, all test comments, unweighted;
- weighted α and α per stratum alongside;
- 1,000 bootstrap resamples within strata;
- labels with fewer than 20 gold positives exploratory; derived intolerance gated on both parts.

Also reported, as in round 1:
- the lexical-bias check (false-positive rates on gold-0 comments that mention a protected group or science);
- agreement between each classifier and the v6 ensemble on the test set;
- the comparison with the registered classifier (L, seed 1).

A round 2 classifier that reaches the criterion does not satisfy the registered criterion, and the paper says so.

## 10. Corpus labels and estimates

The chosen classifier labels the corpus. Because thresholds are tuned on V2, which is enriched like the test set, classifier-based prevalence in the corpus is not taken at face value. Prevalence estimates use the gold labels with their inclusion probabilities, or design-based supervised learning (DSL) combining the classifier's labels with the gold labels.

## 11. Log

| Date | Change or event |
|---|---|
| 2026-12-02 | This plan committed with the two notebooks in section 2 (tag `round2-classifier-plan-2026-12-02`) |
| | Training and validation draw (train_draw_info.json: SHA-256 of train_R2_draw.csv `[ ]`, val_R2_draw.csv `[ ]`; near-duplicates dropped `[ ]`) |
| | v6 labels complete (labels_R2_info.json: SHA-256 of train_R2.csv `[ ]`, val_R2.csv `[ ]`) |
