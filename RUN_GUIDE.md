# DTAF · Run guide

This guide covers installation and notebook execution. See the [README](README.md) for the Transition Report and the results from 20 A-League matches.

The study's movement measure is the **CloseDown Index (CDI)**, `z(Approach) − z(Retreat)` within each pitch third over 0–1.9 s. The existing field `pressure_vs_retreat_index` stores CDI; no schema migration or recalculation is needed for this naming change.

## Data setup

Obtain the authorized current/prior Analytics Cup data from [SkillCorner](https://github.com/SkillCorner/opendata) and the [competition](https://pysport.org/analytics-cup/editions/analytics-cup2). Data access and applicable permissions remain the user's responsibility. Dataset files are excluded from this repository.

Use `inputs/data/raw/{match_id}/`, containing `{match_id}_match.json`, `{match_id}_dynamic_events.csv`, `{match_id}_phases_of_play.csv`, `{match_id}_tracking_extrapolated.jsonl`. Match IDs and hashes are in `validation/study_manifest.json`. For the known study games, the notebook creates provenance manifests and source links under ignored work from these distributed hashes. New games need an explicit authorized-source manifest. Original input folders remain untouched. The tested source-view method uses filesystem symlinks; Windows symlink permissions are untested. Retain any originally supplied review annotations in `inputs/data/annotations/` for strict processed-file byte parity. Those optional annotations affect descriptive metadata, not scientific selection or calculations; they are not redistributed here. Without them, annotation-dependent byte parity is explicitly untested.

## Install and run

Test target: CPython 3.11.7 on macOS arm64. Create a new environment:

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install --only-binary=:all: -r requirements.txt
```

Dependencies are pinned, including the original SciPy optimizer dependency. The constraints file records the resolved dependency closure. No Conda environment, proprietary analytics software, GPU or external compiler is required by the workflow. Other operating systems and fresh interpreter installation are untested.

Open `00_reproduce_study.ipynb` with the new environment's kernel and run top-to-bottom. The default `smoke` mode processes 1874553 without study fits; the full 20-match run took about 8 minutes on the test machine. For headless execution from this directory, keep all technical caches local:

```bash
MPLCONFIGDIR=work/mpl-cache IPYTHONDIR=work/ipython JUPYTER_CONFIG_DIR=work/jupyter-config JUPYTER_RUNTIME_DIR=work/jupyter-runtime .venv/bin/python - <<'PY'
from pathlib import Path
import sys, nbformat
from nbclient import NotebookClient
from jupyter_client import KernelManager
from jupyter_client.kernelspec import KernelSpecManager
n = nbformat.read('00_reproduce_study.ipynb', 4)
s = KernelSpecManager(kernel_dirs=[str(Path(sys.prefix)/'share/jupyter/kernels')], ensure_native_kernel=False)
k = KernelManager(kernel_name='python3', kernel_spec_manager=s)
k.kernel_spec.argv[0] = sys.executable
NotebookClient(n, km=k, timeout=3600).execute()
nbformat.write(n, 'work/executed.ipynb')
PY
```


## Two applications

**Reproduce Study.** Set `EXECUTION_MODE='reproduce_study'`, `FULL_STUDY_EXPLICITLY_APPROVED=True` and a clear approval note. The notebook derives the cohort, movement, zone calibration, context weights, outcomes, 2,000 whole-match bootstrap intervals, native sensitivities, stress tests and descriptive team profiles from raw inputs. Aggregate references are read after calculation. The README images are generated under `work/study_20_matches/outputs/` as `transition_reports/1874553_p1_f4455_1802.png` and `figures/02_stress_tests.png`.

**Describe Episodes:** set `EXECUTION_MODE='describe_episodes'` and explicit match IDs. This requires no 20-game calibration. Reports contain raw measurements, timing, recovery, progression, native events and quality; Transition Report figures place the reaction against the shipped zone quantiles in `reference/`. No study-relative groups, weights or uncertainty intervals are transferred. External scientific validity is untested.

EPV_for/against are separate native possession-endpoint components. PO-xThreat and xPass retain their assessment frames; runs provide linked context. Native model version/horizon and online availability are unknown. Values are not interpolated, summed into total threat or combined into a validated defensive score. Undocumented options do not imply no options.

## Outputs and status

Outputs and checkpoints stay under ignored `work/`. Resumption verifies code, configuration, source and output hashes. Errors prevent COMPLETE. A valid marker records mode, validation status and output hashes; a smoke marker is not a full-study success.

The full study was reproduced from raw inputs in a fresh environment on 16 November 2026 (CPython 3.11.7, macOS arm64): counts, all 40 processed files and all scientific outputs match the reference, including the stress tests; all 10 validation checks pass. Other operating systems remain untested. The optional local 965-case research extension is outside this minimal study workflow. Raw-data outputs and executed notebooks must remain private. Code is released under the MIT licence (`LICENSE.md`); it covers no data. This staging package is not yet published.
