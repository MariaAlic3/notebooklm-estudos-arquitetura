# 🧠 Conselho de Especialistas: Engenharia e Arquitetura de Software com NotebookLM

Este repositório documenta a criação de um "segundo cérebro" temático construído no NotebookLM. O objetivo central é personificar o conhecimento de grandes mentes da engenharia de software — como Martin Fowler, Uncle Bob, Kent Beck e Eric Evans, para atuar como um conselho consultivo de arquitetura, boas práticas e qualidade de código.

## 🎯 1. Contexto e Objetivos
O projeto utiliza a Inteligência Artificial como uma ferramenta de aprendizagem ativa, aplicando curadoria de fontes de alta credibilidade e engenharia de prompts para estruturar um ecossistema de estudos isolado e especializado.

**Objetivos de Estudo:**
*   Compreender os pontos de convergência e divergência entre as filosofias de desenvolvimento de grandes autores.
*   Aprofundar o entendimento prático sobre os princípios SOLID, Clean Architecture, TDD, CI e Refatoração.
*   Desenvolver habilidades de engenharia de prompts voltadas para a extração de conhecimento técnico especializado.

---

## 📚 2. Curadoria de Fontes
Para alimentar o NotebookLM e garantir respostas precisas e livres de alucinações, foram selecionadas as seguintes fontes abertas e artigos de referência:

