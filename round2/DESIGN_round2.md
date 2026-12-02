# Round 2: design of the second gold set

Status: **not preregistered.** This document is committed to the repository with a dated tag before the round 2 test sample is drawn. The draw notebook (`round2_test_draw.ipynb`) refuses to run until the tag of that commit is entered, and it writes the tag into `test_round2_info.json`. Changes made after the tag are listed at the end with date and reason.

## 1. Why a second round

The measurement plan registered on OSF (20 November 2026) stays as registered and round 1 is reported exactly as planned. In round 1 the registered classifier (RobBERT-2023, condition L, seed 1) did not reach Krippendorff's α ≥ .667 for incivility (.611) or intolerance toward people (.317), and delegitimization of science had only 3 gold positives (exploratory). Three diagnostics point to the data rather than the model alone:

- the 550-comment test set held 37 intolerance and 3 delegitimization positives;
- classification thresholds were chosen on 300 validation comments with 27 and 2 positives, and they varied widely across seeds;
- the classifier gave many false positives on comments that mention a protected group without being intolerant.

Round 2 codes a new gold set that oversamples likely positives with dictionaries, so that each label has enough positives to test and to tune on. Every comment keeps a known inclusion probability. A classifier that passes the criterion in round 2 does not satisfy the registered criterion; the paper says so and reports both rounds.

## 2. Frozen inputs

| Input | Identifier |
|---|---|
| Prompt v6 | `prompt_v6.txt`, SHA-256 `77933bec62357e88ceaa2fca53b6394827af34990b9bf683e7f90b86cae8868f` |
| Open models (v6 ensemble) | `models_used.json`, SHA-256 `47cfd7e289088bab26ed1155f3367372085e0188b8328f52048247409b84f89d` (Qwen/Qwen3.8-27B @ 1d4bf0f2, google/gemma-4-31B-it @ 842da379, meta-models/Muse-Glimmer-30B @ cec94fcf) |
| Codebook v0.3 | PDF, SHA-256 `d946a9eb53877f05aff1cba1cd9ea7a9fc45e027588dfb1b478a9bd8f1bf5eea` |
| Round 1 sampling filters | `sampling_info.json`, SHA-256 `64f18f4c31bac0fe5ade531faef4a7c7369a395a565ac730a113f7bf52e56955` |
| Dictionaries | `dictionaries_round2.yaml`, version r2-dict-0.2, SHA-256 `a9c740539bc77bdb23ded95997ebe54b8614a5cdde1539964845f0a47220d937` (tag `round2-dict-0.2`) |
| Counts and pilot notebook | `round2_dictionary_counts.ipynb`, SHA-256 `de8770096faf2782343034bd9a315e3d8a1a079739cf73a933f8d87ea18a9b0b` |
| Test-draw notebook | `round2_test_draw.ipynb`, SHA-256 `9633d8616c8ece549bacf792bfa1594f42075fb7521ce9456d80994dce4b8265` (as committed; `DESIGN_TAG` is the only setting changed to run it) |

The dictionaries were written for this round. Version 0.1 was run once on the corpus for counts only. Entries that mostly matched another sense (for example murder news, idioms, fireworks) were removed or narrowed to call constructions, and the result, version 0.2, is the one used for the pilot, the model-coded sample and the test draw. Both versions are in the repository.

## 3. Population and unit

- Corpus: the cleaned Dutch YouTube comments used in round 1 (52 parquet parts), with the round 1 filters from `sampling_info.json` (replies included, no comment-level exclusion flags).
- Unit: the unique comment text (`text_hash`). When a text was posted more than once, one of its comments is shown to coders with its channel and video.
- Eligible before the round 2 exclusions below: 5,762,833 comments, 5,305,688 unique texts.
- Excluded texts (never drawn):
  - the 800 hand-coded comments of round 1 (test and development);
  - the 2,000 texts of the 30 October training draw;
  - the 10,300 texts labeled by v6 for training and validation;
  - the 200 round 2 pilot texts.

## 4. Strata

Each text is matched against the frozen dictionaries (lowercased, accents folded, co-occurrence within 12 words; scare quotes are matched on the original text). Strata are mutually exclusive, assigned by priority:

| Stratum | Rule | Unique texts (r2-dict-0.2, before the pilot is removed) |
|---|---|---|
| delegit | any delegitimization route: single cue, science term near a delegitimizing term, or science term in scare quotes | 8,581 |
| intol | no delegit hit; any intolerance route: single cue, call for violence, call to silence or exclude, group term near a hostile term | 28,972 |
| rest | everything else | 5,268,135 |

