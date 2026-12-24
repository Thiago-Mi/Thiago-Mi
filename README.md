<a href="https://thiago-mi.github.io/"><img src="assets/hero.svg" alt="Thiago Miranda Aboboreira. A metro map where each line is a skill area and each interchange is a project. Click to explore it." width="100%"></a>

**English** · [Português](README.pt-BR.md)

I am a data scientist at IMAP and I research AI applied to health. I also build the system around the data: database, API, screen and deployment.

**[Explore the interactive map](https://thiago-mi.github.io/)** · [Experience](https://thiago-mi.github.io/#work) · [Research](https://thiago-mi.github.io/#research) · [Projects](https://thiago-mi.github.io/#try) · [LinkedIn](https://www.linkedin.com/in/thiago-ma/) · [Email](mailto:engcmpthiagom@gmail.com)

## Experience

**Data scientist**, IMAP, Instituto Municipal de Administração Pública<br>Since March 2025 · Salvador, Brazil, remote<br>End-to-end data products for the public sector, from extraction in SQL Server to the dashboard used to decide.

- Lume, an analytics platform for public transparency: Python dashboards and a Django and Angular application, with score, seal and ranking.
- ETL pipelines between SQL Server databases and the web application, with SQLAlchemy.
- Executive reports in PDF, XLSX and CSV, generated from dynamic data.
- ERP modules in React: contracts, finance and sales.
- Migration of ColdFusion screens, with permissions by role and an audit log.
- Single sign-on through the identity server, with OAuth2/OIDC.

**Robotics and Python teacher**, Governo do Estado da Bahia<br>March to July 2023 · Itabuna, Brazil, on site<br>I planned and taught robotics and Python programming to high school classes.

**Web developer, internship**, FUSION Tecnologia<br>March to June 2020 · Divinópolis, Brazil, hybrid<br>Web development with JavaScript and Vue.js.

## Research: AI that reads heart exams

Neural networks that read heart exams, and a rule gate that accepts a synthetic exam only if it meets the medical criteria.

- **89.75%** accuracy classifying ECG images
- **0.94** AUROC, where 1 would be perfect separation
- **97.01%** sensitivity for sinus rhythm, the normal one

[Paper published as first author](https://www.researchgate.net/publication/400962964_MODELOS_DE_INTELIGENCIA_ARTIFICIAL_PARA_ANALISE_AUTOMATIZADA_DE_IMAGENS_DE_ELETROCARDIOGRAMAS_AVANCOS_DESAFIOS_E_APLICABILIDADE_CLINICA) in the proceedings of the 10th Interligas Congress (UFSJ), February 2026. In Portuguese.

## What I work with

| Area | What I do | Technologies |
|:--|:--|:--|
| **1. Front-end** | Interactive dashboards, Maps and charts, Personas, wireframes and prototypes, JavaScript, Vue.js | Plotly, Folium, Streamlit, Angular, React, Tailwind |
| **2. Back-end** | REST APIs, PDF, XLSX and CSV reports, Legacy migration, Permissions by role | Python, Django, FastAPI, DRF, Celery |
| **3. Data** | ETL, Exploratory analysis, Statistics, Data modelling, Stored procedures | Pandas, SQLAlchemy, SQL Server, T-SQL, PostgreSQL, pgvector, NeuroKit2 |
| **4. AI** | Machine learning, Deep learning, Computer vision, Medical imaging, Interpretability (Grad-CAM), Semantic search and RAG | Ollama, LiteLLM, DSPy, TensorFlow, Keras |
| **5. Infra and automation** | Web scraping, Continuous delivery, Single sign-on, Audit trail | Docker, OAuth2/OIDC, Playwright, GitHub Actions, Oracle Cloud |

## Seven projects to try

The numbers on each sign are the areas above. The code of these systems is private, so each one has a demo that runs in the browser, with invented data.

<a href="https://thiago-mi.github.io/demos/analises/"><img src="assets/analises.svg" alt="Data analysis for public management" width="100%"></a>

Analyses of real data from city portals, ombudsman offices and service charters, so managers know where to act first.

**[Clean a raw file, find where deadlines slip and see what a sample hides](https://thiago-mi.github.io/demos/analises/)**

<details><summary>What I did and how it is built</summary>

- Ombudsman diagnosis over the whole archive, with no sampling: topic, territory, response time and what was never answered.
- Automated probe that checks portals against the national transparency programme (PNTP) and flags differences from the official result.
- Service charters measured against Law 13.460/2017, with a completeness index per department.

Python and SQL over data from portals and ombudsman offices, with the domain modelled before the maths: deadlines, extensions and information requests (SIC).

Plotly, Pandas, Folium, Python, SQLAlchemy, Streamlit

</details>

<a href="https://thiago-mi.github.io/demos/dashboards/"><img src="assets/dashboards.svg" alt="Management dashboards" width="100%"></a>

Brings corporate databases and management tools into one view per role. Each manager sees only what is theirs.

**[Switch users, filter, drill down and try to see what you may not](https://thiago-mi.github.io/demos/dashboards/)**

<details><summary>What I did and how it is built</summary>

- Interactive Python dashboards with performance analysis, action plans and simulators for local governments.
- ETL pipelines that connect SQL Server databases to the web application through SQLAlchemy.
- Engines that generate executive PDF reports from changing data.

Authorisation by role and entity on the server, caching of heavy queries, fully containerised and integrated with third-party APIs.

SQLAlchemy, Streamlit, Django, SQL Server, Angular, DRF

</details>

<a href="https://thiago-mi.github.io/demos/erp/"><img src="assets/erp.svg" alt="Corporate ERP" width="100%"></a>

Follows contracts from start to end and brings finance, tax and sales together, with single sign-on and roles.

**[Approve a contract, travel back in time and compare three ways to query the database](https://thiago-mi.github.io/demos/erp/)**

<details><summary>What I did and how it is built</summary>

- React modules with Django and FastAPI services on SQL Server.
- Migration of ColdFusion screens to React, writing through stored procedures, with permissions by role and an audit log.
- A screen that replaces the sales team’s spreadsheet, with indicators by product, consultant and type of public client.
- Sign-in through the company’s identity server, with OAuth2/OIDC.

Domain modelled in the database with versioned scripts, a layered API, separate environments and a deployment pipeline.

Django, SQL Server, FastAPI, T-SQL, Docker, React, OAuth2/OIDC

</details>

<a href="https://thiago-mi.github.io/demos/transparencia/"><img src="assets/transparencia.svg" alt="Public Transparency Platform" width="100%"></a>

Serves many public bodies, isolated from each other. Reads the assessments, builds the yearly plan, splits tasks and issues the official report.

**[Assess a public body, carry out the plan with evidence and issue the report](https://thiago-mi.github.io/demos/transparencia/)**

<details><summary>What I did and how it is built</summary>

- Assessment of the public body, action plan by department and deadline, and official PDF reports.
- One system for many public bodies, with each one’s data kept apart.
- Redesign of the experience: personas, information architecture, wireframes and a clickable prototype.

Isolation per organisation, queues for heavy work, documents generated on the server, sensitive data encrypted and an in-house design system.

Django, Angular, Docker, React, DRF, PostgreSQL, Tailwind, Celery

</details>

<a href="https://thiago-mi.github.io/demos/escuta/"><img src="assets/escuta.svg" alt="Social Listening Module" width="100%"></a>

Imports what citizens report to the ombudsman, suggests topics and checks whether portals show what the law requires.

**[Import messages, change the rules and check a portal](https://thiago-mi.github.io/demos/escuta/)**

<details><summary>What I did and how it is built</summary>

- Import of citizen reports from different channels and formats.
- Topic classifier built on fixed rules: the same message always gives the same result.
- Monitoring of public portals with an automated browser (Playwright).

Intake that normalises different formats, several topics per text and a history of every portal check.

Python, PostgreSQL, Playwright

</details>

<a href="https://thiago-mi.github.io/demos/ia/"><img src="assets/ia.svg" alt="AI Platform" width="100%"></a>

Answers questions over private documents and shows the passage it used. Sensitive subjects run on local models.

**[Follow each step of an answer, add documents and measure the quality](https://thiago-mi.github.io/demos/ia/)**

<details><summary>What I did and how it is built</summary>

- Semantic search: documents become vectors, and a question finds the passage by meaning.
- Answers that cite the source and recognise when the base doesn’t cover the subject.
- Deployed on Oracle Cloud, with continuous delivery through GitHub Actions.

Vector database, local models on ARM servers, model choice by data sensitivity and automatic evaluation of answers.

Python, FastAPI, Ollama, pgvector, GitHub Actions, LiteLLM, Oracle Cloud, DSPy

</details>

<a href="https://thiago-mi.github.io/demos/ecg/"><img src="assets/ecg.svg" alt="ECG research" width="100%"></a>

Neural networks that read heart exams, and a rule gate that accepts a synthetic exam only if it meets the medical criteria.

**[Test your eye, stop bad synthetic exams and train a classifier in the browser](https://thiago-mi.github.io/demos/ecg/)**

<details><summary>What I did and how it is built</summary>

- Criteria Adherence Gate (PAC): fixed rules check whether a synthetic exam follows the Brazilian Society of Cardiology guideline.
- Two public databases, PTB-XL and Chapman-Shaoxing, merged into one pipeline that turns the signal into an image.
- Comparison of classifiers and generators (ACGAN and diffusion), with Grad-CAM to show where the network looked.

12-lead exams read as images, attention mechanisms, focal loss for the rare classes and an in-house dashboard to compare experiments.

Python, Django, React, NeuroKit2, TensorFlow, Keras

</details>

## What running systems in production taught me

- **Numbers don’t come from a language model.** Scores, seals and deadlines come from rules you can test and audit. AI comes in where the answer is text.
- **Real data before “done”.** A synthetic test proves the code runs. Only real data proves the model is right.
- **Count trips to the database before tuning the query.** Slowness blamed on the network is almost always the way calls are made.
- **Isolation is checked screen by screen.** An empty filter can never mean access to everything.
- **An applied script never changes.** A new parameter goes at the end of the signature. In the middle, it writes to the wrong field without warning.
- **Production build before the commit.** Type checks and tests miss template errors.

## Projects with open code

- **[Reskin](https://thiago-mi.github.io/reskin/reskin.html)** (2026): one game with three art directions. Animation, sound and interface made with code alone.
- **[Control systems](https://github.com/Thiago-Mi/Projeto-Integrado-de-Controle-de-Sistemas)** (2025): designs P, PI, PD and PID controllers, continuous or discrete. Differential evolution finds the settings, and the app plots step response, Bode and root locus.
- **[Symptom-based diagnosis](https://github.com/Thiago-Mi/Symptom-Based-Diagnostic-Inference-System)** (2024): first-order logic inference engine: 98 rules link symptoms to diseases, each with its degree of certainty.
- **[Multiple knapsack](https://github.com/Thiago-Mi/mochila_po)** (2024): an optimisation problem solved with integer linear programming: what to pack, and in which bag, to gain the most.
- **[Sorting in four languages](https://github.com/Thiago-Mi/Trabalho_3)** (2024): eight algorithms timed in C, C++, Python and JavaScript, to tell the cost of the algorithm from the cost of the language.
- **[Concrete strength](https://github.com/Thiago-Mi/Concrete_Strengh_Prediction)** (2023): predicts strength from the recipe. XGBoost was the best of six models, with a mean error of 3.3 MPa in cross-validation.

## Education

- **Computer Engineering**, UFCI-MG (formerly CEFET-MG), Divinópolis, Brazil, 2024 to 2026. Bachelor’s degree, finishing now. Final project on synthetic ECG exams, in partnership with the medical field at UFSJ.
- **Computer Engineering**, UEMG, Minas Gerais State University, 2019 to 2023.

## Contact

Open to **data, AI and full stack** roles and to **freelance projects**: [engcmpthiagom@gmail.com](mailto:engcmpthiagom@gmail.com) or [LinkedIn](https://www.linkedin.com/in/thiago-ma/).
