# OnBeach — Automacao Multi-Agente com IA

## Visao Geral

Plataforma de automacao para consultoria de saude e fitness. Combina workflows n8n com agentes Claude AI para automatizar anamnese (avaliacao de saude), suporte ao cliente, onboarding e recuperacao de vendas abandonadas.

## Problema Resolvido

A consultoria realizava avaliacoes de saude e onboarding manualmente, gerando gargalo no atendimento. O sistema automatiza a coleta e analise de dados de saude com pipeline de 4 agentes IA, gera PDFs personalizados e conduz o cliente pelo onboarding sem intervencao humana.

## Stack Tecnica

| Categoria | Tecnologia |
|-----------|-----------|
| Orquestracao | n8n |
| IA | Claude AI (multi-agent chains) |
| CRM | Kommo CRM |
| Analytics | BigQuery |
| Documentos | PDF/HTML Generation |
| Pagamentos | PIX, Boleto tracking |

## Arquitetura

```mermaid
graph LR
    A[Cliente] -->|Formulario| B[n8n Webhook]

    subgraph Pipeline Anamnese - 4 Agentes
        C[Agent 1: Avaliacao Inicial]
        D[Agent 2: Recomendacoes de Treino]
        E[Agent 3: Geracao HTML/PDF]
        F[Agent 4: Revisao Final]
        C --> D --> E --> F
    end

    B --> C
    F -->|PDF| G[Email/WhatsApp]
    F -->|Dados| H[BigQuery]

    I[Carrinho Abandonado] -->|Webhook| J[Recovery Workflow]
    J -->|Mensagem Personalizada| A
```

## Workflows em Producao

### Anamnese — Avaliacao de Saude com IA (2 workflows)
- **V1 — Agente Unico**: Processamento completo em um unico agente Claude
- **V2 — Pipeline 4 Agentes**:
  - Agent 1: Analisa dados do formulario e identifica riscos
  - Agent 2: Gera recomendacoes de treino personalizadas
  - Agent 3: Converte analise em documento HTML/PDF formatado
  - Agent 4: Revisao final e controle de qualidade

### Suporte ao Cliente (2 workflows)
- **Conversacional**: Agente IA que responde perguntas sobre servicos, agendamentos e protocolos
- **Two-Response System**: Sistema de resposta em 2 etapas (resposta imediata + follow-up detalhado)

### Onboarding (2 workflows)
- **Programa Principal**: Fluxo de onboarding automatizado
- **Consultoria Individual**: Fluxo adaptado para consultorias 1-a-1

### Recuperacao de Vendas (2 workflows)
- **Carrinho Abandonado**: Detecta abandono e envia sequencia de recuperacao personalizada
- **PIX Recovery**: Monitora PIX gerados nao pagos via BigQuery e reenvia lembrete

## Destaques Tecnicos

- **Multi-Agent Pipeline**: Pipeline sequencial de 4 agentes onde cada um recebe o output do anterior
- **Prompt Engineering Avancado**: 3 arquivos de prompts dedicados com instrucoes detalhadas
- **BigQuery Analytics**: Integracao para tracking de conversoes e metricas de recuperacao
- **PDF Generation**: Geracao dinamica de documentos personalizados a partir de output de IA

## Resultados

- 8 workflows em producao estavel
- Anamnese automatizada de minutos para segundos
- Suporte 24/7 sem equipe dedicada
- Recuperacao ativa de vendas abandonadas com tracking de pagamentos
