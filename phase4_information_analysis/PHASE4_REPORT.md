# Phase 4 — Target-Free Information Analysis

## Objective

This phase evaluates the structural information content of the engineered baseball features without introducing a prediction target. The analysis focuses on feature dependence, redundancy, reconstructability, and stability.

## Dataset

- Observations: 51,274
- Analyzed features: 40
- Exact duplicate columns: 0
- Constant features removed from diagnostics: 0

## Mutual Information

- Pairwise comparisons: 780
- Mean NMI: 0.0408
- Maximum NMI: 0.6552
- Pairs at or above NMI 0.85: 0

### Strongest Dependencies

| feature_a                        | feature_b                        |      nmi |
|:---------------------------------|:---------------------------------|---------:|
| pitch_velocity_sum               | pitch_velocity_squared_sum       | 0.655187 |
| pitches_thrown                   | pitch_velocity_sum               | 0.60579  |
| pitches_thrown                   | pitch_velocity_squared_sum       | 0.449062 |
| pitches_thrown                   | pitch_zone_center_distance_sum   | 0.382776 |
| pitches_seen_count               | zone_center_distance_sum         | 0.380721 |
| pitch_velocity_sum               | pitch_acceleration_magnitude_sum | 0.374257 |
| pitch_velocity_sum               | pitch_release_extension_sum      | 0.373223 |
| pitches_thrown                   | pitch_acceleration_magnitude_sum | 0.365194 |
| pitches_thrown                   | pitch_release_extension_sum      | 0.364081 |
| pitch_velocity_sum               | pitch_zone_center_distance_sum   | 0.355615 |
| pitch_velocity_squared_sum       | pitch_acceleration_magnitude_sum | 0.338548 |
| pitch_velocity_squared_sum       | pitch_release_extension_sum      | 0.334451 |
| pitch_velocity_sum               | pitch_spin_rate_sum              | 0.322245 |
| pitches_thrown                   | pitch_spin_rate_sum              | 0.316096 |
| zone_center_distance_sum         | plate_x_abs_sum                  | 0.313081 |
| pitch_zone_center_distance_sum   | pitch_ball_count                 | 0.302186 |
| ball_count                       | zone_center_distance_sum         | 0.301736 |
| pitch_velocity_squared_sum       | pitch_zone_center_distance_sum   | 0.300804 |
| pitch_acceleration_magnitude_sum | pitch_release_extension_sum      | 0.29804  |
| pitches_thrown                   | pitch_ball_count                 | 0.296862 |

## Bootstrap Stability

- Bootstrap repetitions: 5
- Stable high-dependency pairs: 0

| feature_a                        | feature_b                      |   mean_nmi |    std_nmi |   min_nmi |   max_nmi |   stability_frequency |
|:---------------------------------|:-------------------------------|-----------:|-----------:|----------:|----------:|----------------------:|
| pitch_velocity_squared_sum       | pitch_velocity_sum             |   0.652356 | 0.00429972 |  0.645068 |  0.657819 |                     0 |
| pitch_velocity_sum               | pitches_thrown                 |   0.607356 | 0.00329616 |  0.602092 |  0.612334 |                     0 |
| pitch_velocity_squared_sum       | pitches_thrown                 |   0.447919 | 0.00394284 |  0.440348 |  0.451638 |                     0 |
| pitches_seen_count               | zone_center_distance_sum       |   0.385901 | 0.00430643 |  0.381174 |  0.391419 |                     0 |
| pitch_zone_center_distance_sum   | pitches_thrown                 |   0.383389 | 0.0032695  |  0.380411 |  0.389654 |                     0 |
| pitch_acceleration_magnitude_sum | pitch_velocity_sum             |   0.37796  | 0.0032722  |  0.3738   |  0.383854 |                     0 |
| pitch_release_extension_sum      | pitch_velocity_sum             |   0.375047 | 0.00605661 |  0.369962 |  0.386206 |                     0 |
| pitch_acceleration_magnitude_sum | pitches_thrown                 |   0.368193 | 0.00355785 |  0.362572 |  0.373736 |                     0 |
| pitch_release_extension_sum      | pitches_thrown                 |   0.36542  | 0.00477095 |  0.360987 |  0.374358 |                     0 |
| pitch_velocity_sum               | pitch_zone_center_distance_sum |   0.356194 | 0.00398526 |  0.351301 |  0.36336  |                     0 |
| pitch_acceleration_magnitude_sum | pitch_velocity_squared_sum     |   0.340778 | 0.00306881 |  0.337163 |  0.345169 |                     0 |
| pitch_release_extension_sum      | pitch_velocity_squared_sum     |   0.338008 | 0.00493127 |  0.333431 |  0.346555 |                     0 |
| pitch_spin_rate_sum              | pitch_velocity_sum             |   0.324625 | 0.00328024 |  0.320765 |  0.329617 |                     0 |
| pitch_spin_rate_sum              | pitches_thrown                 |   0.315842 | 0.00256636 |  0.31259  |  0.319836 |                     0 |
| plate_x_abs_sum                  | zone_center_distance_sum       |   0.315808 | 0.00259199 |  0.311338 |  0.318871 |                     0 |
| ball_count                       | zone_center_distance_sum       |   0.305466 | 0.00509654 |  0.297114 |  0.312836 |                     0 |
| pitch_ball_count                 | pitch_zone_center_distance_sum |   0.302253 | 0.0036624  |  0.295963 |  0.307011 |                     0 |
| pitch_acceleration_magnitude_sum | pitch_release_extension_sum    |   0.301324 | 0.00457065 |  0.296528 |  0.310004 |                     0 |
| pitch_velocity_squared_sum       | pitch_zone_center_distance_sum |   0.301185 | 0.00384089 |  0.296579 |  0.307646 |                     0 |
| pitch_spin_rate_sum              | pitch_velocity_squared_sum     |   0.300068 | 0.0029659  |  0.296232 |  0.304332 |                     0 |

