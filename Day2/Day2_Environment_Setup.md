# Day 2 — Environment Setup & Verification

**Program:** NVIDIA – AI / Technology Student Programs  
**Challenge:** Challenge 3 – AI / Technology Student Programs  
**Domain:** Domain 1 – AI & Data Intelligence  
**Week / Day:** Week 1, Day 2  
**Repository:** [AkashIT1106/NVIDIA-AI-](https://github.com/AkashIT1106/NVIDIA-AI-)

---

## 1. Objective

Inspect, configure, and verify the core local development stack required for Week 1 Python and AI/Data Intelligence labs:
- **Python** (with an isolated virtual environment `.venv`)
- **Jupyter Notebook / JupyterLab** (with `ipykernel`, `nbconvert`, `nbformat`, and `matplotlib`)
- **Git** (configured for GitHub repository synchronization)

---

## 2. Environment Inspection Findings

During initial inspection on Windows:

| Tool | Initial Status | Action Taken | Final Status |
| :--- | :--- | :--- | :--- |
| **Python** | `python` alias pointed to WindowsApps stub; Python `3.13.0` was already installed at `C:\Users\AKASH\AppData\Local\Programs\Python\Python313\python.exe` | Used the full Python 3.13.0 binary to create an isolated project virtual environment (`.venv`) outside the Git repository folder | Verified (`Python 3.13.0`) |
| **pip** | `pip 24.2` bundled with Python 3.13.0 | Used `.venv\Scripts\python.exe -m pip` to install Jupyter packages cleanly | Verified (`pip 24.2`) |
| **Jupyter Notebook** | Not installed | Installed `notebook`, `ipykernel`, `nbconvert`, `nbformat`, and `matplotlib` into `.venv` | Verified (`notebook 7.7.0`, `jupyterlab 4.7.0`) |
| **Git** | Not on default shell `PATH`; bundled Git found via GitHub Desktop at `C:\ProgramData\AKASH\GitHubDesktop\app-3.5.2\resources\app\git\cmd\git.exe` | Verified bundled Git binary and existing global identity (`AkashIT1106`) | Verified (`git version 2.47.3.windows.1`) |

> **PATH Recommendation for Interactive Local Use:**  
> To invoke `python` and `git` directly by short name in future PowerShell sessions, add `C:\Users\AKASH\AppData\Local\Programs\Python\Python313` (above WindowsApps) and `C:\ProgramData\AKASH\GitHubDesktop\app-3.5.2\resources\app\git\cmd` to your User `PATH`, or install standalone Git for Windows.

---

## 3. Installed Versions Summary

| Component | Installed Version |
| :--- | :--- |
| **Python** | `3.13.0` |
| **pip** | `24.2` |
| **notebook** | `7.7.0` |
| **jupyterlab** | `4.7.0` |
| **jupyter_core** | `5.9.1` |
| **jupyter_client** | `8.10.0` |
| **jupyter_server** | `2.21.3` |
| **ipykernel** | `7.4.0` |
| **IPython** | `9.19.1` |
| **nbclient** | `0.11.0` |
| **nbconvert** | `7.18.0` |
| **nbformat** | `5.11.1` |
| **traitlets** | `5.16.1` |
| **matplotlib** | `3.11.2` |
| **Git** | `2.47.3.windows.1` |

---

## 4. Setup Commands Executed

### 4.1 Create Virtual Environment
```powershell
C:\Users\AKASH\AppData\Local\Programs\Python\Python313\python.exe -m venv .venv
```

> Keeping `.venv` outside `NVIDIA-AI-/` (and listing `.venv/` in `.gitignore`) prevents accidental commits of environment binaries to GitHub.

### 4.2 Install Jupyter Notebook & Supporting Packages
```powershell
c:\Users\AKASH\OneDrive\Desktop\NVIDIA\.venv\Scripts\python.exe -m pip install --no-input notebook ipykernel nbconvert nbformat matplotlib
```

### 4.3 Verify Git Configuration
```powershell
C:\ProgramData\AKASH\GitHubDesktop\app-3.5.2\resources\app\git\cmd\git.exe config --list --show-origin
```
Confirmed user identity in `C:/Users/AKASH/.gitconfig`:
- `user.name=AkashIT1106`
- `user.email=akashaaksss@gmail.com`
- `credential.helper=manager`

---

## 5. Verification Commands & Genuine Execution Output

```powershell
.venv\Scripts\python.exe --version
.venv\Scripts\python.exe -m pip --version
.venv\Scripts\jupyter.exe --version
git --version
```

Captured terminal output:

```text
Python 3.13.0
pip 24.2 from C:\Users\AKASH\OneDrive\Desktop\NVIDIA\.venv\Lib\site-packages\pip (python 3.13)
Selected Jupyter core packages...
IPython          : 9.19.1
ipykernel        : 7.4.0
ipywidgets       : not installed
jupyter_client   : 8.10.0
jupyter_core     : 5.9.1
jupyter_server   : 2.21.3
jupyterlab       : 4.7.0
nbclient         : 0.11.0
nbconvert        : 7.18.0
nbformat         : 5.11.1
notebook         : 7.7.0
qtconsole        : not installed
traitlets        : 5.16.1
git version 2.47.3.windows.1
```

---

## 6. Evidence Files

Genuine captured command logs and notebook execution evidence are stored in the repository:
- [`Evidence/environment/environment_verification.log`](../Evidence/environment/environment_verification.log) — full captured stdout of version checks and `pip list` package inventory.
- [`Evidence/baseline/day1_execution.log`](../Evidence/baseline/day1_execution.log) — Day 1 notebook verification log.
- [`Evidence/execution/day3_execution.log`](../Evidence/execution/day3_execution.log) — Day 3 notebook execution log.
- [`Evidence/execution/day4_execution.log`](../Evidence/execution/day4_execution.log) — Day 4 notebook execution log.

---

## 7. Launching Jupyter Notebook Locally

To open and interact with the notebooks in your browser:

```powershell
# Activate the virtual environment
c:\Users\AKASH\OneDrive\Desktop\NVIDIA\.venv\Scripts\Activate.ps1

# Move into the repository folder and launch Jupyter Notebook
cd NVIDIA-AI-
jupyter notebook
```