1.  **Martin Fowler (Blog Oficial):**
    *   [Artigo: Break a Monolith into Microservices](https://martinfowler.com/articles/break-monolith-into-microservices.html)
    *   [Artigo: Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
2.  **Robert C. Martin (Uncle Bob):**
    *   [Portal Clean Coder Blog](https://blog.cleancoder.com/)
    *   [Artigos técnicos na Clean Coders](https://cleancoders.com/blog)
3.  **Kent Beck:**
    *   [Substack Oficial: Tidy First?](https://newsletter.kentbeck.com/)
    *   [Ensaios e Resumos](https://kentbeck.com/summaries)
4.  **Eric Evans:**
    *   [Resumo Condensado de Domain-Driven Design (DDD - PDF)](https://ebel-kliniken.com/fileadmin/user_upload/demo/dokument-2.pdf)

---

## 🛠️ 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Esta seção documenta a evolução dos prompts utilizados para extrair o melhor comportamento da IA, bem como os desafios encontrados durante o processo.

### 🧪 Tentativa 1: Prompt Genérico
*   **Prompt:** `"O que o Uncle Bob pensa sobre arquitetura de software?"`
*   **Resultado obtido:** Resposta muito genérica e resumida, citando apenas o livro Clean Architecture, sem cruzar os dados de forma profunda.
*   **Dificuldade encontrada:** A IA não utilizou o contexto completo das outras fontes para gerar um contraponto.

### 🚀 Tentativa 2: Prompt Estruturado (O "Prompt Nota 10")
*   **Prompt:** 
    ```text
    Você atua como um conselho de arquitetura composto por Martin Fowler, Uncle Bob e Kent Beck, baseando-se estritamente nos documentos fornecidos. 
    Analise o seguinte cenário: [Insira um cenário, ex: Criar um microsserviço para um sistema de pagamentos de forma rápida]. 
    Responda em formato de debate, destacando:
    1. Como Uncle Bob priorizaria a estrutura do código (SOLID).
    2. O alerta que Kent Beck daria sobre a cobertura de testes (TDD).
    3. A visão de Martin Fowler sobre a escolha precoce por microsserviços.
    ```
*   **Resultado obtido:** Resposta rica, dividida por seções personificadas, citando trechos exatos dos artigos anexados nas fontes.

### 🩹 Cicatrizes & Soluções (Troubleshooting)
*   **Problema:** O NotebookLM misturou conceitos gerais da internet com os conceitos dos artigos.
*   **Solução:** Foi necessário adicionar uma restrição explícita no início do prompt: *"Responda utilizando única e exclusivamente o contexto fornecido nas fontes. Caso a informação não esteja nos documentos, diga explicitamente que o conselho não possui dados suficientes."*

---

## 📖 4. Miniguia de Estudo (Entrega Final)

### 📝 Resumos Estruturados

#### ⚖️ O Embate Filosófico: Pureza Estrutural vs. Evolução Orgânica
*Análise gerada via NotebookLM a partir do prompt:* `"Me fale sobre contraste entre a rigidez de design do Uncle Bob vs. o pragmatismo de evolução orgânica de Martin Fowler."*

> **Core do Contraste:** A divergência central entre os dois autores reside na prioridade dada entre a **preservação da pureza estrutural** (Uncle Bob) e a **capacidade de adaptação contínua** (Martin Fowler).

*   **🛡️ A Visão de Uncle Bob (Estabilidade e Isolamento Rigoroso):** Uncle Bob defende um design fundamentado na **Arquitetura Limpa**, exigindo uma separação rigorosa entre a lógica de negócio (o coração do sistema) e detalhes de infraestrutura (bancos de dados e interfaces de usuário). 
    *   *Abordagem de Design:* O design deve ser protegido por princípios rígidos e pelo uso disciplinado do TDD (*Test Driven Development*), visto como uma obrigação profissional para garantir que o código permaneça limpo e testável ao longo do tempo.
    *   *Objetivo Principal:* Evitar a "podridão" técnica através de uma estrutura que "grita" sua intenção, mantendo as dependências voltadas estritamente para as camadas internas de política de negócio.

*   **🔄 A Visão de Martin Fowler (Pragmatismo e Arquitetura Evolucionária):** Martin Fowler adota um pragmatismo focado na evolução orgânica do ecossistema de software. Ele sustenta que as decisões de design devem ser guiadas pelo **refatoramento contínuo**, permitindo que a estrutura mude para refletir novos aprendizados sobre o domínio sem alterar o comportamento observável.
    *   *Abordagem de Design:* Prioriza a **Integração Contínua (CI)** como uma prática de comunicação diária que reduz riscos e permite que o design evolua de forma fluida. A decomposição de sistemas (como monólitos) não deve ser um redesenho completo, mas uma jornada de passos evolutivos atômicos.
    *   *Objetivo Principal:* Garantir a sustentabilidade através do fluxo de mudanças, defendendo que até mesmo o design de bancos de dados deve ser evolutivo, utilizando migrações pequenas e testáveis integradas ao ciclo de desenvolvimento.

**🎯 Conclusão do Confronto Técnico:** Em resumo, enquanto Uncle Bob busca a manutenibilidade pela rigidez dos princípios de design e isolamento do modelo, Fowler a busca pela disciplina do refatoramento e integração frequente, mostrando que a sustentabilidade de um software pode ser alcançada por caminhos metodologicamente diferentes.

---

### 📕 Glossário de Conceitos Aprendidos
*   **SOLID:** Acrônimo para cinco princípios de design de software orientado a objetos (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation e Dependency Inversion) que visam tornar o código mais compreensível, flexível e mantível.
*   **TDD (Test-Driven Development):** Técnica de desenvolvimento que se baseia em um ciclo curto: primeiro escreve-se um caso de teste automatizado que falha, depois produz-se o código mínimo para passar no teste e, finalmente, refatora-se o código.
*   **Clean Architecture (Arquitetura Limpa):** Padrão de arquitetura de software que visa a separação de preocupações, dividindo o sistema em camadas concêntricas onde as camadas internas (regras de negócio) não conhecem nada sobre as camadas externas (banco de dados, frameworks, UI).
*   **Continuous Integration (CI / Integração Contínua):** Prática de desenvolvimento que exige que os desenvolvedores integrem o código em um repositório compartilhado várias vezes ao dia, onde cada integração é verificada por um build automatizado e testes para detectar erros o mais rápido possível.
*   **Bounded Context (Contexto Delimitado):** Conceito chave do DDD (Domain-Driven Design) que define explicitamente os limites conceituais e estruturais dentro de um sistema onde um modelo de domínio específico e sua linguagem onipresente se aplicam.

---

### 🔄 Prompts Reutilizáveis para Revisão
Aqui estão os templates de prompts prontos para reuso no NotebookLM para apoiar futuras revisões sobre o tema:

*   **Prompt de Revisão por Contraponto:**
    ```text
    Com base nas fontes, gere um questionário de 5 perguntas de múltipla escolha sobre os pontos onde [Autor A] e [Autor B] discordam ou possuem focos diferentes. Apresente as respostas com a justificativa baseada nos textos.
    ```
*   **Prompt para Geração de Flashcards:**
    ```text
    Extraia os 10 conceitos mais técnicos e complexos abordados nestes artigos e crie uma tabela contendo: Termo | Definição Simplificada | Exemplo Prático de Aplicação.
    ```