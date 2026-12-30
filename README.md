# Baseball Feature Design Hackathon

## Overview

Deterministic Statcast feature engineering across eleven seasons, producing interpretable team-game aggregates of pitch physics, mechanics, selection, geometry, and outcomes data.

This project constructs deterministic, interpretable team-game features from
Statcast pitch-level records spanning the 2016–2026 seasons.

The objective is feature design rather than predictive modeling. The resulting
features describe pitch physics, release mechanics, plate geometry, pitch
selection, batter events, and game outcomes.

## Final deliverables

| File | Description |
|---|---|
| `features_final.csv` | Final team-game feature matrix with 38 engineered features |
| `feature_dictionary.csv` | Definitions, feature families, and representations |
| `feature_selection_audit.csv` | Retained and excluded feature rationale |
| `final_validation_report.csv` | Structural and numerical validation results |
| `technical_writeup.md` | Full methodology and statistical evidence |

## Dataset scope

- Seasons: 2016–2026
- Original engineered feature set: 40
- Final retained features: 38
- Excluded features: 2
- Team-game rows: 51,274
- Unique games: 25,637

## Feature families

| Family | Features |
|---|---:|
| Pitch workload | 3 |
| Velocity and velocity dynamics | 3 |
| Pitch kinematics and movement | 5 |
| Release mechanics and spin | 3 |
| Plate and strike-zone geometry | 7 |
| Pitch selection | 6 |
| Pitch and batter events | 7 |
| Game outcomes | 4 |
| **Total** | **38** |

## Methodological constraints

- Deterministic feature engineering.
- No trained or machine-learned features.
- No normalization, percentages, or per-pitch/per-inning rates.
- No external data sources.
- Raw counts, sums, and geometric aggregates.
- Two team-level records per game.

## Validation

The final output was checked for:
- Duplicate game/team keys.
- Two unique teams per game.
- Missing values.
- Non-finite values.
- Constant features.
- Expected feature count.

See `final_validation_report.csv` for the recorded checks.

## Reproducibility

The original `features.csv` is preserved. The final output is generated as a
separate file. The feature dictionary and selection audit document the
semantics and rationale of the final feature set.

## Privacy and submission

Follow the competition's sharing restrictions. Keep the notebook and feature
files private and share only with the authorized host until the competition
announces its winners.
