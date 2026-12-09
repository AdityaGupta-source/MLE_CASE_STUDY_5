# Run in VS Code (Windows)

## Install once

- [Python 3.12](https://www.python.org/downloads/)
- [VS Code](https://code.visualstudio.com/) with the **Python** and **Jupyter** extensions

## Set up once

Open the `MLE_CASE_STUDY_5` folder (**File > Open Folder**), open a terminal (`` Ctrl+` ``) and run these one at a time. Skip this if the folder already has a `.venv` made on this computer.

```powershell
py -3.12 -m venv .venv
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Run

1. Open `bias_audit.ipynb`.
2. Click the kernel name (top right) > **Select Another Kernel** if shown > **Python Environments** > **.venv**.
3. Click **Run All**.

## Rules

- Open the project **folder**, not just the notebook.
- Use the **.venv** kernel, not `base`. `ModuleNotFoundError` means the wrong one is selected.
- Run cells from top to bottom.
- Do not rename `data/`, `figures/` or `results/`.