## Ridge Reconstruction

Each feature was reconstructed from the remaining features using out-of-fold Ridge regression. High reconstruction R² indicates that a feature's information is substantially recoverable from the other engineered features. It does not measure predictive value against an external outcome.

| feature                            |   reconstruction_r2 |   reconstruction_mae |   normalized_mae |   median_selected_alpha | reconstruction_status      |
|:-----------------------------------|--------------------:|---------------------:|-----------------:|------------------------:|:---------------------------|
| swing_count                        |            0.999999 |          0.000429769 |      3.84686e-05 |               0.001     | highly_reconstructible     |
| contact_count                      |            0.999999 |          0.000449093 |      4.67379e-05 |               0.001     | highly_reconstructible     |
| whiff_count                        |            0.999997 |          0.000365756 |      6.86163e-05 |               0.001     | highly_reconstructible     |
| pitches_seen_count                 |            0.999963 |          0.0370895   |      0.00161632  |               0.001     | highly_reconstructible     |
| foul_count                         |            0.999954 |          0.00500793  |      0.000670373 |               0.001     | highly_reconstructible     |
| in_play_count                      |            0.99989  |          0.00487157  |      0.00101007  |               0.001     | highly_reconstructible     |
| ball_count                         |            0.99987  |          0.0372526   |      0.00305865  |               0.001     | highly_reconstructible     |
| called_strike_count                |            0.999347 |          0.0372162   |      0.00684326  |               0.001     | highly_reconstructible     |
| pitch_velocity_sum                 |            0.999344 |         23.3317      |      0.0112355   |               3.16228   | highly_reconstructible     |
| pitch_velocity_squared_sum         |            0.997899 |       4501.64        |      0.023629    |               3.16228   | highly_reconstructible     |
| pitch_fastball_count               |            0.996102 |          0.490359    |      0.0250233   |               3.16228   | highly_reconstructible     |
| pitch_breaking_count               |            0.994193 |          0.494848    |      0.0309023   |               3.16228   | highly_reconstructible     |
| pitches_thrown                     |            0.992381 |          1.30727     |      0.0569694   |               3.16228   | highly_reconstructible     |
| pitch_offspeed_count               |            0.988766 |          0.492339    |      0.042837    |               3.16228   | highly_reconstructible     |
| fastball_seen_count                |            0.9887   |          1.28888     |      0.0657723   |               0.0316228 | highly_reconstructible     |
| pitch_movement_magnitude_sum       |            0.984242 |          3.4925      |      0.0966469   |              10         | highly_reconstructible     |
| breaking_seen_count                |            0.983349 |          1.28769     |      0.0804138   |               0.0316228 | highly_reconstructible     |
| offspeed_seen_count                |            0.967269 |          1.2922      |      0.112431    |               0.0316228 | highly_reconstructible     |
| pitch_vertical_movement_abs_sum    |            0.965331 |          4.71359     |      0.144314    |               3.16228   | highly_reconstructible     |
| pitch_acceleration_magnitude_sum   |            0.960084 |        141.958       |      0.153373    |              31.6228    | highly_reconstructible     |
| zone_center_distance_sum           |            0.955099 |          4.96929     |      0.162468    |               0.0316228 | highly_reconstructible     |
| pitch_horizontal_movement_abs_sum  |            0.950219 |          4.99952     |      0.17252     |              10         | highly_reconstructible     |
| pitch_ball_count                   |            0.933537 |          2.48815     |      0.204292    |               1         | highly_reconstructible     |
| pitch_zone_center_distance_sum     |            0.923296 |          6.59518     |      0.215625    |               3.16228   | highly_reconstructible     |
| pitch_strike_count                 |            0.887903 |          3.18038     |      0.265971    |               0.316228  | moderately_reconstructible |
| pitch_release_extension_sum        |            0.879685 |         38.8298      |      0.252343    |               0.1       | moderately_reconstructible |
| zone_pitch_count                   |            0.851613 |          3.32285     |      0.302396    |               0.0316228 | moderately_reconstructible |
| plate_x_abs_sum                    |            0.849302 |          6.00732     |      0.306348    |               1         | moderately_reconstructible |
| pitch_spin_rate_sum                |            0.847707 |      15205.5         |      0.264389    |              31.6228    | moderately_reconstructible |
| plate_z_abs_sum                    |            0.846954 |         18.2027      |      0.308261    |               0.0316228 | moderately_reconstructible |
| strikeout_event_count              |            0.812347 |          1.015       |      0.340894    |               0.1       | moderately_reconstructible |
| pitch_movement_vector_shift_sum    |            0.787148 |         13.0803      |      0.365336    |              10         | moderately_reconstructible |
| hit_event_count                    |            0.72333  |          1.39105     |      0.406315    |               1         | moderately_reconstructible |
| pitch_velocity_shock_sum           |            0.691043 |         78.4786      |      0.438513    |              31.6228    | moderately_reconstructible |
| walk_event_count                   |            0.6292   |          0.950085    |      0.483772    |               0.316228  | moderately_reconstructible |
| zone_boundary_pressure_count       |            0.545856 |          3.21003     |      0.535875    |               1         | weakly_reconstructible     |
| pitch_zone_boundary_pressure_count |            0.430328 |          3.59306     |      0.599817    |               0.316228  | weakly_reconstructible     |
| pitch_release_point_shift_sum      |            0.347552 |          4.92311     |      0.59582     |               1         | weakly_reconstructible     |
| home_run_event_count               |            0.182579 |          0.82577     |      0.708747    |               0.316228  | weakly_reconstructible     |
| pitch_batters_faced_count          |            0.121894 |          0.943585    |      0.756893    |              31.6228    | weakly_reconstructible     |

