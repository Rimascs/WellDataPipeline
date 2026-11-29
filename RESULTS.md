# Synthetic demonstration results

These results were obtained from a separately prepared local demonstration, not an operational Saudi Aramco dataset or a measurement of company performance.

| Check | Result |
|---|---:|
| Synthetic wells | 10 |
| Input files | 30 |
| Merged dimensions | 17,353 rows × 21 columns |
| Missing cells before imputation | 143,137 |
| Missing cells after imputation | 71,917 |
| Per-well validation | 10/10 passed |
| Global validation | Passed |
| GR–VSH maximum normalized difference | 2.177 × 10⁻⁷ |
| GR–VSH fitted R² (rounded) | 1.000000 |
| Visualizations | 7 |

## Limitations

Missing values remain where entire curves are absent. Validation covers implemented checks only. The GR–VSH relationship is mathematically derived and does not represent independent prediction accuracy. CSV workflow was tested; LAS export was not tested. This is not a comprehensive privacy audit or geological validation.
