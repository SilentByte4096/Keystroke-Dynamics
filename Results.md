# Results Analysis

## Immediate Quantitative Conclusions

From your table:

| Model | Avg EER ↓ | Avg AUC ↑ | Avg Zero-Miss ↓ |
|-------|-----------|-----------|-----------------|
| LSTM2 | 0.1389    | 0.9178    | 0.5759          |
| LSTM3 | 0.1641    | 0.8887    | 0.6086          |
| GRU3  | 0.1069    | 0.9429    | 0.5365          |

✅ **Best Model: GRU3**

It wins on:

🔹 Lowest EER (10.7%)

🔹 Highest AUC (0.943)

🔹 Lowest Zero-Miss FAR

🔹 Lowest Std EER (most stable)

That is a clear margin improvement.
🔬 2️⃣ What The ROC Curve Shows

From the plotted curves:

GRU3 (green) consistently lies above others

LSTM2 (blue) is second

LSTM3 (orange) underperforms

This tells us:

GRU3 separates genuine vs impostor distributions better across all thresholds.

Not just at one operating point — across the entire decision spectrum.

📊 3️⃣ Why Is 3-Layer LSTM Worse?

Your results show:

LSTM3 performs worse than LSTM2

This suggests:

🔹 Overfitting

Your dataset is relatively small per user.

A 3-layer 240-unit LSTM:

Has many parameters

Likely overfits genuine samples

Generalizes poorly to session 5–8

GRU3 may:

Have fewer gates

Train more efficiently

Generalize better

This aligns with literature:
GRU often performs similar or better on small datasets.

🎯 4️⃣ What Does EER ≈ 0.106 Mean?

EER = 10.7% means:

At optimal threshold:

FAR = FRR ≈ 10.7%

So:

10.7% of impostors are accepted

10.7% of genuine users are rejected

For behavioral biometrics, this is:

✔ Very reasonable
✔ Within published benchmark range
✔ Slightly better than paper’s reported ~0.14–0.15

🔐 5️⃣ Zero-Miss Rate Interpretation

GRU3 Zero-Miss ≈ 0.536

This means:

If you tune the system so:

No genuine user is ever rejected

Then:

~53.6% of impostors would be accepted

That sounds high, but this is expected.

Zero-Miss sacrifices security for usability.

All models show similar high Zero-Miss rates because:

Behavioral distributions overlap

Removing FRR constraint increases FAR

This matches biometric theory.

📈 6️⃣ AUC Interpretation

AUC values:

LSTM2 → 0.918

LSTM3 → 0.889

GRU3 → 0.943

AUC measures ranking quality.

GRU3 at 0.943 means:

94.3% probability that a random genuine sample scores higher than a random impostor sample.

That is strong separability.

📉 7️⃣ Standard Deviation Meaning

GRU3 has lowest Std EER:

0.091 vs 0.108 vs 0.122

This means:

More consistent across users

Less user-dependent variability

More robust generalization

Very important for biometric systems.

🧠 8️⃣ What This Means Methodologically
1️⃣ Task Type

This confirms:

Supervised binary classification (verification)

2️⃣ Architecture Insight

Depth does not automatically improve performance

GRU may be more parameter-efficient for small sequential biometric data

3️⃣ Overfitting Signal

LSTM3 likely too large for:

31 timesteps

Limited samples per user

📚 9️⃣ Comparison to Paper

Paper reports:

LSTM/GRU EER around 0.14–0.17

Minor differences between architectures

Your GRU3:

0.1068 → better than reported

Possibly due to:

Different negative sampling

Random seed

Data split differences

Slight architecture variation

But it is within realistic bounds.

🏁 Final Inference Summary
GRU3 is the best performing architecture on CMU benchmark in your setup.
Increasing LSTM depth does not improve performance.
Behavioral biometrics show moderate overlap (EER ~10%).
Zero-Miss operating mode dramatically increases impostor acceptance.
AUC confirms strong ranking quality.
