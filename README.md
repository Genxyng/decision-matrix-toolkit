# Decision Matrix Toolkit — Free AHP Demo

A free, single-file **AHP consistency calculator**: compare up to 8 criteria
two at a time on Saaty's 1–9 scale and get geometric-mean weights,
λmax, consistency index (CI) and consistency ratio (CR) instantly.
Open `index.html` in any browser — it runs fully offline, nothing is uploaded.

## Full toolkit (paid, not in this repo)

The complete **Decision Matrix Toolkit** adds, in one Excel / Google Sheets
workbook with live formulas (no macros):

- **AHP** sheet — up to 8 criteria, automatic reciprocals, weights, CR + RI table
- **TOPSIS** sheet — up to 10 alternatives × 8 criteria, Benefit/Cost
  direction, closeness coefficient and ranking (weights flow in from AHP)
- **Weighted Scoring** — quick 1–10 scoring with normalised weights
- **Sensitivity analysis** — shift one weight ±10 points (sweep −20…+20)
  and see whether the winner flips
- A fully worked fictional supplier example and a blank printable template
- A 14-page English guide + 2-page Indonesian summary + CSV templates

Planned price: **$14** on Gumroad (listing not yet published — this repo is
the free demo and documentation only; the paid files are not included here).

## Transparency

This demo and the toolkit were **created with AI assistance**. All text,
templates and examples are original; example companies and numbers are
fictional. Formulas were verified against published worked examples:
the classic AHP matrix [[1,3,5],[1/3,1,3],[1/5,1/3,1]] reproduces the
published weights 0.6370 / 0.2583 / 0.1047 with CR 0.0332, and TOPSIS
closeness values match an independent implementation to <1e-15.

Methods: AHP (Saaty, 1980) and TOPSIS (Hwang & Yoon, 1981). This is a
decision aid — it structures judgement, it does not guarantee outcomes.

## License

The demo in this repo may be used and shared freely with attribution.
The full toolkit is licensed for personal / small-team internal use;
resale or redistribution of the toolkit itself is not permitted.
