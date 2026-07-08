# Dio-
Desafio DIO - Explore o Poder do NotebookLM
# 📑 Miniguia de Estudos: Framework Scrum com NotebookLM

## 🎯 Contexto e Objetivos
Este repositório contém o projeto prático desenvolvido para o desafio da DIO, com foco no uso da Inteligência Artificial como ferramenta de aprendizagem ativa. O tema escolhido para a criação do caderno temático no NotebookLM foi o **Framework Scrum e Práticas Ágeis**.

**Objetivos de Estudo:**
* Consolidar o entendimento sobre os papéis (Scrum Master, Product Owner, Developers), eventos e artefatos do Scrum.
* Dominar a dinâmica de cerimônias críticas, como a Sprint Retrospective e o conceito de Time-boxing.
* Criar um guia de consulta rápida e reutilizável para apoiar a preparação para exames e aplicações em projetos de software.

---

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM e garantir respostas precisas e alinhadas com o mercado, foram selecionadas as seguintes fontes abertas oficiais:

1. **The Scrum Guide (2020)** - Ken Schwaber e Jeff Sutherland. O guia oficial definitivo do Scrum. [Link para o PDF Oficial](https://scrumguides.org/download.html)
2. **Agile Practice Guide (Sessão de Frameworks)** - Project Management Institute (PMI). Visão complementar sobre a mentalidade ágil.
3. **Scrum Glossary** - Scrum.org. Base oficial para a definição de termos e conceitos. [Link para o Glossário](https://www.scrum.org/resources/scrum-glossary)

---

## 🧠 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta seção, documentei o processo de refinamento das perguntas para extrair o melhor nível de profundidade do NotebookLM.

### Iteração 1: O problema da superficialidade
* **Prompt Inicial:** "Me explique o que é uma Sprint Retrospective."
* **Resultado da IA:** Deu uma resposta genérica, dizendo apenas que é uma reunião de melhoria no final da Sprint.
* **Cicatriz (Dificuldade):** Faltou profundidade técnica sobre a estrutura da reunião e quem deve participar.

### Iteração 2: Aplicando Contexto e Restrições
* **Prompt Refinado (Engenharia de Prompt):** "Atue como um Agile Coach sênior. Com base exclusivamente nos documentos fornecidos, estruture uma explicação detalhada sobre a Sprint Retrospective. Inclua: 1) O objetivo principal; 2) Quem participa obrigatoriamente; 3) O limite de tempo (time-boxing) para uma Sprint de um mês; 4) Exemplos práticos de melhorias que podem sair dessa cerimônia."
* **Resultado da IA:** Resposta precisa, citando o time-boxing correto de 3 horas para uma Sprint mensal, focando na inspeção de pessoas, relacionamentos, processos e ferramentas.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 📌 Resumos Estruturados

#### 1. Os Três Pilares do Scrum
O Scrum é fundamentado no empirismo. O NotebookLM sintetizou os três pilares essenciais das fontes:
* **Transparência:** Os aspectos emergentes do processo devem ser visíveis para aqueles que realizam o trabalho e para quem o recebe.
* **Inspeção:** Os artefatos do Scrum e o progresso em direção às metas devem ser inspecionados frequentemente.
* **Adaptação:** Se algum aspecto se desviar dos limites aceitáveis, o processo ou os materiais devem ser ajustados imediatamente.

#### 2. Eventos e o Conceito de Time-boxing
Todos os eventos no Scrum são "Time-boxed", ou seja, possuem uma duração máxima fixa para evitar desperdício de tempo:
* **Sprint:** O coração do Scrum, com duração de um mês ou menos.
* **Sprint Planning:** Máximo de 8 horas para uma Sprint de um mês.
* **Daily Scrum:** Evento de 15 minutos para os Developers.
* **Sprint Review:** Máximo de 4 horas para uma Sprint de um mês.
* **Sprint Retrospective:** Máximo de 3 horas para uma Sprint de um mês.

---

### 🗂️ Glossário de Conceitos-Chave

* **Product Backlog:** Uma lista ordenada e emergente do que é necessário para melhorar o produto. É a única fonte de trabalho para o Scrum Team.
* **Incremento:** O tijolo concreto em direção à Meta do Produto. Cada Incremento é adicionado a todos os Incrementos anteriores e completamente verificado, garantindo que funcionem juntos.
* **Definition of Done (DoD):** Uma descrição formal do estado do Incremento quando ele atinge as medidas de qualidade exigidas para o produto.
* **Developers:** Os membros do Scrum Team que estão comprometidos em criar qualquer aspecto de um Incremento utilizável a cada Sprint.

---

### 🔄 Prompts Reutilizáveis para Revisão

Copie e cole estes prompts no seu caderno do NotebookLM para realizar revisões rápidas antes de avaliações:

```text
Prompt para Simulado:
"Com base no Guia do Scrum fornecido, crie 5 questões de múltipla escolha sobre os papéis do Scrum Team. Inclua cenários onde há conflito entre as atribuições do Product Owner e do Scrum Master. Não dê as respostas imediatamente; aguarde eu responder para me dar o feedback."
