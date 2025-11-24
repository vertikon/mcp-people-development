# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-people-development.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-people-development.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-people-development.state.mcp.create` - Criação de novo MCP
- `mcp-people-development.state.mcp.update` - Atualização de MCP existente
- `mcp-people-development.state.mcp.delete` - Exclusão de MCP
- `mcp-people-development.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-people-development.state.events.>` - Todos os eventos de estado
- `mcp-people-development.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-people-development.state.events.template` - Eventos relacionados a templates
- `mcp-people-development.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-people-development.state.cache.invalidate` - Invalidação de cache
- `mcp-people-development.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-people-development.mcp.generate` - Geração de projeto MCP
- `mcp-people-development.mcp.validate` - Validação de projeto MCP
- `mcp-people-development.mcp.deploy` - Deploy de projeto MCP
- `mcp-people-development.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-people-development.mcp.handlers.>` - Todos os handlers MCP
- `mcp-people-development.mcp.handlers.tools` - Handlers de tools
- `mcp-people-development.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-people-development.ai.chat` - Requisições de chat
- `mcp-people-development.ai.rag` - Operações de RAG
- `mcp-people-development.ai.memory` - Operações de memória
- `mcp-people-development.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-people-development.ai.models.>` - Operações com modelos
- `mcp-people-development.ai.models.load` - Carregamento de modelo
- `mcp-people-development.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-people-development.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-people-development.infrastructure.storage.>` - Operações de storage
- `mcp-people-development.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-people-development.services.orchestration.>` - Operações de orquestração
- `mcp-people-development.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-people-development.monitoring.metrics.>` - Publicação de métricas
- `mcp-people-development.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-people-development.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-people-development.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-people-development.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-people-development.<componente>.<evento>` ou `mcp-people-development.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-people-development-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-people-development.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-people-development.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-people-development.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-people-development.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

