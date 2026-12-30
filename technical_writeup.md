# From Pitch Physics to Team-Game Structure:
## A Deterministic, Multi-Domain Statcast Feature Engineering Framework

### Abstract

This project develops a deterministic feature-engineering framework for
transforming pitch-level Statcast observations into interpretable team-game
representations. The framework organizes baseball activity across multiple
domains: pitch workload, velocity, pitch kinematics, release mechanics,
plate geometry, pitch selection, batter events, and game outcomes.

The final representation contains 38 engineered features aggregated at the
team-game level. Feature selection was informed by structural equality checks,
candidate count-identity analysis, mutual-information diagnostics, and
volume-adjusted rank-association analysis. No prediction target, trained
feature, or machine-learned representation was used to construct the final
features.

### 1. Research motivation

Pitch-level baseball data contains several complementary forms of information.
A pitch is not described only by its outcome. Its velocity, movement, spin,
release characteristics, and location contribute to its physical and
strategic interpretation. At the same time, the sequence and composition of
pitches produce observable batter events and game outcomes.

A useful feature design should preserve these different dimensions rather
than reducing the game to a small set of conventional box-score statistics.

This project therefore treats feature engineering as a domain representation
problem. The goal is to create deterministic aggregates that preserve
interpretable baseball concepts at the team-game level.

### 2. Dataset and scope

The project uses the competition-provided Statcast data spanning the
2016–2026 seasons.

The original engineered feature matrix contains 51,274 team-game rows,
representing 25,637 games and two team records per game. The initial
feature set contains 40 numerical features and two identifiers:
`game_pk` and `team`.

The feature construction process is restricted to the competition-provided
data. No external datasets or downloaded information are introduced.

Feature availability is treated as a measurement constraint. Fields with
limited historical availability must not be silently represented as
historically complete. The final feature set is based on the competition's
cross-season feature construction and its source-coverage audit.

### 3. Feature engineering framework

All features are deterministic aggregates. They are constructed from
pitch-level observations and grouped into team-game records.

The final feature set contains eight conceptual families.

| Feature family | Count | Representation |
|---|---:|---|
| Pitch workload | 3 | Raw counts |
| Velocity and velocity dynamics | 3 | Sums and squared sums |
| Pitch kinematics and movement | 5 | Magnitude and movement aggregates |
| Release mechanics and spin | 3 | Measurement and displacement sums |
| Plate and strike-zone geometry | 7 | Geometric sums and counts |
| Pitch selection | 6 | Pitch-type counts |
| Pitch and batter events | 7 | Event counts |
| Game outcomes | 4 | Outcome counts |
| **Total** | **38** | |

#### 3.1 Pitch workload

Workload features represent the amount of recorded pitch activity and
batter-facing activity. These features provide the scale and context for
interpreting other team-game aggregates.

#### 3.2 Velocity and velocity dynamics

Velocity is represented through the sum of recorded release velocities,
the sum of squared velocities, and an aggregate of pitch-to-pitch velocity
changes.

The squared sum retains information about the distribution of velocity
magnitudes that is not represented by the ordinary sum alone. These
aggregates are related, but they are not interchangeable.

#### 3.3 Pitch kinematics and movement

Movement features summarize total movement magnitude, horizontal and
vertical movement magnitudes, acceleration magnitude, and changes in
movement vectors.

These features preserve different aspects of pitch behavior. In particular,
the vector-shift aggregate represents changes between pitch movement
vectors rather than simply the amount of movement.

#### 3.4 Release mechanics and spin

Release-related features describe spin rate, extension, and changes in
release point. Release-point displacement is retained because it represents
a different physical concept from total pitch velocity or movement.

#### 3.5 Plate and strike-zone geometry

Geometric features summarize pitch-location distance, horizontal and
vertical plate-location magnitudes, zone membership, and boundary pressure.

The two distance aggregates and the two boundary-pressure counts are
retained as separately engineered representations. Their low volume-adjusted
partial associations in the focused semantic audit indicate that they should
not be assumed to be interchangeable.

#### 3.6 Pitch selection

Pitch selection is represented by counts of fastballs, breaking pitches,
and offspeed pitches, together with the corresponding seen-count
representations.

These features capture pitch composition from distinct aggregation
perspectives. They are not converted into percentages or rates.

#### 3.7 Pitch and batter events

Event features include strikes, balls, whiffs, called strikes, fouls, and
balls put into play.

The final representation deliberately excludes the aggregate `swing_count`
and `contact_count`, while retaining the underlying event components.
This reduces redundant aggregate representation without discarding the
individual event categories.

#### 3.8 Game outcomes

Strikeouts, walks, hits, and home runs are represented as raw event counts.
These are retained as distinct outcome dimensions rather than combined into
a single score.

### 4. Structural and statistical evaluation

Feature evaluation was conducted without a prediction target. The purpose
was to inspect redundancy, shared information, and structural relationships
among engineered features.

#### 4.1 Pairwise equality analysis

All 780 pairwise combinations of the original 40 features were evaluated
for exact equality, near equality, mean absolute difference, maximum
absolute difference, and Pearson correlation.

No pair met the audit's exact-duplicate or near-duplicate thresholds.

This result indicates that the original feature set did not contain
straightforward pairwise duplicates under the chosen numerical tolerances.
It does not imply that all features are statistically independent.

#### 4.2 Count-identity analysis

Candidate count identities were investigated by comparing each count
feature against sums of two or three other count features.

Four high-overlap relationships were identified:

