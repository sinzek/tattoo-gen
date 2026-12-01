# TattooGen Study Results and Reproduction

We generated 50 baseline videos and 50 videos with revised prompts. After MUSIQ scoring and independent review by all three team members, we exported [30 baseline pairs](data/pairs/baseline/pairs.jsonl) and [36 proposed pairs](data/pairs/proposed/pairs.jsonl). This guide records how we ran and evaluated the study and how to reproduce it.

## Completed study

### Model selection

We selected LTX-2 19B Dev FP8. It preserved the rose tattoo across usable frames in the shared-prompt pilot. The Cosmos3 pair came from a different prompt. The [model-selection report](docs/MODEL_EVALUATION.md) records all three outcomes.

We archived the three model-selection clips and sidecars in [data/videos/model_selection](data/videos/model_selection/) and the two selected pilot pairs in [data/pairs/model_selection](data/pairs/model_selection/). The pilot manifest preserves prompt IDs, seeds, ratings, and file hashes.

### Duration test

We ran [01_ltx2_duration_test.ipynb](notebooks/01_ltx2_duration_test.ipynb) on prompts 1–3 from the model-selection prompt set. The recipe fixed seed 42, resolution 768 × 512, 24 fps, and 40 steps, and compared 49 and 65 frames.

All six clips completed on an L4. Mean generation and export time was 417.7 seconds at 49 frames and 521.7 seconds at 65 frames. The shorter recipe saved 19.9% on average and was faster on each prompt. At these averages, 50 clips would take about 5h 48m or 7h 15m, respectively, plus setup, interruptions, and retries. [Duration test clips and sidecars](https://drive.google.com/drive/folders/1rS7bj-mB4U088nJ-NN2Ld60uAfhYXxzV)

| Prompt | 49 frames, MUSIQ at frames 0, 18, 36 | 65 frames, MUSIQ at frames 0, 18, 36, 54 |
|---|---|---|
| 1 · Rose close-up | 64.62, 59.71, 58.67 | 60.40, 63.01, 61.27, 62.00 |
| 2 · Moving forearm | 59.87, 58.04, 56.69 | 51.84, 67.35, 61.23, 57.11 |
| 3 · Wide walking shot | 57.09, 49.02, 48.62 | 53.56, 43.23, 50.77, 51.75 |

The cutoff of 65 left zero clips with two eligible frames at either length. At an exploratory cutoff of 58, both lengths had two of three clips with two or more eligible frames. Candidate eligibility comes before pair review. In an AI-assisted visual check, the 49-frame rose and forearm clips kept their designs recognizable across samples, and the 65-frame forearm clip had more hand occlusion. We selected 49 frames for the baseline. The duration test used three paired development prompts.

### Baseline generation and MUSIQ

We ran [02_ltx2_baseline_batch.ipynb](notebooks/02_ltx2_baseline_batch.ipynb) on the 50 [dataset prompts](data/metadata/prompts.csv) with the 49-frame LTX-2 recipe. All 50 MP4s were imported into [data/videos/baseline](data/videos/baseline/), where each clip has its original generation JSON. The frozen plan and original run outputs are in the [baseline run folder](https://drive.google.com/drive/folders/1Pm9y_abl7miwYU3ZHmTgcuqHrX7zXZ66). The sampled frames are stored in `data/images/baseline/` and `data/images/proposed/`.

All 50 baseline clips have raw MUSIQ scores in `SQLite/tattoo_gen.db` and its [JSON snapshot](data/metadata/database_records.json). The [raw scoring config](config/baseline-scoring.json) samples frames 0, 18, and 36 (0.00, 0.75, and 1.50 seconds) and applies no cutoff. The 150 scores range from 27.84 to 75.24 with a median of 60.74.

| Candidate cutoff | Passing frames | Clips with at least two passing frames | Candidate pairs per reviewer |
|---|---:|---:|---:|
| 58 | 92 / 150 | 34 / 50 | 66 |
| 60 | 79 / 150 | 29 / 50 | 53 |
| 65 | 52 / 150 | 19 / 50 | 29 |

### Review packet

We prepared `baseline-review.zip` with the exact prompts and original PNGs for 66 eligible pairs across 34 clips. The review ZIPs are generated locally. The individual review JSONs and consolidated summaries are stored under `data/review/`.

The [team review config](config/team-review.json) uses a MUSIQ cutoff of 58 for both phases, based on the development duration test. It uses the same 0.75-second frame interval and equal weights for consistency, visibility, prompt adherence, and useful variation. We required all three team members to verify the same tattoo before a pair could be selected. For qualifying pairs, the coordinator tool takes the median per criterion and selects the highest weighted total per clip. Ties go to the lowest image IDs. Agreement and rejected pairs are preserved for analysis.

### Baseline team review and export

The three of us independently rated all 66 baseline candidate pairs. We unanimously verified the same tattoo on 56 pairs and split on 10. Of the 50 planned clips, 16 had fewer than two frames pass MUSIQ, four had eligible pairs without a unanimous match, and 30 yielded an approved pair. The baseline pair yield was **30 / 50 (60%)**.

The [baseline export](data/pairs/baseline/) contains 60 PNGs and a [manifest](data/pairs/baseline/pairs.jsonl) with each selected pair's prompt, two MUSIQ scores, consolidated ratings, and frame checksums. The [individual baseline submissions](data/review/baseline-review/) and [baseline summary](data/review/baseline-summary.json) record the independent ratings and selection outcomes. The official export and the reviewed database snapshot were verified against the original frame hashes.

| Criterion | Mean consensus rating across 56 unanimous matches | Mean consensus rating across 30 selected pairs |
|---|---:|---:|
| Consistency | 4.82 | 4.80 |
| Visibility | 4.68 | 4.60 |
| Prompt adherence | 3.27 | 3.10 |
| Useful variation | 2.00 | 2.17 |

## Proposed generation recipe

During baseline review, we repeatedly flagged tattoos that missed the requested motif. We also gave low useful variation scores to many selected pairs.

The 50-prompt proposed batch completed with the second prompt revision and CFG 3.0 on an NVIDIA L4. Generation and export took 448.84 seconds per clip on average, or 6 hours 14 minutes summed across clips. The proposed run folder contains all 50 MP4s, their original JSON sidecars, the frozen plan, and the package log. The importer verified the sidecars against the plan and the MP4 checksums.

The three-clip guidance test increased video classifier-free guidance (CFG) from 3.0 to 4.0. It averaged 423.4 seconds per clip versus 417.7 seconds for the matching 49-frame duration-test runs. We used CFG 3.0 for the proposed batch so the baseline comparison tested the prompt changes at the same guidance setting.

We rewrote the generation prompts for the same 50 scenarios. We described each motif using recognizable visual features and requested a continuous shot with steady exposure. We kept the original tattoo placement, style, framing, and intended occlusion. We scored prompt adherence against the original requirements in both arms. The sidecars and proposed pair export preserve both versions of the prompt. We used the same native LTX-2 19B Dev FP8 checkpoint, seed 42, 49 frames, 768 × 512 resolution, 24 fps, and 40 denoising steps as in the baseline.

### Prompt revision checks

The first rewrite check at CFG 3.0 showed fast zoom in all three clips. The rose clip still faded at both ends, the wolf clip had an extra detached arm and a human-like wolf face, and the mandala was recognizable but some petals merged. For the [second revision](data/metadata/prompts_revised_v2.csv), we requested a locked camera, fixed focal length, and steady exposure from the first frame to the last, and simplified the rose, wolf, and mandala descriptions. We found the second three-clip check better on visual inspection and used that revision for the full batch.

### Proposed generation scoring

We scored 150 proposed frames at 0.00, 0.75, and 1.50 seconds using the same MUSIQ checkpoint and cutoff as the baseline. After restoring the scoring environment, twelve baseline control frames reproduced their stored scores exactly. The proposed review ZIP contains 88 candidate pairs across 40 clips and shows the revised prompt sent to LTX-2. The three of us used this same packet and scored prompt adherence against the original requirements.

| Pre-review metric | Baseline | Proposed |
|---|---:|---:|
| Median frame MUSIQ | 60.74 | 63.99 |
| Frames with MUSIQ ≥ 58 | 92 / 150 | 109 / 150 |
| Clips with at least two passing frames | 34 / 50 | 40 / 50 |
| Candidate pairs per reviewer | 66 | 88 |

### Final team review and pair yield

The three of us independently rated all 88 proposed candidate pairs. We unanimously verified tattoo identity on 78 and split on 10. Of the 50 clips, 10 had fewer than two MUSIQ-passing frames and four had eligible pairs without a unanimous match. The [proposed export](data/pairs/proposed/pairs.jsonl) contains 36 approved pairs and 72 PNGs. Its manifest records the original evaluation prompt, the revised generation prompt, both MUSIQ scores, and the consensus ratings. The [individual proposed submissions](data/review/proposed-review-v2/submissions/) and [proposed summary](data/review/proposed-summary.json) provide the underlying review records.

| Final outcome | Baseline | Proposed |
|---|---:|---:|
| Approved pairs per 50 planned clips | 30 (60%) | 36 (72%) |
| Unanimous tattoo matches among candidate pairs | 56 / 66 | 78 / 88 |
| Mean consistency of selected pairs | 4.80 | 4.97 |
| Mean visibility of selected pairs | 4.60 | 4.69 |
| Mean prompt adherence of selected pairs | 3.10 | 3.72 |
| Mean useful variation of selected pairs | 2.17 | 2.06 |
| Mean weighted rubric score of selected pairs | 73.33 / 100 | 77.22 / 100 |

Of the 50 prompt IDs, 26 yielded a pair in both arms, 10 only in proposed, four only in baseline, and 10 in neither. Across the 26 matched IDs, mean prompt adherence rose from 3.04 to 3.69 and mean useful variation fell from 2.15 to 1.96. These are descriptive results for the clips we generated and the ratings we recorded.

## Reproduce the study

The original [README](README.md) covers database setup. The Colab notebooks bundle the runner and prompt CSVs, with `SOURCE_REPO = None` using the bundled assets. We ran them on an L4 with High RAM and used a Colab `HF_TOKEN` secret for the pinned [Gemma encoder](https://huggingface.co/google/gemma-3-12b-it-qat-q4_0-unquantized). Allow about 60 GiB of VM scratch for the checkpoints. After changing runner code or prompt CSVs, refresh notebook assets with `python notebooks/sync_colab_assets.py`. Use the same frozen plan and Drive output folder to resume interrupted generation.

### Rebuild the baseline review packet

With the baseline clips imported and scored, rebuild the baseline review ZIP from the repository root.

```bash
PYTHONPATH=src python -m database.team_review packet --output data/review/baseline-review.zip
```

### Reproduce proposed generation

1. Upload [03_ltx2_proposed_batch.ipynb](notebooks/03_ltx2_proposed_batch.ipynb), select an L4 with High RAM, and enable the same `HF_TOKEN` secret used for the baseline. Leave `SOURCE_REPO = None`. The notebook bundles both original prompt CSVs and the runner.
2. Upload [prompts_revised_v2.csv](data/metadata/prompts_revised_v2.csv) to Drive and point `REVISED_PROMPT_CSV` to it. It contains all 50 original scenario IDs and attributes with revised generation text.
3. Set `RUN_MODE = "rewrite_check"` and preview the plan. Confirm three jobs in this run and 50 in the frozen plan. Set `RUN_GENERATION = True`, rerun the plan cell, then run the environment and generation cells. Compare the three outputs against baseline dataset prompts 1–3 for motif, visible fades at either end, and MUSIQ at 0, 0.75, and 1.50 seconds.
4. If the check is usable, switch to `RUN_MODE = "batch"` with the same CSV and CFG. Rerun the plan and generation cells. Verified clips from the check count toward the 50 and are skipped. The second revision saves to `TattooGen/runs/ltx2_proposed_revised_v2_cfg3`. Changing the CSV contents after generation starts requires a new filename and output folder. Keep the plan, MP4s, sidecars, and failure logs.

The notebook retains `development` mode for the earlier CFG 4.0 test on the original model-selection prompts. Those three clips can be compared with the matching 49-frame [duration-test clips](https://drive.google.com/drive/folders/1rS7bj-mB4U088nJ-NN2Ld60uAfhYXxzV). Batch mode with no revised CSV runs the guidance-only experiment in a separate folder.

### Reproduce scoring and review

From the repository root, point `RUN_DIRECTORY` at the downloaded batch folder. Run the commands in the same Python environment used for baseline MUSIQ. Keep each original JSON beside its MP4.

```bash
export PYTHONPATH=src
RUN_DIRECTORY=/absolute/path/to/ltx2_proposed_revised_v2_cfg3
python -m database.dataset import "$RUN_DIRECTORY"/proposed-ltx2-*.json > /tmp/tattoogen-proposed-imports.txt
awk '/: generation [0-9]+$/ {print $NF}' /tmp/tattoogen-proposed-imports.txt |
  while read -r generation_id; do
    python -m database.process_video prepare --generation-id "$generation_id" \
      --config config/proposed-scoring.json || break
  done
python -m database.team_review packet --phase proposed \
  --source ltx2-proposed-raw-musiq --output data/review/proposed-review.zip
```

Have the same three people independently review the proposed packet. Collect the three JSONs with `--phase proposed --source ltx2-proposed-raw-musiq` and a new summary path. Export with `--experiment ltx2-team-review-v1 --method proposed --output data/pairs/proposed`.

Compare both arms by prompt ID. Report the fraction of frames passing MUSIQ, reviewer agreement, the four human criteria for approved pairs, and approved pairs per 50 planned clips. Keep failed generations and clips without an approved pair in the yield denominator.
