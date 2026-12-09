# LLM Vulnerability Detection: A Paired Evaluation on PrimeVul

Nicholas Haswell, Kennesaw State University, CS 7545 AI for Security and Privacy.

Do large language models actually detect vulnerabilities, or do they guess "vulnerable" too often? This project evaluates Claude and GPT on paired vulnerable and patched functions from the PrimeVul dataset, using a paired design that punishes lazy guessing: a model only gets a pair right when it flags the vulnerable version and clears the patched one.

## Results

![Function-level versus pair-wise accuracy](figures/cs7545_accuracy.png)

![CWE naming accuracy](figures/cs7545_cwe.png)

100 pairs, 400 evaluation records (200 per model).

| Metric | Claude | GPT |
|---|---|---|
| Function-level accuracy | 0.490 [95% CI 0.422-0.559] | 0.505 [95% CI 0.436-0.574] |
| Pair-wise accuracy | 0.040 [0.016-0.098] | 0.040 [0.016-0.098] |
| CWE exact (flagged true vulns) | 0.131 | 0.186 |
| CWE family (flagged true vulns) | 0.321 | 0.407 |

- McNemar exact test, function-level: p = 0.711. No statistically detectable difference between the models at this sample size.
- Pair-wise accuracy of 0.040 for both models is the headline: function-level scores near 0.50 collapse once the paired design requires discrimination between vulnerable and patched code.
- Failure-case mining shows most errors are over-flagging: models label patched functions vulnerable (P-V outcomes dominate).

Full numbers: [results/summary.md](results/summary.md).

## Method

1. **Dataset load** (`notebooks/01_dataset_load.ipynb`): inspect the PrimeVul schema, verify the vulnerable/patched pair structure, examine the CWE distribution, build and freeze a stratified evaluation sample.
2. **Evaluation** (`notebooks/02_evaluation.ipynb`): run Claude and GPT inference with identical prompts, separate output folders per model, then compile and score.
3. **Analysis** (`notebooks/03_analysis.ipynb`): headline metrics with 95% confidence intervals, McNemar significance testing, CWE exact versus family accuracy, failure-case mining, and explanation review for selected cases.

## Team and attribution

Team project, 3 members. I designed the evaluation sample, built the inference and analysis pipeline, and ran the statistical analysis and reporting. The inference harness integrates a teammate's repository (Mark Paulraj), cloned in the evaluation notebook; credit and license for that code remain with its author. Teammates also presented slides from the final presentation.

## Limitations

- 100 pairs is a small sample; confidence intervals are wide and the McNemar result should be read as "no detectable difference at this size," not proof of equivalence.
- PrimeVul labels inherit noise from commit-based labeling.
- Results reflect the model versions and prompts used in July 2026.

## Reproduce

Notebooks were developed in Google Colab with data on Google Drive. Paths are marked `<DRIVE_ROOT>`; point them at your PrimeVul copy and results folders. API keys load from Colab Secrets (never committed).

```bash
pip install -r requirements.txt
```
