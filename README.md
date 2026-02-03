# Roadmap de Confiança em Engenharia de Software (Hands-on & Mindset Driven)

Este documento apresenta um roteiro de crescimento para quem já sabe programar, mas quer se tornar um engenheiro de software forte, confiante e bem-rounded. A ênfase é em projetos incrementalmente práticos, fundamentos sólidos, práticas de engenharia do mundo real, documentação e mindset — com confiança vindo da preparação e repetição, não da velocidade.

---

## 🎯 Objetivo Central

- Construir confiança por meio de prática deliberada e reflexão
- Focar em projetos pequenos que evoluem com o tempo
- Consolidar fundamentos reais (sem atalhos)
- Abranger práticas de engenharia do mundo real (arquitetura, testes, CI, deploy, etc.)
- Documentação e reflexão como parte do aprendizado
- Mostrar que não há uma única “forma certa” — explorar trade-offs

---

## 🧠 Filosofia Orientadora

- Confiança vem da preparação e da repetição
- Projetos modestos que crescem geram aprendizado duradouro
- Cada conceito deve estar atrelado à prática real
- Documentação faz parte do aprendizado
- Não existe receita única — entender trade-offs é essencial

---

## 📂 Organização (Notion)

### 📁 Estrutura Principal

- Criar uma página principal no Notion com o nome do seu projeto
  - Esta página representa o **sistema em evolução** (ex.: *Gerenciador de Usuários API*)
- Criar **uma subpágina por marco** (milestone)

### 📄 Requisitos das Subpáginas de Marco

Cada subpágina de marco deve incluir:
- O que foi construído
- Como foi construído
- Perguntas e incógnitas
- Erros e como foram resolvidos
- Reflexões pessoais
- O que foi aprendido
- O que não deve ser repetido

### 🧭 Diretrizes de Documentação

- Use Tabela de Conteúdos (Table of Contents) dentro de cada página de marco
- Incentivar diagramas e modelos mentais (Whimsical ou similar)

---

## 🧠 Por que essa Prática Importa

- O projeto conta uma história de evolução
- Dá visão clara de como decisões se desenvolveram
- Erros iniciais viram artefatos de aprendizado
- O workspace do Notion se transforma em portfólio vivo
- Softwares crescem por meio de marcos, não de rupturas isoladas

---

## 🧩 Categorias de Issues

- **[TECH]** — Implementação técnica
- **[ME]** — Evolução de mindset, reflexão e raciocínio
- **[HO]** — Desafios práticos/práticas de hands-on

---

## 🌿 Convenção de Branches

- Formato: `milestone-{número_milestone}-{descrição_curta}-username-feature_descrição_curta`
  - Exemplo: `milestone-1-start-up-johndoe-add-swagger`

---

## 🛣️ Sequência do Roadmap (Must Follow This Order)

- Milestone 0 — Git e Fundamentos do GitHub
- Milestone 0.1 — Fundamentos de Linguagens & Execution Model
- Milestone 1 — Start Up
- Milestone 1.1 — REST API Best Practices
- Milestone 1.2 — Arquitetura da API
- Milestone 1.3 — Validação
- Milestone 2 — Testes Automatizados
- Milestone 2.1 — HTTP e DNS
- Milestone 3 — Integração Contínua
- Milestone 4 — Docker
- [HO] Hands-On — Dockerflix
- Milestone 5 — Banco de Dados Local
- Milestone 6 — Migrações
- Milestone 7 — Publicação da API em URL Pública
- Milestone 8 — CD (Delivery Contínuo)
- Milestone 9 — Infraestrutura como Código (IaC)

---

## 🗺️ Milestones, Descrições, e Estrutura de Conteúdo

> Abaixo segue a organização para cada marco. Em cada marco, incluo objetivos, tarefas, conceitos, além de seções [ME] (reflexões) e [HO] (desafios práticos).

---

### Milestone 0 — Git e GitHub Fundamentals

