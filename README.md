# ISYV-Bench

Evaluation benchmark for the **ICQ (Identity-Conditioned Querying)** task: given a
multi-shot video clip and a reference image of one person in it, answer a question
about that specific person (what they do, who they interact with, where they go,
and why).

This release contains the annotation file only. Videos and reference images are not
redistributed (see [Media](#media)).

## Contents

```
isvy_bench.json   1,600 question–answer pairs
```

## Statistics

| Item | Value |
| --- | --- |
| QA pairs | 1,600 |
| Unique video clips | 1,482 |
| Unique reference (character) images | 1,499 (one sample's image is unavailable upstream) |
| Difficulty levels (`level`) | 5 tiers: 200 / 400 / 600 / 200 / 200 |
| Cognitive levels (`draw_level`) | 6 tiers: 150 / 300 / 350 / 200 / 350 / 250 |
| Question types | 9 |
| Multiple-choice entries (`options`) | 1,450 (average 4.11 options) |
| Entries with chain-of-thought (`cot_content`) | 1,200 |
| Entries with a baseline prediction (`model_output`) | 1,400 |

### Question types

| `question_type` | Count |
| --- | --- |
| `causal_reasoning` | 250 |
| `character_relationship` | 200 |
| `local_motion` | 200 |
| `spatio_temporal_trajectory` | 200 |
| `character_exist_easy` | 150 |
| `multi_action_sequence` | 150 |
| `multi_shot_grounding` | 150 |
| `single_action_choice` | 150 |
| `single_shot_grounding` | 150 |

## Fields

| Field | Description |
| --- | --- |
| `level` | Difficulty tier, 1–5 |
| `draw_level` | Cognitive level, 1–6 |
| `question_type` | One of the nine task types above |
| `question` | Question text; `character[i]` refers to the i-th person in the clip |
| `options` | Answer options (`A. …`, `B. …`), when the item is multiple choice |
| `answer` | Ground-truth answer (`A`–`D`, or the short answer text) |
| `nature_question` | Template-normalised version of `question` |
| `url` | Video file name, e.g. `videos/video_0949.mp4` |
| `image_url` | Reference image file name, e.g. `images/image_1461.jpg` |
| `key_character` | The queried person, e.g. `character[1]` |
| `caption` | Visual description of the reference image |
| `timestamp` | Shot boundaries of the clip (shot index → start–end seconds) |
| `candidate` | Candidate shot indices that contain the key character |
| `associated_characters` | Persons involved in the queried action and their role |
| `character_description` | Appearance description per `character[i]` |
| `gt_shot_index` | Ground-truth shot index that answers the question |
| `cot_content` | Chain-of-thought annotation, when available |
| `consider` | Reasoning hint / key evidence, when available |
| `model_output` | Baseline model prediction, when available |
| `correct` | Whether the baseline prediction is correct |
| `from_class` | Source category, e.g. live-action film, 2D animation, 3D animation, game CG |
| `org_*` | Pre-editing version of the annotation (`org_question`, `org_answer`, …) |

## Media

Videos and reference images are **not** included in this repository (the full set is
several tens of GB and the source footage is third-party licensed material). Every
entry carries the expected file name, so a local copy can be laid out as:

```
videos/video_0001.mp4, videos/video_0002.mp4, …
images/image_0001.jpg, images/image_0002.jpg, …
```

Media access for research purposes can be requested from the authors.

## Notes

- `model_output` / `correct` are a frozen baseline snapshot (a single strong MLLM);
  the snapshot answers 427 of 1,400 items correctly (30.5%). Re-evaluate with your own
  model and ignore these two fields when scoring.
- One sample references an image that no longer exists on the source side; its
  `image_url` is kept for completeness but no file is shipped.

## License

Annotations are released for non-commercial research use. The underlying videos and
images remain subject to their original rights holders and are not covered by this
license.