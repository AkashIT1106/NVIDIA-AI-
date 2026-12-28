# Week 1 Learning Report

---

## Program Details

| Field | Detail |
| :--- | :--- |
| **1. Program Title** | NVIDIA – AI / Technology Student Programs |
| **2. Challenge** | Challenge 3 – AI / Technology Student Programs |
| **3. Domain** | Domain 1 – AI & Data Intelligence |
| **4. Reporting Period** | Week 1 – Days 1–5 |
| **GitHub Repository** | [https://github.com/AkashIT1106/NVIDIA-AI-](https://github.com/AkashIT1106/NVIDIA-AI-) |

---

## 5. Learning Objectives

The goals for Week 1 were to:
1. Assess foundational readiness in Python programming, logical reasoning, and basic data literacy.
2. Set up, isolate, and verify a reproducible Python, Jupyter Notebook, and Git development environment on Windows.
3. Master core Python building blocks: variables, primitive data types, type conversion, operators, `input()`, `print()`, and small applied scripts.
4. Solve five foundational conditional and loop programming exercises with clean algorithms, explanations, and thorough edge-case testing.
5. Document all work transparently with genuine execution logs and publish a well-structured repository to GitHub.

---

## 6. Day-Wise Activities Completed

| Day | Activity | Deliverable | Status |
| :---: | :--- | :--- | :---: |
| **Day 1** | Created 14-question baseline diagnostic covering 7 topic areas, complete with executable reference solutions, synthetic dataset chart, and honest self-evaluation tracker. | [`Day1/Day1_Baseline_Assessment.ipynb`](Day1/Day1_Baseline_Assessment.ipynb) | Completed (15/15 code cells executed, 0 errors) |
| **Day 2** | Located existing Python 3.13.0 and Git 2.47.3 installations, created isolated `.venv`, installed Jupyter Notebook & `matplotlib`, verified all versions, and captured stdout log. | [`Day2/Day2_Environment_Setup.md`](Day2/Day2_Environment_Setup.md) | Completed & Verified |
| **Day 3** | Authored interactive tutorial covering 10 core Python topics, 3 applied mini programs (temperature converter, model accuracy calculator, grade classifier), and 5 worked practice exercises. | [`Day3/Day3_Python_Fundamentals.ipynb`](Day3/Day3_Python_Fundamentals.ipynb) | Completed (11/11 code cells executed, 0 errors) |
| **Day 4** | Implemented, documented, and verified 5 conditional/loop programming exercises with step-by-step algorithms, complexity notes, explanations, and 23 total test cases including edge cases. | [`Day4/Day4_Conditional_Loop_Exercises.ipynb`](Day4/Day4_Conditional_Loop_Exercises.ipynb) | Completed (6/6 code cells executed, 23/23 tests passed) |
| **Day 5** | Compiled this comprehensive learning report, organized genuine evidence artifacts under `Evidence/`, verified repository hygiene, and pushed to GitHub. | [`Week1_Learning_Report.md`](Week1_Learning_Report.md) | Completed |

---

## 7. Python Concepts Learned

- **Language Model:** Dynamic typing, runtime object binding, indentation-based blocks (`IndentationError`), mutable (`list`) vs. immutable (`str`) objects.
- **Variables & Naming:** PEP 8 `snake_case`, valid identifiers, reserved keywords, multiple assignment, and Pythonic swapping (`a, b = b, a`).
- **Primitive & Core Data Types:** `int`, `float` (including scientific notation), `str` (slicing, methods), `bool` (truthiness), plus inspection via `type()` and `isinstance()`.
- **Type Conversion:** Implicit numeric promotion (`int + float → float`), explicit casting (`int()`, `float()`, `str()`, `bool()`), safe handling of `ValueError` (e.g., `int(float("3.14"))`).
- **Operators:** Arithmetic (`+`, `-`, `*`, `/`, `//`, `%`, `**`), operator precedence, comparison operators including chained comparisons (`0.80 <= x <= 0.95`), logical operators (`and`, `or`, `not`) and short-circuit evaluation.
- **I/O:** Interactive `input()` string handling and explicit numeric casting; structured `print()` output with `sep`, `end`, f-strings, alignment, and precision specifiers.
- **Control Flow:** `if / elif / else` branching, boundary condition care (`>=` vs `>`), `for` loops with `range()`, `while` loop termination invariants, accumulator pattern, and defensive input validation.
- **Data Literacy:** Summary statistics (`mean`, `median`, `min`, `max`), outlier identification, visual scatter plots, and why accuracy alone is misleading under class imbalance.

---

## 8. Baseline Assessment Results (Day 1)

> **Transparency & Academic Integrity Statement:**  
> No personal timed student score has been fabricated. [`Day1/Day1_Baseline_Assessment.ipynb`](Day1/Day1_Baseline_Assessment.ipynb) clearly distinguishes between:
> - **Automated Reference Answer Key Verification:** **14 / 14 checks passed** (confirming all reference solutions, assertions, and dataset visualizations execute cleanly).
> - **Student Personal Self-Evaluation Score:** **PENDING (0/14 self-graded)** — ready for the student to complete independently by updating `student_self_eval` inside the notebook.

Topics covered across the 14 questions (2 per topic):
1. Python Fundamentals (`Q1`, `Q2`)
2. Variables & Data Types (`Q3`, `Q4`)
3. Operators & Expressions (`Q5`, `Q6`)
4. Conditional Statements (`Q7`, `Q8`)
5. Loops (`Q9`, `Q10`)
6. Basic Logical Reasoning (`Q11`, `Q12`)
7. Basic Data Literacy (`Q13`, `Q14`) — includes a synthetic training-log analysis plot saved at [`Evidence/baseline/day1_sample_dataset_accuracy_vs_latency.png`](Evidence/baseline/day1_sample_dataset_accuracy_vs_latency.png) (Accuracy mean: `87.50%`, median: `89.95%`, latency outlier: Run 5 `Large CNN` at `185 ms`).

---

## 9. Environment Setup Verification (Day 2)

| Component | Verified Version |
| :--- | :--- |
| **Python** | `3.13.0` |
| **pip** | `24.2` |
| **Jupyter Notebook** | `7.7.0` |
| **JupyterLab** | `4.7.0` |
| **ipykernel** | `7.4.0` |
| **IPython** | `9.19.1` |
| **nbconvert** | `7.18.0` |
| **nbformat** | `5.11.1` |
| **matplotlib** | `3.11.2` |
| **Git** | `2.47.3.windows.1` |

- Virtual environment created cleanly at `c:\Users\AKASH\OneDrive\Desktop\NVIDIA\.venv` (kept outside the tracked repo folder and ignored by `.gitignore`).
- Genuine captured verification output stored in [`Evidence/environment/environment_verification.log`](Evidence/environment/environment_verification.log).

---

## 10. Five Programming Exercises and Results (Day 4)

All five exercises in [`Day4/Day4_Conditional_Loop_Exercises.ipynb`](Day4/Day4_Conditional_Loop_Exercises.ipynb) were implemented as documented functions with step-by-step algorithms, complexity notes, explanations, and assertion-verified test suites:

| # | Exercise | Key Edge Cases Tested | Test Cases | Result |
| :---: | :--- | :--- | :---: | :---: |
| 1 | Positive, Negative, or Zero | `0`, float `3.14`, IEEE 754 `-0.0` | 5 | PASSED |
| 2 | Even or Odd | `0`, negative even `-6`, negative odd `-9`, `bool` rejection | 5 | PASSED |
| 3 | Largest of Three Numbers | All negative `(-5, -2, -10)`, tie `(7, 7, 3)`, all equal `(10, 10, 10)`, floats `(1.5, 1.55, 1.05)` | 5 | PASSED |
| 4 | Multiplication Table | Zero (`0 × 1..5`), negative (`-4 × 1..5`), standard (`7 × 1..10`) | 3 | PASSED |
| 5 | Sum of First N Natural Numbers (Loop) | `N=1`, `N=0`, `N=100` (cross-checked with Gauss formula `N(N+1)//2`), negative `N=-5` raising `ValueError` | 5 | PASSED |

**Overall Day 4 Verification:** **5/5 exercises executed | 23/23 test cases passed | 0 errors.**  
Genuine log: [`Evidence/execution/day4_execution.log`](Evidence/execution/day4_execution.log).

---

## 11. Challenges Faced and Solutions

| Challenge | Root Cause | Solution Implemented |
| :--- | :--- | :--- |
| `python` command failed in shell | Default WindowsApps alias shadowed the real Python installation | Located `Python 3.13.0` at `C:\Users\AKASH\AppData\Local\Programs\Python\Python313\python.exe`, created `.venv`, and documented adding it to User `PATH`. |
| `git` command not on default `PATH` | Git was installed inside GitHub Desktop rather than system `PATH` | Located and verified bundled Git `2.47.3.windows.1` at `C:\ProgramData\AKASH\GitHubDesktop\app-3.5.2\resources\app\git\cmd\git.exe`. |
| Jupyter Notebook initially missing | Base Python installation only included `pip` | Installed `notebook`, `ipykernel`, `nbconvert`, `nbformat`, and `matplotlib` cleanly into `.venv`. |
| `input()` blocks headless notebook execution | `nbconvert` / `ExecutePreprocessor` runs non-interactively without stdin | Demonstrated genuine `input()` calls using `unittest.mock.patch` with documented sample inputs and explained how to run interactively. |
| Scatter plot label overlap on Day 1 chart | `Quantized MLP` and `Small MLP` sat close in latency/accuracy | Adjusted per-point label offsets and axis limits (`xlim`/`ylim`) after inspecting the rendered PNG, then re-executed Day 1. |
| Avoiding fabricated baseline scores | Honest evaluation requires real student attempts | Structured Day 1 to explicitly distinguish automated reference verification (`14/14`) from the student's pending self-evaluation (`0/14`). |

---

## 12. Skills Gained

- Configuring isolated Python virtual environments and managing Jupyter kernels.
- Writing clean, modular, type-hinted Python functions with defensive input validation (`TypeError`/`ValueError`).
- Designing step-by-step algorithms and reasoning about time/space complexity (`O(1)`, `O(N)`).
- Writing automated assertion tests covering normal, boundary, and edge cases.
- Creating reproducible Jupyter notebooks with embedded outputs and matplotlib visualizations.
- Interpreting AI model evaluation metrics critically (mean vs. median, outliers, class imbalance).
- Organizing GitHub repositories with `.gitignore`, structured folders, and genuine evidence logs.

---

## 13. Learning Outcomes

By the end of Week 1, the following concrete outcomes were achieved and verified:
- A working, reproducible Python `3.13.0` + Jupyter Notebook `7.7.0` + Git `2.47.3` workspace.
- Three fully executed, zero-error Jupyter notebooks (`Day1`, `Day3`, `Day4`) with **32/32 executed code cells** and visible outputs.
- Five verified conditional and loop programs passing **23/23 test cases** including edge cases.
- Genuine evidence artifacts organized under `Evidence/environment/`, `Evidence/baseline/`, and `Evidence/execution/`.
- Professional technical documentation (`README.md`, `Day2_Environment_Setup.md`, `Week1_Learning_Report.md`) published cleanly to GitHub.

---

## 14. Conclusion

Week 1 established a strong, verifiable technical foundation for **Challenge 3 (Domain 1 – AI & Data Intelligence)**. The development environment is properly configured and isolated, core Python fundamentals and control-flow exercises are implemented and tested with zero errors, and all supporting documentation and genuine execution evidence are organized cleanly in GitHub. The next step for Week 1 personal follow-up is for the student to complete their independent self-evaluation in `Day1/Day1_Baseline_Assessment.ipynb` before progressing to Week 2 data manipulation and analysis topics.

---

## Evidence Index

- **Environment:** [`Evidence/environment/environment_verification.log`](Evidence/environment/environment_verification.log)
- **Baseline:** [`Evidence/baseline/day1_execution.log`](Evidence/baseline/day1_execution.log), [`Evidence/baseline/day1_sample_dataset_accuracy_vs_latency.png`](Evidence/baseline/day1_sample_dataset_accuracy_vs_latency.png)
- **Execution:** [`Evidence/execution/day3_execution.log`](Evidence/execution/day3_execution.log), [`Evidence/execution/day4_execution.log`](Evidence/execution/day4_execution.log)