- **Objetivo**: Construir a base de colaboração, histórico e fluxos de trabalho profissionais com Git e GitHub.
- **Tarefas**:
  - Criar um repositório no GitHub
  - Adicionar o mentor como colaborador
  - Comitar e empurrar código regularmente
  - Bloquear commits no `main` sem PRs; PRs devem ser revisadas e aprovadas antes de mesclar
  - Usar branches para features e correções
- **Conceitos**:
  - O que é Git e por que ele existe
  - Problema que controle de versão resolve
  - O que é um commit e por que os commits importam
  - Como softwares eram gerenciados antes do Git (FTP, pastas compartilhadas, backups manuais)
- **[ME] Questões de Reflexão**:
  - Por que o controle de versão é indispensável
  - Por que o histórico de commits é documentação
- **[HO] Desafios Práticos**:
  - Configurar um fluxo básico de branches
  - Produzir um changelog simples com commits bem descritos
  - Demonstrar um fluxo de PR com revisão
- Observação: mantenha a prática simples no início e evolua a complexidade conforme o projeto cresce.

---

### Milestone 0.1 — Fundamentos de Linguagens & Execution Model

- **Objetivo**: Entender como linguagens são executadas, como o código se torna software executável e qual o papel do runtime.
- **Tópicos para Explorar**:
  - Diferença entre linguagens interpretadas e compiladas
  - Modelos de execução híbridos
  - Como funciona o pipeline de compilação no .NET
  - O que acontece em compile-time vs runtime
  - O que é o Just-In-Time (JIT) e por que existe
- **Conceitos para Entender**:
  - Código-fonte vs código de máquina
  - Intermediate Language (IL)
  - Assemblies (.dll, .exe)
  - Common Language Runtime (CLR)
  - Trade-offs do JIT
- **[ME] Questões de Reflexão**:
  - Por que entender execução de código torna você um engenheiro melhor
  - Quais partes da execução parecem ainda “mágicas”
  - Como esse conhecimento muda depuração e raciocínio de desempenho
- **[HO] Desafios Práticos**:
  - Desenhar um diagrama do fluxo de execução do .NET
  - Explicar JIT para alguém sem background de backend

---

### Milestone 1 — Start Up

- **Objetivo**: Criar uma API simples em .NET.
- **Especificações**:
  - Uma camada única (single layer)
  - Sem testes
  - Sem banco de dados (lista em memória)
  - Foco em inicialização do projeto e configuração
  - Adicionar Swagger ao projeto (UI do Swagger)
  - Perguntas pendentes no final (ex.: o que é um projeto Web API? que tipos de projeto existem em .NET e por quê?)
- Observação: manter o escopo pequeno para consolidar fundamentos de configuração, arquitetura inicial e prática de entrega incremental.

---

### Milestone 1.1 — REST API Best Practices

- **Objetivo**: Práticas recomendadas de REST para APIs.
- **Tarefas**:
  - Verbos HTTP corretos e rotas
  - Respostas consistentes de API
  - Usar `ActionResult` / `ActionResult<T>`
  - Códigos de status HTTP corretos
  - Configuração de Swagger
- **[HO] Desafios Práticos**:
  - Ajustar endpoints e respostas para refletir convenções REST
  - Validar que Swagger expressa corretamente as operações

---

### Milestone 1.2 — Arquitetura da API

- **Objetivo**: Entender por que existe arquitetura de software e como estruturar código para facilitar manutenção, testes e evolução.
- **Desafio**: Refatorar a API de Gerenciador de Usuários para introduzir fronteiras arquiteturais claras.
- **Tarefas**:
  - Adicionar camada de Domínio
  - Separar responsabilidades entre camadas
  - Mover lógica de negócio para fora dos controllers
  - Definir dependências entre camadas
  - Injetar o use-case ou serviço via injeção de dependência
