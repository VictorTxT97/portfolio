# Ruptura — Plataforma de Automacao CRM

## Visao Geral

Sistema completo de automacao de vendas para empresa de educacao digital. Integra multiplas fontes de captacao de leads em um funil unificado no Kommo CRM, com distribuicao automatica, qualificacao por IA e follow-up automatizado.

## Problema Resolvido

O cliente recebia leads de 4+ fontes diferentes (formularios, quizzes, telefone, pagamentos) sem integracao. Vendedores perdiam leads, nao havia follow-up sistematizado e a gestao nao tinha visibilidade do funil. O sistema automatizou todo o fluxo desde a captacao ate o acompanhamento pos-venda.

## Stack Tecnica

| Categoria | Tecnologia |
|-----------|-----------|
| Orquestracao | n8n v2.4.8 (self-hosted) |
| Banco de Dados | PostgreSQL v16 |
| CRM | Kommo CRM (API v4, OAuth2) |
| IA | Claude AI (Anthropic) |
| Telefonia | Net2Phone / Netfone |
| Formularios | TypeForm, Wix |
| Pagamentos | Assiny |
| Monitoramento | Health checks, Error handler com IA |

## Arquitetura

```mermaid
graph TD
    A[TypeForm] -->|Webhook| D[n8n Orchestrator]
    B[Wix Quiz] -->|Progressive Webhooks| D
    C[Net2Phone] -->|Call Events| D
    E[Assiny] -->|Payment Events| D

    D -->|Lead Creation| F[Kommo CRM]
    D -->|State Management| G[PostgreSQL]
    D -->|Qualification| H[Claude AI]

    F -->|Status Changes| D
    G -->|Follow-up Triggers| D
    H -->|Score + Analysis| G

    D -->|Alerts| I[Error Handler]
    D -->|Reports| J[Discord/Relatorio]
```

## Workflows em Producao

### Captacao de Leads (4 workflows)
- **Pop Up v2** — Captura leads de formularios popup do site, cria contato no Kommo com tags e distribuicao round-robin
- **Assiny v2** — Processa eventos de pagamento (compra aprovada, PIX gerado, carrinho abandonado, boleto) e cria/atualiza leads no CRM
- **Kommo Status** — Reage a mudancas de status no pipeline do CRM, disparando acoes automaticas
- **Quiz Wix** — Acumula ~20 webhooks progressivos do quiz Wix em uma unica entrada atomica via PostgreSQL UPSERT

### Telefonia (2 workflows)
- Integracao click-to-call com widget customizado no Kommo
- Registro automatico de chamadas no historico do lead

### Operacao & Monitoramento (3 workflows)
- **Error Handler** — Captura erros de qualquer workflow, analisa com Claude AI e notifica via Discord
- **Health Check** — Monitora saude de todos os workflows a cada 30 minutos
- **Relatorio** — Gera relatorio diario de metricas do funil e envia para Discord

## Destaques Tecnicos

- **Progressive Webhook Pattern**: Quiz Wix envia ~20 webhooks em ~27 segundos. Implementei um pattern de acumulacao com PostgreSQL UPSERT que consolida todas as respostas em um registro unico antes de criar o lead
- **Atomic State Management**: Claims atomicos para processar leads concorrentes sem duplicacao
- **Round-Robin Inteligente**: Distribuicao de leads entre vendedores com regras por fonte e tipo de evento
- **Error Recovery com IA**: Error handler analisa erros com Claude AI e sugere correcoes automaticamente

## Resultados

- 28 workflows em producao estavel
- 5 vendedores atendidos com distribuicao automatica
- 4+ fontes de leads unificadas em pipeline unico
- Follow-up automatizado reduzindo perda de leads
- Monitoramento 24/7 com alertas em tempo real
