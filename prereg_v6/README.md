# Preregistration materials: LLM annotation of hostile comments toward science (prompt v6)

This record freezes an annotation pipeline before its confirmatory test. The pipeline uses three open-weight language models to label Dutch YouTube comments for incivility, intolerance toward people and delegitimization of science, following codebook v0.3. Its labels are meant to train a Dutch classifier, provided they agree closely enough with human gold labels on a held-out test set.

The files were frozen and hashed before prompt v6 was run on the test set. The plan, including the rule that decides whether the LLM labels are good enough, is registered on AsPredicted, linked from this record's metadata. Section 7b of the notebook applies that rule.

## Files

| File | What it is | AsPredicted question |
| --- | --- | --- |
| prompt_v6.txt | The prompt template sent to every model. `{context}` becomes the channel name and whether the comment is a reply; `{text}` becomes the comment, cut at 2,000 characters. Its 35 worked examples are invented. | 4 |
| codebook_incivility_intolerance_EN_v0.3.pdf | The codebook behind the gold labels | 3 |
| llm_annotation_v6_open_prereg.ipynb | The full pipeline: prompt, model runs, parser and retry, majority vote, metrics, the preregistered criterion (section 7b), energy tracking (section 5b) and a lock that allows one test run per prompt version. Outputs are cleared. The only edit for the test run is `RUN_SPLIT = "test"`. | 3 to 6 |
| models_used.json | Hugging Face repository IDs and commit hashes of the three models | 4 |
| finetune_robbert_v6_prereg.ipynb | The classifier stage: the four training conditions, RobBERT fine-tuning, the classifier gate (5b), the training-data comparisons (5c) and the lexical-bias check (5d). Outputs are cleared. | 2 to 5, 7 |
| requirements.txt | Package versions used for the runs | 4 |
| sampling_info.json | Seed, stratum sizes, population counts and the enrichment lexicon of the annotation sample | 7 |
| test_ids.csv | ID, sampling stratum and sampling weight of the 550 test comments | 7 |
| gold_labels_test.csv | The v0.3 gold labels of those comments (IDs and labels only) and their source: `recheck_v03` for the 75 comments re-coded blind under v0.3; `derived_from_v02_delegit_recheck_v03` for 474 comments whose incivility and intolerance-toward-people labels come from v0.2 coding and whose delegitimization label was re-coded blind under v0.3; `derived_from_v02_people_delegit_recheck_v03` for one comment whose intolerance-toward-people label was also re-coded under v0.3 after that re-check | 3, 8 |
| SHA256SUMS.txt | SHA-256 hashes of all files above | 8 |

## The pipeline in brief

- **Models:** Qwen/Qwen3.8-27B, google/gemma-4-31B-it and meta-models/Muse-Glimmer-30B, each at the commit listed in models_used.json. Weights in bf16 without quantization, run on a Colab G4 GPU. Thinking is off for Qwen and Gemma; Glimmer uses low reasoning strength.
- **Decoding:** greedy, at most 1,024 new tokens (2,048 for Glimmer), one run per model and comment.
- **Parsing:** the last JSON object in an answer that holds all three labels is used. An invalid answer is retried once with a request for only the JSON object; if it is still invalid, that model's vote is missing.
- **Voting:** majority over the valid answers, with ties coded 0. Intolerance (the umbrella label) is intolerance toward people OR delegitimization.
- **Classifier:** RobBERT-2023 base (DTAI-KULeuven/robbert-2023-dutch-base), one output per coded label; up to 5 epochs with the best epoch on validation kept, learning rate 2e-5, batch size 32, 10% warmup, weight decay 0.01, maximum 256 tokens, positive-class weights capped at 10, per-label thresholds chosen on validation, five seeds per condition.
- **Criterion:** Krippendorff's α (nominal) between the ensemble vote and the gold labels on all 550 test comments, unweighted, for each coded label, with a 95% bootstrap interval; a label passes at α ≥ .667. A label with fewer than 20 positive gold labels is reported with its interval but not tested against the threshold, and counts as exploratory. The classifier gate applies the same rule to the RobBERT model.
- **Energy use:** CodeCarbon measures each model's run (loading and inference). Energy in kWh and estimated emissions are reported descriptively and play no part in any decision.

## Data and privacy

No comment text is included. The comments come from public YouTube channels, but they were written by private individuals, so the text is not redistributed. `annotation_id` values (G0001 and so on) are internal to the project and cannot be used to look up a comment.

## Checking the files

In the folder with the files, run `shasum -a 256 -c SHA256SUMS.txt` on macOS or `sha256sum -c SHA256SUMS.txt` on Linux. Every file should report OK.

## Rerunning the pipeline

The notebook needs the comment texts, which are not shared, and a GPU that holds a 27 to 31B-parameter model in bf16. The paths in the notebook point to the authors' Google Drive and need adjusting.


