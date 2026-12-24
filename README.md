<a href="https://thiago-mi.github.io/"><img src="assets/hero.svg" alt="Thiago Miranda Aboboreira. A pixel art knight in front of a castle. Click to play." width="100%"></a>

**English** · [Português](README.pt-BR.md)

I build management systems end to end: data, API, interface, infrastructure and AI. I work for regulated organisations, where every number has to be explained and each person may only see what is theirs.

**[Play the portfolio RPG](https://thiago-mi.github.io/)** · [Go straight to the systems](https://thiago-mi.github.io/#sistemas) · [LinkedIn](https://www.linkedin.com/in/thiago-ma/) · [Email](mailto:engcmpthiagom@gmail.com)

## Five systems and one research project

Click any strip to try a small working version. The originals were built under contract and their code is private.

<a href="https://thiago-mi.github.io/#transparencia"><img src="assets/transparencia.svg" alt="Public Transparency" width="100%"></a>

SaaS for many public bodies. It reads external and internal assessments, writes the yearly action plan, splits tasks by department and deadline, and issues the official PDF report. The team stopped producing documents and started carrying out the plan.

**[Tick what was published and watch the seal change](https://thiago-mi.github.io/#transparencia)**

<details><summary>How it is built</summary>

Multitenant with isolation per organisation, queues for heavy work, documents generated on the server, sensitive data encrypted at rest and an in-house design system.

Django, DRF, PostgreSQL, Celery, Angular, React, Tailwind, Docker

</details>

<a href="https://thiago-mi.github.io/#escuta"><img src="assets/escuta.svg" alt="Social Listening" width="100%"></a>

It takes what citizens report to the ombudsman, suggests topics for each message and checks whether public portals show what the law requires. You can point at the exact word behind each classification.

**[Write a complaint and see it sorted](https://thiago-mi.github.io/#escuta)**

<details><summary>How it is built</summary>

Ingestion that normalises different formats, a rule-based classifier with several topics per text, collection with an automated browser and history per run.

Python, Playwright, PostgreSQL

</details>

<a href="https://thiago-mi.github.io/#erp"><img src="assets/erp.svg" alt="Corporate ERP" width="100%"></a>

Contracts, finance, tax and sales in a single source. Finance closes the month knowing which contract each figure came from.

**[Change a contract and trace the amount](https://thiago-mi.github.io/#erp)**

<details><summary>How it is built</summary>

Domain modelled in the database with versioned scripts, layered API, single sign-on with roles and permissions, separate environments with a deployment pipeline.

SQL Server, T-SQL, Django, FastAPI, React, Docker, OAuth2/OIDC

</details>

<a href="https://thiago-mi.github.io/#ia"><img src="assets/ia.svg" alt="AI Platform" width="100%"></a>

It answers questions over private documents and cites the source. When the base does not cover the subject, it says it does not know instead of making something up.

**[Ask something it refuses to answer](https://thiago-mi.github.io/#ia)**

<details><summary>How it is built</summary>

Vector database, local inference on ARM servers, model routing by data sensitivity, automatic evaluation of answers and continuous delivery on a self-hosted runner.

FastAPI, pgvector, Ollama, LiteLLM, DSPy, Oracle Cloud, GitHub Actions

</details>

<a href="https://thiago-mi.github.io/#dashboards"><img src="assets/dashboards.svg" alt="Management dashboards" width="100%"></a>

They bring corporate databases and management tools together in one view per role. Each manager opens the same address and sees only what is theirs.

**[Switch users and see the scope change](https://thiago-mi.github.io/#dashboards)**

<details><summary>How it is built</summary>

Authorisation by role and entity on the server, caching of heavy queries, fully containerised and integrated with third-party APIs.

Angular, Django, SQL Server, ng-zorro, REST

</details>

<a href="https://thiago-mi.github.io/#ecg"><img src="assets/ecg.svg" alt="Synthetic ECG for rare diagnoses" width="100%"></a>

Final thesis at CEFET-MG. The most serious conditions are the ones with the fewest examples, and that is where the classifier fails. The proposal is to generate synthetic exams of those classes and measure whether the classifier really improves.

**[Try to recognise the rhythm](https://thiago-mi.github.io/#ecg)**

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

## Contact

I am finishing Computer Engineering at CEFET-MG, in Divinópolis, Brazil. Open to **full stack, data and AI** roles and to **freelance projects**: [engcmpthiagom@gmail.com](mailto:engcmpthiagom@gmail.com) or [LinkedIn](https://www.linkedin.com/in/thiago-ma/).
