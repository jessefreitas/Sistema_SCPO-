# 🚀 SCPO - Sistema de Cadeia de Pensamento Operacional

## 📑 Índice da Documentação

### 🎯 [README Principal](../README.md)

Visão geral do sistema, princípios fundamentais e benefícios.

### 💡 [Vibecoding - Biblioteca de Prompts](../prompts/README.md)

Guia completo para instruir GitHub Copilot e outros agentes com excelência.

---

## 📚 Prompts Organizados por Categoria

### 🚀 [Backend Development](../prompts/prompts-backend.md)

- APIs & Endpoints (REST, GraphQL, WebHooks)
- Autenticação & Segurança (JWT, OAuth, Rate Limiting)
- Database (SQL, Migrations, Transações)
- Performance (Cache, Connection Pooling)
- Integração (Filas, Message Brokers)
- Logs & Monitoramento (APM, Health Checks)

### 🎨 [Frontend Development](../prompts/prompts-frontend.md)

- React (Componentes, Hooks, Context)
- Vue.js (Composition API, Pinia)
- Angular (Components, Services, Guards)
- Vanilla JavaScript (DOM, Fetch, Web Components)
- CSS (Grid, Flexbox, Animations)
- Mobile & PWA (Service Workers, Gestures)

### 🧪 [Testes e Quality Assurance](../prompts/prompts-testes.md)

- Unit Tests (PHPUnit, Jest, Mocking)
- Integration Tests (API, Database)
- E2E Testing (Cypress, Playwright)
- Performance Testing (Load, Lighthouse)
- Security Testing (Vulnerability Scanning)
- Code Quality (Coverage, Static Analysis)

### 🚀 [DevOps & Infraestrutura](../prompts/prompts-devops.md)

- Docker & Containerização
- Kubernetes (Deployments, Services)
- CI/CD Pipelines (GitHub Actions, GitLab CI)
- Cloud Infrastructure (AWS, GCP, Azure)
- Monitoring & Observabilidade
- Security & Compliance

### 🔄 [Refatoração & Otimização](../prompts/prompts-refatoracao.md)

- Clean Code (Extract Methods, Complexity)
- Performance (Query Optimization, Algorithms)
- Architecture (Design Patterns, SOLID)
- Legacy Modernization
- Security Refactoring
- Testability Improvements

### 📱 [Mobile Development](../prompts/prompts-mobile.md)

- React Native (Components, Navigation)
- Android (Kotlin, MVVM, Room)
- iOS (SwiftUI, Core Data)
- Flutter (Widgets, Bloc Pattern)
- Performance Mobile
- Mobile Security & DevOps

### 🗃️ [Database & Data Engineering](../prompts/prompts-database.md)

- PostgreSQL (Optimization, JSON/JSONB)
- MySQL/MariaDB (InnoDB, Replication)
- NoSQL (MongoDB, Redis, Elasticsearch)
- Data Warehousing (ETL, Star Schema)
- Performance Tuning
- Security & Compliance

---

## 🛠️ Ferramentas e Utilitários

### 🔧 [Validador SCPO](../tools/scpo_validator.py)

Valida estruturas JSON e calcula economia de tokens.

### ⚡ [Gerador de Prompts](../tools/scpo_prompt_generator.py)

Gera prompts otimizados para agentes baseado nos esquemas SCPO.

### 🔌 [Cliente PHP](../integrations/scpo_client.php)

Biblioteca PHP para interagir com APIs SCPO.

### 🌐 [Workflow n8n](../integrations/n8n-scpo-workflow.json)

Workflow completo para automação no n8n.

---

## 📊 Esquemas e Especificações

### 📋 [CODE_TASK_BRIEF](../schemas/code_task_brief.json)

Entrada padronizada para tarefas de desenvolvimento.

### 📝 [STEP_PLAN](../schemas/step_plan.json)

Plano telegráfico de execução (máx. 10 steps).

### ⚙️ [EXECUTE_REQUEST](../schemas/execute_request.json)

Requisição de execução para o agente.

### 🧪 [TEST_INTENT](../schemas/test_intent.json)

Testes mínimos para validação automática.

### 📊 [DECISION_LOG](../schemas/decision_log.json)

Log objetivo de decisões tomadas.

### 🔄 [DELTA_STATE](../schemas/delta_state.json)

Estado incremental - apenas mudanças.

### 📁 [ARTIFACT_INDEX](../schemas/artifact_index.json)

Índice de artefatos gerados/modificados.

---

## 📈 Exemplos Práticos

### 🎯 [Exemplo Completo: Sistema de Artigos](../examples/exemplo_pratico_completo.md)

Implementação end-to-end com backend PHP e frontend React.

### 📊 [Análise de Economia de Tokens](./analise_economia_tokens.md)

Comparativo detalhado: SCPO vs Prompts tradicionais.

### 🔄 [Exemplo PHP API](../examples/complete_php_api_example.md)

Caso prático de implementação de API REST.

---

## 🎯 Guias de Uso

### 🚀 Começando Rapidamente

1. Clone o repositório
2. Leia o [README principal](../README.md)
3. Explore a [biblioteca de prompts](../prompts/README.md)
4. Teste com [exemplos práticos](../examples/)
5. Configure [integrações](../integrations/)

### 💡 Melhores Práticas

- Use prompts estruturados da biblioteca
- Sempre especifique constraints técnicos
- Inclua critérios de aceite objetivos
- Aproveite cache semântico para reutilização
- Monitore economia de tokens

### 🔧 Customização

- Adapte esquemas para suas necessidades
- Crie novos templates de prompts
- Configure cache Redis para performance
- Integre com suas ferramentas de CI/CD

---

## 📚 Recursos Adicionais

### 🎓 Treinamento

- Workshop: "Como instruir IA com eficiência"
- Guia: "Transformando prompts caóticos em estruturados"
- Best practices para equipes

### 🤝 Comunidade

- Issues: Reporte bugs e sugestões
- Discussions: Compartilhe casos de uso
- Pull Requests: Contribua com novos prompts

### 📖 Referências

- [Documentação GitHub Copilot](https://docs.github.com/copilot)
- [OpenAI Best Practices](https://platform.openai.com/docs/guides/prompt-engineering)
- [n8n Documentation](https://docs.n8n.io)

---

## 🎉 Resultados Comprovados

- ✅ **70-80% economia** de tokens
- ✅ **3x mais rápido** para gerar código
- ✅ **Qualidade consistente** e auditável
- ✅ **Reutilização automática** via cache
- ✅ **ROI positivo** em 4-6 meses

---

**"Brilhe a vossa luz" (Mt 5,16): transparência nos resultados, prudência no raciocínio.**

> Sistema criado com ❤️ pela equipe OmniForge para democratizar o uso eficiente de IA no desenvolvimento.
