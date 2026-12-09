# How to run this project in VS Code (Windows)

## 1. Install these once

| Software | Notes |
|---|---|
| [Python 3.12](https://www.python.org/downloads/) (64-bit) | Tick **Add python.exe to PATH**. Use 3.12: the project was tested with it |
| [Visual Studio Code](https://code.visualstudio.com/) | |
| [Git](https://git-scm.com/downloads) | Only needed to clone from GitHub |

In VS Code, open Extensions (`Ctrl+Shift+X`) and install:

- **Python** (by Microsoft)
- **Jupyter** (by Microsoft)

## 2. Get the project

Skip this if you already have the folder.

```powershell
git clone https://github.com/AdityaGupta-source/MLE_CASE_STUDY_5.git
```

Then in VS Code choose **File > Open Folder** and select the `MLE_CASE_STUDY_5` folder.

## 3. Create the environment (first time only)

Open a terminal in VS Code (`` Ctrl+` ``) and run these one at a time.

If the folder already has a `.venv` that works on this computer, skip to step 4.

```powershell
py -3.12 -m venv .venv
```

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

The last command needs internet and can take a few minutes.

## 4. Run the notebook

1. Open `bias_audit.ipynb`.
2. Click **Select Kernel** (top right) > **Python Environments** > **.venv**.
3. Click **Run All**.

All charts appear below their cells and are also saved in `figures/`. The 20-split cell is the slowest one.

## 5. Rules to follow

1. Open the **project folder** in VS Code, not just the notebook file. The code uses relative paths.
2. Always select the **.venv** kernel.
3. Run cells **from top to bottom**. Later cells use variables from earlier ones.
4. Keep the folders `data/`, `figures/` and `results/` where they are, with the same names.
5. Do not edit the CSV file in `data/`.
6. Do not copy `.venv` to another computer. Create it again with step 3.
7. If you change a model or a feature, re-run everything and update the numbers in the conclusions, `README.md` and `VIVA_NOTES.md`. They are typed in by hand.

## 6. If something goes wrong

| Problem | Fix |
|---|---|
| `py` is not recognised, or Python 3.12 is not found | Install Python 3.12, then restart VS Code |
| `ModuleNotFoundError` | The wrong kernel is selected. Choose `.venv` |
| `.venv` does not show in the kernel list | Press `Ctrl+Shift+P`, run **Developer: Reload Window** |
| `FileNotFoundError` for the CSV or a figure | Open the project folder itself, and check that `data/`, `figures/` and `results/` exist |
| VS Code asks to install `ipykernel` | Click **Install** |
| Warnings about `tensorflow`, `fairlearn` or `inFairness` | Harmless. They belong to AIF360 features this project does not use |

## 7. Before the evaluation

Run the notebook once at home and save it. The saved outputs stay visible even without internet.
