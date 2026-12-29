<div align="center">

<p><sub>IBTRIZ.EXE / PROJECT 002 · DATA SYSTEMS</sub></p>

<img src="https://raw.githubusercontent.com/ibtriz/ibtriz/fbe4c9a915effc10ccd745d63b02a9db30847eaf/img/png/blue_luma__super_mario_galaxy__png_by_sylvanbey_dfwxwsw-pre.png" width="104" alt="Blue Luma — subtle project mascot" />

# LEDGERLENS

### Financial Data Intelligence Platform

*Turning synthetic transactions into reliable, traceable insights.*

<img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=20&duration=3200&pause=1200&color=74A8FD&center=true&vCenter=true&width=760&lines=INGEST.+VALIDATE.+RECONCILE.;DATA+QUALITY+BY+DESIGN.;FROM+RAW+RECORDS+TO+RELIABLE+INSIGHTS." alt="LedgerLens — Ingest, validate, reconcile" />

<p>
  <img src="https://img.shields.io/badge/STATUS-PLANNING-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Status: Planning" />
  <img src="https://img.shields.io/badge/FOCUS-DATA_ENGINEERING-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Focus: Data Engineering" />
  <img src="https://img.shields.io/badge/BACKEND-JAVA-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Backend: Java" />
  <img src="https://img.shields.io/badge/DATA-SYNTHETIC-74A8FD?style=flat-square&labelColor=0A0A0F" alt="Synthetic data only" />
</p>

<p><b>Data Engineering · Backend services · Data quality</b></p>

