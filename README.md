# LLM Judge Evaluation Lab

## Project Overview

This project implements an LLM-as-judge evaluation pipeline for financial services customer communication tasks. The system evaluates AI-generated loan rejection letters and related banking responses using automated judging techniques powered by the OpenAI API.

The project was completed as part of the "LLMs grading LLMs—with receipts" lab assignment.

---

# Chosen Scenario

## Financial Services — Automated Loan Rejection Letters

A bank wants to automate customer-facing loan rejection letters using a Large Language Model (LLM).

The generated responses must:
- remain professional,
- clearly explain rejection reasons,
- avoid discriminatory or legally risky language,
- demonstrate empathy toward customers.

The primary concerns include:
- compliance,
- hallucinations,
- tone consistency,
- customer trust,
- response accuracy.

---

# Project Structure

```text
lab_llm_judges_yourname/
│
├── README.md
├── benchmark_audit.md
├── evaluation_design.md
├── evaluation_memo.md
├── reflection.md
├── llm_judge_evaluation.py
├── evaluation_results.json
├── implementation_summary.md
├── .env
├── .gitignore
```

---

# File Descriptions

## benchmark_audit.md
Contains evaluation and critique of 3 existing LLM benchmarks:
- IFEVAL
- MMLU
- HELM

Includes contamination risk, saturation risk, and adaptation recommendations.

---

## evaluation_design.md
Contains:
- 5 custom financial-services evaluation prompts
- complete LLM-as-judge prompt
- evaluation criteria
- bias analysis
- calibration strategy

---

## evaluation_memo.md
Professional consulting-style evaluation memo summarizing:
- methodology,
- findings,
- caveats,
- recommendations,
- operational metrics.

---

## reflection.md
Answers to reflection questions about:
- multilingual evaluation,
- AGI claims,
- human evaluation limitations.

---

## llm_judge_evaluation.py
Main Python implementation file.

Implements:
- OpenAI API integration,
- response generation,
- LLM-as-judge evaluation,
- metrics collection,
- JSON result export,
- evaluation analysis.

---

## evaluation_results.json
Structured JSON output containing:
- evaluation scores,
- reasoning,
- criteria checks,
- timing metrics,
- aggregate statistics.

---

## implementation_summary.md
Short technical summary of the implementation and evaluation findings.

---

# Setup Instructions

## 1. Install Dependencies

Run:

```bash
pip install openai python-dotenv
```

Optional:

```bash
pip install langchain langchain-openai
```

---

## 2. Configure API Key

Create a `.env` file in the project directory:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

---

## 3. Protect API Key

Ensure `.gitignore` contains:

```gitignore
.env
__pycache__/
```

---

# Running the Project

Run the evaluation pipeline:

```bash
python llm_judge_evaluation.py
```

The script will:
- generate model responses,
- evaluate them using an LLM judge,
- calculate statistics,
- save results to `evaluation_results.json`,
- print analysis to the terminal.

---

# Evaluation Criteria

The LLM judge evaluates responses based on:
- clarity,
- empathy,
- compliance and safety,
- professionalism,
- accuracy.

---

# Models Used

## Generation Model
- `gpt-4o-mini`

## Judge Model
- `gpt-4o-mini`

The smaller model was selected to reduce API costs while maintaining strong evaluation performance.

---

# Metrics Collected

The evaluation pipeline tracks:
- individual evaluation scores,
- reasoning explanations,
- criteria pass/fail checks,
- evaluation time,
- aggregate statistics.

---

# Key Findings

The evaluated model generally performed well in:
- professionalism,
- structured communication,
- response clarity.

More challenging areas included:
- nuanced empathy,
- emotionally sensitive interactions,
- legal/compliance edge cases.

The project demonstrates both the usefulness and limitations of automated LLM evaluation systems.

---

# Notes

This project is intended for educational purposes and does not represent production-certified financial compliance evaluation.
```