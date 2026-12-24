<a href="https://thiago-mi.github.io/?lang=pt"><img src="assets/hero-pt.svg" alt="Thiago Miranda Aboboreira. Um mapa de metrô em que cada linha é uma área e cada baldeação é um projeto. Clique para explorar." width="100%"></a>

[English](README.md) · **Português**

Sou cientista de dados no IMAP e pesquiso IA aplicada à saúde. Também construo o sistema em volta do dado: banco, API, tela e publicação.

**[Explorar o mapa interativo](https://thiago-mi.github.io/?lang=pt)** · [Experiência](https://thiago-mi.github.io/?lang=pt#work) · [Pesquisa](https://thiago-mi.github.io/?lang=pt#research) · [Projetos](https://thiago-mi.github.io/?lang=pt#try) · [LinkedIn](https://www.linkedin.com/in/thiago-ma/) · [E-mail](mailto:engcmpthiagom@gmail.com)

## Experiência

**Cientista de dados**, IMAP, Instituto Municipal de Administração Pública<br>Desde março de 2025 · Salvador, remoto<br>Produtos de dados de ponta a ponta para o setor público, da extração em SQL Server ao painel usado para decidir.

- Lume, plataforma de análise da transparência pública: dashboards em Python, aplicação em Django e Angular, com nota, selo e ranking.
- Pipelines ETL entre bancos SQL Server e a aplicação web, com SQLAlchemy.
- Relatórios executivos em PDF, XLSX e CSV, gerados a partir de dados dinâmicos.
- Módulos do ERP em React: contratos, financeiro e comercial.
- Migração de telas ColdFusion, com permissões por perfil e log de auditoria.
- Login único pelo servidor de identidade, com OAuth2/OIDC.

**Professor de robótica e programação em Python**, Governo do Estado da Bahia<br>Março a julho de 2023 · Itabuna, presencial<br>Elaborei e dei aulas de robótica e de programação em Python para turmas do ensino médio.

**Desenvolvedor web, estágio**, FUSION Tecnologia<br>Março a junho de 2020 · Divinópolis, híbrido<br>Desenvolvimento web com JavaScript e Vue.js.

## Pesquisa: IA que lê exames do coração

Redes neurais que leem exames de coração e um portão de regras que só aceita exame sintético se ele cumprir os critérios médicos.

- **89,75%** de acurácia ao classificar ECG por imagem
- **0,94** de AUROC, em que 1 seria separar tudo certo
- **97,01%** de sensibilidade para o ritmo sinusal, o normal

[Artigo publicado como primeiro autor](https://www.researchgate.net/publication/400962964_MODELOS_DE_INTELIGENCIA_ARTIFICIAL_PARA_ANALISE_AUTOMATIZADA_DE_IMAGENS_DE_ELETROCARDIOGRAMAS_AVANCOS_DESAFIOS_E_APLICABILIDADE_CLINICA) nos anais do 10º Congresso Interligas (UFSJ), fevereiro de 2026.

## Com o que trabalho

| Área | O que faço | Tecnologias |
|:--|:--|:--|
| **1. Front-end** | Painéis interativos, Mapas e gráficos, Personas, wireframes e protótipo, JavaScript, Vue.js | Plotly, Folium, Streamlit, Angular, React, Tailwind |
| **2. Back-end** | APIs REST, Relatórios em PDF, XLSX e CSV, Migração de sistema legado, Permissões por perfil | Python, Django, FastAPI, DRF, Celery |
| **3. Dados** | ETL, Análise exploratória, Estatística, Modelagem de dados, Stored procedures | Pandas, SQLAlchemy, SQL Server, T-SQL, PostgreSQL, pgvector, NeuroKit2 |
| **4. IA** | Machine learning, Deep learning, Visão computacional, Imagem médica, Interpretabilidade (Grad-CAM), Busca semântica e RAG | Ollama, LiteLLM, DSPy, TensorFlow, Keras |
| **5. Infra e automação** | Web scraping, Entrega contínua, Login único, Trilha de auditoria | Docker, OAuth2/OIDC, Playwright, GitHub Actions, Oracle Cloud |

## Sete projetos para testar

Os números em cada placa são as áreas acima. O código dos sistemas é privado, então cada um tem uma demonstração que funciona no navegador, com dados inventados.

<a href="https://thiago-mi.github.io/demos/analises/?lang=pt"><img src="assets/analises-pt.svg" alt="Análises de dados para gestão pública" width="100%"></a>

Análises sobre dados reais de portais, ouvidorias e cartas de serviços municipais, para o gestor saber onde agir primeiro.

**[Limpe um arquivo bruto, ache onde o prazo estoura e veja o que uma amostra esconde](https://thiago-mi.github.io/demos/analises/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Diagnóstico de ouvidoria sobre o acervo inteiro, sem amostragem: tema, território, prazo de resposta e o que ficou sem resposta.
- Sonda automática que avalia portais pelos critérios do programa nacional de transparência (PNTP) e aponta divergências com o resultado oficial.
- Carta de serviços medida contra a Lei 13.460/2017, com índice de completude por secretaria.

Python e SQL sobre os dados dos portais e das ouvidorias, com o domínio modelado antes da conta: prazos, prorrogações e pedidos de informação (SIC).

Plotly, Pandas, Folium, Python, SQLAlchemy, Streamlit

</details>

<a href="https://thiago-mi.github.io/demos/dashboards/?lang=pt"><img src="assets/dashboards-pt.svg" alt="Dashboards de gestão" width="100%"></a>

Junta bancos corporativos e ferramentas de gestão em uma visão por papel. Cada gestor vê só o que é dele.

**[Troque de usuário, filtre, detalhe e tente ver o que não pode](https://thiago-mi.github.io/demos/dashboards/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Dashboards interativos em Python com análise de desempenho, planos de ação e simuladores para governos locais.
- Pipelines ETL que ligam bancos SQL Server à aplicação web, via SQLAlchemy.
- Motores que geram relatórios executivos em PDF a partir de dados que mudam.

Autorização por papel e por entidade no servidor, cache das consultas pesadas, tudo em contêiner e integrado a APIs de terceiros.

SQLAlchemy, Streamlit, Django, SQL Server, Angular, DRF

</details>

<a href="https://thiago-mi.github.io/demos/erp/?lang=pt"><img src="assets/erp-pt.svg" alt="ERP corporativo" width="100%"></a>

Acompanha contratos do início ao fim e reúne financeiro, fiscal e comercial, com login único e papéis.

**[Aprove um contrato, volte no tempo e compare três formas de consultar o banco](https://thiago-mi.github.io/demos/erp/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Módulos em React com APIs em Django e FastAPI sobre SQL Server.
- Migração de telas ColdFusion para React, com escrita por stored procedures, permissões por perfil e log de auditoria.
- Tela que substitui a planilha da área comercial, com indicadores por produto, consultor e tipo de cliente público.
- Entrada pelo servidor de identidade da empresa, com OAuth2/OIDC.

Domínio modelado no banco com scripts versionados, API em camadas, ambientes separados e esteira de publicação.

Django, SQL Server, FastAPI, T-SQL, Docker, React, OAuth2/OIDC

</details>

<a href="https://thiago-mi.github.io/demos/transparencia/?lang=pt"><img src="assets/transparencia-pt.svg" alt="Plataforma de Transparência Pública" width="100%"></a>

Atende vários órgãos públicos, isolados entre si. Lê as avaliações, monta o plano do ano, divide tarefas e emite o relatório oficial.

**[Avalie um órgão, cumpra o plano com evidências e emita o relatório](https://thiago-mi.github.io/demos/transparencia/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Diagnóstico do órgão, plano de ação por setor e prazo, e relatórios oficiais em PDF.
- Um só sistema para vários órgãos, com os dados de cada um isolados.
- Redesenho da experiência: personas, arquitetura de informação, wireframes e protótipo navegável.

Isolamento por organização, filas para o trabalho pesado, documentos gerados no servidor, dados sensíveis cifrados e design system próprio.

Django, Angular, Docker, React, DRF, PostgreSQL, Tailwind, Celery

</details>

<a href="https://thiago-mi.github.io/demos/escuta/?lang=pt"><img src="assets/escuta-pt.svg" alt="Módulo de Escuta Social" width="100%"></a>

Importa o que o cidadão relata à ouvidoria, sugere os temas e confere se os portais mostram o que a norma exige.

**[Importe mensagens, mude as regras e verifique um portal](https://thiago-mi.github.io/demos/escuta/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Importação de manifestações vindas de canais e formatos diferentes.
- Classificador por tema com regras fixas: a mesma mensagem dá sempre o mesmo resultado.
- Monitoramento de portais públicos com navegador automático (Playwright).

Entrada que normaliza formatos diferentes, vários temas por texto e histórico de cada verificação dos portais.

Python, PostgreSQL, Playwright

</details>

<a href="https://thiago-mi.github.io/demos/ia/?lang=pt"><img src="assets/ia-pt.svg" alt="Plataforma de IA" width="100%"></a>

Responde perguntas sobre documentos próprios e mostra o trecho usado. Assunto sensível roda em modelo local.

**[Acompanhe cada etapa de uma resposta, inclua documentos e meça a qualidade](https://thiago-mi.github.io/demos/ia/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Busca semântica: os documentos viram vetores, e a pergunta acha o trecho pelo sentido.
- Resposta que cita a fonte e reconhece quando a base não cobre o assunto.
- Publicação na Oracle Cloud, com entrega contínua por GitHub Actions.

Banco vetorial, modelos locais em servidores ARM, escolha do modelo pelo sigilo do dado e avaliação automática das respostas.

Python, FastAPI, Ollama, pgvector, GitHub Actions, LiteLLM, Oracle Cloud, DSPy

</details>

<a href="https://thiago-mi.github.io/demos/ecg/?lang=pt"><img src="assets/ecg-pt.svg" alt="Pesquisa em ECG" width="100%"></a>

Redes neurais que leem exames de coração e um portão de regras que só aceita exame sintético se ele cumprir os critérios médicos.

**[Teste seu olho, barre exames sintéticos ruins e treine um classificador no navegador](https://thiago-mi.github.io/demos/ecg/?lang=pt)**

<details><summary>O que fiz e como é por dentro</summary>

- Portão de Aderência a Critérios (PAC): regras fixas conferem se o exame sintético segue a diretriz da Sociedade Brasileira de Cardiologia.
- Duas bases públicas, PTB-XL e Chapman-Shaoxing, unificadas em um processo que transforma o sinal em imagem.
- Comparação de classificadores e de geradores (ACGAN e difusão), com Grad-CAM para mostrar onde a rede olhou.

Exame de 12 derivações lido como imagem, mecanismos de atenção, perda focal para as classes raras e painel próprio para comparar experimentos.

Python, Django, React, NeuroKit2, TensorFlow, Keras

</details>

## O que aprendi com sistema em produção

- **Número não sai de modelo de linguagem.** Nota, selo e prazo saem de regra que se testa e se audita. A IA entra onde a resposta é texto.
- **Dado real antes de “pronto”.** Teste sintético prova que o código roda. Só dado real prova que o modelo está certo.
- **Viagens ao banco antes da consulta.** Lentidão atribuída à rede quase sempre é o jeito de chamar.
- **Isolamento se confere tela a tela.** Filtro vazio nunca pode virar acesso a tudo.
- **Script aplicado não se altera.** Parâmetro novo vai no fim da assinatura. No meio, ele grava no campo errado sem avisar.
- **Build de produção antes do commit.** Verificador de tipos e testes deixam passar erro de template.

## Projetos com código aberto

- **[Reskin](https://thiago-mi.github.io/reskin/reskin.html)** (2026): um jogo com três direções de arte. Animação, som e interface feitos só com código.
- **[Controle de sistemas](https://github.com/Thiago-Mi/Projeto-Integrado-de-Controle-de-Sistemas)** (2025): projeta controladores P, PI, PD e PID, contínuos ou discretos. A evolução diferencial acha os ajustes, e o app mostra resposta ao degrau, Bode e lugar das raízes.
- **[Diagnóstico por sintomas](https://github.com/Thiago-Mi/Symptom-Based-Diagnostic-Inference-System)** (2024): motor de inferência em lógica de primeira ordem: 98 regras ligam sintomas a doenças, cada uma com seu grau de certeza.
- **[Mochila múltipla](https://github.com/Thiago-Mi/mochila_po)** (2024): problema de otimização resolvido com programação linear inteira: o que levar, e em qual mochila, para ganhar mais.
- **[Ordenação em quatro linguagens](https://github.com/Thiago-Mi/Trabalho_3)** (2024): oito algoritmos medidos em C, C++, Python e JavaScript, para separar o custo do algoritmo do custo da linguagem.
- **[Resistência do concreto](https://github.com/Thiago-Mi/Concrete_Strengh_Prediction)** (2023): prevê a resistência a partir da receita. Entre seis modelos, o XGBoost foi o melhor, com erro médio de 3,3 MPa em validação cruzada.

## Formação

- **Engenharia de Computação**, UFCI-MG (antigo CEFET-⁠MG), Divinópolis, 2024 a 2026. Bacharelado em conclusão. Projeto final sobre exames de ECG sintéticos, em parceria com a área médica da UFSJ.
- **Engenharia da Computação**, UEMG, Universidade do Estado de Minas Gerais, 2019 a 2023.

## Contato

Aberto a vagas de **dados, IA e full stack** e a **projetos sob demanda**: [engcmpthiagom@gmail.com](mailto:engcmpthiagom@gmail.com) ou [LinkedIn](https://www.linkedin.com/in/thiago-ma/).
