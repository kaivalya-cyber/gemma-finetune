# Sampling more only helps if you can select

**Kaivalya Singh** — Evergreen Valley High School

Paper: [`paper.pdf`](paper.pdf) · Source: [`paper.tex`](paper.tex)

## Summary

Software-engineering agents can sample several patches per issue, but deployment must submit
one without evaluation labels. This paper audits label-free patch selection on 94,341
issue-by-configuration units over 41,073 public SWE trajectories (eleven three-attempt
configurations plus one eight-attempt arm) from two public corpora. Resolve outcomes turn out
to be largely a property of the issue, the fixed-budget curve barely moves with more samples,
and every cheap signal sits close to chance — including a local Gemma 4 26B-A4B Q4_0 judge.
Cross-fit difficulty certifies selectability at some thresholds but needs sibling labels and was
not blind. Conclusion: sampling more alone does not make selection deployable with the
label-free signals these trajectories contain.

## Headline numbers

| Result | Value |
|---|---|
| Audit size | 94,341 issue-by-configuration units · 41,073 issues |
| Resolve is an issue property | ICC **0.646–0.864** |
| Fixed-budget curve f(k) | moves at most **1.07 pp** |
| Oracle pass@K vs selected | leads by **4.82–15.75 pp** |
| Cheap label-free signals | AUROC **0.51–0.58** |
| Agreement above a random draw | 7 of 11 configurations (sign test p = 0.549) |
| Own tests as a signal | within-issue AUROC 0.5125 (95% CI 0.4973–0.5286, p = 0.119) |
| Cross-fit difficulty certification | 2/11, 10/11, 11/11 at α = 0.05, 0.10, 0.20 |
| Gemma 4 26B-A4B Q4_0 judge | 0.5786 (0.5587–0.5987), +0.0209 over exit reason; misorders ~42% of mixed pairs |

## Reproduce

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
bash reproduce_all.sh
```

`reproduce_all.sh` runs the recon pass, fetches the patch columns for the eleven frozen
configurations from the public Hugging Face datasets, canonicalises patches, runs the
normalizer validation gate and every pre-registered analysis, then writes `results/` and
`figures/`.

**Data note:** the raw patch caches under `out/` (~7 GB of parquet) are not committed — the
reproduce script downloads them. `build/` holds archived paper build clones and is also
excluded.

## What is in here

- `paper.tex`, `paper.md`, `paper.pdf` — the paper
- `src/`, `scripts/`, `tests/` — the analysis code
- `results/`, `tables/`, `figures/` — reported numbers and figures
- `PREREG*.md`, `DEVIATIONS.md`, `AUDIT.md`, `CLAIMS_LEDGER.md`, `WEAKNESSES.md` — the pre-registration
  record, deviations log and self-audit trail behind every claim
- `notebook_public.ipynb` — the public notebook

## Licence

MIT — see [`LICENSE`](LICENSE).
