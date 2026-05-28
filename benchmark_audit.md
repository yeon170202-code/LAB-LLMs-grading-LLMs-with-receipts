## Client Scenario: Financial Services (Option A)
---
### Benchmark Evaluation Card 1
Benchmark Name
IFEVAL (Instruction Following Evaluation)

Year
2023

Source
https://huggingface.co/datasets/google/IFEval

Why it seemed relevant
IFEVAL evaluates how well LLMs follow instructions precisely and consistently. This is highly relevant for automated loan rejection letters because financial communication must follow strict requirements regarding tone, structure, clarity, and compliance language.

In this banking scenario, the model must obey constraints such as:

remaining empathetic,
avoiding discriminatory language,
clearly explaining denial reasons,
maintaining professional formatting.
Instruction-following ability is therefore directly connected to real-world performance.

Contamination Risk
[X] Medium — Some overlap possible

Explanation
IFEVAL is publicly known and widely used in modern LLM evaluation pipelines. Large commercial models were likely exposed to similar instruction-following datasets during training or fine-tuning.

Although the exact benchmark examples may not have been memorized directly, the general task format is likely familiar to modern models, which could inflate performance.

Saturation Risk
[X] Medium — Some models perform well

Explanation
Modern frontier models already perform strongly on instruction-following tasks. While weaker models still struggle with nuanced constraints, many advanced models achieve high scores, reducing the benchmark’s ability to distinguish top-performing systems.

However, domain-specific financial constraints still introduce useful difficulty.

Format
[X] Free-form text

Verdict
[X] Adapt it

How to Adapt It
Instead of generic instruction-following prompts, create finance-specific prompts such as:

“Write a legally compliant loan rejection letter.”
“Explain a mortgage denial without making discriminatory statements.”
“Respond empathetically to an angry customer while remaining professional.”
Additional evaluation criteria should include:

compliance,
empathy,
hallucination prevention,
legal risk detection.

--- 

### Benchmark Evaluation Card 2
Benchmark Name
MMLU (Massive Multitask Language Understanding)

Year
2020

Source
https://arxiv.org/abs/2009.03300

Why it seemed relevant
MMLU evaluates broad reasoning and professional knowledge across many academic and professional domains, including business, economics, law, and ethics. Since financial institutions require accurate reasoning and policy understanding, this benchmark initially appears useful.

The benchmark may help identify whether a model has sufficient general reasoning ability to:

explain financial decisions,
understand formal language,
maintain factual consistency.
Contamination Risk
[X] High — Model definitely saw similar material during training

Explanation
MMLU is one of the most famous LLM benchmarks and has been heavily discussed in research papers, evaluation suites, and public datasets. Most modern LLMs were likely trained on related or overlapping material.

As a result, high scores may partially reflect familiarity with benchmark patterns instead of genuine reasoning capability.

Saturation Risk
[X] High — Many models achieve near-perfect scores

Explanation
Many state-of-the-art models now achieve very high MMLU scores, especially on non-specialized categories. This reduces the benchmark’s usefulness for differentiating strong models in practical business applications.

Additionally, MMLU does not test nuanced real-world communication quality such as:

empathy,
tone,
customer satisfaction,
regulatory compliance.
Format
[X] Multiple Choice

Verdict
[X] Reject it

Why Reject It
The benchmark is too academic and disconnected from real-world banking communication tasks. It measures generalized knowledge rather than production-level customer interactions.

A banking use case requires:

free-form communication,
legal sensitivity,
emotional tone management,
contextual customer support.
MMLU does not adequately evaluate these capabilities.

---

### Benchmark Evaluation Card 3
Benchmark Name
HELM (Holistic Evaluation of Language Models)

Year
2022

Source
https://crfm.stanford.edu/helm/

Why it seemed relevant
HELM evaluates language models using multiple dimensions simultaneously rather than relying only on accuracy. It considers:

robustness,
fairness,
calibration,
toxicity,
efficiency,
bias,
generalization.
This aligns closely with financial services requirements because banks care not only about correctness, but also:

fairness,
compliance,
safety,
customer trust,
operational cost.
HELM’s holistic philosophy matches real-world deployment concerns.

Contamination Risk
[X] Medium — Some overlap possible

Explanation
HELM includes many publicly available datasets and evaluation tasks that may overlap with training data. While contamination risk exists, HELM’s value lies more in its evaluation framework than in individual benchmark questions.

The methodology remains useful even if some benchmark tasks are partially saturated.

Saturation Risk
[X] Medium — Some models perform well

Explanation
Certain HELM tasks have become easier for modern LLMs, especially basic language understanding tasks. However, HELM remains valuable because it evaluates many dimensions beyond simple accuracy.

Metrics like fairness, robustness, and efficiency remain difficult to optimize simultaneously.

Format
[X] Free-form text
[X] Multiple Choice
[X] Other: Multi-metric holistic evaluation

Verdict
[X] Use it as inspiration

How to Use It
Instead of directly adopting HELM benchmarks, use HELM’s evaluation philosophy to design a custom banking evaluation framework.

The custom evaluation should include:

clarity scoring,
empathy scoring,
compliance checks,
hallucination detection,
response time,
token usage,
cost estimation,
fairness analysis.
This creates a more realistic production-oriented evaluation strategy for financial services AI systems.