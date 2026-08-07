# Decomposing Driver Performance: Mean vs Variance in Formula 1

Lando Norris won his first F1 World Championship in 2025, defeating four-time champion Max Verstappen. This project asks a simple question: **did Norris get faster, or did he get more consistent?**

Using a hierarchical mixed-effects model on ~73,000 race laps (2022–2025), driver performance is decomposed into two components — mean pace and lap-to-lap variance — after statistically isolating car/constructor development from driver skill. The answer: Norris's year-over-year gain in raw pace was unremarkable relative to the field, but his reduction in lap-to-lap variance was not. His residual standard deviation fell by roughly 23% from 2022 to 2025, a decline that is both statistically significant and unique among the sport's top drivers over the same period. In a championship decided by cumulative points rather than peak speed, consistency — not speed — looks like the better explanation for the title.

## What's here

- **[`presentation.pdf`](presentation.pdf)** — the presentation deck, reconstructed frame-by-frame from a recording of the live presentation (the original slide source file was lost; see `slides/slides_transcript.md` for a full text transcript alongside the individual slide images).
- **[`analysis.qmd`](analysis.qmd)** — the full analysis: data prep, model specification, diagnostics, hypothesis tests, and conclusions. This is the actual paper submitted for STA9797 (Baruch College, Zicklin School of Business).
- **[`VERSION_SUBMITTED STA9797_Final_Project-1.pdf`](<VERSION_SUBMITTED STA9797_Final_Project-1.pdf>)** — the rendered paper.
- **[`f1_predict.qmd`](f1_predict.qmd)** — a smaller, separate analysis estimating driver ability from 2025 head-to-head race results via a Bradley-Terry model, independent of the lap-time-based approach above.

## Method, briefly

Lap times are pulled from [FastF1](https://github.com/theOehrly/Fast-F1) and normalized against the fastest lap ever recorded at each circuit (within the current regulatory era), so tracks of different lengths are comparable. A linear mixed-effects model (`lme4`) regresses normalized lap time on driver, season, a driver × season interaction (the key term — did *this driver* improve *beyond* what the field or their car did?), tire compound and tire age, and event, with random intercepts for tire stint and for team × season. The team × season random effect is what lets the model separate "the car got faster" from "the driver got better" — without it, Norris's 2025 season and McLaren's 2025 car would be statistically inseparable.

Results are checked two ways: a Brown-Forsythe/Levene test for equality of residual variance across seasons, and a 500-replicate parametric bootstrap for confidence intervals on the driver-improvement slope.

## Reproducing this

Data isn't shipped in this repo — it lives in a local QuestDB instance populated from FastF1, queried live when `analysis.qmd` renders. If you don't have that database, you can still read the full methodology and results in the PDF, or step through the code as documented logic.

```r
quarto::quarto_render("analysis.qmd")
```

## Coming next

A Bayesian extension — modeling lap-time variance directly (rather than via post-hoc residual tests) with a heteroskedastic Stan model, thin-plate splines for tire degradation, and AR(1) autocorrelation for within-stint lap dependence. In progress, not yet included here.
