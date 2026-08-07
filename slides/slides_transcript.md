# Slide Transcript — "Decomposing Driver Performance: Mean vs Variance in Formula 1"

Transcribed from the Zoom screen-recording `video1720498645.mp4` (Craig Allen, presented 2025-12-18). Each section corresponds to `slide-NN.png` in this directory. Slide numbers are confirmed against the Zoom page-counter overlay ("N / 19") visible in the recording.

Notes on recording limitations (see also the accompanying report): on slides 6 and 15 the bottom of the slide content is cut off by the edge of the screen-recording frame itself (not a cropping artifact — the source capture is 1920x1080 and the slide content runs past the bottom edge). Transcriptions below include everything that is legible; anything suspected to be cut off is flagged.

---

## Slide 1: Decomposing Driver Performance

**Decomposing Driver Performance**
**Mean vs Variance in Formula 1**

Craig Allen
2025-12-18

---

## Slide 2: The 2025 Formula 1 World Champion

**Lando Norris** won his first World Championship in 2025, defeating four-time champion Max Verstappen.

This raises a question:

> Did Norris get *faster*, or did he get *more consistent*?

Image caption: "Lando Norris - 2025 World Champion"

---

## Slide 3: Research Questions

**Primary Question:**

Can we separate driver improvement into two components?

1. **Mean performance** - raw pace improvement
2. **Variance reduction** - consistency improvement

**Hypotheses:**

- H₁ₐ: Norris improved via faster mean lap times
- H₁ᵦ: Norris improved via reduced lap-to-lap variance

---

## Slide 4: Why Consistency Matters

Championships are decided by **cumulative points**, not peak speed.

A driver who:
- Makes fewer mistakes
- Avoids costly outlier laps
- Delivers reliable finishes

…can outperform a faster but more volatile competitor.

