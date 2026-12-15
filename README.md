# Decision Matrix Toolkit, free AHP demo

This repo holds a free AHP consistency calculator in a single file. You compare up to 8 criteria two at a time on Saaty's 1–9 scale. The page then works out the geometric-mean weights, λmax, the consistency index CI, and the consistency ratio CR. Just open `index.html` in a browser. It runs offline and uploads nothing.

## The full toolkit

The paid Decision Matrix Toolkit is not in this repo. It is one workbook for Excel or Google Sheets, built with live formulas and no macros. The AHP sheet handles up to 8 criteria, fills in the reciprocals for you, and shows the weights, the CR, and an RI table. TOPSIS ranks up to 10 alternatives across 8 criteria. Each criterion is marked Benefit or Cost, and the ranking comes from the closeness coefficient. Weights carry over from the AHP sheet on their own.

There is also a weighted scoring sheet for quick 1–10 scoring with normalised weights. A sensitivity sheet lets you shift one weight by ±10 points, or sweep it from −20 to +20, to see whether the winner changes. The workbook includes a worked example with a fictional supplier and a blank template you can print. A 14-page English guide, a 2-page Indonesian summary, and CSV templates come with it.

The planned price is **$14** on Gumroad. The listing is not published yet, so for now this repo is only the free demo and its documentation.

## Transparency

I made this demo and the toolkit with AI assistance. The text, templates, and examples are original, and the example companies and numbers are fictional. I checked the formulas against published worked examples. The classic AHP matrix [[1,3,5],[1/3,1,3],[1/5,1/3,1]] gives back the published weights 0.6370 / 0.2583 / 0.1047 with a CR of 0.0332. The TOPSIS closeness values match an independent implementation to <1e-15.

The methods are AHP from Saaty, 1980, and TOPSIS from Hwang & Yoon, 1981. Treat the toolkit as a decision aid. It gives your judgement some structure. It cannot guarantee the outcome.

## License

You may use and share the demo in this repo freely, with attribution. The full toolkit is licensed for personal or small-team internal use. Reselling or redistributing the toolkit itself is not permitted.