## Redundancy Clusters

No multi-feature redundancy clusters were detected.

## Interpretation Limitations

- Mutual information measures pairwise statistical dependence, not causal relationships.
- Quantile discretization is used only for estimating NMI.
- Ridge reconstruction measures linear reconstructability.
- Bootstrap stability reflects the sampled observations and does not establish temporal stability.
- Pitch-volume adjustment removes a simple linear association with the selected volume feature; it is not a complete conditional mutual information estimator.
- Representative candidates are structural heuristics, not automatically selected final features.
- No predictive target, predictive performance, or leaderboard score is inferred from these analyses.

## Output Files

- `bootstrap_dependency_stability.csv`
- `bootstrap_dependency_stability.png`
- `dependency_reconstructability.png`
- `exact_duplicate_features.csv`
- `feature_distinctiveness_profile.csv`
- `feature_nmi_summary.csv`
- `nmi_heatmap.png`
- `pairwise_nmi_matrix.csv`
- `pairwise_nmi_rankings.csv`
- `phase4_summary.json`
- `redundancy_clusters.csv`
- `redundancy_representative_candidates.csv`
- `ridge_reconstruction_diagnostics.csv`
- `ridge_reconstruction_ranking.png`
- `volume_adjusted_dependency_comparison.csv`
- `volume_adjusted_nmi_matrix.csv`
