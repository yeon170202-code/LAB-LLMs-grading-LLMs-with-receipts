This project implemented an LLM-as-judge evaluation pipeline for financial services customer communication tasks using the OpenAI API and Python. The system evaluated AI-generated banking responses across multiple realistic scenarios, including loan rejection letters, customer complaints, fair lending questions, and financial hardship situations.

The evaluation pipeline used the gpt-4o-mini model both to generate responses and to act as an automated evaluator. The judge assessed outputs according to five primary criteria:

clarity,
empathy,
compliance and safety,
professionalism,
accuracy.
Structured JSON outputs were used to improve consistency and simplify downstream analysis.

Five test cases were evaluated automatically. The system collected:

individual scores,
reasoning explanations,
criteria assessments,
response timing metrics,
aggregate statistics.
The average evaluation score indicated generally strong performance in professional tone and clarity. However, several limitations were observed in emotionally sensitive edge cases, particularly involving nuanced empathy and legal sensitivity.

The implementation demonstrated how LLM-based evaluation systems can automate quality assessment workflows while still requiring careful calibration, bias awareness, and human oversight for high-risk production environments.