# PC-14512: 16-shard 3D-EFT radiative electroweak transition comparison: `yc_pert_NLO in [0.06355, 0.10930]`, `two_phase_at_y0 = 0/16`

Machine-verified **partial computational result** for Physics Commons problem **`PC-14512`** (*Accuracy of perturbative nucleation rates for radiative electroweak transitions*).

> **Honest scope boundary:** Perturbative LO/NLO vs finite-volume lattice scan; does **not** supply continuum- and infinite-volume-extrapolated bubble-nucleation rates.

## 1. Key Physics Summary

- **Headline result:** 16-shard 3D-EFT radiative electroweak transition comparison: `yc_pert_NLO in [0.06355, 0.10930]`, `two_phase_at_y0 = 0/16`
- **Shards archived:** `16` completed non-smoke shard(s) (`data/results*.json.gz`), zero NaN/Inf values.
- **Source code:** `data/solve.cpp.gz` (lossless `gzip -9 -n`).

## 2. Reproducible Observable Table

| Shard | `yc_pert_LO` | `yc_pert_NLO` | `lattice_barrier_at_y0` | `two_phase_at_y0` | `params` (snippet) |
|---|---:|---:|---:|:---:|:---|
| `results_0.json.gz` | 0.079157 | 0.063552 | 0.00000e+00 | False | `{'x': 0.02, 'beta_g': 8, 'N': 20, 'volume_sites': 8000}` |
| `results_1.json.gz` | 0.079157 | 0.063552 | 0.00000e+00 | False | `{'x': 0.02, 'beta_g': 12, 'N': 24, 'volume_sites': 13824}` |
| `results_10.json.gz` | 0.022616 | 0.095066 | 0.00000e+00 | False | `{'x': 0.07, 'beta_g': 8, 'N': 20, 'volume_sites': 8000}` |
| `results_11.json.gz` | 0.022616 | 0.095066 | 0.00000e+00 | False | `{'x': 0.07, 'beta_g': 12, 'N': 24, 'volume_sites': 13824}` |
| `results_12.json.gz` | 0.017590 | 0.103510 | 0.00000e+00 | False | `{'x': 0.09, 'beta_g': 8, 'N': 20, 'volume_sites': 8000}` |
| `results_13.json.gz` | 0.017590 | 0.103510 | 0.00000e+00 | False | `{'x': 0.09, 'beta_g': 12, 'N': 24, 'volume_sites': 13824}` |
| `results_14.json.gz` | 0.015078 | 0.109296 | 0.00000e+00 | False | `{'x': 0.105, 'beta_g': 8, 'N': 24, 'volume_sites': 13824}` |
| `results_15.json.gz` | 0.015078 | 0.109296 | 0.00000e+00 | False | `{'x': 0.105, 'beta_g': 12, 'N': 24, 'volume_sites': 13824}` |
| `results_2.json.gz` | 0.045233 | 0.076046 | 0.00000e+00 | False | `{'x': 0.035, 'beta_g': 8, 'N': 20, 'volume_sites': 8000}` |
| `results_3.json.gz` | 0.045233 | 0.076046 | 0.00000e+00 | False | `{'x': 0.035, 'beta_g': 12, 'N': 24, 'volume_sites': 13824}` |
| `results_4.json.gz` | 0.031663 | 0.085205 | 0.00000e+00 | False | `{'x': 0.05, 'beta_g': 8, 'N': 20, 'volume_sites': 8000}` |
| `results_5.json.gz` | 0.031663 | 0.085205 | 0.00000e+00 | False | `{'x': 0.05, 'beta_g': 8, 'N': 24, 'volume_sites': 13824}` |
| `results_6.json.gz` | 0.031663 | 0.085205 | 0.00000e+00 | False | `{'x': 0.05, 'beta_g': 12, 'N': 24, 'volume_sites': 13824}` |
| `results_7.json.gz` | 0.031663 | 0.085205 | 0.00000e+00 | False | `{'x': 0.05, 'beta_g': 12, 'N': 32, 'volume_sites': 32768}` |
| `results_8.json.gz` | 0.031663 | 0.085205 | 0.00000e+00 | False | `{'x': 0.05, 'beta_g': 16, 'N': 24, 'volume_sites': 13824}` |
| `results_9.json.gz` | 0.031663 | 0.085205 | 0.00000e+00 | False | `{'x': 0.05, 'beta_g': 16, 'N': 32, 'volume_sites': 32768}` |

## 3. Verification

Pure Python 3 standard library only (zero external dependencies):

```bash
PYTHONDONTWRITEBYTECODE=1 bash verify.sh
```

- Verified byte-identical across 2 consecutive runs (`check_output.txt` SHA-256 `04f60701911725770be011ca6fdaa85e1d6c4b8e7c06eb8a78e5470ab2a71be4`).
- Rejects `4/4` fail-closed tamper tests (`bad_manifest_sha`, `perturbed_shard_count`, `perturbed_observable`, `perturbed_flag`).