(Right side: embedded F1 onboard video clip of a car's front wing/tire, F1 logo watermark bottom-left of video.)

---

## Slide 5: The Competitor: Max Verstappen

**Max Verstappen** dominated 2022-2023 with Red Bull.

- 2022: 15 wins
- 2023: 19 wins (record)
- 2024: 9 wins
- 2025: Runner-up

Known for exceptional raw pace and racecraft.

Image caption/context: photo of Max Verstappen in Red Bull racing suit.

---

## Slide 6: Data Overview

**Source:** FastF1 Python Library

**Scope:**
- 2022-2025 seasons
- Race sessions only
- Dry conditions only
- Green flag laps only

**Sample Size:**
- 73,182 laps
- 31 drivers
- 82 race events
- 22 unique circuits *(this bullet is at the very bottom edge of the recording frame — it is legible but may be the last item; any further bullets below it, if they exist, are cut off by the recording)*

**Key Variables:**

| Variable | Description |
|---|---|
| `pct_of_reference` | Normalized lap time |
| `Driver` | 3-letter code |
| `Team` | Constructor |
| `year` | Season |
| `Compound` | Tire type |
| `TyreLife` | Laps on tire |
| `stint_id` | Unique stint *(table may continue below the visible frame — the row for stint_id's description "Unique stint" is the last one visible; the table appears complete but the very bottom edge is at the frame limit)*

---

## Slide 7: Tire Degradation: Non-Linear Effects

Chart: "Tire Degradation Example (Norris Only) LOESS Smoothing" — line chart, x-axis "Tire Life (Laps)" (0–40), y-axis "Normalized Lap Time" (1.02–1.08), three compound lines (HARD, MEDIUM, SOFT) with confidence bands. SOFT (red) starts highest (~1.06) and shows a bump around 15-20 laps before declining; MEDIUM (yellow/gold) stays fairly flat around 1.045–1.06; HARD (gray) is lowest and flattest, around 1.04–1.05.

Caption: "Reproduced Tire Degradation Chart"

**Key insight:** Soft tires degrade faster after 15-20 laps

This motivates the `TyreLife` + `TyreLife_sq` terms in the model.

---

## Slide 8: The Mixed Effects Model

**Hierarchical Structure:**

Model equation (as displayed):

pct_of_reference₍ᵢⱼₖₛ₎ = β₀ + β₁yearₛ + β₂Driverᵢ + β₃(Driverᵢ × yearₛ) + **X**γ + u₍stint₎ + v₍k,s₎ + ε

where: X included fixed effects of laps, drivers, tea[m]s, season, and individual races. *(Note: the slide text reads "tea,s" — appears to be a typo for "teams" in the original slide.)*

- u₍stint₎ is a random intercept for stint
- v₍Team:year₎ is a random intercept capturing car performance
- ε is the residual error.

---

## Slide 9: Why Mixed Effects

| Component | Purpose |
|---|---|
| `stint_id` random intercept | Captures within-stint correlation (fuel, tires) |
| `Team:year` random intercept | Isolates car performance from driver skill |
| `Driver:year` interaction | Measures driver improvement *beyond* car gains |

---

## Slide 10: Isolating Car vs Driver Effects

**Team:year Effects (Car)**

| Team | 2022 | 2025 | Change |
|---|---|---|---|
| McLaren | +0.18% | +0.25% | +0.07% |
| Red Bull | +0.24% | -0.01% | -0.25% |
| Ferrari | +0.10% | -0.02% | -0.12% |
| Mercedes | +0.20% | +0.12% | -0.08% |

*Negative = faster car*

Lando Norris' performance improvement cannot be solely attributed to development by McLaren.

The +0.07% change suggests McLaren actually got *slower* relative to the field.

This rules out car development as the explanation for Norris's championship.

---

## Slide 11: Driver Improvement Slopes

| Driver | Slope (%/year) | Interpretation |
|---|---|---|
| PIA | -0.37 | Improving fastest |
| NOR | -0.30 | Improving |
| VER | +0.32 | Getting slower* |
| HAM | +0.42 | Getting slower* |
| LEC | +0.49 | Getting slower* |

*Relative to baseline year trend

**But:** Norris's slope is **not statistically significant** vs the field

Bootstrap 95% CI for `Driver:year` interaction: [-0.008, +0.003]

---

## Slide 12: The Key Insight: Variance Reduction

**Norris's Residual SD by Year:**

| Year | SD (%) | Change |
|---|---|---|
| 2022 | 0.848 | – |
| 2023 | 0.749 | -11.7% |
| 2024 | 0.752 | +0.5% |
| 2025 | 0.653 | -13.2% |

**Cumulative: -23% reduction**

**Comparison to Rivals:**

| Driver | Change 2022-2025 |
|---|---|
| NOR | -23.0% |
| VER | +2.2% |
| LEC | +2.6% |
| HAM | +7.8% |

Norris is the **only** top driver with substantial variance reduction.

---

## Slide 13: Statistical Significance

**Brown-Forsythe Test** (robust to non-normality):

H₀: σ²₂₀₂₂ = σ²₂₀₂₃ = σ²₂₀₂₄ = σ²₂₀₂₅

| Driver | F-statistic | p-value |
|---|---|---|
| NOR | 8.14 | < 0.001 |
| VER | 5.25 | 0.001 |
| LEC | 4.77 | 0.003 |
| HAM | 3.72 | 0.011 |

---

## Slide 14: Visualizing the Shrinking Distribution

Chart: "Evolution of Lando Norris's Performance Spread" — violin/box plot by season (2022, 2023, 2024, 2025) on x-axis "Season", y-axis "Residual (Deviation from Target Pace)" from -2.0% to 2.0%. Subtitle on chart: "The narrowing distribution shows a 23% reduction in lap-to-lap variance." The violins visibly narrow from 2022 to 2025, with boxplots centered near 0%.

Caption: "Reproduced Variance Chart"

The distribution **narrows** each year = fewer extreme laps = more consistent.

---

## Slide 15: The McLaren MCL38/MCL39

Image caption: "McLaren MCL38 - Norris's championship-winning car"

**The car effect is controlled for.**

Our model's `Team:year` random effect absorbs car development.

What remains is **driver skill**.

Norris's consistency improvement is *not* explained by:
- Car upgrades
- Team strategy
- Tire allocation *(this bullet sits at the very bottom edge of the recording frame; it is legible, but if there were additional bullets below it they are cut off by the recording)*

---

## Slide 16: Summary of Findings

| Hypothesis | Evidence | Conclusion |
|---|---|---|
| H₁ₐ: Mean improvement | Norris improved, but not significantly more than field | **Not supported** |
| H₁ᵦ: Variance reduction | 23% reduction, statistically significant, unique among top drivers | **Supported** |

---

## Slide 17: Summary of Findings (cont.)

**Decomposition:**

| Component | Estimate | Source |
|---|---|---|
| McLaren car | +0.07% (slower) | Team:year effect |
| Norris mean pace | -0.30%/year | Driver:year interaction |
| Norris consistency | -23% SD | Residual analysis |

(Note: "-0.30%/year" appears highlighted/selected in the recording — a presenter annotation artifact, not part of the slide design.)

---

## Slide 18: Conclusions

1. Driver performance can be decomposed into **mean** and **variance** components
2. Norris's championship is best explained by **consistency improvement** rather than raw speed gains
3. A 23% reduction in lap-to-lap variance translates to:
   - Fewer costly mistakes
   - More reliable finishes
   - Better points accumulation
4. This supports the racing adage: *"Championships are won by finishing races"*

---

## Slide 19: Limitations

- **Fuel load proxy:** `LapNumber` is imperfect for fuel mass
- **Track evolution:** Rubber buildup not explicitly modeled
- **Position effects:** "Dirty air" aerodynamics not captured
- **Model convergence:** Some rank deficiency due to incomplete driver-year combinations
- **Qualifying excluded:** Different dynamics may reveal complementary patterns