- **Conceitos para Entender**:
  - O que é arquitetura de software?
  - Por que usar camadas?
  - Benefícios e trade-offs
  - Quando a arquitetura vira overkill
  - O que é injeção de dependências e seus prós/Contras
  - Tipos de DI
- **[ME] Questões de Reflexão**:
  - Por que código “funcional” nem sempre é suficiente
  - Como arquitetura ruim atrasa equipes
  - Quando simplicidade pode ser melhor que abstração
- **[ME] Questões de Reflexão (Exemplos)**:
  - Por que organização de código impacta o tempo de entrega
  - Como escolher entre camadas adicionais vs solução simples
- **[HO] Desafios Práticos**:
  - Criar uma nova camada de domínio
  - Definir interfaces entre camadas
  - Configurar DI para injetar serviços

---

### Milestone 1.3 — Validação

- **Objetivo**: Entender por que validação existe, onde deve acontecer e quais responsabilidades pertencem à aplicação.
- **Desafio**: Refletir sobre o uso atual de FluentValidation e explorar estratégias alternativas de validação.
- **Perguntas de Reflexão ([ME])**:
  - Por que FluentValidation é uma boa escolha neste contexto?
  - Por que a camada de aplicação é responsável pela validação?
  - Prós e contras dessa abordagem?
- **Estratégias de Validação a Explorar**:
  - Data annotations
  - Validação de nível de domínio
  - Restrições de banco de dados
  - Validação no frontend
  - Serviços de validação externos
  - Lançar exceções
- **Insight-chave**: não existe uma única estratégia correta; entender trade-offs, contexto e consequências.
- **[HO] Desafios Práticos**:
  - Aplicar/Comparar distintas estratégias de validação
  - Documentar cenários de validação (quando, onde e por quê)

---

### Milestone 2 — Testes Automatizados

- **Objetivo**: Introduzir o ciclo de vida de testes e camadas de teste.
- **Conteúdo**:
  - Testes de camada de aplicação
  - NUnit + FluentAssertions
  - Arrange / Act / Assert
  - Tests devem descrever regras de negócio, não implementação
- **[ME] Questões de Reflexão**:
  - Por que unit tests importam?
  - Como pensar em Test Pyramid vs Test Trophy vs Test Honeycomb?
  - Prós e contras de TDD
  - Cobertura de testes (>80% é importante?) e o que a métrica realmente mede
  - Modelos alternativos além do Test Pyramid (Trophy, Honeycomb)
- **[HO] Desafios Práticos**:
  - Escrever testes unitários para regras de negócio
  - Definir a pirâmide de testes para o projeto

---

### Milestone 2.1 — HTTP e DNS

- **Objetivo**: Compreender profundamente HTTP, resolução de DNS, statelessness e implicações de desempenho.
- **Desafios**:
  - O que acontece ao chamar uma API
  - Explorar implicações de DNS e confiabilidade de redes
- **[ME] Questões de Reflexão**:
  - Como decisões de HTTP afetam desempenho, cache, e escalabilidade?

---

### Milestone 3 — Integração Contínua (CI)

- **Objetivo**: Entender CI como cultura e ferramenta.
- **Conteúdo**:
  - Conceitos de CI e cultura de equipe
  - GitHub Actions
  - Build → Testes
  - Bloquear merge em falha
- **[ME] Questões**:
  - CI como cultura, não apenas ferramenta
  - Responsabilidade quando pipelines falham
  - CI vs CD
- **[HO] Desafios Práticos**:
  - Implementar pipeline básico de CI com build e testes
  - Garantir que PRs falhem quando o build/test falham

---

### Milestone 4 — Docker

- **Objetivo**: Compreender containers vs VMs, fundamentos de Docker, Dockerfiles e Docker Compose.
- **Conteúdo**:
  - Conceitos de containers
  - Dockerfile
  - Docker Compose
- **[ME] Questões**:
  - Papel do Docker no ecossistema de containers
  - O que Docker resolve (e não resolve)
  - Alternativas ao Docker
