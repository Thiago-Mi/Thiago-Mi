<a href="https://thiago-mi.github.io/?lang=pt"><img src="assets/hero-pt.svg" alt="Thiago Miranda Aboboreira. Um mapa de metrô em que cada linha é uma área e cada baldeação é um projeto. Clique para explorar." width="100%"></a>

[English](README.md) · **Português**

Sou desenvolvedor full stack, de dados e IA. Levo o sistema do banco até a tela, coloco no ar e traduzo norma e lei em software que as pessoas conseguem usar.

**[Explorar o mapa interativo](https://thiago-mi.github.io/?lang=pt)** · [Competências](https://thiago-mi.github.io/?lang=pt#skills) · [Experiência](https://thiago-mi.github.io/?lang=pt#work) · [LinkedIn](https://www.linkedin.com/in/thiago-ma/) · [E-mail](mailto:engcmpthiagom@gmail.com)

## Com o que trabalho

| Área | Tecnologias |
|:--|:--|
| **1. Front-end** | Angular, React, ng-zorro, Tailwind |
| **2. Back-end** | Django, DRF, FastAPI, Celery, Python |
| **3. Dados** | PostgreSQL, SQL Server, T-SQL, pgvector |
| **4. IA** | TensorFlow, Keras, Ollama, LiteLLM, DSPy |
| **5. Infra e automação** | Docker, GitHub Actions, Oracle Cloud, OAuth2/OIDC, Playwright |

## Cinco sistemas e uma pesquisa

Os números em cada placa são as áreas acima. Clique em uma para abrir a demonstração. Os originais foram feitos sob contrato e o código é privado.

<a href="https://thiago-mi.github.io/demos/transparencia/?lang=pt"><img src="assets/transparencia-pt.svg" alt="Transparência Pública" width="100%"></a>

SaaS para vários órgãos públicos. Lê as avaliações externa e interna, monta o plano de ação do ano, divide tarefas por setor e prazo e emite o relatório oficial em PDF. A equipe deixou de produzir documento para executar plano.

**[Avalie um órgão, cumpra o plano com evidências e emita o relatório](https://thiago-mi.github.io/demos/transparencia/?lang=pt)**

<details><summary>Como é construído</summary>

Multitenant com isolamento por organização, filas para o trabalho pesado, documentos gerados no servidor, dados sensíveis cifrados em repouso e design system próprio.

Django, DRF, PostgreSQL, Celery, Angular, React, Tailwind, Docker

</details>

<a href="https://thiago-mi.github.io/demos/escuta/?lang=pt"><img src="assets/escuta-pt.svg" alt="Escuta Social" width="100%"></a>

Recebe o que o cidadão relata à ouvidoria, sugere os temas de cada mensagem e confere se os portais públicos mostram o que a norma exige. Dá para apontar a palavra exata que levou a cada classificação.

**[Importe mensagens, mude as regras e verifique um portal](https://thiago-mi.github.io/demos/escuta/?lang=pt)**

<details><summary>Como é construído</summary>

Ingestão que normaliza formatos diferentes, classificador por regras com vários temas por texto, coleta com navegador automatizado e histórico por rodada.

Python, Playwright, PostgreSQL

</details>

<a href="https://thiago-mi.github.io/demos/erp/?lang=pt"><img src="assets/erp-pt.svg" alt="ERP corporativo" width="100%"></a>

Contratos, financeiro, fiscal e comercial em uma fonte única, em que todo lançamento leva ao contrato de origem. Substituiu planilhas e sistemas que não conversavam.

**[Aprove um contrato, volte no tempo e compare três formas de consultar o banco](https://thiago-mi.github.io/demos/erp/?lang=pt)**

<details><summary>Como é construído</summary>

Domínio modelado no banco com scripts versionados, API em camadas, login único com papéis e permissões, ambientes separados com esteira de publicação.

SQL Server, T-SQL, Django, FastAPI, React, Docker, OAuth2/OIDC

</details>

<a href="https://thiago-mi.github.io/demos/ia/?lang=pt"><img src="assets/ia-pt.svg" alt="Plataforma de IA" width="100%"></a>

Responde perguntas sobre documentos próprios citando a fonte. Quando a base não cobre o assunto, diz que não sabe em vez de inventar.

**[Acompanhe cada etapa de uma resposta, inclua documentos e meça a qualidade](https://thiago-mi.github.io/demos/ia/?lang=pt)**

<details><summary>Como é construído</summary>

Banco vetorial, inferência local em servidores ARM, roteamento de modelo pelo nível de sensibilidade do dado, avaliação automática das respostas e entrega contínua em runner próprio.

FastAPI, pgvector, Ollama, LiteLLM, DSPy, Oracle Cloud, GitHub Actions

</details>

<a href="https://thiago-mi.github.io/demos/dashboards/?lang=pt"><img src="assets/dashboards-pt.svg" alt="Dashboards de gestão" width="100%"></a>

Juntam bancos corporativos e ferramentas de gestão numa visão por papel. Cada gestor abre o mesmo endereço e vê só o que é dele.

**[Troque de usuário, filtre, detalhe e tente ver o que não pode](https://thiago-mi.github.io/demos/dashboards/?lang=pt)**

<details><summary>Como é construído</summary>

Autorização por papel e por entidade no servidor, cache das consultas pesadas, tudo em contêiner e integrado a APIs de terceiros.

Angular, Django, SQL Server, ng-zorro, REST

</details>

<a href="https://thiago-mi.github.io/demos/ecg/?lang=pt"><img src="assets/ecg-pt.svg" alt="ECG sintético para diagnósticos raros" width="100%"></a>

Trabalho de conclusão no CEFET-MG. As doenças mais graves são as que têm menos exemplos, e é nelas que o classificador falha. A proposta é gerar exames sintéticos dessas classes e medir se o classificador melhora de verdade.

**[Gere exames, teste seu olho e treine um classificador no navegador](https://thiago-mi.github.io/demos/ecg/?lang=pt)**

<details><summary>Como é construído</summary>

Classificação multirrótulo de ECG de 12 derivações tratado como imagem, mecanismos de atenção e transfer learning, painel próprio para os experimentos com comparação A/B e teste de significância.

TensorFlow, Keras, Python, Django, React, LaTeX

</details>

## O que aprendi com sistema em produção

- **Número não sai de modelo de linguagem.** Nota, selo e prazo saem de regra que se testa e se audita. A IA entra onde a resposta é texto.
- **Dado real antes de “pronto”.** Teste sintético prova que o código roda. Só dado real prova que o modelo está certo.
- **Viagens ao banco antes da consulta.** Lentidão atribuída à rede quase sempre é o jeito de chamar.
- **Isolamento se confere tela a tela.** Filtro vazio nunca pode virar acesso a tudo.
- **Script aplicado não se altera.** Parâmetro novo vai no fim da assinatura. No meio, ele grava no campo errado sem avisar.
- **Build de produção antes do commit.** Verificador de tipos e testes deixam passar erro de template.

## Projetos abertos

- **[Reskin](https://thiago-mi.github.io/reskin/reskin.html)** (2026): um jogo com três direções de arte. Animação, som e interface feitos só com código.
- **[Controle de sistemas](https://github.com/Thiago-Mi/Projeto-Integrado-de-Controle-de-Sistemas)** (2025): aplicativo em Python para projetar e comparar controladores P, PI e PID.
- **[Diagnóstico por sintomas](https://github.com/Thiago-Mi/Symptom-Based-Diagnostic-Inference-System)** (2024): motor de regras que infere diagnósticos possíveis e o grau de certeza de cada um.
- **[Resistência do concreto](https://github.com/Thiago-Mi/Concrete_Strengh_Prediction)** (2023): modelo de aprendizado de máquina que prevê a resistência a partir da receita.

## Contato

Estou concluindo Engenharia de Computação no CEFET-MG, em Divinópolis. Aberto a vagas de **full stack, dados e IA** e a **projetos sob demanda**: [engcmpthiagom@gmail.com](mailto:engcmpthiagom@gmail.com) ou [LinkedIn](https://www.linkedin.com/in/thiago-ma/).
