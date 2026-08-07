# Venus longwave flux-fitting k-distribution driver

Research driver for applying a precomputed 32-term flux-fitting $k$-distribution (FFKD) to longwave gas absorption in the Venus atmosphere. The supplied tables cover 10–6000 cm⁻¹ and include CO₂, H₂O, and SO₂.

This repository applies an existing parameterization. It does not construct or fit the FFKD tables and does not calculate radiative fluxes by itself. Its outputs are vertical gas-absorption (`VAC`) and Planck-source (`PLANCK`) inputs for a radiative-transfer solver.

## Layout

- [`app/main.f90`](app/main.f90) reads the run settings, processes the selected atmosphere profiles, and invokes the FFKD calculations.
- [`src/Atmospheres.f90`](src/Atmospheres.f90) defines the available atmosphere files and reads altitude, pressure, temperature, and gas profiles.
- [`src/KD.f90`](src/KD.f90) contains the working implementation: table loading, pressure interpolation, CO₂ temperature correction, gas-absorption assembly, Planck interpolation, and output writing.
- `data/F_LW/` contains `W_STAND`, effective cross-sections for CO₂/H₂O/SO₂, the direct-access `KD-Planck` table, and `WS(T)`.
- `data/atmospheres/` contains the supplied `HAUS.00` and `VIRA.*` profiles.

## Inputs

[`atm_settings.ini`](atm_settings.ini) specifies:

1. the number of atmospheres to process (`N_ATM`);
2. the number of gases and vertical levels (`NG`, `JAM`);
3. the three-character gas names.

The atmosphere filenames are not read from this file. They are currently hard-coded in `test_atm_files` in [`src/Atmospheres.f90`](src/Atmospheres.f90) in this order: `HAUS.00`, `VIRA.11`, `VIRA.14`, `VIRA.A6`. Therefore, `N_ATM` selects the first profiles from that list and must not exceed four. In particular, `N_ATM = 1` always selects `HAUS.00` with the current ordering; it does not provide a way to choose an arbitrary single profile.

The program uses paths relative to the working directory, so it should be run from the repository root.

## Processing one or several atmosphere profiles

The original driver was intentionally designed to accept `N_ATM > 1`. The profiles are not held or calculated simultaneously: they are processed **sequentially**, one complete atmosphere after another.

The historical workflow was:

```text
read one atmosphere
        ↓
calculate its VAC and PLANCK files
        ↓
call a radiative-transfer model for that atmosphere
        ↓
continue with the next atmosphere and overwrite VAC and PLANCK
```

The legacy source reserved a `CALL RTcalc` position inside this loop. Thus, `VAC` and `PLANCK` were intended as temporary inputs consumed by a radiative-transfer calculation before the next profile replaced them.

**This standalone repository does not contain or call that radiative-transfer model.** It still calculates every selected atmosphere, but it opens the same `VAC` and `PLANCK` filenames on every iteration. Therefore, after a batch run, only the output of the final selected atmosphere remains available.

With the supplied ordering, the retained result is:

| `N_ATM` | Atmospheres calculated sequentially | Result retained after the run |
|---:|---|---|
| 1 | `HAUS.00` | `HAUS.00` |
| 2 | `HAUS.00`, `VIRA.11` | `VIRA.11` |
| 3 | `HAUS.00`, `VIRA.11`, `VIRA.14` | `VIRA.14` |
| 4 | `HAUS.00`, `VIRA.11`, `VIRA.14`, `VIRA.A6` | `VIRA.A6` |

Use `N_ATM > 1` only if another calculation consumes `VAC` and `PLANCK` inside the loop, or after implementing distinct per-atmosphere output filenames. Otherwise, earlier batch results are calculated but discarded.

## Outputs

- `VAC` contains altitude, log-pressure, and 32 gas-absorption terms.
- `PLANCK` contains altitude, temperature, and 32 Planck terms.

The committed `VAC` and `PLANCK` files are reference outputs for the final `VIRA.A6` calculation produced with the supplied `N_ATM = 4` configuration. Per-atmosphere output filenames have not yet been implemented.

## Build and run

Requirements:

- a Fortran compiler supported by the Fortran Package Manager;
- [`fpm`](https://fpm.fortran-lang.org/).

Run:

```sh
fpm run
```

The current reference calculation can be checked with:

```sh
fpm run
git diff --exit-code -- VAC PLANCK
```

The second command succeeds when the newly calculated final `VIRA.A6` outputs match the committed reference files byte for byte.

## Current limitations

- In standalone batch runs, only the output for the final processed atmosphere is retained; earlier results require an in-loop consumer or distinct filenames.
- The atmosphere list, array dimensions, 32-term mapping, and several interpolation ranges are fixed in the source code.
- There is no automated test suite or continuous-integration configuration; the reference-output comparison above is currently only a smoke test.
- The code is a research driver rather than a stable library API.

## Citation

If this parameterization is used in scientific work, please cite:

Fomin, B., and Razumovskiy, M. (2026). “The flux-fitting $k$-distribution technique: An application to thermal infrared absorption in the atmosphere of Venus.” *Journal of Quantitative Spectroscopy and Radiative Transfer*, **358**, 109912. [https://doi.org/10.1016/j.jqsrt.2026.109912](https://doi.org/10.1016/j.jqsrt.2026.109912)

## License

The original code, documentation, and parameterization tables in this repository are available under the [MIT License](LICENSE). The license permits use, modification, redistribution, and integration into other radiative-transfer models, provided that the copyright and license notices are retained.

The MIT License does not change the terms of any third-party atmospheric profiles or source datasets included for reproducibility. Scientific citation of the method is requested separately from the legal permission granted by the license.