- **[HO] Desafios Práticos**:
  - Criar Dockerfiles para frontend e backend
  - Criar docker-compose para orquestrar ambos

#### [HO] Hands-On — Dockerflix

- **Descrição**: Aplicação full-stack (frontend Angular, backend Node).
- **Requisitos**:
  - Dockerfile para frontend e backend
  - Docker Compose para rodar ambos
  - Frontend consome API backend
  - Push de imagens para Docker Hub
  - Validar tudo rodando com Docker
- Observação: foco em entendimento de comunicação entre serviços em contêineres e ciclo completo de build/run.

---

### Milestone 5 — Banco de Dados Local

- **Objetivo**: Introduzir banco de dados real, rodar localmente com Docker Compose, configurar conexão, persistir e recuperar dados.
- **Observação**: reproduzir o sistema completo com um único comando.

---

### Milestone 6 — Migrações

- **Objetivo**: Entender evolução de esquemas, migrações de banco de dados, aplicar migrations localmente, versionar alterações e entender estratégias de rollback.

---

### Milestone 7 — Publicação da API em URL Pública

- **Objetivo**: Publicar a API, gerenciar configurações por ambiente, secrets, acesso externo.
- **Conteúdo**: distinções entre serviços públicos vs privados, práticas de segurança.

---

### Milestone 8 — Continuous Delivery (CD)

- **Objetivo**: Estender CI para CD, automatizar deployments, garantir deploys apenas após validação, manter sistema sempre apto para deploy.
- **Tópicos**: estratégias de lançamento, risco, rollback.

---

### Milestone 9 — Infraestrutura como Código (IaC)

- **Objetivo**: Gerenciar infraestrutura via código, entender drift, ferramentas declarativas (ex.: Terraform), versionar mudanças de infraestrutura, integrar IaC com pipelines de CI/CD.

---

## 🧭 Exemplos de Issues por Marco

Para apoiar cada marco, seguem modelos de issues (em português) que podem ser usados diretamente no Notion ou no repositório:

- [TECH] Exemplo de Issue
  - Descrição: Definir objetivo técnico do marco, critérios de conclusão, e as entregas esperadas.
  - Requisitos: listar tarefas mínimas para validar a conclusão segura do marco.

- [ME] Exemplo de Issue (Reflexões)
  - Perguntas orientadoras: listadas para estimular pensamento crítico sobre trade-offs, decisões de design e impacto no futuro do sistema.
  - Entregáveis: respostas estruturadas, diagramas, links para referências.

- [HO] Exemplo de Issue (Hands-On)
  - Desafio prático correspondente ao marco, com passos, critérios de sucesso e validação.
  - Observações: o que observar durante a execução, possíveis armadilias.

> Observação: cada marco terá suas próprias issues de [TECH], [ME] e [HO], com conteúdos adaptados ao tema daquele marco.

---

## 🗒️ Observações Finais

- Este roadmap é uma jornada guiada, não um checklist apressado.
- O foco não é velocidade, e sim clareza, discernimento técnico e julgamento de engenharia.
- Use o Notion como diário vivo de evolução — cada marco é uma peça de um sistema em crescimento.
- Sinta-se à vontade para adaptar a nomenclatura, o alcance e o tempo dedicado a cada marco conforme o seu contexto e nível de conforto.

---

## Dicas Práticas para Começar

- Inicie com Milestone 0 e 0.1 para firmar hábitos de versionamento e entender o básico de execução de código.
- Em cada marco, mantenha um registro claro de: o que foi feito, como foi feito, dificuldades, soluções, aprendizados e decisões que não repetiria.
- Reutilize o modelo de Notion sugerido para manter a documentação coesa e útil como portfólio.
- Revise regularmente as reflexões [ME] para fortalecer o seu “porquê” por trás de cada prática.

---

Se quiser, eu posso adaptar este README para o seu ambiente específico (linguagens, stack, preferências de ferramentas) e já gerar um template de Notion pronto para você copiar e colar.