| Candidate identity | Exact equality fraction |
|---|---:|
| `swing_count` = `contact_count` + `whiff_count` | 99.9902% |
| `contact_count` = `foul_count` + `in_play_count` | 99.7445% |
| `swing_count` = `whiff_count` + `foul_count` + `in_play_count` | 99.7348% |
| `pitches_seen_count` = `swing_count` + `called_strike_count` + `ball_count` | 98.1745% |

These relationships are near-identities rather than universal mathematical
equalities. The small number of exceptions is retained in the audit
evidence rather than being concealed.

The first three relationships overlap structurally. In particular, the
`swing_count` and `contact_count` aggregates are largely reconstructable
from their component event counts.

Consequently, `swing_count` and `contact_count` were excluded from the
final feature matrix. Their more granular event components remain.

`pitches_seen_count` was retained because its candidate identity is not
exact and its workload interpretation remains useful.

#### 4.3 Mutual-information diagnostics

Pairwise normalized mutual information was used during the earlier
diagnostic stage to inspect shared statistical information.

The strongest reported relationship was between
`pitch_velocity_sum` and `pitch_velocity_squared_sum`, with NMI of
approximately 0.6851.

Other high-information relationships included pitch workload and velocity
aggregates. These findings are consistent with the fact that aggregate
measurements often share a dependence on the amount of recorded pitch
activity.

Mutual information was treated as a dependence diagnostic, not as a
supervised relevance score. No target variable was introduced.

#### 4.4 Reconstruction diagnostics

Grouped Ridge reconstruction diagnostics were used to examine how well
individual features could be reconstructed from the remaining feature
matrix.

The earlier diagnostic results showed substantial variation. For example,
`pitch_release_point_shift_sum` had a reconstruction R-squared of
approximately 0.3366, `pitch_batters_faced_count` approximately 0.1251,
and `home_run_event_count` approximately 0.1751.

By contrast, several event and workload aggregates were highly
reconstructable.

These values are not predictive performance metrics. They do not establish
that a feature is useless or useful for an unknown downstream task.
They provide evidence about redundancy within the engineered representation.

#### 4.5 Volume-adjusted partial rank association

Each feature was rank-transformed, and its ranked values were regressed
against ranked `pitches_thrown`. Correlations between the resulting
residuals were then calculated.

This diagnostic approximates the association between feature ranks after
removing a linear rank-scale relationship with pitch volume.

The strongest reported relationship was between
`pitch_velocity_sum` and `pitch_velocity_squared_sum`, with a partial
rank correlation of approximately 0.9634.

Other strong associations included the relationship between
`pitches_seen_count` and `zone_center_distance_sum` (approximately 0.9287),
and between `zone_center_distance_sum` and `plate_x_abs_sum`
(approximately 0.8927).

These associations inform interpretation and redundancy review. They are
not formal tests of conditional independence.

### 5. Final feature selection

The final feature matrix retains 38 of the original 40 features.

| Feature | Decision | Rationale |
|---|---|---|
| `swing_count` | Excluded | Near-derived from contact and whiff counts |
| `contact_count` | Excluded | Near-derived from foul and in-play counts |
| Other 38 features | Retained | Preserve distinct domain concepts or useful raw aggregates |

The selection procedure does not remove features solely because they have
high correlation or reconstruction scores. Such a rule would risk
discarding physically distinct measurements that share common workload
variation.

The retained features therefore balance structural redundancy reduction
with domain interpretability.

### 6. Competition constraint compliance

The design follows the stated competition constraints:

- No trained or machine-learned features.
- No predictive target used for feature construction or selection.
- No normalization or conversion into percentages and rates.
- No external data sources.
- Deterministic feature construction.
- Team-game aggregation.
- Raw counts, sums, and geometric aggregates.

The feature matrix is a representation of observed baseball activity,
not a fitted prediction model.

### 7. Limitations

Several limitations should be considered.

First, Statcast measurement coverage varies by field and season. A feature
that is unavailable in earlier seasons cannot be assumed to have been
measured historically merely because the final aggregation contains a
numeric value.

Second, aggregation removes pitch-level ordering and within-game detail.
The team-game representation is therefore not a substitute for the
original pitch sequence.

Third, shared pitch volume can induce strong associations among sums
and counts. Volume-adjusted rank diagnostics reduce one source of shared
association but do not eliminate all confounding or establish causal
relationships.

Fourth, count identities are not universally exact in the observed data.
The near-identity results should be interpreted as empirical structural
evidence, not universal baseball accounting laws.

Finally, target-free diagnostics cannot establish downstream predictive
utility. The evaluation is intentionally restricted to feature structure,
interpretability, and redundancy.

### 8. Reproducibility and deliverables

The final package contains:

- `features_final.csv`: the 38-feature team-game matrix.
- `feature_dictionary.csv`: definitions and conceptual families.
- `feature_selection_audit.csv`: retained and excluded feature rationale.
- `final_validation_report.csv`: structural validation results.
- `README.md`: project overview and reproduction notes.

The original `features.csv` is preserved unchanged.

### 9. Conclusion

This project presents a deterministic multi-domain feature representation
of Statcast activity at the team-game level. Rather than relying exclusively
on conventional outcome statistics, it combines pitch physics, movement,
release mechanics, plate geometry, pitch selection, batter events, and
game outcomes.

The final 38-feature representation reflects a deliberate balance between
domain coverage and structural redundancy. Statistical diagnostics are
used to support feature selection without turning the task into predictive
modeling or introducing learned representations.

The result is an interpretable and reproducible feature-engineering
artifact designed around the competition's constraints.