The draw notebook recounts the strata after all exclusions and stores the counts (`stratum_unique_texts`) used for the weights.

## 5. Pilot and the yields used for sizing

- Pilot: 200 texts (delegit 80, intol 80, rest 40), drawn by `round2_dictionary_counts.ipynb` with seed 20261201 from the same strata. The first author codes them in Potato with the full v0.3 scheme, blind to stratum and in random order, after the test draw. The pilot is used as validation data only and never enters the test set.
- The pilot draw gave each comment its own random key and kept one comment per text, so a text posted several times had a slightly higher chance of selection. This does not matter for its use as validation data. The test draw below uses one key per text instead.
- The test sizes were not set from human coding. They were set from model labels: a sample of 2,000 texts drawn with the same strata, filters and seed as the pilot (delegit 800, intol 800, rest 400; it contains the 200 pilot texts), coded with prompt v6 by Claude Opus 5.5 through OpenRouter (zero-data-retention providers). These are estimates, not gold labels. The test draw does not exclude these texts apart from the pilot; their model labels are not shown to the coders.

Yields by model label (share of texts coded positive; 95% Wilson intervals):

| Stratum | n | Incivility | Intolerance toward people | Delegitimization |
|---|---|---|---|---|
| delegit | 800 | 79.8% [76.8, 82.4] | 4.0% [2.8, 5.6] | 33.1% [30.0, 36.5] |
| intol | 800 | 58.6% [55.2, 62.0] | 52.2% [48.8, 55.7] | 0.2% [0.1, 0.9] |
| rest | 400 | 30.0% [25.7, 34.7] | 4.8% [3.1, 7.3] | 0.0% [0.0, 1.0] |

## 6. Test sample

- Sizes: delegit 200, intol 300, rest 500 (1,000 texts).
- Rationale. Targets: at least 40 delegitimization and 100 intolerance gold positives, and a large rest stratum, which carries almost all of the weight in population estimates.
  - At the model yields, the delegit stratum gives about 66 delegitimization positives (60 at the lower end of the interval).
  - Intolerance toward people comes to about 189 positives (157 from the intol stratum, 24 from rest, 8 from the delegit stratum). In round 1, the v6 pipeline coded more intolerance toward people than the human gold labels (precision .36 in the random half). The intol stratum is therefore sized so that about 100 positives remain even if the human yield is half the model's (about 94).
- Seed: 20261202. Every unique text gets the key `int(BLAKE2b("20261202:" + text_hash, 8 bytes)) / 2^64`. Within each stratum the sample takes the texts with the smallest keys, which is a simple random sample of unique texts. A second random number from the same seed picks which comment of a repeated text is shown.
- Inclusion probability: n_h / N_h for stratum h; the sample weight is N_h / n_h.
- Items are shuffled and numbered T0001 to T1000. Coders see the comment, the channel, a link to the video, and whether it is a reply. They do not see the stratum or the dictionary matches.

## 7. Coding

- Coding scheme: codebook v0.3 in full (incivility, intolerance toward people, delegitimization of science; target, explicitness, unsure flag, notes), in Potato 2.11.1, the same screen as the round 1 blind re-check.
- Two coders, the first author and a second coder, each code all 1,000 test texts independently. The second coder's file holds the same texts in a different random order (seed 20261203). Both are blind to stratum, to each other's codes and to all model labels. The second coder trains on the codebook and on practice comments that are in neither the test sample nor the pilot before starting, and does not discuss individual comments until all 1,000 are coded.
- Intercoder reliability is computed on these independent codes, before any discussion.
- Gold labels: where the two coders agree on a label, that value is gold. Where they disagree, they discuss the comment with the codebook and agree on a value, still blind to stratum and model labels. The number of disagreements per label and how they were resolved are reported. The gold file (`gold_round2.csv`: item and the three coded labels) is written once, after all disagreements are resolved. As a check, results are also reported against each coder's own codes.
- The first author knows the design and the dictionaries. Coding is still blind at the item level: strata are mixed and not shown.

## 8. Criteria

Carried over from the registered plan, applied to each coded label:

