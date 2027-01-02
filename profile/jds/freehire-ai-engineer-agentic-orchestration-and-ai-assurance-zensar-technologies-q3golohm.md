# AI Engineer Agentic Orchestration and AI Assurance — Zensar Technologies

Posted: 2026-12-30
Location: Pune · Work mode: not stated
Apply (source): 
freehire page: https://freehire.me/jobs/ai-engineer-agentic-orchestration-and-ai-assurance-zensar-technologies-q3golohm

**Job De ion**

You will design agent orchestrations, evaluate ML models, and build the evaluation, security and observability that gate every release. This is an engineering role, not a research or advisory one: you will write, test and ship the code yourself.

**Responsibilities 2. Machine learning models, evaluation and explainability 3. Evaluation-driven development (EDD) 4. Red, blue and purple teaming 5. Golden datasets and trajectories 6. Observability and drift monitoring in production**

- Agentic and multi-agent workflow orchestration
- Design and build single-agent and multi-agent workflows using LangGraph or similar frameworks, including shared state, routing, retries, fallbacks and human approval gates.
- Build hybrid pipelines where agents call ML models as tools, with pinned agent and model versions in manifests.
- Enforce guardrails, tool permissions, loop limits and token budgets at the orchestration and tool-gateway layers.
- Expose agents through secure APIs (Python FastAPI or Node.js) and integrate them with tools such as Jira, Azure DevOps and GitHub.
- Build, train and serve ML models (for example credit risk, fraud or limit models) with a model registry, model cards and versioned endpoints.
- Evaluate models segment by segment: precision, recall, F1, AUC-ROC, KS, Gini and calibration (Brier score, reliability by score band).
- Implement SHAP for per-prediction and global feature attribution, and LIME as an independent check on a sample.
- Build explainability checks such as SHAP stability across versions, SHAP–LIME agreement, reason-code fidelity, monotonicity and fairness (disparate impact by group).
- Define evaluation criteria and thresholds before building, and make every change pass them before it is merged or released.
- Assure multi-agent orchestrations and multi-model pipelines in layers: each component on its own scorer, then the end-to-end flow, working component thresholds back from the end-to-end target.
- Implement scoring with deterministic graders first, then an LLM judge calibrated against human labels, with a human sample on every run.
- Measure reliability with repeated runs (pass^k) and set release gates on statistical lower bounds (for example the Wilson lower bound), not raw scores.
- Track every evaluation run as a reproducible experiment, with model, prompt, dataset and judge versions recorded.
- Red team (attack): run adversarial tests such as direct and indirect prompt injection, jailbreaks, system-prompt and data extraction, goal hijack, tool misuse, excessive agency and denial of wallet; for ML models, adversarial and out-of-range inputs.
- Blue team (defend): design and verify guardrails at the input, reasoning and output layers, tool-gateway allowlists, monitoring rules and incident runbooks.
- Purple team (fix): reproduce each finding, fix it at source, retest, confirm detection, and add the attack to the golden dataset as a regression case.
- Map findings to the OWASP Top 10 for LLM Applications and the OWASP Top 10 for Agentic Applications.
- Build versioned, SME-validated golden datasets with development, protected acceptance and repeatability splits.
- For deterministic components, generate test cases from approved business rules using equivalence partitioning, boundary-value analysis, pairwise coverage and seeded, repeatable generation.
- For non-deterministic (LLM and agentic) components, define golden trajectories: allowed and forbidden tool paths, tool arguments, start state and acceptable outcome ranges.
- Score agents on trajectory match and tool-argument accuracy as well as the final outcome.
- Build golden data for ML models (stratified labelled rows) and RAG systems (questions, expected sources, reference answers, plus unanswerable and conflicting-source cases).
- Instrument agents and models with end-to-end traces (OpenTelemetry or OpenInference), with one span per agent step and per model call.
- Set up dashboards and alerts on agent behaviour, infrastructure and model quality using tools such as Arize Phoenix or LangSmith.
- Detect data drift (for example population stability index), concept and label drift, and changes in LLM provider, prompt, policy or knowledge base.
- Turn production traces into candidate golden cases through a human-approved review loop.
- Support AI incident response for confidence collapse, guardrail bypass, PII leaks, fairness breaches and evaluation drift.

