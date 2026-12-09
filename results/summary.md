# Results summary

Evaluation run: 100 PrimeVul pairs, 400 records, models Claude and GPT, identical prompts.

## Function-level accuracy (n = 200 per model)

- Claude: 0.490, 95% CI [0.422, 0.559]
- GPT: 0.505, 95% CI [0.436, 0.574]

## Pair-wise accuracy

A pair counts as correct only when the vulnerable function is flagged and its patched counterpart is cleared.

- Claude: 0.040, 95% CI [0.016, 0.098]; outcomes P-C 4, P-V 80, P-B 10, P-R 6
- GPT: 0.040, 95% CI [0.016, 0.098]

## Significance

- Function-level discordant pairs: only-Claude-correct 13, only-GPT-correct 16; McNemar exact p = 0.711
- Pair-wise discordant pairs: 3 and 3; McNemar exact p = 1.000
- Interpretation: p >= 0.05 means no statistically detectable difference at this sample size.

## CWE naming accuracy

Denominator: true vulnerabilities the model flagged (CWE naming is only meaningful when the model said "vulnerable").

| Model | Flagged true vulns | CWE exact | CWE family |
|---|---|---|---|
| Claude | 84 | 0.131 | 0.321 |
| GPT | 86 | 0.186 | 0.407 |

## Failure pattern

Only 7 of 100 pairs were pair-correct for at least one model. The dominant failure is over-flagging patched code (P-V), which is why pair-wise accuracy collapses relative to function-level accuracy.
