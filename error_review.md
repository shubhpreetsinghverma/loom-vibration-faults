# Error review: 15 recordings

From Scheme B, where every loom is predicted by a model that never heard it. The first 9 are wrong. The other 6 are right, but are the ones the model was least sure about. Plots are in section 8 of the notebook.

| Recording | Loom | True | Predicted (probability) | What I see | Group |
|---|---|---|---|---|---|
| LV-0117 | B-05 | belt_slip | normal (0.80) | Beat at 9.9 Hz, almost normal speed; beat peak has a shoulder on its low side and the wander is high (0.28 Hz) | 1 |
| LV-0134 | B-05 | belt_slip | normal (0.78) | Beat at 9.9 Hz; looks steady except for uneven spike heights | 1 |
| LV-0156 | B-05 | belt_slip | normal (0.76) | Beat at 9.7 Hz, slow only by a hair; spikes grow during the clip | 1 |
| LV-0096 | C-01 | belt_slip | normal (0.48) | Clearly slow beat at 9.0 Hz, but tall spikes and strong frame ringing near 310 Hz | 2 |
| LV-0148 | C-01 | belt_slip | normal (0.47) | Clearly slow beat at 8.7 Hz, with the same ringing near 310 Hz | 2 |
| LV-0118 | B-06 | misalignment | normal (0.40) | Obvious 20.5 Hz peak, but tall beat spikes and ringing near 160 Hz | 2 |
| LV-0144 | B-06 | misalignment | normal (0.51) | Obvious 20.6 Hz peak and one at 31 Hz; same ringing near 160 Hz | 2 |
| LV-0072 | B-03 | normal | bearing_wear (0.42) | Clean 10.3 Hz beat, no extra bursts; unusually strong ringing near 310 Hz | 2 |
| LV-0122 | A-02 | bearing_wear | normal (0.50) | Only faint bursts between beats; little energy above 500 Hz (10%) | 3 |
| LV-0061 | B-06 | misalignment | misalignment (0.42) | 20.6 Hz peak, but the 10 Hz beat is also strong; ringing near 160 Hz | 2 |
| LV-0085 | B-06 | misalignment | misalignment (0.51) | Clear 20.6 Hz peak; tall spikes and ringing near 160 Hz | 2 |
| LV-0045 | B-03 | normal | normal (0.46) | Clean 10.3 Hz beat with strong ringing near 310 Hz | 2 |
| LV-0069 | A-05 | normal | normal (0.45) | Quiet loom with small spikes; background noise is a larger share of the signal | 4 |
| LV-0098 | A-05 | normal | normal (0.48) | Quiet loom, thick noise band around the beat | 4 |
| LV-0215 | B-08 | bearing_wear | bearing_wear (0.48) | Dense bursts all through the clip and very strong energy above 500 Hz; stronger than most bearing clips | 3 |

## Groups

1. **Belt slip at almost normal speed (3 clips, all wrong).** The speed gives nothing away. Only the unsteady beat does.
2. **This loom's own ringing hides a clear signal (8 clips, 5 wrong).** The fault, or the healthy beat, is easy to see, but the frame rings at a pitch or strength that is unusual in the training looms.
3. **Unusual strength of bearing wear (2 clips, 1 wrong).** One is very faint, one very strong.
4. **Quiet loom (2 clips, 0 wrong).** Noise takes a larger share, so the shares above 500 Hz look slightly raised.

## Solve first: group 2

It has the most mistakes, and the information is already in the signal. Idea: compare each clip with a healthy recording of the same loom, so the model sees the change and not the loom's own sound. Group 1 comes next: its errors are the most confident ones, and longer clips would show the wandering speed better.
