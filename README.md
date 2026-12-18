# Code for: A Framework and Checklist for Validity Threats in Foundation Model Research

In this repository, we collect the code for the experiments in the ICLR 2027 paper ``A Framework and Checklist for Validity Threats in Foundation Model Research''.

## Overview

The paper contains four experiments, each of which illustrates validity threats of one research strategy. Each experiment has its own folder in `experiments/`:

| Experiment | Paper | Folder |
|---|---|---|
| Success and failure of scaling laws | Section 3.1, Figure 3, Appendix F.1.3 | [`experiments/proxy-scaling-laws`](experiments/proxy-scaling-laws) |
| Fine-tuning as a proxy for pretraining in privacy measurements | Section 3.2, Figure 4, Appendix F.2.3 | [`experiments/proxy-finetuning-privacy`](experiments/proxy-finetuning-privacy) |
| Confounding in observational analyses of data mixtures | Section 4, Figure 5, Table 4, Appendix G.3 | [`experiments/observational-confounding`](experiments/observational-confounding) |
| Exchangeability and interference in single-run estimates of memorization | Section 5, Figure 7, Appendix H.1.2 | [`experiments/single-run-memorization`](experiments/single-run-memorization) |

## Adding code

1. Put the code into the folder of its experiment, and delete the `.gitkeep` file there.
2. List the dependencies with versions in `requirements.txt` (or `environment.yml`) in the experiment folder.
3. Keep large files out of git: no model checkpoints and no raw training data. Upload larger outputs elsewhere, for example to Hugging Face, and link to them.
4. Use paths relative to the experiment folder, and remove cluster paths, user names and API keys.
