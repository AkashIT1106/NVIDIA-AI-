# NVIDIA AI / Technology Student Program — Challenge 3 (Week 1)

**Program:** NVIDIA – AI / Technology Student Programs  
**Challenge:** Challenge 3 – AI / Technology Student Programs  
**Domain:** Domain 1 – AI & Data Intelligence  
**Scope:** Week 1 (Days 1–5)  
**Repository:** [https://github.com/AkashIT1106/NVIDIA-AI-](https://github.com/AkashIT1106/NVIDIA-AI-)

---

## Project Overview

This repository documents the completed **Week 1 (Days 1–5)** coursework for **Challenge 3** in **Domain 1 – AI & Data Intelligence**. It includes a structured baseline diagnostic notebook, verified environment setup documentation, comprehensive Python fundamentals lessons, five solved conditional/loop programming exercises with edge-case tests, genuine execution logs, and a consolidated Week 1 learning report.

## Week 1 Objectives

1. **Day 1:** Establish a baseline across Python fundamentals, variables/types, operators, conditionals, loops, logical reasoning, and basic data literacy.
2. **Day 2:** Configure and verify a working Python virtual environment, Jupyter Notebook, and Git/GitHub setup.
3. **Day 3:** Build fluency in Python core syntax, primitive data types, type conversion, operators, `input()`, `print()`, and small programs.
4. **Day 4:** Implement, explain, and test five foundational conditional and loop programming exercises (including edge cases).
5. **Day 5:** Consolidate learnings, verification results, challenges, and genuine execution evidence into a professional Week 1 learning report.

## Technologies Used

| Tool / Library | Version | Purpose |
| :--- | :--- | :--- |
| Python | `3.13.0` | Core programming language |
| Jupyter Notebook | `7.7.0` | Interactive notebooks (`.ipynb`) |
| JupyterLab | `4.7.0` | Optional notebook IDE |
| `ipykernel` | `7.4.0` | Python 3 notebook execution kernel |
| `nbconvert` / `nbformat` | `7.18.0` / `5.11.1` | Programmatic execution & validation |
| `matplotlib` | `3.11.2` | Data literacy visualization (Day 1 sample chart) |
| Git | `2.47.3.windows.1` | Version control & GitHub synchronization |

## Repository Structure

```text
NVIDIA-AI-/
├── README.md
├── Week1_Learning_Report.md
├── .gitignore
├── Day1/
│   └── Day1_Baseline_Assessment.ipynb
├── Day2/
│   └── Day2_Environment_Setup.md
├── Day3/
│   └── Day3_Python_Fundamentals.ipynb
├── Day4/
│   └── Day4_Conditional_Loop_Exercises.ipynb
└── Evidence/
    ├── environment/
    │   └── environment_verification.log
    ├── baseline/
    │   ├── day1_execution.log
    │   └── day1_sample_dataset_accuracy_vs_latency.png
    └── execution/
        ├── day3_execution.log
        └── day4_execution.log
```

## Day-by-Day Deliverables

| Day | Deliverable | Description |
| :---: | :--- | :--- |
| Day 1 | [`Day1/Day1_Baseline_Assessment.ipynb`](Day1/Day1_Baseline_Assessment.ipynb) | 14-question baseline diagnostic template with executable reference answer key, data literacy chart, and honest self-evaluation tracker. |
| Day 2 | [`Day2/Day2_Environment_Setup.md`](Day2/Day2_Environment_Setup.md) | Environment setup instructions, exact installed versions, and verification command outputs. |
| Day 3 | [`Day3/Day3_Python_Fundamentals.ipynb`](Day3/Day3_Python_Fundamentals.ipynb) | Guided tutorial covering 10 core Python topics, 3 mini programs, and 5 worked practice exercises. |
| Day 4 | [`Day4/Day4_Conditional_Loop_Exercises.ipynb`](Day4/Day4_Conditional_Loop_Exercises.ipynb) | 5 solved conditional/loop exercises with algorithms, explanations, test cases, edge cases, and assertion checks. |
| Day 5 | [`Week1_Learning_Report.md`](Week1_Learning_Report.md) | Consolidated Week 1 learning report referencing all verified deliverables and evidence logs. |

> **Baseline Integrity Note:** In `Day1_Baseline_Assessment.ipynb`, no personal timed student score has been fabricated. The notebook clearly separates automated verification of the *reference answer key* (`14/14` reference checks passed) from the *student self-evaluation tracker* (left as `Pending` for the student to record independently).

## How to Run the Notebooks Locally

```powershell
# 1. Clone the repository
git clone https://github.com/AkashIT1106/NVIDIA-AI-.git
cd NVIDIA-AI-

# 2. Create and activate a virtual environment (Windows PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# 3. Install required packages
python -m pip install notebook ipykernel nbconvert nbformat matplotlib

# 4. Launch Jupyter Notebook
jupyter notebook
```

Open any notebook inside `Day1/`, `Day3/`, or `Day4/` and select **Kernel → Restart & Run All**.

To execute headlessly from the command line:

```powershell
jupyter nbconvert --to notebook --execute --inplace Day4/Day4_Conditional_Loop_Exercises.ipynb
```

> **Note on `input()` in Day 3:** To keep non-interactive execution error-free, the `input()` demo cell temporarily patches `builtins.input` with documented sample inputs. Remove `with patch(...)` when running interactively in Jupyter to enter your own values.
