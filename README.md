# Task 2 : Loom Fault Classifier from Vibration Data

Tantuvi Textiles (fictional) wants early warnings from loom vibration. This project cleans 223 two-second recordings, turns 201 usable ones into features, and tests how well a random forest names the loom's condition.

## Results

| Test | Macro-F1 (mean ± spread) |
|---|---|
| Baseline: always "normal" | 0.19 ± 0.01 |
| Scheme A: shuffled clips | 0.99 ± 0.02 |
| **Scheme B: unseen looms** | **0.94 ± 0.05** |

![Confusion matrix](confusion_matrix.png)

## Which number to believe

I trust Scheme B. In Scheme A the clips are shuffled, so the model trains and is tested on clips from the same looms. Each loom has its own ringing sound, and in this survey a faulty loom always has the same fault. So the model can score well by recognising the loom. In Scheme B, all clips from a loom stay on one side, so the model has to recognise the fault itself. The score drops from 0.99 to 0.94. The engineer should plan with 0.94, because the mill will use the model on looms we never recorded.

## What matters most

- **Running speed:** a slipping belt slows the 10 Hz beat; misalignment moves the strongest peak to 20 Hz.
- **Energy at 500-1000 Hz:** worn bearings add short, sharp bursts, which are high-pitched.
- **Spectral centroid:** the "average pitch". It rises with bearing wear and falls with misalignment.

## What gets confused

The model got 9 of 201 clips wrong. In 8 of them it called a real fault normal, and 5 of those were belt slip. Three came from one loom that was slipping but still ran at 9.7 to 9.9 Hz, so its speed looked healthy. I would try comparing each clip with a healthy recording of the same loom.

## Limitation

Each faulty loom shows only one kind of fault, and only five looms have belt slip. So the score for a new loom is uncertain. Use the model next to an inspection, never alone.

## Files

- `loom_vibration_faults.ipynb`: all steps, with outputs
- `features.csv`: one row per usable recording
- `cleaning_log.md`: dropped and fixed recordings
- `uninspected_predictions.csv`: six unlabelled recordings
- `error_review.md`: 15 difficult recordings

To run it, put the task zip next to the notebook.

*All data is synthetic. Do not use this for safety decisions.*
