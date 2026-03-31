# Sales Brain — Agente de Vendas Autonomo com IA

## Visao Geral

Backend enterprise em Java 21 + Spring Boot 3.3 para um agente autonomo de vendas via WhatsApp. Utiliza Claude AI com arquitetura multi-agente, RAG (Retrieval-Augmented Generation) com pgvector para base de conhecimento, e Redis Streams para processamento assincrono.

## Problema Resolvido

O custo de aquisicao de leads era alto e a equipe de vendas nao conseguia responder rapidamente a todos os contatos. O Sales Brain automatiza a qualificacao e nurturing de leads via WhatsApp, respondendo em menos de 60 segundos com contexto completo do produto e historico da conversa.

## Stack Tecnica

| Categoria | Tecnologia |
|-----------|-----------|
| Linguagem | Java 21 (Virtual Threads) |
| Framework | Spring Boot 3.3 |
| Banco de Dados | PostgreSQL + pgvector (Supabase) |
| Fila | Redis Streams (Railway) |
| IA | Claude Haiku (Anthropic API) |
| WhatsApp | Evolution API |
| Migrations | Flyway |
| Build | Gradle (Kotlin DSL) |
| Deploy | Railway (container) |

## Arquitetura

```mermaid
graph TD
    A[WhatsApp] -->|Evolution API| B[Webhook Controller]
    B --> C[Lead Ingestion Use Case]
    C --> D[PostgreSQL]
    C --> E[Redis Streams]

    E --> F[Agent Orchestrator]
    F -->|Score 0-40| G[Qualifier Agent]
    F -->|Score 40-70| H[Nurturer Agent]
    F -->|Score 70+| I[Closer Agent]

    G --> J[Prompt Builder]
    H --> J
    I --> J

    J -->|RAG Query| K[pgvector Knowledge Base]
    J -->|Generate| L[Claude Haiku]
    L -->|Response| A

    M[Follow-Up Job] -->|24h Timer| E
    N[Knowledge Ingestion] -->|Embeddings| K
```

## Arquitetura de Software

O projeto segue **Hexagonal Architecture** (Ports & Adapters):

```
src/main/java/
  domain/          # Entidades e regras de negocio
  application/     # Use cases e orquestracao
  port/            # Interfaces (in/out)
  infrastructure/  # Configuracao Spring
  adapter/
    in/            # Controllers, webhooks
    out/           # Repositorios, APIs externas
```

## Features Principais

### Sistema Multi-Agente
- **Qualifier** (score 0-40): Identifica necessidade, coleta informacoes basicas
- **Nurturer** (score 40-70): Aprofunda relacionamento, apresenta produto com contexto
- **Closer** (score 70+): Conduz para fechamento com tecnicas de vendas

### RAG (Retrieval-Augmented Generation)
- Base de conhecimento com embeddings via pgvector
- Ingestao de documentos de produto, FAQ, objecoes e scripts de venda
- Busca semantica para contexto relevante em cada resposta

### Processamento Assincrono
- Redis Streams para desacoplamento entre recebimento e processamento
- Virtual Threads (Java 21) para I/O eficiente sem thread pool bloqueante
- Follow-up automatico apos 24h sem resposta (max 2 tentativas)

### Monitoramento
- Dashboard de metricas via API REST
- Tracking de custo por conversa (~R$0.40/lead com Haiku)
- Contagem de tokens por interacao

## Documentacao

O projeto conta com **12 Architecture Decision Records (ADRs)** documentando decisoes como:
- Escolha de Virtual Threads vs WebFlux
- pgvector vs servico externo de embeddings
- Redis Streams vs RabbitMQ
- Estrategia de scoring multi-agente
- Modelo de custo (Haiku vs Sonnet)

## Resultados

- Resposta automatica em < 60 segundos
- Custo estimado de ~R$0.40 por lead qualificado
- Arquitetura preparada para multi-tenant
- 66 classes Java com separacao limpa de responsabilidades
- 100% das decisoes arquiteturais documentadas em ADRs
