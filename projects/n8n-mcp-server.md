# MCP Server para n8n

## Visao Geral

Servidor Model Context Protocol (MCP) que fornece controle programatico sobre instancias n8n. Permite gerenciamento completo de workflows, monitoramento de execucoes e listagem de credenciais atraves de uma interface padronizada.

## Problema Resolvido

Gerenciar multiplas instancias n8n manualmente pelo UI e ineficiente e propenso a erros. Este servidor MCP permite que agentes de IA e ferramentas de CI/CD interajam diretamente com n8n, automatizando deploy de workflows, monitoramento e troubleshooting.

## Stack Tecnica

| Categoria | Tecnologia |
|-----------|-----------|
| Runtime | Node.js |
| Protocolo | MCP SDK |
| API | n8n REST API v1 |
| Auth | API Key |
| Config | Environment variables |

## Ferramentas Disponiveis (12)

### Workflows (7 ferramentas)
| Ferramenta | Descricao |
|-----------|-----------|
| `list_workflows` | Lista todos os workflows com filtro por status |
| `get_workflow` | Retorna detalhes completos de um workflow |
| `create_workflow` | Cria workflow a partir de definicao de nodes e connections |
| `update_workflow` | Atualiza workflow existente |
| `delete_workflow` | Remove workflow por ID |
| `activate_workflow` | Ativa workflow para processar triggers |
| `deactivate_workflow` | Desativa workflow |

### Execucoes (3 ferramentas)
| Ferramenta | Descricao |
|-----------|-----------|
| `list_executions` | Lista execucoes com filtro por status e workflow |
| `get_execution` | Retorna detalhes de execucao incluindo dados de erro |
| `delete_execution` | Remove registro de execucao |

### Credenciais (1 ferramenta)
| Ferramenta | Descricao |
|-----------|-----------|
| `list_credentials` | Lista credenciais disponiveis (sem expor secrets) |

## Impacto

- Gerenciamento programatico de 3 instancias n8n em producao
- Integracao com agentes Claude Code para desenvolvimento assistido
- Reducao de tempo de deploy e troubleshooting de workflows
