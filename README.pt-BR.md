<a href="https://thiago-mi.github.io/?lang=pt"><img src="assets/hero-pt.svg" alt="Thiago Miranda Aboboreira. Um cavaleiro em pixel art diante de um castelo. Clique para jogar." width="100%"></a>

[English](README.md) · **Português**

Construo sistemas de gestão de ponta a ponta: dados, API, interface, infraestrutura e IA. Trabalho para organizações sob regulação, onde todo número precisa ter explicação e cada pessoa só pode ver o que é dela.

**[Jogar o RPG do portfólio](https://thiago-mi.github.io/?lang=pt)** · [Ir direto aos sistemas](https://thiago-mi.github.io/?lang=pt#sistemas) · [LinkedIn](https://www.linkedin.com/in/thiago-ma/) · [E-mail](mailto:engcmpthiagom@gmail.com)

## Cinco sistemas e uma pesquisa

Clique em qualquer faixa para testar uma versão pequena e funcional. Os originais foram feitos sob contrato e o código é privado.

<a href="https://thiago-mi.github.io/?lang=pt#transparencia"><img src="assets/transparencia-pt.svg" alt="Transparência Pública" width="100%"></a>

SaaS para vários órgãos públicos. Lê as avaliações externa e interna, monta o plano de ação do ano, divide tarefas por setor e prazo e emite o relatório oficial em PDF. A equipe deixou de produzir documento para executar plano.

**[Marque o que foi publicado e veja o selo mudar](https://thiago-mi.github.io/?lang=pt#transparencia)**

<details><summary>Como é construído</summary>

Multitenant com isolamento por organização, filas para o trabalho pesado, documentos gerados no servidor, dados sensíveis cifrados em repouso e design system próprio.

Django, DRF, PostgreSQL, Celery, Angular, React, Tailwind, Docker

</details>

<a href="https://thiago-mi.github.io/?lang=pt#escuta"><img src="assets/escuta-pt.svg" alt="Escuta Social" width="100%"></a>

Recebe o que o cidadão relata à ouvidoria, sugere os temas de cada mensagem e confere se os portais públicos mostram o que a norma exige. Dá para apontar a palavra exata que levou a cada classificação.

**[Escreva uma reclamação e veja a classificação](https://thiago-mi.github.io/?lang=pt#escuta)**

<details><summary>Como é construído</summary>

Ingestão que normaliza formatos diferentes, classificador por regras com vários temas por texto, coleta com navegador automatizado e histórico por rodada.

Python, Playwright, PostgreSQL

</details>

<a href="https://thiago-mi.github.io/?lang=pt#erp"><img src="assets/erp-pt.svg" alt="ERP corporativo" width="100%"></a>

Contratos, financeiro, fiscal e comercial numa fonte única. O financeiro fecha o mês sabendo de qual contrato veio cada valor.

**[Mude um contrato e rastreie o valor](https://thiago-mi.github.io/?lang=pt#erp)**

<details><summary>Como é construído</summary>

Domínio modelado no banco com scripts versionados, API em camadas, login único com papéis e permissões, ambientes separados com esteira de publicação.

SQL Server, T-SQL, Django, FastAPI, React, Docker, OAuth2/OIDC

</details>

<a href="https://thiago-mi.github.io/?lang=pt#ia"><img src="assets/ia-pt.svg" alt="Plataforma de IA" width="100%"></a>

Responde perguntas sobre documentos próprios citando a fonte. Quando a base não cobre o assunto, diz que não sabe em vez de inventar.

**[Faça uma pergunta que ele se recusa a responder](https://thiago-mi.github.io/?lang=pt#ia)**

<details><summary>Como é construído</summary>

Banco vetorial, inferência local em servidores ARM, roteamento de modelo pelo nível de sensibilidade do dado, avaliação automática das respostas e entrega contínua em runner próprio.

FastAPI, pgvector, Ollama, LiteLLM, DSPy, Oracle Cloud, GitHub Actions

</details>

<a href="https://thiago-mi.github.io/?lang=pt#dashboards"><img src="assets/dashboards-pt.svg" alt="Dashboards de gestão" width="100%"></a>

Juntam bancos corporativos e ferramentas de gestão numa visão por papel. Cada gestor abre o mesmo endereço e vê só o que é dele.

**[Troque de usuário e veja o recorte](https://thiago-mi.github.io/?lang=pt#dashboards)**

<details><summary>Como é construído</summary>

Autorização por papel e por entidade no servidor, cache das consultas pesadas, tudo em contêiner e integrado a APIs de terceiros.

Angular, Django, SQL Server, ng-zorro, REST

</details>

<a href="https://thiago-mi.github.io/?lang=pt#ecg"><img src="assets/ecg-pt.svg" alt="ECG sintético para diagnósticos raros" width="100%"></a>

Trabalho de conclusão no CEFET-MG. As doenças mais graves são as que têm menos exemplos, e é nelas que o classificador falha. A proposta é gerar exames sintéticos dessas classes e medir se o classificador melhora de verdade.

**[Tente reconhecer o ritmo](https://thiago-mi.github.io/?lang=pt#ecg)**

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

## Contato

Estou concluindo Engenharia de Computação no CEFET-MG, em Divinópolis. Aberto a vagas de **full stack, dados e IA** e a **projetos sob demanda**: [engcmpthiagom@gmail.com](mailto:engcmpthiagom@gmail.com) ou [LinkedIn](https://www.linkedin.com/in/thiago-ma/).
