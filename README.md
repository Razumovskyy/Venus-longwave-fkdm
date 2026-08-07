# Venus longwave FFKD driver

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

The atmosphere filenames are not read from this file. They are currently hard-coded in `test_atm_files` in [`src/Atmospheres.f90`](src/Atmospheres.f90) in this order: `HAUS.00`, `VIRA.11`, `VIRA.14`, `VIRA.A6`. Therefore, `N_ATM` selects the first profiles from that list and must not exceed four.

The program uses paths relative to the working directory, so it should be run from the repository root.

## Outputs and current overwrite behavior

- `VAC` contains altitude, log-pressure, and 32 gas-absorption terms.
- `PLANCK` contains altitude, temperature, and 32 Planck terms.

Both files are opened again for every atmosphere. Consequently, when `N_ATM > 1`, each atmosphere overwrites the preceding result. With the supplied `atm_settings.ini` (`N_ATM = 4`), the final files contain only `VIRA.A6`.

The committed `VAC` and `PLANCK` files are reference outputs for that final `VIRA.A6` calculation. Per-atmosphere output filenames have not yet been implemented.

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

- Only the output for the final processed atmosphere is retained.
- The atmosphere list, array dimensions, 32-term mapping, and several interpolation ranges are fixed in the source code.
- There is no automated test suite or continuous-integration configuration; the reference-output comparison above is currently only a smoke test.
- The code is a research driver rather than a stable library API.

## License status

This repository does not currently contain a `LICENSE` file. Public visibility alone does not grant permission to reuse or redistribute the code. An explicit license must be selected before this repository can be treated as a reusable public software package.
