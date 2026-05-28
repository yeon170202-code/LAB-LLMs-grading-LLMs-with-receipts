# TO:
BrightPath National Bank

# FROM:
Yeon Dullin

# DATE:
May 28, 2026

# SUBJECT:
LLM Evaluation Results — Automated Loan Rejection Letter System

---

# EXECUTIVE SUMMARY

This evaluation assessed the suitability of a large language model (LLM) for generating automated loan rejection letters in a financial services environment. The evaluation focused on clarity, empathy, professionalism, compliance, and response accuracy because these areas directly affect customer trust, legal risk, and operational quality.

Under the evaluation conditions used in this project, the model demonstrated strong performance in generating professional and understandable responses. However, several limitations and risks were identified, particularly regarding hallucinations, tone consistency, and legal sensitivity in edge-case scenarios.

---

# METHODOLOGY

The evaluation combined both existing benchmark analysis and custom task-specific testing. Existing benchmarks such as IFEVAL, MMLU, and HELM were reviewed to assess their relevance to financial communication tasks. While these benchmarks provided useful insight into instruction following and reasoning capabilities, they did not fully represent the nuanced requirements of banking customer communication.

To address this limitation, a custom mini-benchmark was created consisting of five realistic banking scenarios, including:
- standard loan rejection letters,
- missing document requests,
- responses to frustrated customers,
- fair lending compliance questions,
- financial hardship assistance situations.

Each response was evaluated using an LLM-as-judge framework implemented with the OpenAI API. The judge evaluated responses based on:
- clarity,
- empathy,
- compliance and safety,
- professionalism,
- factual accuracy.

The evaluation pipeline was implemented in Python using the gpt-4o-mini model with structured JSON outputs for scoring consistency. Time taken per evaluation and estimated token usage were also tracked.

---

# RESULTS

The evaluated model performed well overall on standard customer communication tasks. Most generated responses were clear, professional, and appropriately structured for banking environments. The average evaluation score across test cases was approximately 4 out of 5 under the defined rubric.

The model showed particularly strong performance in:
- professional tone,
- grammatical correctness,
- structured formatting,
- basic empathy.

However, weaknesses appeared in more sensitive edge cases. In some evaluations, the model generated overly generic responses or lacked sufficient emotional nuance when responding to frustrated or financially distressed customers. Additionally, while no major compliance violations were observed during testing, some responses approached potentially risky wording related to lending decisions and fairness explanations.

The LLM judge identified occasional issues involving:
- excessive verbosity,
- vague explanations,
- insufficient personalization,
- overly cautious language.

These findings suggest that while the system is operationally promising, human review may still be necessary for high-risk customer interactions.

---

# CAVEATS & LIMITATIONS

The evaluation results should be interpreted carefully and only within the conditions tested in this project. The benchmarks and prompts used represent a limited sample of real-world customer interactions and cannot guarantee production-level reliability across all scenarios.

Several additional limitations apply:
- Some public benchmarks may suffer from contamination because modern models were likely trained on similar data.
- Certain benchmark tasks are becoming saturated, meaning high scores no longer strongly differentiate advanced models.
- LLM-as-judge systems are themselves imperfect and may contain hidden biases related to language style, response length, or cultural assumptions.
- Results may vary slightly across API versions, hardware environments, or repeated runs due to reproducibility limitations.

This evaluation does not certify legal compliance or regulatory approval for production deployment.

---

# RECOMMENDATION

Under these evaluation conditions, the tested model appears suitable for assisting with low-risk financial customer communication tasks, particularly standard loan rejection explanations and document request messaging.

However, deployment should include:
- human oversight for high-risk or legally sensitive communications,
- compliance review procedures,
- periodic auditing and recalibration of evaluation criteria,
- monitoring for hallucinations and unsafe outputs.

Confidence in the model is moderate for standard operational scenarios and lower for emotionally sensitive or legally complex interactions.

---

# ADDITIONAL METRICS

In addition to quality scores, operational metrics were also considered. The gpt-4o-mini model demonstrated fast response times and relatively low token costs compared to larger frontier models. This makes the system potentially cost-effective for large-scale deployment.

However, increased prompt complexity and repeated evaluation runs may significantly increase token consumption and operational cost over time. Environmental impact and infrastructure efficiency should also be considered when scaling automated evaluation pipelines in production environments.