**Qualifications**

**Must-have skills**

- Strong Python, including building and testing production services (FastAPI or similar).
- Hands-on experience building multi-agent workflows with LangGraph, CrewAI, AutoGen or a comparable framework.
- Experience working with LLM APIs from at least two providers (for example OpenAI, Anthropic, Google Gemini or Azure AI Foundry).
- Practical ML skills with scikit-learn, XGBoost or LightGBM, including training, evaluation by segment and calibration.
- Hands-on implementation of SHAP and LIME, and the ability to explain their outputs to non-technical reviewers.
- Experience designing LLM and agent evaluations: golden datasets, LLM-as-judge with human calibration, and RAG metrics such as faithfulness and context relevance (for example Ragas).
- Working knowledge of AI security testing: prompt injection, jailbreaks, guardrails and the OWASP Top 10 for LLM Applications.
- Experience with tracing and monitoring of LLM or ML systems (for example Arize Phoenix, LangSmith or OpenTelemetry).
- Good grounding in statistics: sampling, confidence intervals, drift measures and fairness metrics.
- Git, CI/CD and containerised deployment (Docker; Kubernetes is a plus).

**Good-to-have skills**

- Adversarial testing tools such as PyRIT, Garak or Promptfoo.
- Fairness and privacy tooling such as AIF360 and Microsoft Presidio.
- Experience with the OWASP Top 10 for Agentic Applications.
- Retrieval and knowledge-graph tooling such as pgvector and Neo4j.
- Node.js or Type for gateway and integration work.
- Domain exposure to BFSI (for example credit risk, KYC or AML) or another regulated industry.
- Familiarity with test design techniques such as equivalence partitioning, boundary-value analysis and pairwise testing.
- Experience with performance testing tools such as k6 or JMeter for AI workloads.

**Qualifications and experience**

- Bachelor's or Master's degree in computer science, data science, statistics or a related field.
- 4–8 years of software or ML engineering experience, with at least 2 years hands-on with GenAI, LLM or agentic applications.
- A track record of shipping at least one AI system to production, including its evaluation and monitoring.

Clear written and spoken communication, including the ability to present evaluation and security findings to clients and leadership

**About Us**

At Zensar, we're *experience-led everything*. We are committed to conceptualizing, designing, engineering, marketing, and managing digital solutions and experiences for over 130 leading enterprises. We are a company driven by a bold purpose: *Together, we shape experiences for better futures*. Whether for our clients, our people, or the world around us, this belief powers everything we do. At the heart of our culture is *ONE with Client* - a set of four core values that reflect who we are and how we work: *One Zensar, Nurturing, Empowering, and Client Focus*.

Part of the $4.8 billion RPG Group, we're a community of 10,000+ innovators across 30+ global locations, including Milpitas, Seattle, Princeton, Cape Town, London, Zurich, Singapore, and Mexico City. Explore Life at Zensar and join us to Grow. Own. Achieve. Learn. to be the best version of yourself.

We believe the best work happens when individuality is celebrated, growth is encouraged, and well-being is prioritized. We are an equal employment opportunity (EEO) and affirmative action employer, committed to creating an inclusive workplace. All qualified applicants will be considered without regard to race, creed, color, ancestry, religion, sex, national origin, citizenship, age, sexual orientation, gender identity, disability, marital status, family medical leave status, or protected veteran status.

Skills tagged by freehire: agentic-ai, ai, anthropic, api, autogen, azure, azure-devops, ci-cd, credit-risk, crewai, data-science, devops, docker, fastapi, gemini, generative-ai, git, github, jira, jmeter, k6, kubernetes, kyc, langgraph, langsmith, lightgbm, llm, machine-learning, neo4j, nodejs, observability, openai, opentelemetry, owasp, pgvector, python, rag, scikit-learn, shap, statistics, workflow-orchestration, xgboost