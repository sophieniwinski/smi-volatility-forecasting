# AI Disclosure Statement

## Overview

This project was developed with the assistance of Claude (Anthropic) and Claude Code, in line with the applicable academic integrity guidelines.

AI tools were used in a supporting role to improve code quality, correctness, clarity, and grammar.

**The research question, data choices, model design, interpretation of results, and all methodological decisions are my own.**

## How AI Was Used in This Project

### Code Debugging
Claude Code assisted with debugging by identifying syntax errors, explaining error messages, and suggesting fixes for bugs in data processing, modelling, and the generation of figures and tables.

### Code Structure and Repository Organisation
Claude Code was used to reorganise the code I had written into a clearer structure: helper functions in `code/helpers.py`, and separate python files and jupyter notebooks for (1) data loading, (2) data cleaning, (3) models and robustness checks, and (4) interpretation of results through figures and tables.

It was also used to improve the clarity and efficiency of specific functions, such as the calendar alignment function and the daily variance computation.

### Implementation of Formulas and Machine Learning Models
Claude Code helped translate several mathematical formulas into Python, including the Garman–Klass and Parkinson estimators, the forecast target, and the HAR inputs. These implementations are in `code/helpers.py`.

It also assisted with implementing the machine learning models, notably the Long Short-Term Memory (LSTM) network and its tuning procedure, also located in `code/helpers.py`.

### Documentation and Writing
Claude Code was used to improve the clarity and structure of the README and to make my existing code comments more concise and easier to follow.

For the report, Claude (Anthropic) helped refine individual sections, reviewed the draft for errors, assisted with formatting tables, and helped typeset the following formulas: (i) the Garman–Klass estimator, (ii) the forecast target, (iii) the HAR model, (iv) the QLIKE loss function, and (v) the regime regression.

## Explicitly Not Used

Claude (Anthropic) and Claude Code were **not** used to:
- fabricate data, experiments, or findings;
- generate results I did not understand;
- bypass the requirements of the assignment;
- automatically generate the project as a whole.

I ran all experiments locally (VSCode) as well as on Nuvolos, and all reported results can be reproduced with the provided code.

---

## Author Responsibility

I reviewed and validated all AI-suggested code, adapted AI outputs to the specific context of this project, and remain responsible for the correctness, reproducibility, and academic integrity of the work.

---

## Academic Integrity Statement

The use of Claude (Anthropic) and Claude Code in this project follows the principles of transparency, proper attribution of assistance, and human oversight and responsibility.

Claude (Anthropic) and Claude Code were used as **assistive technologies** and **support tools**, comparable to documentation and forums. They were not used as a substitute for learning or analysis.