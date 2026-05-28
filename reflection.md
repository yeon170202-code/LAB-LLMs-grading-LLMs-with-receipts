# Reflection Question 1

## What would change in your evaluation design if your client’s data was in French?

If the client’s data were in French, the evaluation design would need significant adaptation. Many existing benchmarks are primarily English-focused, which creates language representation bias. Models often perform better in English because they are trained on larger amounts of English-language data. As a result, evaluation quality in French may not match English performance levels.

The prompts, ground truth examples, and judge prompts would need to be rewritten in French rather than translated directly word-for-word. Financial communication also contains specialized terminology that differs across languages and legal systems. Certain phrases considered professional or empathetic in English may sound unnatural or overly formal in French. Cultural expectations regarding politeness, professionalism, and customer support would also need to be considered carefully.

Quality verification would become more difficult because evaluating tone, compliance, and empathy in another language requires fluent human reviewers with financial domain knowledge. Human evaluation would become even more important since automated LLM judges may introduce additional multilingual biases or misunderstand nuanced phrasing in French financial communication.

---

# Reflection Question 2
## Your client asks: “Is this model AGI-level?” How do you respond?

I would explain that “AGI-level” is not clearly or universally defined in AI research. High performance on a specific benchmark or business task does not necessarily mean a model possesses general intelligence comparable to humans. In this project, the evaluation only measures performance within a narrow financial communication context.

To evaluate something closer to “general intelligence,” the model would need to demonstrate strong and reliable performance across many domains, including:
- reasoning,
- planning,
- creativity,
- long-term memory,
- adaptability,
- multilingual communication,
- real-world problem solving.

Even then, benchmark success alone would not fully prove AGI capability because many benchmarks suffer from contamination, saturation, and limited real-world realism.

I would also emphasize that evaluation results should always be interpreted cautiously. Under these testing conditions, the model performed effectively for the specific tasks evaluated, but this does not imply human-level understanding or universal competence.

---

# Reflection Question 3
## What is the one thing you could not evaluate without a human, and why?

The most difficult aspect to evaluate without humans is emotional appropriateness and nuanced empathy. While LLM judges and rule-based systems can detect keywords, structure, and general tone patterns, they cannot fully understand how a vulnerable or frustrated customer emotionally experiences a message.

For example, two responses may both appear polite according to automated metrics, but a human reviewer may recognize that one sounds cold, dismissive, or insincere. In financial services, emotionally sensitive situations such as loan denial, financial hardship, or customer complaints often require subtle judgment that depends on human context, lived experience, and cultural understanding.

In practice, I would incorporate human evaluation for:
- legally sensitive responses,
- emotionally difficult customer interactions,
- fairness and inclusivity review,
- calibration of LLM judges.

Human reviewers would serve as a quality assurance layer to validate whether automated evaluation systems align with real customer expectations and business standards.