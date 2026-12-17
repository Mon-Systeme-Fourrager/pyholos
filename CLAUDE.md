# pyholos: notes for agents

pyholos builds the input files of the Holos 4.0 CLI (Agriculture and Agri-Food Canada's farm GHG model) from Python
objects, launches the CLI and reads its outputs. This repository is the Mon-Systeme-Fourrager fork of
`holos-aafc/pyholos`; the default branch is `develop`.

The chain it belongs to:
1. **Farm data:** a farm description; for RuFaS dairy farms, holos-preprocessor prepares it.
2. **pyholos (this repo):** writes `Farm.settings` and one CSV per component (fields, animal groups).
3. **Holos CLI:** runs the farm.
4. **Results:** CSV files per farm, read back by pyholos or holos-runner.

## Tests

The same as CI (`.github/workflows/main.yml`), Python 3.12 or 3.13:

```bash
unzip ./src/pyholos/resources/soil_landscapes_of_canada_v3r2.zip -d ./src/pyholos/resources/
python -m pip install -r requirements.txt && python -m pip install -e .
PATH_HOLOS_CLI=dummy python -m unittest discover -s tests -p "*.py"
```

- `tests/test_launching.py` runs the real Holos CLI and only on Windows (`skipUnless win`), so CI on Linux skips it.
  Locally it needs the CLI unzipped (`PATH_RESOURCES_UNZIP`, see `src/pyholos/config.py`) and one of the CLI's
  regional formats (see the CLI notes below).
- The pre-commit hooks (`.pre-commit-config.yaml`: ruff and isort) run in CI too.

## Rules

1. **No invented values.** Every default, constant and test value comes from Holos (file and line in the Holos
   source), a cited document or the data given. If there is no source, leave the value out and say so; never fill a
   gap with a plausible number.
2. **No farm data, no people's names, no local paths, no secrets.** Use synthetic or Holos example farms only. This
   fork is **public**.
3. **No AI attribution:** no `Co-Authored-By` and no "Generated with" line in commits, PR titles, PR bodies or
   comments. A commit message is a single line.
4. **Pushes are a separate step.** Check first (attribution, secrets, names, local paths), read the result, then
   push in its own command. Pushing never opens a PR; open one, or merge, only when asked.
5. **Upstream first.** Changes that also hold for `holos-aafc/pyholos` belong upstream. Keep fork-only changes
   small and say why in the PR.

## Known pitfalls

Line numbers are on `develop` at `20827dc`.

- **`Crop Is Grazed` is always `False`.**
  - `src/pyholos/components/land_management/field_system.py:89` writes
    `HolosVar(name='Crop Is Grazed', value="False")`; there is no parameter for it.
  - The CLI adds a grazing item only when it is true (Holos `H.CLI/Converters/FieldSystemInputConverter.cs:206-212`,
    `ProcessGrazingItems`, at commit `53a967c`).
  - So manure deposited on pasture is never linked to a field, and pasture N2O is counted nowhere.
- **The carbon modelling strategy is hard-coded to ICBM.**
  - `src/pyholos/farm/farm_settings.py:262-264` writes `CarbonModellingStrategies.ICBM.name`, whatever is passed;
    the docstring says it is forced (`:496`).
  - The residue input method defaults to `"Default"` (`farm_settings.py:54`, written at `:72-73`).
  - In our CLI runs this combination gave **0 crop-residue N2O**. That the cause is ICBM finding no per-crop residue
    carbon inputs is *to confirm* in the Holos source. Treat the residue N2O term as missing, not as zero.
- **5 kg N/ha of atmospheric deposition is always written.**
  - `field_system.py:55` writes `Nitrogen Deposit` from `CoreConstants.NitrogenDepositionAmount`, which is 5
    kg N/ha/year (`src/pyholos/core_constants.py:9`).
  - In our runs Holos counted it with the synthetic fertilizer N. So a field with 0 kg N/ha of fertilizer still shows
    N2O from synthetic N.

## Holos CLI notes (from the Holos source at `53a967c`, the commit our CLI build comes from)

- The CLI ends with `Environment.Exit(1)` after a normal run (`H.CLI/Program.cs:289`), so the exit code says
  nothing. Judge success from the output files and the log.
- It accepts only the fr-CA, en-CA and en-US cultures (`H.CLI/UserInput/CLILanguageConstants.cs:32-71`); any other
  throws `NotSupportedException`. An empty culture name (invariant globalization, as in some containers) defaults to
  en-CA (`:26-30`). The output file names carry the culture (e.g. `..._Farm-en-CA.csv`).
- On Windows, a farm whose output paths pass 260 characters produced no output in our runs, with no error. The exact
  cause is *to confirm*. Keep work folders short.
