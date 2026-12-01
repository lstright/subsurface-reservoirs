# Student guide: running the notebooks and reporting your results

You have **two ways** to run the notebooks. Use whichever is easier; the notebooks are identical.

| | Google Colab | GitHub Codespaces |
|:--|:--|:--|
| Account | Google | GitHub (free) |
| Install anything? | No | No |
| Best for | quick start, most labs | when Colab is blocked, or you prefer a full editor |
| Saves your work? | Only if you save a copy to your Drive | Only inside the Codespace (it is deleted after 30 days idle); download your file to keep it |

Everything runs in your web browser. You do not need to install Python.

## Option 1 · Google Colab

1. Open the course page (`github.com/lstright/subsurface-reservoirs`) and click the **Colab** link for your notebook. (Or open the notebook in the `lab_notebooks` folder, and click the **Open in Colab** badge at the top.)
2. Sign in with your Google account if asked.
3. **Save your own copy first:** *File → Save a copy in Drive*. Work in the copy.
4. Run the **Step 0 · Setup** cell (click the ▶ beside it). The first run takes about 10–20 seconds. It must end with a line like `course data folder: /content/subsurface-reservoirs/course_data`.
5. Read the notebook from the top. Run each code cell with **Shift + Enter**, **in order**. Make a prediction before you run a result cell.
6. If something looks wrong: *Runtime → Restart session and run all*.

If Colab says "This notebook was not authored by Google", click **Run anyway**.

## Option 2 · GitHub Codespaces

1. Sign in to GitHub. Go to `github.com/lstright/subsurface-reservoirs`.
2. Click the green **Code** button → **Codespaces** tab → **Create codespace on main**. (Or click the **Open in GitHub Codespaces** badge.) The first start takes 1–3 minutes while Python packages install. Because the course repository is not yours, GitHub may say it will use a fork. Accept this; you cannot change the original.
3. In the file list on the left, open `lab_notebooks`, then the notebook.
4. At the top right of the notebook click **Select Kernel → Python Environments → Python 3**.
5. Run the cells in order (▶ beside each cell, or **Shift + Enter**). Run **Step 0 · Setup** first.
6. **When you finish, stop the Codespace** (bottom-left green box → *Stop current codespace*), or it keeps using your free hours. You get a monthly free allowance; stopping it when you leave keeps that allowance for the whole semester.

## Reporting your results

Every notebook ends with a **Report your results** cell. This is what you hand in.

1. Complete the notebook up to the end. All cells must have been run, and the outputs (numbers and figures) must be visible.
2. Double-click the **Report your results** cell and fill in:
   - your name, date and where you ran it,
   - three experiments (what you changed, what you saw, why),
   - two check-your-understanding answers,
   - one thing that surprised you.
   Press **Shift + Enter** to close the cell.
3. Run **Restart and run all** one last time, to prove the notebook runs from top to bottom without errors.
4. Save the file **with its outputs**:
   - **Colab:** *File → Download → Download .ipynb* (and, if your instructor asks, *File → Print* → save as PDF).
   - **Codespaces:** right-click the notebook in the file list → **Download…**. (Optional PDF: open the notebook, `…` menu → *Export* → HTML, then print the page to PDF.)
5. Rename the file `LabNN_YourLastName.ipynb`, for example `Lab07_Smith.ipynb`, and submit it where your instructor tells you.

Your instructor checks that (a) every code cell ran, (b) the figures and numbers appear, and (c) your report cell is filled in with real numbers from **your** run. Do not copy another student's values: the experiment cells ask for numbers that depend on the values *you* choose.

## Problems

| What you see | What to do |
|:--|:--|
| `course data folder: NOT FOUND` | You skipped Step 0, or the repository did not download. Re-run Step 0. In Colab, *Runtime → Restart session*, then run Step 0. |
| `FileNotFoundError: Could not find ...` | Same as above. As a last resort, in the notebook's data-finder cell put the path of the `course_data` folder inside the quotes of `DATA_FOLDER = ""`. |
| `NameError: name '...' is not defined` | You skipped a cell above it. Use *Run all* from the top, or *Restart and run all*. |
| Figures missing in the downloaded file | You downloaded before running, or ran the cells out of order. Restart and run all, then download. |
| Colab disconnects | Colab clears the files you created after about 90 minutes idle. Re-open the notebook and run it again from the top. This is normal; the notebooks take under a minute to run. |
| Codespace will not start | Try again in a few minutes. If it still fails, use Colab. |
| Something else | Copy the **last three lines** of the red error message into an email to your instructor, with the name of the notebook and where you ran it. |

## Academic integrity

Run the code yourself, write your own answers, and cite any help you receive. Using AI to explain an error is fine; having it write your report answers is not.
