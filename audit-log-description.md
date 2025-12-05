# Recuperação de Logs de Auditoria com Filtros

## Visão Geral

Endpoint para recuperar o histórico de alterações (audit log) de um objeto específico no sistema, identificado pela combinação de tabela e ID do registro. A funcionalidade permite consultar todas as modificações realizadas em um recurso específico, facilitando rastreabilidade e auditoria de dados.

## Controle de Acesso

- **Permissão Requerida**: `ReadChangesToNonUser`
- A permissão garante que apenas usuários autorizados possam acessar logs de auditoria de objetos que não pertencem ao próprio usuário

## Funcionalidades de Filtragem

O endpoint suporta filtros avançados para refinar os resultados da consulta:

### 1. Filtro por Usuário
- Permite filtrar alterações realizadas por um usuário específico
- Útil para rastrear ações de um usuário em particular

### 2. Filtro por Tipo de Ação
- Filtra alterações por tipo de operação (CREATE, UPDATE, DELETE, etc.)
- Facilita identificar operações específicas no histórico

### 3. Filtro por Intervalo de Datas
- Permite definir um período específico para consulta
- Suporta filtros por data inicial e/ou data final
- Útil para análises temporais e relatórios periódicos

## Casos de Uso

- **Auditoria de Dados**: Rastrear todas as alterações em um registro específico
- **Conformidade**: Atender requisitos de compliance e rastreabilidade
- **Debugging**: Identificar quando e por quem uma alteração foi realizada
- **Análise Temporal**: Entender a evolução de um objeto ao longo do tempo
- **Relatórios**: Gerar relatórios de auditoria com filtros específicos

## Exemplo de Uso

```http
GET /api/audit-logs/{table}/{recordId}?userId=123&actionType=UPDATE&startDate=2024-01-01&endDate=2024-12-31
```

## Resposta Esperada

Retorna uma lista paginada de alterações com informações detalhadas sobre:
- Usuário que realizou a alteração
- Tipo de ação executada
- Data e hora da alteração
- Valores anteriores e novos (quando aplicável)
- Metadados adicionais da operação
