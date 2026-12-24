# Jupyter Setup Guide

## Option A: Python and pip (recommended)
1. Install Python 3 from https://www.python.org/downloads/ and tick **Add Python to PATH** on Windows.
2. Create a project folder and a virtual environment:
   ```
   python -m venv venv
   ```
3. Activate it:
   - Windows: `venv\Scripts\activate`
   - macOS or Linux: `source venv/bin/activate`
4. Install JupyterLab:
   ```
   pip install jupyterlab
   ```
5. Start it:
   ```
   jupyter lab
   ```
   The browser opens at `http://localhost:8888`.

## Option B: Anaconda or Miniconda
```
conda create -n ds-internship python=3.12
conda activate ds-internship
conda install jupyterlab
jupyter lab
```

## Option C: No installation
Open https://jupyter.org/try-jupyter/lab/ in a browser. Files are not saved on your computer, so download your notebook before closing the tab.

## Register the environment as a kernel
```
pip install ipykernel
python -m ipykernel install --user --name ds-internship --display-name "Python (DS Internship)"
```

## Basic usage
- Create a notebook from the Launcher: **Notebook > Python 3**.
- Run a cell with `Shift + Enter`.
- Save with `Ctrl + S`.
- Stop the server with `Ctrl + C` in the terminal.

## Troubleshooting
| Problem | Fix |
|---|---|
| `jupyter` is not recognized | Run `python -m jupyter lab` |
| Port 8888 is busy | Run `jupyter lab --port 8889` |
| Kernel keeps dying | Restart the kernel and check memory use |
| Import error for an installed package | Install it in the same environment as the kernel using `%pip install package_name` |
