# Decision Matrix Toolkit demo

Free AHP calculator in one HTML file. Open `index.html`, compare up to
8 criteria two at a time using Saaty's scale from 1 to 9, and it works out
the weights and the consistency ratio for you. Works offline. Nothing gets
uploaded anywhere.

I built it as a demo for the full toolkit, which is a spreadsheet for Excel
and Google Sheets. That one also does TOPSIS ranking for up to 10 options,
weighted scoring, and a sensitivity sheet where you drag one weight around
to see if the winner changes. There is a worked example with a made up
supplier, a blank template, a 14 page guide in English and a short summary
in Indonesian.

Planned price is $14 on Gumroad. It is not published yet, so right now this
repo is just the demo.

A note on how it was made. I used AI help for the demo and the toolkit, and
the examples are fictional. The formulas I checked against published worked
examples. The classic AHP matrix with rows 1 3 5, then 1/3 1 3, then
1/5 1/3 1 gives weights 0.6370, 0.2583 and 0.1047 with a CR of 0.0332,
which matches the books. TOPSIS closeness values matched an independent
implementation to under 1e-15.

AHP is from Saaty in 1980. TOPSIS is from Hwang and Yoon in 1981. Use it to
structure your thinking, not to replace it. It cannot promise the outcome.

Use and share the demo freely, just credit where it came from. The full
toolkit is for personal or small team use. Please do not resell it.
