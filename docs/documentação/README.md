# Dicionário de Dados Completo — Central de Inteligência Jurídica

> Mapeamento **exaustivo** de todos os dados que circulam no sistema: **entrada**, **saída** e
> **processamento intermediário** — incluindo dados **transientes** que "se perdem" na própria
> classe (variáveis locais, valores computados e descartados). Análise feita **script por script**,
> com rastreabilidade por `arquivo:linha`.

## Escopo e método

Esta documentação foi produzida a partir da leitura direta do código-fonte de **todos os módulos**
do repositório. Cada dado é classificado e rastreado até seu arquivo de origem.

### Linguagens presentes no repositório

O pedido mencionava Rust, Python, TypeScript e HTML. A varredura recursiva encontrou:

| Linguagem | Situação | Cobertura nesta documentação |
|---|---|---|
| **Python** (401 `.py`) | Backend completo | ✅ Documentos 01–06, 08 |
| **JavaScript / JSX** (33 `.jsx` + 12 `.js`) | SPA React 18 + Vite | ✅ Documento 07 |
| **HTML** (7 `.html`) | Consoles estáticos servidos pelo FastAPI | ✅ Documento 08 (§ Served HTML) |
| **YAML** (179) | Configuração que dirige comportamento em runtime | ✅ Documento 08 |
| **Rust** (`.rs`) | ❌ **Inexistente** no repositório | — (nada a mapear) |
| **TypeScript** (`.ts/.tsx`) | ❌ **Inexistente** — o frontend é JS puro | — (nada a mapear) |

> Rust e TypeScript **não existem** neste repositório; portanto não há dados a mapear nessas
> linguagens. Todo dado que circula transita por Python (backend), JavaScript/JSX (frontend),
> HTML (consoles) e YAML (configuração).

### Classificação de cada dado

| Classe | Significado |
|---|---|
| **entrada** | Dado que entra no módulo/sistema (body HTTP, param, env var, arquivo, resposta externa, input de usuário) |
| **saída** | Dado retornado ao chamador (response, arquivo gerado, mensagem, registro persistido devolvido) |
| **intermediário** | Dado computado e **propagado adiante** para outra etapa |
| **transiente** | Dado local/efêmero, computado e **descartado** dentro da própria classe/função (o "dado que se perde") |
| **persistido** | Dado gravado em Postgres/Redis/ChromaDB/S3/arquivo/memória de processo |

## Índice dos documentos

| # | Documento | Cobre |
|---|---|---|
| 00 | [Catálogo Global](00-catalogo-global.md) | Dados transversais: env vars (consolidado), claims JWT, `correlation_id`, tipos de PII, enums globais, ciclo de vida da PII (LGPD), fluxos cross-module |
| 01 | [API REST / GraphQL / WS / SSE](01-api-rest-graphql.md) | Todo endpoint: params, body, headers, response, claims, env vars — camada `src/api/` |
| 02 | [Agentes e Orquestração](02-agentes-orquestracao.md) | Task dicts, intents, propostas, consenso, planos, raciocínio CoT, resultados de agentes |
| 03 | [HITL, Autonomia, Segurança e Treino](03-hitl-autonomia-seguranca.md) | Fila HITL, trust scores, PII, guardrails, circuit breaker, sandbox, treino, módulos/slots |
| 04 | [Integrações, Memória e Perfis](04-integracoes-memoria.md) | Identificadores, adapters, risco, e-CAC, vault, VectorMemory/RAG, DATASUS/saúde, perfis |
| 05 | [Fiscal — SPED / Apuração / PER-DCOMP](05-fiscal-sped.md) | Registros SPED (campos por bloco), apuração, reconciliação, PER/DCOMP, retificação, peças, contratos |
| 06 | [Infraestrutura e Persistência](06-infra-persistencia.md) | Cache, ledger, métricas Prometheus, modelo ORM (colunas), A2A/MCP, serviços externos, workers, storage |
| 07 | [Frontend SPA (React)](07-frontend-spa.md) | Estado, store, localStorage/JWT, payloads de API por tela, WebSocket, SSE, formulários |
| 08 | [Configuração, Migrações e HTML](08-configuracao-yaml.md) | YAML (routing/governance/personas/regras fiscais/risco), migrações Alembic (colunas), catálogo de env vars, HTML servido |

## Legenda de relações de fluxo

Na coluna **Fluxo (de → para)**, a seta indica a origem e o destino do dado. Exemplos:
- `request.task_description → InputSanitizer → supervisor_agent.process_task → response.supervisor_result`
- `identificador bruto → audit_hash (SHA-256) → DecisionLedger` (PII nunca persiste em claro)

## Princípios de dados observados (transversais)

1. **PII nunca persiste em claro.** Identificadores viram `mask_identifier` (exibição) e `audit_hash`
   SHA-256 (auditoria). Textos de publicações e memória vetorial passam por `redact_pii` antes de gravar.
2. **Valores monetários fiscais** são armazenados como `String` no ORM para preservar precisão decimal.
3. **CNPJ/documentos** só são persistidos **mascarados** (`cnpj_masked`).
4. **Erros nunca vazam `str(exc)`** ao cliente (CWE-209) — apenas um `correlation_id` de referência.
5. **Contratos de resposta frouxos:** o frontend lê múltiplos aliases de campo defensivamente
   (ex.: `severidade || sev`, `protocolo || protocol || id`).

---

*Documentação gerada por análise script-por-script. Para diagramas de classes/sequência ver
[`../UML_ANALYSIS.md`](../UML_ANALYSIS.md); para arquitetura ver
[`../ARQUITETURA_COMPLETA.md`](../ARQUITETURA_COMPLETA.md).*
