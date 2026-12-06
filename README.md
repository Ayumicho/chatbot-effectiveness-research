# Chatbot Effectiveness Research

**How can chatbots improve customer service in SMEs?**

A mixed-methods study combining a survey of 166 respondents with semi-structured consumer interviews. It looks at how chatbot clarity, efficiency and issue resolution relate to customer satisfaction and loyalty in small and medium-sized enterprises. The project was carried out for **Digiwerkplaats**, a Dutch digital innovation hub that supports SMEs with digital transformation. It was part of the Applied Data Science & AI programme at Breda University of Applied Sciences (BUas).

---

## Background

SMEs face the same customer expectations as large companies (instant answers and 24/7 availability) with a fraction of the budget and staff. Chatbots look like a cheap way to close that gap. Whether they actually help depends on how well they communicate, what they can resolve, and what happens when they can't.

### Research question and sub-questions

**Main question:** How can chatbots help improve SMEs' customer service?

1. How does the clarity of a chatbot's responses influence the overall customer experience?
2. How does the chatbot's ability to resolve issues impact customer loyalty to the business?
3. How does a chatbot handling common inquiries affect customer service effectiveness in SMEs?
4. How does interacting with a chatbot instead of a human impact brand perception in SMEs?

The project was a team effort, but each sub-question was researched by one team member individually, using a shared survey and interview design. The individual results were then brought together in a joint policy paper. Sub-question 4 was not completed, therefore the policy paper answers sub-questions 1–3. My own individual research paper, included in this repository, covers sub-question 2.

---

## Methodology

| Component | Approach |
|---|---|
| **Survey** | Online questionnaire in Qualtrics with 5-point Likert items, about 5–10 minutes, anonymous. Stratified sampling across age, gender and chatbot-usage frequency. Target was 100 respondents; **166** took part. |
| **Interviews** | Semi-structured interviews with consumers who had used SME chatbots, selected by purposive sampling. Each took 20–40 minutes. |
| **Quantitative analysis** | Descriptive statistics, Pearson correlation matrices, and OLS regression in a Jupyter notebook (pandas, statsmodels, seaborn). |
| **Qualitative analysis** | Inductive thematic analysis with open, axial and selective coding. |
| **Stakeholder analysis** | Power–interest mapping of SME owners, customers, IT, customer service, and marketing/sales. |
| **Ethics** | Informed consent, the right to withdraw, anonymised responses, and GDPR-compliant storage for academic use only. |


## Key findings

### Clarity
- Most respondents rated chatbot clarity as clear or very clear, with a mean of about 4.0 on a 5-point scale.
- Clarity correlated positively with customer satisfaction (**r = 0.56, p < 0.05**).

### Efficiency and issue resolution
- Response speed was rated highly (mean = 4.19).
- Issue-resolution effectiveness correlated strongly with recommendation intent (**r = 0.74, p < 0.05**).

### Loyalty (individual research paper, sub-question 2)
- **Switching risk:** If a chatbot consistently fails to resolve issues, respondents lean towards switching to a competitor (mean 3.6/5). Most answered "somewhat likely" or "extremely likely."
- **Correlation:** "A positive chatbot experience would make me choose this company over competitors" correlated with "I would recommend the business based on its chatbot" (**r = 0.66**).
- **Item–loyalty correlations:** Each item correlated with the overall loyalty score at r = 0.45–0.61 (all p < 0.05). The null hypothesis of no relationship between chatbot problem-solving and loyalty was rejected.
- **OLS regression:** The model explained 48% of the variance (R² = 0.482). Recommendation intent was the strongest predictor (β = 0.52, p < 0.001), followed by trust gained through issue resolution (p = 0.003).

### Interview themes
1. **Effectiveness and human backup:** Chatbots work well for routine questions and break down on complex ones.
2. **Trust through accuracy:** Trust comes from precise answers and from a bot that knows when to hand over to a human.
3. **Convenience vs. loyalty:** 24/7 availability is appreciated but does not create loyalty by itself.
4. **Brand connection:** Accessible support signals commitment, but loyalty depends on balancing automation with human help.

### Recommendations for SMEs
1. Prioritise clear, relevant responses.
2. Use chatbots for FAQs and routine inquiries so staff can handle complex cases.
3. Build a seamless escalation path to a human agent, passing along the conversation context.
4. Update chatbot content regularly and add personalisation where possible.

**Bottom line:** A hybrid chatbot–human model works best for SMEs. Chatbots serve as the fast first line, and people handle what the bot can't.


## Repository structure

```
chatbot-effectiveness-research/
├── docs/
│   ├── data-management/            # data management plan and related documents
│   └── poster/                     # conference poster
├── papers/
│   ├── policy-paper/               # LaTeX source + compiled PDF
│   ├── research-paper/             # LaTeX source + compiled PDF
│   │   └── Data_Analysis.ipynb     # Jupyter notebook for regression analysis
│   └── research-proposal/          # LaTeX source + compiled PDF
└── README.md
```

> Raw survey responses and interview transcripts are not included, to protect participant confidentiality as promised in the informed consent form.


## Limitations

- The sample of 166 survey respondents and a small number of interviews limits how far the results generalise.
- The findings are specific to the SME context.
- The results are correlational, so the study cannot establish causal effects of chatbot performance on loyalty.

Future work could test hybrid chatbot–human models directly, look at personalisation and empathy, and follow customers over time.


## Team

Ayumi Cho · Ashraf Nahlouse · Louie Daans · Lucas Duckworth

Breda University of Applied Sciences, 2024 · Client: Digiwerkplaats

## License

The research paper is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Contact the authors about reuse of the other documents.