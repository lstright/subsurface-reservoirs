# Instructor setup (one time)

## 1. Put the files in the repository

Copy everything from this package into the root of your local clone of `subsurface-reservoirs`. The `lab_notebooks/` and
`demo_notebooks/` folders replace the earlier versions (they add three things to each notebook: Colab and Codespaces badges, a
**Step 0 · Setup** cell, and a **Report your results** cell). New in the root: `course_data/`, `docs/`, `.devcontainer/`.

**One manual step:** the Codespaces settings file arrives as a visible file named `devcontainer.json` in the package root, because hidden folders can't be written to your computer from here. In your clone, create a folder named `.devcontainer` and move `devcontainer.json` into it (`.devcontainer/devcontainer.json`). Codespaces will not use the environment until it is there.

```
git pull
# copy the package contents over the repository (including the hidden .devcontainer folder)
git add -A
git commit -m "Add Colab and Codespaces setup, course data, student guide, report cells"
git push
```

Colab and Codespaces read from GitHub, so **nothing works until you push** (the repository must stay **public**, or Colab cannot open
the notebooks without students signing in with access).

`course_data/` is about 30 MB (two scanned-log TIF files are 28 MB of it). GitHub accepts this without special handling. If your
`.gitattributes` sends `*.tif` or `*.xlsx` to Git LFS, Colab cannot download LFS files with a plain `git clone --depth 1`. In that case remove the LFS rule for these files (`git lfs untrack "*.tif"`) before you commit them.

## 2. Test the links yourself (5 minutes)

1. Open `https://colab.research.google.com/github/lstright/subsurface-reservoirs/blob/main/lab_notebooks/Lab07_Well_Logs_and_Core.ipynb`
   in a private browser window. Run Step 0; it must print a `course_data` path. Run all cells.
2. On GitHub, **Code → Codespaces → Create codespace on main**. Wait for the setup, open `lab_notebooks/Lab07_…ipynb`,
   choose the Python 3 kernel, run all cells.
3. Do the **Report your results** and download steps from the student guide once, so that you know what you will receive.

I could not test Colab or Codespaces from where I work; the notebooks, data folder and Step 0 cell were tested by running them from a
clean copy of this repository layout with no other course files present.

## 3. What students need

- A Google account (Colab) **or** a GitHub account (Codespaces). Students with neither can use the other.
- Link them to `docs/STUDENT_GUIDE.md` on the repository front page, or paste the guide into Canvas.
- Codespaces has a free monthly allowance of core-hours per account (more with the GitHub Student Developer Pack; check GitHub's current numbers).
  The devcontainer asks for the smallest machine (2 cores), and the guide tells students to stop the Codespace when finished.

## 4. Collecting reports (pick one)

| Method | Effort for you | Notes |
|:--|:--|:--|
| **Canvas upload of the downloaded `.ipynb`** (default in the guide) | low | You open the file in Colab or in a browser; outputs are saved inside it. |
| Canvas upload of a PDF | low | Students use *File → Print* in Colab. Easier for you to read, no code. |
| Check-off in class | lowest | Students show the finished notebook and the filled-in report cell; you initial it. Matches your "check-off in class" grading. |
| GitHub Classroom | higher | Each student gets a private copy and pushes their work. Only worth it if you want version history. |

Because your grading is a check-off, the guide says what you look at: every cell run, figures visible, report cell filled in with
numbers from their own experiments.

## 5. Optional

- **Prebuild** the Codespace (repository *Settings → Codespaces → Set up prebuild*) so that students start in seconds. It uses a small amount of storage and Actions minutes.
- Keep the notebooks' outputs cleared in the repository. To strip outputs automatically before each commit, install `nbstripout` locally (`pip install nbstripout && nbstripout --install`).
- To change what students report, edit the **Report your results** cell in one notebook and tell me; I can regenerate all 18 the same way.

## 6. Known script problems (also in the README of the notebook package)

- `VolumeCalculation.py` dome volume is above z = 0 and the mass omits porosity, saturation and efficiency.
- `PorosityGS.py` failed on current NumPy (`np.trapz`); two samples' weights do not sum to 1.
- `Transport.py` could not run as written; the demo notebook is a rebuild.
- The automatic method in `LogDigitizer.py` follows the wrong curve on the supplied scan; the red-guided method matches your CSV.