- Krippendorff's α ≥ .667 between the system and the gold labels, judged on the point estimate.
- The decision uses all 1,000 test texts unweighted, as in round 1. Because the sample is enriched, α weighted by the sample weights and α per stratum are reported alongside it.
- Uncertainty: 1,000 bootstrap resamples, drawn within strata.
- A label with fewer than 20 gold positives in the test set is exploratory. Derived intolerance (intolerance toward people or delegitimization) is gated only if both parts pass.
- Intercoder reliability (first author vs second coder, all 1,000 texts) is reported per label with the same α and bootstrap, weighted and unweighted.

## 9. What the test set is used for

1. The frozen v6 open ensemble, run once on the 1,000 test texts with the registered settings. These texts were coded after v6 was frozen, so this is an independent check of the registered LLM stage (reported as an addition to the registration, not part of it).
2. The round 2 classifier. Its training sets, validation set (including the pilot), threshold rule, seeds and selection rule are committed in a separate document with a dated tag before any round 2 classifier is trained. The classifier is chosen on validation data only, the test set is scored once, and every variant trained is reported.
3. Design-based estimates of prevalence and, if needed, design-based supervised learning (DSL) with the gold labels and their inclusion probabilities.

## 10. Data handling

Comment text never enters this repository. The test files (`test_round2.jsonl`, `second_coder_round2.jsonl`), the coded labels and the model answers stay in institution-approved storage. The key file (`test_round2_key.csv`) holds no text: item number, text hash, stratum, dictionary routes and matched entries, inclusion probability and sample weight. `test_round2_info.json` records seeds, sizes, stratum counts, exclusion counts, the design tag and the SHA-256 of the three sample files; its hashes are copied into the log below after the draw.

## 11. Log

| Date | Change or event |
|---|---|
| 2026-12-01 | Dictionaries r2-dict-0.2 frozen (SHA-256 in section 2) |
| 2026-12-01 | Pilot drawn (coded after the test draw, as validation data) |
| 2026-12-01 | This document committed with the files in section 2 (tag `round2-design-2026-12-01`) |
| 2026-12-01 | Test sample drawn with tag `round2-design-2026-12-01` (22:17 UTC). SHA-256: test_round2.jsonl `ea881d739c32c30a858ad88759fe61de940f0d928198e83df6c065219299c8da`, test_round2_key.csv `ae18702f915aae41889177c055ec56fde169acdd98b0376db16cecfd6254304c`, second_coder_round2.jsonl `ab52ab43369b2557f81e944088e4d9d867fd4e71ef52586340c3e131bfa90906`. Texts per stratum after the exclusions: delegit 8,501, intol 28,892, rest 5,268,095 |
| 2026-12-02 | Notebook for the frozen v6 open ensemble on the test set committed before the run: `round2_llm_annotation_v6_open.ipynb`, SHA-256 `36d6fa08201fe319c8a83c2bf28ef8ce8f120a87e550ef95ec2a691bf7e3b3ea`. Prompt, parser, model loading, decoding, energy tracking and majority vote are copied unchanged from the registered notebook `llm_annotation_v6_open_prereg.ipynb` (SHA-256 `e0b41a4fa52fc9d4186aa1ca6c868332b4e92586e5709bd1ec645baac3a467f3`); it checks the registered prompt hash, model commits and pinned package versions, and computes the criterion of section 8 |
| 2026-12-02 | Open ensemble run on the test set complete and locked (18:34 UTC; Colab G4, RTX PRO 6000 Blackwell): registered commits, transformers 5.23.0; 0 invalid answers after the retry for each model; 1.15 kWh. SHA-256: qwen38_27b_round2_test.csv `6dfff863ac2cefc95d4b16d6139256c0542400694738522aab04ec8501183b89`, gemma4_31b_round2_test.csv `0cb1c9add51ea3d1d3e1bf4513b2970fd3922565b50506f56bd1037b3dd45a87`, glimmer_30b_round2_test.csv `0fab1295b4ce63e4d9582ad249ad5569ec1b1210a9f5252e408da5bb861361f2`, ensemble_round2_test.csv `64edf393d3c780d9536a1fd4ac21ca852d19c8c1ce493fda186e42fb59ec2293`. Not opened before the gold labels exist |
| 2026-12-02 | Classifier plan committed (section 9, item 2): `CLASSIFIER_round2.md` with `round2_train_draw.ipynb` and `round2_train_label_v6_open.ipynb` (tag `round2-classifier-plan-2026-12-02`); the pilot's role in validation is set there |