[English](#english) · [Português](#português)

</div>

---

<a id="english"></a>

# 🇬🇧 English

## Overview

**LedgerLens** is a personal portfolio project focused on Financial Data Engineering and Backend Development.

The goal is to build an educational financial data intelligence platform that generates and processes synthetic banking transactions, validates data quality, builds analytical datasets, and exposes insights through a REST API.

The project simulates a common challenge in financial institutions: transforming large volumes of transactional data into reliable, traceable, and useful information.

Rather than building a banking application or payment system, LedgerLens focuses on the data platform behind analytical and operational insights.

> Data quality is not a final checkpoint. It is part of the pipeline architecture.

## Project Goals

- Build reproducible batch data ingestion pipelines.
- Practice ETL/ELT processes using Python and SQL.
- Design data contracts and validation rules.
- Implement data quality checks and financial reconciliation.
- Organize analytical data using Bronze, Silver, and Gold layers.
- Build analytical datasets and financial indicators.
- Develop a Java/Spring Boot API to expose processed data.
- Explore AWS data services and cloud architecture.
- Experiment with AI-assisted development and, eventually, an AI-powered analytical assistant.

## Business Context

Financial institutions process transactions from multiple channels and need reliable data to monitor operations and understand business behavior.

LedgerLens simulates this environment through synthetic financial data.

The platform aims to answer questions such as:

- What is the transaction volume and financial value over time?
- How do approval and decline rates change?
- Are there inconsistencies between received and processed records?
- Which records are invalid, duplicated, or incomplete?
- Which indicators show unusual changes compared to historical behavior?
- Can every processing run be traced back to its source and schema version?

**All data used by this project is synthetic.** No real customer information, internal banking data, or confidential financial records will be used.

## Scope

### MVP

The initial version will focus on a working local data platform.

- Generate synthetic accounts, merchants, and transactions.
- Ingest CSV and JSON files through batch pipelines.
- Preserve original data and ingestion metadata.
- Validate schemas, required fields, data types, duplicates, and business rules.
- Separate accepted and rejected records with traceable rejection reasons.
- Transform datasets into Bronze, Silver, and Gold layers.
- Calculate basic financial indicators.
- Expose analytical results and pipeline execution history through a REST API.
- Document architecture, data contracts, quality rules, and local execution.

### Out of Scope for the MVP

- Integration with real banking systems or customer data.
- Payment execution, transfers, or financial operations.
- Automated credit decisions or account blocking.
- Definitive fraud classification.
- Real-time processing, Kafka, or streaming.
- Microservices, Kubernetes, Spark, or distributed lakehouse infrastructure.
- Unrestricted LLM access to databases or arbitrary SQL execution.
- AWS infrastructure before the local pipeline is validated.

## Core Modules

### 1. Synthetic Data Generator

Generates reproducible financial datasets with configurable seeds and consistent relationships between accounts, merchants, and transactions.

It will include controlled scenarios for pipeline testing:

- Duplicate transactions.
- Missing required fields.
- Invalid dates.
- Values outside permitted ranges.
- Unexpected schema changes.
- Approved and declined transactions.
- Unusual transaction volume variations.

Synthetic records and intentionally invalid test cases must be distinguishable.

### 2. Transaction Ingestion

Responsible for receiving and processing CSV/JSON datasets.

Main responsibilities:

- Validate input format and data contracts.
- Register ingestion execution IDs and source metadata.
- Track timestamps and schema versions.
- Handle transient failures and invalid records separately.
- Support controlled reprocessing.
- Ensure idempotency to prevent duplicates when the same input is processed again.

### 3. Data Quality & Reconciliation

Data quality is a core part of the platform.

Initial validation rules include:

- Transaction identifiers must be present and unique.
- Referenced accounts and merchants must exist.
- Dates must follow expected formats and boundaries.
- Transaction amounts must respect domain rules.
- Transaction statuses must belong to an allowed set.
- Source and processed record counts must be reconcilable.
- Rejected records must include an identifiable reason.

Each pipeline execution should produce a quality report containing:

- Total received records.
- Accepted records.
- Rejected records.
- Duplicate records.
- Successfully processed records.

### 4. Financial Analytics

Transforms validated data into analytical datasets and business indicators.

Initial metrics:

- Daily transaction volume and financial value.
- Transactions by channel and category.
- Approval and decline rates.
- Average transaction value.
- Distribution by period and synthetic region.
- Historical indicator trends.

Every metric should have a documented definition, granularity, filters, and known limitations.

### 5. Backend API

The Java/Spring Boot backend acts as a service layer for accessing processed data and pipeline metadata.

It should not duplicate Python pipeline responsibilities or execute heavy analytical transformations inside HTTP requests.

Initial endpoint candidates:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/transactions` | Query transactions with filters and pagination |
| GET | `/analytics/overview` | Retrieve general financial indicators |
| GET | `/analytics/volume` | Retrieve transaction volume over time |
| GET | `/analytics/approval-rate` | Retrieve approval and decline rates |
| GET | `/data-quality/runs` | Retrieve pipeline execution history |
| GET | `/data-quality/runs/{runId}` | Retrieve execution details |
| GET | `/anomalies` | Retrieve detected anomalies (future module) |

These endpoints are initial proposals. Final contracts and resources will be defined during domain modeling.

### 6. Anomaly Monitoring — Future Extension

Start with explainable statistical rules:

- Moving averages.
- Configurable thresholds.
- Standard deviation.
- Historical comparisons.

Possible scenarios include unusual increases in declined transactions, sudden changes in average transaction value, and unexpected transaction volume.

Machine learning methods such as Isolation Forest may be explored later.

**An anomaly does not prove fraud.** This project is not intended to be a production fraud detection system.

### 7. AI Assistant — Future Extension

An analytical assistant may eventually allow users to ask questions in natural language:

- "Why did the decline rate increase during this period?"
- "Which channels showed the highest variation?"
- "What data quality issues appeared in the latest pipeline run?"

The assistant should use controlled tools and predefined metrics, identify the period and data behind its answers, and communicate uncertainty.

It must not have unrestricted database access or execute arbitrary SQL generated by an LLM.

## Proposed Architecture

### Local Architecture

```mermaid
flowchart LR
    A["Synthetic Data Generator"] --> B["CSV / JSON"]
    B --> C["Python Ingestion & Validation"]
    C --> D["Bronze / Raw"]
    D --> E["Silver / Clean"]
    E --> F["Gold / Analytics"]
    F --> G["PostgreSQL / Analytical Files"]
    G --> H["Java / Spring Boot API"]
    H --> I["Dashboard / HTTP Client"]
```

The initial architecture uses batch processing.

The separation between data layers may start with a simple local implementation and evolve as the project grows.

### Future Cloud Architecture

```mermaid
flowchart LR
    A["Local Pipeline / API Export"] --> B["Amazon S3 - Bronze"]
    B --> C["AWS Glue Data Catalog"]
    C --> D["AWS Glue Jobs"]
    D --> E["Amazon S3 - Silver / Gold"]
    E --> F["Amazon Athena"]
    F --> G["Analytics Consumer"]
```

Cloud infrastructure is an optional extension, introduced only after the local pipeline is stable.

## Data Architecture

The project follows a Medallion-inspired approach.

| Layer | Responsibility |
|---|---|
| Bronze / Raw | Preserve original datasets and source metadata. |
| Silver / Clean | Store typed, standardized, deduplicated, and validated records. |
| Gold / Analytics | Provide analytical tables and aggregated metrics for consumption. |

The main objective is to preserve traceability while progressively improving data usability.

## Proposed Technology Stack

### Data Engineering

![Python](https://img.shields.io/badge/Python-0A0A0F?style=flat-square&logo=python&logoColor=74A8FD)
![SQL](https://img.shields.io/badge/SQL-0A0A0F?style=flat-square&logo=postgresql&logoColor=74A8FD)
![Pandas](https://img.shields.io/badge/Pandas-0A0A0F?style=flat-square&logo=pandas&logoColor=74A8FD)
![Parquet](https://img.shields.io/badge/Parquet-0A0A0F?style=flat-square&logo=apacheparquet&logoColor=74A8FD)

### Backend

![Java](https://img.shields.io/badge/Java-0A0A0F?style=flat-square&logo=openjdk&logoColor=74A8FD)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0A0A0F?style=flat-square&logo=springboot&logoColor=74A8FD)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0A0F?style=flat-square&logo=postgresql&logoColor=74A8FD)
![OpenAPI](https://img.shields.io/badge/OpenAPI-0A0A0F?style=flat-square&logo=openapiinitiative&logoColor=74A8FD)

### Infrastructure & Tools

![Docker](https://img.shields.io/badge/Docker-0A0A0F?style=flat-square&logo=docker&logoColor=74A8FD)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0A0A0F?style=flat-square&logo=githubactions&logoColor=74A8FD)
![AWS](https://img.shields.io/badge/AWS-0A0A0F?style=flat-square&logo=amazonwebservices&logoColor=74A8FD)

### Future Exploration

- AWS S3, Glue, Athena, IAM, and CloudWatch.
- Apache Airflow or managed AWS orchestration services.
- Streamlit and Plotly for analytical visualization.
- Statistical anomaly detection and machine learning.
- LLM integration through controlled tools and contracts.

> **Technology selection is still in progress.** The stack above represents the planned learning direction, not a claim that every technology is already implemented or required for the MVP.

## AI-Assisted Development

AI will be explored both as a development tool and as a possible product capability.

Potential development applications:

- Generating synthetic datasets and testing scenarios.
- Drafting unit, integration, and data quality tests.
- Reviewing code and suggesting refactoring opportunities.
- Explaining errors and supporting debugging.
- Documenting data contracts, APIs, and architectural decisions.
- Exploring alternative implementation strategies.

AI-generated code must be reviewed, understood, and validated before being incorporated.

Credentials, personal information, internal banking data, and restricted code must never be sent to unapproved AI tools.

## Roadmap

| Milestone | Deliverable | Focus |
|---|---|---|
| M0 | Domain discovery and data contract | Data modeling and business rules |
| M1 | Synthetic data generator | Python and reproducibility |
| M2 | Local ingestion pipeline | Batch processing and persistence |
| M3 | Data quality and reconciliation | Validation and traceability |
| M4 | Analytics layer | SQL and data modeling |
| M5 | Backend API | Java and Spring Boot |
| M6 | Engineering foundation | Docker, tests, CI/CD, observability |
| M7 | AWS Data Platform (optional) | S3, Glue, Athena |
| M8 | Orchestration and observability (optional) | DataOps |
| M9 | Anomaly detection and AI assistant (optional) | Statistics, ML, and LLMs |

The MVP is considered complete when the local pipeline, data quality rules, analytical layer, and API are demonstrable.

Cloud infrastructure and AI features are extensions, not prerequisites.

## Suggested Repository Structure

The structure below is a starting proposal and may change during implementation.

```text
ledgerlens/
├── data/
│   ├── samples/
│   ├── raw/
│   └── processed/
│
├── data-generator/
│   ├── src/
│   └── tests/
│
├── data-pipeline/
│   ├── src/
│   ├── tests/
│   └── contracts/
│
├── backend/
│   └── src/
│
├── docs/
│   ├── architecture/
│   ├── data-contracts/
│   └── decisions/
│
├── docker-compose.yml
└── README.md
```

## First Steps

- [ ] Define the initial transaction domain: account, card, or payment transactions.
- [ ] Define the minimum entities and their relationships.
- [ ] Document transaction states and business rules.
- [ ] Create the first CSV/JSON data contract.
- [ ] Implement a small deterministic synthetic data generator.
- [ ] Build a vertical pipeline: generate → validate → persist → query metrics.
- [ ] Document local setup and reproducible scenarios.

## Engineering Principles

- **Data quality by design:** validation and reconciliation are part of the pipeline, not afterthoughts.
- **Reproducibility:** every processing run should be traceable and repeatable.
- **Idempotency:** reprocessing the same input must not create inconsistent results.
- **Batch before streaming:** introduce real-time processing only when a requirement justifies it.
- **Rules before ML:** establish explainable baselines before experimenting with machine learning.
- **Separation of responsibilities:** Python handles data processing; Java exposes application services.
- **Controlled AI integration:** use explicit tools and contracts instead of unrestricted database access.
- **Incremental architecture:** avoid introducing infrastructure without a clear technical reason.

## Resources

- [FCA — Using synthetic data in financial services](https://www.fca.org.uk/publication/corporate/report-using-synthetic-data-in-financial-services.pdf)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/index.html)
- [AWS Glue Documentation](https://docs.aws.amazon.com/glue/)
- [Amazon Athena Documentation](https://docs.aws.amazon.com/athena/)

## Project Status

<sub>Current status: Planning / Discovery</sub>

LedgerLens is an educational portfolio project. Its architecture, technology choices, and scope will evolve as implementation and technical discovery progress.

---

<a id="portugues"></a>

# 🇧🇷 Português

## Visão Geral

**LedgerLens** é um projeto pessoal de portfólio com foco em Engenharia de Dados Financeiros e Desenvolvimento Backend.

O objetivo é construir uma plataforma educacional de inteligência de dados financeiros capaz de gerar e processar transações bancárias sintéticas, validar a qualidade dos dados, construir conjuntos analíticos e disponibilizar informações por meio de uma API REST.

O projeto simula um desafio comum em instituições financeiras: transformar grandes volumes de dados transacionais em informações confiáveis, rastreáveis e úteis.

Em vez de construir uma aplicação bancária ou um sistema de pagamentos, o LedgerLens concentra-se na plataforma de dados que sustenta análises e indicadores operacionais.

> Qualidade de dados não é uma etapa final. Faz parte da arquitetura do pipeline.

## Objetivos do Projeto

- Construir pipelines reproduzíveis de ingestão de dados em batch.
- Praticar processos ETL/ELT com Python e SQL.
- Projetar contratos e regras de validação de dados.
- Implementar verificações de qualidade e conciliação financeira.
- Organizar dados analíticos usando camadas Bronze, Silver e Gold.
- Construir conjuntos analíticos e indicadores financeiros.
- Desenvolver uma API Java/Spring Boot para disponibilizar dados processados.
- Explorar serviços AWS para dados e arquitetura cloud.
- Experimentar desenvolvimento assistido por IA e, futuramente, um assistente analítico com IA.

## Contexto de Negócio

Instituições financeiras processam transações de múltiplos canais e precisam de dados confiáveis para acompanhar operações e entender o comportamento do negócio.

O LedgerLens simula esse ambiente utilizando dados financeiros sintéticos.

A plataforma pretende responder perguntas como:

- Qual é o volume e o valor financeiro das transações ao longo do tempo?
- Como variam as taxas de aprovação e recusa?
- Existem inconsistências entre registros recebidos e processados?
- Quais registros são inválidos, duplicados ou incompletos?
- Quais indicadores apresentam mudanças incomuns em relação ao histórico?
- É possível rastrear cada execução de processamento até sua origem e versão do schema?

**Todos os dados utilizados pelo projeto serão sintéticos.** Não serão utilizados dados reais de clientes, dados internos do banco ou registros financeiros confidenciais.

## Escopo

### MVP

A versão inicial terá como foco uma plataforma de dados funcional em ambiente local.

- Gerar dados sintéticos de contas, estabelecimentos e transações.
- Ingerir arquivos CSV e JSON por meio de pipelines batch.
- Preservar os dados originais e os metadados de ingestão.
- Validar schemas, campos obrigatórios, tipos, duplicidades, valores e regras de negócio.
- Separar registros aceitos e rejeitados, com motivos rastreáveis.
- Transformar os dados nas camadas Bronze, Silver e Gold.
- Calcular indicadores financeiros básicos.
- Disponibilizar resultados analíticos e histórico de execução por uma API REST.
- Documentar arquitetura, contratos de dados, regras de qualidade e execução local.

### Fora do Escopo do MVP

- Integração com sistemas bancários reais ou dados de clientes.
- Execução de pagamentos, transferências ou operações financeiras.
- Decisões automáticas de crédito ou bloqueio de contas.
- Classificação definitiva de fraude.
- Processamento em tempo real, Kafka ou streaming.
- Microservices, Kubernetes, Spark ou infraestrutura distribuída de lakehouse.
- Acesso irrestrito de LLMs ao banco de dados ou execução arbitrária de SQL.
- Infraestrutura AWS antes da validação do pipeline local.

## Módulos Principais

### 1. Synthetic Data Generator

Gera conjuntos de dados financeiros reproduzíveis, com seeds configuráveis e relacionamentos consistentes entre contas, estabelecimentos e transações.

Também incluirá cenários controlados para testar o pipeline:

- Transações duplicadas.
- Campos obrigatórios ausentes.
- Datas inválidas.
- Valores fora dos limites permitidos.
- Mudanças inesperadas de schema.
- Transações aprovadas e recusadas.
- Variações incomuns no volume de transações.

Os registros sintéticos válidos devem ser diferenciados dos casos de teste intencionalmente inválidos.

### 2. Transaction Ingestion

Responsável por receber e processar conjuntos de dados CSV/JSON.

Principais responsabilidades:

- Validar formato de entrada e contratos de dados.
- Registrar identificadores das execuções e metadados da origem.
- Controlar timestamps e versões de schema.
- Tratar falhas transitórias e registros inválidos separadamente.
- Permitir reprocessamento controlado.
- Garantir idempotência para evitar duplicidades ao reexecutar a mesma entrada.

### 3. Data Quality & Reconciliation

A qualidade dos dados é um dos pilares da plataforma.

Regras iniciais de validação:

- Identificadores de transação devem ser obrigatórios e únicos.
- Contas e estabelecimentos referenciados devem existir.
- Datas devem respeitar formatos e limites esperados.
- Valores devem respeitar as regras de domínio.
- Status de transação deve pertencer ao conjunto permitido.
- Quantidades de registros da origem e do processamento devem ser conciliáveis.
- Registros rejeitados devem possuir um motivo identificável.

Cada execução do pipeline deverá gerar um relatório de qualidade contendo:

- Total de registros recebidos.
- Registros aceitos.
- Registros rejeitados.
- Registros duplicados.
- Registros processados com sucesso.

### 4. Financial Analytics

Transforma dados validados em conjuntos analíticos e indicadores de negócio.

Indicadores iniciais:

- Volume e valor financeiro de transações por dia.
- Quantidade de transações por canal e categoria.
- Taxas de aprovação e recusa.
- Ticket médio.
- Distribuição por período e região sintética.
- Evolução histórica dos indicadores.

Cada métrica deverá possuir definição, granularidade, filtros e limitações documentados.

### 5. Backend API

O backend Java/Spring Boot funcionará como camada de serviço para consultar dados processados e metadados operacionais dos pipelines.

Ele não deverá duplicar as responsabilidades do pipeline Python nem executar transformações analíticas pesadas dentro das requisições HTTP.

Endpoints candidatos:

| Método | Endpoint | Finalidade |
|---|---|---|
| GET | `/transactions` | Consultar transações com filtros e paginação |
| GET | `/analytics/overview` | Consultar indicadores financeiros gerais |
| GET | `/analytics/volume` | Consultar volume de transações por período |
| GET | `/analytics/approval-rate` | Consultar taxas de aprovação e recusa |
| GET | `/data-quality/runs` | Consultar histórico de execuções |
| GET | `/data-quality/runs/{runId}` | Consultar detalhes de uma execução |
| GET | `/anomalies` | Consultar anomalias identificadas (módulo futuro) |

Esses endpoints são propostas iniciais. Os contratos e recursos finais serão definidos durante a modelagem do domínio.

### 6. Anomaly Monitoring — Evolução Futura

Começar com regras estatísticas explicáveis:

- Médias móveis.
- Limites configuráveis.
- Desvio padrão.
- Comparações históricas.

Exemplos de cenários: aumento incomum de transações recusadas, alteração brusca no ticket médio e volume inesperado de movimentações.

Métodos de Machine Learning, como Isolation Forest, poderão ser explorados posteriormente.

**Uma anomalia não comprova fraude.** O projeto não pretende ser um sistema antifraude.

### 7. AI Assistant — Evolução Futura

Um assistente analítico poderá permitir perguntas em linguagem natural:

- "Por que a taxa de recusa aumentou neste período?"
- "Quais canais tiveram a maior variação?"
- "Quais problemas de qualidade apareceram na última execução?"

O assistente deverá utilizar ferramentas controladas e métricas predefinidas, identificar o período e os dados utilizados nas respostas e comunicar incertezas.

Não deverá possuir acesso irrestrito ao banco ou executar SQL arbitrário gerado por um LLM.

## Arquitetura Proposta

### Arquitetura Local

```mermaid
flowchart LR
    A["Synthetic Data Generator"] --> B["CSV / JSON"]
    B --> C["Python Ingestion & Validation"]
    C --> D["Bronze / Raw"]
    D --> E["Silver / Clean"]
    E --> F["Gold / Analytics"]
    F --> G["PostgreSQL / Arquivos Analíticos"]
    G --> H["Java / Spring Boot API"]
    H --> I["Dashboard / Cliente HTTP"]
```

A arquitetura inicial utiliza processamento batch.

A separação entre as camadas de dados poderá começar de forma simples no ambiente local e evoluir conforme o projeto crescer.

### Arquitetura Cloud Futura

```mermaid
flowchart LR
    A["Pipeline Local / Exportação da API"] --> B["Amazon S3 - Bronze"]
    B --> C["AWS Glue Data Catalog"]
    C --> D["AWS Glue Jobs"]
    D --> E["Amazon S3 - Silver / Gold"]
    E --> F["Amazon Athena"]
    F --> G["Consumidor Analítico"]
```

A infraestrutura cloud será uma extensão opcional, introduzida somente após a estabilização do pipeline local.

## Arquitetura de Dados

O projeto seguirá uma abordagem inspirada na Medallion Architecture.

| Camada | Responsabilidade |
|---|---|
| Bronze / Raw | Preservar datasets originais e metadados da origem. |
| Silver / Clean | Armazenar registros tipados, padronizados, deduplicados e validados. |
| Gold / Analytics | Disponibilizar tabelas analíticas e indicadores agregados para consumo. |

O objetivo principal é preservar a rastreabilidade enquanto melhora progressivamente a usabilidade dos dados.

## Stack Tecnológica Proposta

### Engenharia de Dados

![Python](https://img.shields.io/badge/Python-0A0A0F?style=flat-square&logo=python&logoColor=74A8FD)
![SQL](https://img.shields.io/badge/SQL-0A0A0F?style=flat-square&logo=postgresql&logoColor=74A8FD)
![Pandas](https://img.shields.io/badge/Pandas-0A0A0F?style=flat-square&logo=pandas&logoColor=74A8FD)
![Parquet](https://img.shields.io/badge/Parquet-0A0A0F?style=flat-square&logo=apacheparquet&logoColor=74A8FD)

### Backend

![Java](https://img.shields.io/badge/Java-0A0A0F?style=flat-square&logo=openjdk&logoColor=74A8FD)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0A0A0F?style=flat-square&logo=springboot&logoColor=74A8FD)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0A0A0F?style=flat-square&logo=postgresql&logoColor=74A8FD)
![OpenAPI](https://img.shields.io/badge/OpenAPI-0A0A0F?style=flat-square&logo=openapiinitiative&logoColor=74A8FD)

### Infraestrutura e Ferramentas

![Docker](https://img.shields.io/badge/Docker-0A0A0F?style=flat-square&logo=docker&logoColor=74A8FD)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0A0A0F?style=flat-square&logo=githubactions&logoColor=74A8FD)
![AWS](https://img.shields.io/badge/AWS-0A0A0F?style=flat-square&logo=amazonwebservices&logoColor=74A8FD)

### Explorações Futuras

- AWS S3, Glue, Athena, IAM e CloudWatch.
- Apache Airflow ou serviços gerenciados de orquestração AWS.
- Streamlit e Plotly para visualização analítica.
- Detecção estatística de anomalias e Machine Learning.
- Integração com LLMs por meio de ferramentas e contratos controlados.

> **A escolha das tecnologias ainda está em andamento.** A stack representa a direção de aprendizado planejada, não uma afirmação de que todas as ferramentas já estejam implementadas ou sejam obrigatórias para o MVP.

## Desenvolvimento Assistido por IA

A IA será explorada tanto como ferramenta de desenvolvimento quanto como possível funcionalidade do produto.

Possíveis aplicações durante o desenvolvimento:

- Gerar datasets sintéticos e cenários de teste.
- Criar rascunhos de testes unitários, de integração e de qualidade de dados.
- Revisar código e sugerir oportunidades de refatoração.
- Explicar erros e apoiar debugging.
- Documentar contratos de dados, APIs e decisões arquiteturais.
- Explorar alternativas de implementação.

Todo código gerado por IA deverá ser revisado, compreendido e validado antes de ser incorporado.

Credenciais, informações pessoais, dados bancários internos e código restrito nunca deverão ser enviados para ferramentas de IA não aprovadas.

## Roadmap

| Milestone | Entrega | Foco |
|---|---|---|
| M0 | Descoberta do domínio e contrato de dados | Modelagem e regras de negócio |
| M1 | Gerador de dados sintéticos | Python e reprodutibilidade |
| M2 | Pipeline local de ingestão | Batch e persistência |
| M3 | Qualidade de dados e conciliação | Validação e rastreabilidade |
| M4 | Camada analítica | SQL e modelagem de dados |
| M5 | Backend API | Java e Spring Boot |
| M6 | Fundação de engenharia | Docker, testes, CI/CD e observabilidade |
| M7 | AWS Data Platform (opcional) | S3, Glue e Athena |
| M8 | Orquestração e observabilidade (opcional) | DataOps |
| M9 | Detecção de anomalias e assistente com IA (opcional) | Estatística, ML e LLMs |

O MVP será considerado concluído quando o pipeline local, as regras de qualidade, a camada analítica e a API estiverem demonstráveis.

Infraestrutura cloud e funcionalidades de IA são extensões, não pré-requisitos.

## Estrutura Sugerida do Repositório

A estrutura abaixo é uma proposta inicial e poderá mudar durante a implementação.

```text
ledgerlens/
├── data/
│   ├── samples/
│   ├── raw/
│   └── processed/
│
├── data-generator/
│   ├── src/
│   └── tests/
│
├── data-pipeline/
│   ├── src/
│   ├── tests/
│   └── contracts/
│
├── backend/
│   └── src/
│
├── docs/
│   ├── architecture/
│   ├── data-contracts/
│   └── decisions/
│
├── docker-compose.yml
└── README.md
```

## Primeiros Passos

- [ ] Definir o recorte inicial do domínio: transações de conta, cartão ou pagamentos.
- [ ] Definir as entidades mínimas e seus relacionamentos.
- [ ] Documentar estados de transação e regras de negócio.
- [ ] Criar o primeiro contrato de dados CSV/JSON.
- [ ] Implementar um pequeno gerador determinístico de dados sintéticos.
- [ ] Criar um pipeline vertical: gerar → validar → persistir → consultar indicadores.
- [ ] Documentar a configuração local e os cenários reproduzíveis.

## Princípios de Engenharia

- **Qualidade de dados por design:** validações e conciliações fazem parte do pipeline, não são etapas posteriores.
- **Reprodutibilidade:** cada execução de processamento deve ser rastreável e repetível.
- **Idempotência:** reprocessar a mesma entrada não pode gerar resultados inconsistentes.
- **Batch antes de streaming:** processamento em tempo real só será considerado quando houver requisito que o justifique.
- **Regras antes de ML:** estabelecer referências explicáveis antes de experimentar Machine Learning.
- **Separação de responsabilidades:** Python processa os dados; Java disponibiliza os serviços da aplicação.
- **Integração controlada de IA:** utilizar ferramentas e contratos explícitos, não acesso irrestrito ao banco.
- **Arquitetura incremental:** evitar infraestrutura sem uma justificativa técnica clara.

## Recursos

- [FCA — Using synthetic data in financial services](https://www.fca.org.uk/publication/corporate/report-using-synthetic-data-in-financial-services.pdf)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/index.html)
- [AWS Glue Documentation](https://docs.aws.amazon.com/glue/)
- [Amazon Athena Documentation](https://docs.aws.amazon.com/athena/)

## Status do Projeto

<sub>Status atual: Planning / Discovery</sub>

LedgerLens é um projeto educacional de portfólio. Sua arquitetura, escolhas tecnológicas e escopo irão evoluir conforme a implementação e a descoberta técnica avançarem.
