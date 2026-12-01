# GEOL 450 · Python scripts as Jupyter notebooks

Every Python script from the course is here as a notebook with step-by-step explanations,
numbered learning objectives (tagged with course learning objectives, CLO 1–6), a "How to use
this notebook" block, predict-first prompts, experiments and check-your-understanding questions.
There are **no answer keys** in the notebooks. They are delivered with their outputs cleared:
students run them.

Your original scripts and folders were not changed. This folder is new.

## Contents

### `lab_notebooks/` (from the lab scripts in `GEOL450_SP27_NewMaterials_v3/Lab_Files`)

| Notebook | Topic |
|:--|:--|
| Lab01_Setup_and_First_Steps | set up Python and take first steps (optional companion) |
| Lab02_Porosity_Permeability | porosity and permeability of modern sands |
| Lab03_Pressure_Temperature_Phase | pressure, temperature and fluid phase |
| Lab04_Groundwater | field heads and a flow model |
| Lab05_Burial_Maturity | burial history and maturity (synthetic burial table) |
| Lab06_Structure_and_Trap_Volumes | structure mapping and trap volumes |
| Lab07_Well_Logs_and_Core | well logs, correlation and core-to-log depth match |
| Lab09_CO2_Storage_Capacity | CO₂ storage capacity under uncertainty |
| Lab11_Geothermal_Resource | mapping heat and sizing a geothermal resource |
| Lab12a_Lithium_and_Uranium_Resources | lithium brine and uranium roll-front resources (synthetic holes) |
| Lab12b_ISR_Restoration_and_Rebound | cleanup after in-situ recovery, rebound and monitoring |
| Lab15_Contaminant_Transport | contaminant transport and monitoring |

(Labs 8, 10, 13 and 14 use Petrel, Eclipse or Excel and have no Python script. Each lab notebook is
an optional companion to the lab's Excel file and handout; check-off follows the handout.)

### `demo_notebooks/` (from your own scripts)

| Notebook | From | Note |
|:--|:--|:--|
| Accommodation_vs_Sediment_Supply | `Python/ASRatio.py` | adds plots |
| Porosity_Permeability_from_Grain_Size_and_Burial | `Python/PorosityGS.py` | uses `np.trapezoid` when `np.trapz` is missing |
| Porosity_and_Geothermal_Gradient | `Python/PorosityGS_geotermalgradient.py` | one sample, gradient sweep |
| Dome_Volume_and_CO2_Mass | `Python/VolumeCalculation.py` | defaults reproduce the original numbers |
| Plume_Transport_Irregular_Flow | `Homeworks/pythonProject/Transport.py` | **rebuilt** (the script could not run; see the notebook) |
| Digitizing_a_Scanned_Well_Log | `…/Extra Well Data/pythonProject/LogDigitizer.py` | needs the two `.tif` files from that folder |

`GeomodelingPython` notebooks were already notebooks and were not changed.

## How to open them

1. Install Python 3 (Anaconda or python.org) and the packages: `pip install -r requirements.txt`
2. In a terminal, in this folder: `jupyter lab`
3. Open a notebook and run it with **Shift + Enter** from top to bottom.

Notebooks look for the course data (`Datasets/`, `Homeworks/`, `Lectures/`) by searching upward
from the notebook folder. Keep this folder **inside the course folder** (next to `Datasets/`).
If a file is not found, set `DATA_FOLDER` in the first code cell of the notebook.
Figures and tables are written to a `lab_outputs` folder next to the notebook.

## Problems found in the original scripts

These are real issues in the scripts. Where the notebook changes a result, it says so in the text.

- **ASRatio.py**: the label for scenario 1 says "supply-limited" but supply is larger than accommodation (accommodation-limited). Corrected in the notebook.
- **VolumeCalculation.py**: the dome volume is measured above z = 0, but the dome only drops from 800 m to 799 m at the edge, so almost all of the volume is below the spill point. The mass also leaves out porosity, saturation and efficiency, so it is a very large overestimate. The notebook reproduces the original and then shows the more complete version.
- **PorosityGS.py**: fails on current NumPy (`np.trapz` removed). The comments are wrong in places (3 vs 4 samples, 0.25 vs 0.1 minor ticks). Weights for two samples do not sum to 1 (silty sand 0.813, bimodal 0.92), and the 3-coefficient regression is fitted to 4 samples.
- **Transport.py**: cannot run (`np.quad`, missing imports, `gradh`, no main program, no `wells.csv`); computes half of the plume. Rebuilt in the notebook.
- **LogDigitizer.py**: the automatic method does not follow the solid curve on the supplied scan (the red-guided method does). One output file name says `0p1m`, but the interval is 0.15 m.
- **Lab 2 (Porosity and permeability) script** read only the summary sheet; the notebook reads all sample sheets.
- **Lab 5**: the script lacked the 42 Ma row (no numerical effect). **Lab 6**: contact depths in the script differ from the handout.

## How the notebooks were checked

Every code cell of every notebook was run in order in a fresh Python process, and the numbers were
compared with the original scripts. The notebooks were not opened inside JupyterLab (it could not
be installed in the build environment), so run **Restart Kernel and Run All** once in JupyterLab
before you hand them out.
