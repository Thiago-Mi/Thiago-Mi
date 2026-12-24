<a href="https://thiago-mi.github.io/"><img src="assets/hero.svg" alt="Thiago Miranda Aboboreira. A metro map where each line is a skill area and each interchange is a project. Click to explore it." width="100%"></a>

**English** · [Português](README.pt-BR.md)

I am a full stack, data and AI developer. I take a system from the database to the screen, put it live, and translate rules and law into software that people can use.

**[Explore the interactive map](https://thiago-mi.github.io/)** · [Strengths](https://thiago-mi.github.io/#skills) · [Experience](https://thiago-mi.github.io/#work) · [LinkedIn](https://www.linkedin.com/in/thiago-ma/) · [Email](mailto:engcmpthiagom@gmail.com)

## What I work with

| Area | Technologies |
|:--|:--|
| **1. Front-end** | Angular, React, ng-zorro, Tailwind |
| **2. Back-end** | Django, DRF, FastAPI, Celery, Python |
| **3. Data** | PostgreSQL, SQL Server, T-SQL, pgvector |
| **4. AI** | TensorFlow, Keras, Ollama, LiteLLM, DSPy |
| **5. Infra and automation** | Docker, GitHub Actions, Oracle Cloud, OAuth2/OIDC, Playwright |

## Five systems and one research project

The numbers on each sign are the areas above. Click one to open its demo page. The originals were built under contract and their code is private.

<a href="https://thiago-mi.github.io/demos/transparencia/"><img src="assets/transparencia.svg" alt="Public Transparency" width="100%"></a>

SaaS for many public bodies. It reads external and internal assessments, writes the yearly action plan, splits tasks by department and deadline, and issues the official PDF report. The team stopped producing documents and started carrying out the plan.

**[Assess a public body, carry out the plan with evidence and issue the report](https://thiago-mi.github.io/demos/transparencia/)**

<details><summary>How it is built</summary>

Multitenant with isolation per organisation, queues for heavy work, documents generated on the server, sensitive data encrypted at rest and an in-house design system.

Django, DRF, PostgreSQL, Celery, Angular, React, Tailwind, Docker

</details>

<a href="https://thiago-mi.github.io/demos/escuta/"><img src="assets/escuta.svg" alt="Social Listening" width="100%"></a>

It takes what citizens report to the ombudsman, suggests topics for each message and checks whether public portals show what the law requires. You can point at the exact word behind each classification.

**[Import messages, change the rules and check a portal](https://thiago-mi.github.io/demos/escuta/)**

<details><summary>How it is built</summary>

Ingestion that normalises different formats, a rule-based classifier with several topics per text, collection with an automated browser and history per run.

Python, Playwright, PostgreSQL

</details>

<a href="https://thiago-mi.github.io/demos/erp/"><img src="assets/erp.svg" alt="Corporate ERP" width="100%"></a>

Contracts, finance, tax and sales in a single source, where every entry leads back to its contract. It replaced spreadsheets and systems that didn’t talk to each other.

**[Approve a contract, travel back in time and compare three ways to query the database](https://thiago-mi.github.io/demos/erp/)**

<details><summary>How it is built</summary>

Domain modelled in the database with versioned scripts, layered API, single sign-on with roles and permissions, separate environments with a deployment pipeline.

SQL Server, T-SQL, Django, FastAPI, React, Docker, OAuth2/OIDC

</details>

<a href="https://thiago-mi.github.io/demos/ia/"><img src="assets/ia.svg" alt="AI Platform" width="100%"></a>

It answers questions over private documents and cites the source. When the base does not cover the subject, it says it does not know instead of making something up.

**[Follow each step of an answer, add documents and measure the quality](https://thiago-mi.github.io/demos/ia/)**

<details><summary>How it is built</summary>

Vector database, local inference on ARM servers, model routing by data sensitivity, automatic evaluation of answers and continuous delivery on a self-hosted runner.

FastAPI, pgvector, Ollama, LiteLLM, DSPy, Oracle Cloud, GitHub Actions

</details>

<a href="https://thiago-mi.github.io/demos/dashboards/"><img src="assets/dashboards.svg" alt="Management dashboards" width="100%"></a>

They bring corporate databases and management tools together in one view per role. Each manager opens the same address and sees only what is theirs.

**[Switch users, filter, drill down and try to see what you may not](https://thiago-mi.github.io/demos/dashboards/)**

<details><summary>How it is built</summary>

Authorisation by role and entity on the server, caching of heavy queries, fully containerised and integrated with third-party APIs.

Angular, Django, SQL Server, ng-zorro, REST

</details>

<a href="https://thiago-mi.github.io/demos/ecg/"><img src="assets/ecg.svg" alt="Synthetic ECG for rare diagnoses" width="100%"></a>

Final thesis at CEFET-MG. The most serious conditions are the ones with the fewest examples, and that is where the classifier fails. The proposal is to generate synthetic exams of those classes and measure whether the classifier really improves.

**[Generate exams, test your eye and train a classifier in the browser](https://thiago-mi.github.io/demos/ecg/)**

<details><summary>How it is built</summary>

Multi-label classification of 12-lead ECG treated as an image, attention mechanisms and transfer learning, and an in-house dashboard for the experiments with A/B comparison and significance testing.

TensorFlow, Keras, Python, Django, React, LaTeX

</details>

## What running systems in production taught me

- **Numbers don’t come from a language model.** Scores, seals and deadlines come from rules you can test and audit. AI comes in where the answer is text.
- **Real data before “done”.** A synthetic test proves the code runs. Only real data proves the model is right.
- **Count trips to the database before tuning the query.** Slowness blamed on the network is almost always the way calls are made.
- **Isolation is checked screen by screen.** An empty filter can never mean access to everything.
- **An applied script never changes.** A new parameter goes at the end of the signature. In the middle, it writes to the wrong field without warning.
- **Production build before the commit.** Type checks and tests miss template errors.

## Public projects

- **[Reskin](https://thiago-mi.github.io/reskin/reskin.html)** (2026): one game with three art directions. Animation, sound and interface made with code alone.
- **[Control systems](https://github.com/Thiago-Mi/Projeto-Integrado-de-Controle-de-Sistemas)** (2025): a Python app to design and compare P, PI and PID controllers.
- **[Symptom-based diagnosis](https://github.com/Thiago-Mi/Symptom-Based-Diagnostic-Inference-System)** (2024): a rule engine that infers possible diagnoses and how certain each one is.
- **[Concrete strength](https://github.com/Thiago-Mi/Concrete_Strengh_Prediction)** (2023): a machine learning model that predicts strength from the recipe.

## Contact

I am finishing Computer Engineering at CEFET-MG, in Divinópolis, Brazil. Open to **full stack, data and AI** roles and to **freelance projects**: [engcmpthiagom@gmail.com](mailto:engcmpthiagom@gmail.com) or [LinkedIn](https://www.linkedin.com/in/thiago-ma/).
