# Methodology and limits

## Inputs and readiness score

The profile asks for industry, employee-size band, current AI use, main business goal and the manual work area. Twelve questions assess six areas: strategy and leadership, processes and automation, data readiness, people and skills, technology and infrastructure, and AI governance. Each known answer has a value from 0 to 4. **Not sure / Vet inte** is excluded from numerical averages and is shown as unknown.

Each area's score is the mean of its known two answers multiplied by 25. The six area scores receive **equal weight** in the overall score, rounded to the nearest whole number. An overall score is shown only when at least **8 of 12** readiness answers are known **and** each area has at least one known answer. Otherwise the application displays **Insufficient information**. A one-answer area may still be uncertain; coverage and unknown counts remain visible. The five profile selections affect recommendation relevance, not the numerical readiness formula.

## Separate basic-control concern

Three further questions ask about protection of personal/confidential information, approved AI tools and rules, and human review of consequential AI output. These do not enter the readiness score. One reported absent control gives **high concern**, even if another answer is unknown. A partial control gives **moderate concern** unless an absent control already gives high concern. **Lower concern** requires all three controls to be reported in place. Otherwise unknown information is marked **insufficient information**. This is a concern indicator, not a legal or security verdict.

## Opportunities and plan

The application uses a fixed catalog for 12 industry categories. Each contains one AI, one no-code automation and one process-improvement opportunity. Simple rules rank these suggestions using the profile and assessment. In the pilot build, AI is ranked lower when readiness is below 50, coverage is insufficient or a control is absent, partial or unknown. A process option receives more weight when coverage is insufficient. All three categories remain visible. AI suggestions are conditional on resolving missing controls; no-code suggestions with control gaps ask users to check access and approved tools before an automated handoff. The four-week plan starts with business context, process/data and ownership, then a bounded use case and a small-scale evaluation. When controls have gaps, it directs users to a manual, non-sensitive evaluation before an AI pilot.

This ranking is a transparent **demonstration heuristic**. It is not an expert system, predictive model or scientifically validated instrument. The application was developed with AI assistance but makes no live generative AI call while users answer. Self-reported answers can be incomplete or inconsistent; the tool does not verify company practices, laws, vendors, financial benefits or actual outcomes. It is not legal advice, a security audit, a GDPR/EU AI Act determination or certification. A company should validate facts and involve appropriate specialists before implementation.
