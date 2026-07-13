# Análise UML Completa — Central de Inteligência Jurídica

> Documentação UML abrangente do sistema, orientada a **arquitetura e refatoramento**.
> Todos os diagramas usam **Mermaid** (renderizam nativamente no GitHub). Os nomes de
> classes/módulos são **case-sensitive e fiéis ao código**. Cada entidade indica seu
> **arquivo-fonte** para rastreabilidade.

---

## 0. Nota de Escopo e Stack Real

O prompt original pressupunha um repositório **multi-linguagem (Python + Rust + TypeScript)**.
A varredura recursiva do repositório encontrou uma realidade diferente, que esta análise
documenta fielmente:

| Linguagem | Arquivos | Situação |
|---|---|---|
| **Python** | **401 `.py`** | Backend inteiro (FastAPI + núcleo multiagente + fiscal + integrações) |
| **JavaScript / JSX** | **33 `.jsx` + 12 `.js`** | SPA React 18 + Vite (`frontend/`) |
| **Rust** (`.rs`) | **0** | ❌ Não existe no repositório |
| **TypeScript** (`.ts/.tsx/.d.ts`) | **0** | ❌ Não existe — o frontend é **JavaScript puro**, não TS |
| YAML | 179 | Configuração (routing, governance, personas, regras fiscais, monitoring) |

**Justificativa das ausências (checklist do prompt):**
- **Rust:** não há crates nem `Cargo.toml`. Nenhum diagrama específico de *ownership/traits*
  é aplicável. Onde o prompt pedia atenção a `Arc/Rc/Mutex`, o equivalente Python
  (concorrência) aparece via `asyncio`, `threading.RLock` (em `CircuitBreaker`, `CacheManager`)
  e `asyncio.Semaphore` (em `ParallelResourceManager`) — modelados nos diagramas de atividades.
- **TypeScript:** o `frontend/package.json` declara apenas `react`/`react-dom` (sem `typescript`).
  A atenção a *interfaces compartilhadas front↔back* do prompt se materializa aqui como
  **contratos implícitos** (schemas Pydantic no back, JSON no front) — mapeados na §4 (Componentes)
  e §6 (Sequência). Não há geração de código/DTO compartilhado; o "contrato" é a superfície REST/GraphQL.

**Entidades transversais entre linguagens (Python ↔ JS):** o contrato é a fronteira HTTP.
Os DTOs Pydantic de `src/api/schemas/` e os tipos GraphQL de `src/api/intelligence_graphql/types.py`
são serializados para JSON e consumidos, sem tipagem estática, por `frontend/src/api/client.js`.
O sistema de **módulos/slots** (`src/modules/` ↔ `frontend/src/hooks/useSlots.js`) é o único
contrato *dinâmico* compartilhado (via SSE).

---

## Índice

1. [Mapeamento Estrutural (Top-down)](#1-mapeamento-estrutural-top-down)
2. [Diagrama de Casos de Uso](#2-diagrama-de-casos-de-uso)
3. [Diagrama de Pacotes](#3-diagrama-de-pacotes)
4. [Diagrama de Componentes](#4-diagrama-de-componentes)
5. [Diagramas de Classes (por camada)](#5-diagramas-de-classes-por-camada)
   - 5.1 [Núcleo de Agentes e Hierarquias](#51-núcleo-de-agentes-e-hierarquias)
   - 5.2 [Orquestração, Consenso, Planejamento](#52-orquestração-consenso-planejamento-e-avaliação)
   - 5.3 [HITL e Autonomia Progressiva](#53-hitl-e-autonomia-progressiva)
   - 5.4 [Integrações Jurídicas (Due Diligence 360°)](#54-integrações-jurídicas--due-diligence-360)
   - 5.5 [Subsistema Fiscal (SPED / PER-DCOMP)](#55-subsistema-fiscal--sped--perdcomp)
   - 5.6 [Infraestrutura Transversal](#56-infraestrutura-transversal-resiliência-cache-auditoria)
   - 5.7 [Protocolos A2A / MCP](#57-protocolos-a2a--mcp)
   - 5.8 [Camada de API e Segurança](#58-camada-de-api-fastapi--segurança)
   - 5.9 [Modelo de Dados (ORM)](#59-modelo-de-dados-persistência-sqlalchemy)
   - 5.10 [Frontend SPA (React)](#510-frontend-spa-react)
6. [Diagramas de Sequência](#6-diagramas-de-sequência)
7. [Diagramas de Atividades](#7-diagramas-de-atividades)
8. [Diagrama de Implantação](#8-diagrama-de-implantação-deployment)
9. [Análise Crítica: Coesão, Acoplamento e Refatoramento](#9-análise-crítica-coesão-acoplamento-e-oportunidades-de-refatoramento)

### Legenda de Notações (usada em todos os diagramas)

| Notação | Significado |
|---|---|
| `«entity»` | Entidade de domínio (dado persistente / de negócio) |
| `«value-object»` / `«dto»` | Objeto imutável de valor / transporte de dados |
| `«service»` | Serviço sem estado de domínio (lógica de aplicação) |
| `«controller»` | Ponto de entrada (endpoint/handler) |
| `«orchestrator»` | Coordena múltiplos componentes/agentes |
| `«agent»` | Agente autônomo (executa tarefa cognitiva) |
| `«repository»` | Abstração de persistência |
| `«adapter»` / `«gateway»` | Fronteira com sistema externo |
| `«factory»` | Construção de objetos |
| `«strategy»` | Comportamento intercambiável (função/regra plugável) |
| `«policy»` | Regra de governança/autorização |
| Relações | `▷` herança/implementação · `◆` composição · `◇` agregação · `→` associação · `⇢` dependência |

---

## 1. Mapeamento Estrutural (Top-down)

### 1.1 Fronteiras de sistema

```mermaid
flowchart LR
    subgraph FE["🌐 Frontend — JavaScript / React 18 + Vite"]
        SPA["SPA (frontend/src)<br/>build → src/api/static/spa"]
    end
    subgraph BE["🐍 Backend — Python 3.11 / FastAPI"]
        API["Camada API<br/>REST + WS + SSE + GraphQL"]
        NUC["Núcleo Multiagente"]
        FIS["Subsistema Fiscal"]
        INT["Integrações Jurídicas"]
    end
    subgraph EXT["🔌 Sistemas Externos"]
        CNJ["CNJ DataJud"]
        CAM["Câmara dos Deputados"]
        RF["Receita/BrasilAPI · TSE"]
        ECAC["e-CAC (SOAP)"]
        LLM["OpenAI / Ollama"]
    end
    subgraph DATA["🗄️ Estado"]
        PG[("PostgreSQL")]
        RD[("Redis")]
        CH[("ChromaDB")]
        S3[("MinIO/S3")]
    end

    SPA -- "REST /api/v1 (JSON+JWT)" --> API
    SPA -- "WebSocket /hitl/ws" --> API
    SPA -- "SSE /slots/stream" --> API
    SPA -- "GraphQL /intelligence/graphql" --> API
    API --> NUC & FIS & INT
    NUC --> LLM
    INT --> CNJ & CAM & RF
    FIS --> ECAC
    NUC --> RD & CH
    FIS --> PG & S3
    API --> PG & RD
```

**Fronteira Python↔JavaScript:** existe **um único processo servidor** (FastAPI/uvicorn). A SPA é
compilada (`vite build`) para estáticos **versionados** em `src/api/static/spa/` e servida pelo
próprio FastAPI em `/app` (mesma origem → sem CORS em produção). Toda comunicação é HTTP: REST
(maioria), **WebSocket** (fila HITL em tempo real), **SSE** (mudanças de módulos/slots) e
**GraphQL** (apenas a investigação 360°).

### 1.2 Mapa de diretórios × responsabilidade × linguagem

| Diretório | Responsabilidade | Linguagem | Nº `.py` |
|---|---|---|---|
| `src/api/` | FastAPI: ~30 routers, auth/RBAC, middleware, GraphQL, SPA | Python | 49 |
| `src/agents/` | Agentes (Supervisor, Tribunal, Architect, squad, Fiscal, Intelligence) | Python | 16 |
| `src/orchestration/` + `src/orchestrator.py` | `UnifiedOrchestrator`, `AgentOrchestrator` | Python | 2 |
| `src/consensus/` | `WeightedConsensusEngine` | Python | 2 |
| `src/planning/` `src/evaluation/` `src/parallel/` `src/chains/` | Planejamento, avaliação contínua, paralelismo, cadeias resilientes | Python | 14 |
| `src/hitl/` | Fila HITL + Autonomia Progressiva | Python | 3 |
| `src/routing/` | Classificação de intenção + roteamento adaptativo | Python | 4 |
| `src/integrations/` | Adapters de fontes jurídicas + orquestrador de investigação + e-CAC | Python | 26 |
| `src/fiscal/` | Parsers SPED, regras, apuração, PER/DCOMP, writer | Python | 28 |
| `src/governance/` `src/safety/` | Política de fontes (CJ-001), PII, guardrails | Python | 6 |
| `src/protocols/` | A2A, MCP (AgentCard/Registry), SafetyProtocol | Python | 7 |
| `src/memory/` `src/rag/` | VectorMemory (ChromaDB), RAG, chunking | Python | 7 |
| `src/db/` | SQLAlchemy 2 (async+sync), modelos ORM | Python | 5 |
| `src/utils/` | Cache, CircuitBreaker→Ledger, métricas, sanitização | Python | 14 |
| `src/services/` | Clientes HTTP externos (DataJud, Câmara, Ollama) | Python | 7 |
| `src/workers/` | Celery (jobs assíncronos SPED) | Python | 3 |
| `src/documents/` `src/contracts/` | Geração de peças + análise de contratos | Python | 9 |
| `src/datasus/` `src/saude/` `src/profiles/` `src/modules/` `src/storage/` | Pipeline SIH-RD, perfis, plugins de módulos, S3 | Python | 19 |
| `frontend/src/` | SPA React (screens, api client, hooks, componentes) | JS/JSX | 33 jsx |

### 1.3 Dependências externas (extraídas dos arquivos de gerenciamento)

**Python (`requirements.txt`):** `fastapi==0.111`, `uvicorn`, `httpx`, `tenacity` (retry),
`sqlalchemy[asyncio]>=2`, `asyncpg`, `psycopg2-binary`, `alembic`, `redis==4.6`,
`prometheus-client`, `PyJWT`, `cryptography` (Fernet), `pydantic>=2.9,<2.10`, `pydantic-settings`,
`PyYAML`, `chromadb==0.4.18`, `sentence-transformers`, `numpy<2`, `ollama`, `openai>=1.30`,
`strawberry-graphql[fastapi]` (GraphQL), `celery[redis]`, `boto3` (S3/MinIO),
`python-multipart` + `defusedxml` + `pypdf` (upload seguro), `polars` + `dbfread` (DATASUS).

**Frontend (`frontend/package.json`):** runtime só `react@18.3` + `react-dom`; dev `vite@5.4`,
`@vitejs/plugin-react`, `vitest`, `eslint`. **Sem** router, sem store lib, sem TypeScript.

**Achado de arquitetura:** a política de pino do Pydantic (`<2.10`) e do `httpx` (`<0.28`) é
ditada por conflitos entre `strawberry-graphql`, `ollama` e `openai` — um ponto de fragilidade de
dependências documentado no próprio arquivo.

---

## 2. Diagrama de Casos de Uso

**Objetivo:** identificar atores e funcionalidades de negócio de alto nível.
**Escopo:** toda a plataforma. Atores derivados de `src/api/rbac.py` (`Role`) e das fontes externas.

```mermaid
flowchart TB
    Adv(["👤 Advogado / Consulente<br/>(READONLY / OPERATOR)"])
    Op(["👤 Operador HITL<br/>(OPERATOR)"])
    Aud(["👤 Auditor / Compliance<br/>(AUDITOR)"])
    Adm(["👤 Administrador<br/>(ADMIN)"])
    Contrib(["🏢 Contribuinte / Cliente"])
    LLMx(["🤖 LLM (OpenAI/Ollama)"])
    Trib(["🏛️ Tribunais / CNJ / Câmara"])
    ECACx(["🏛️ e-CAC (Receita)"])

    subgraph Consulta["Espaço de Trabalho"]
        UC1(["Consultar processo (CNJ)"])
        UC2(["Pesquisar jurisprudência"])
        UC3(["Analisar cenário legislativo"])
        UC4(["Assistente (tarefa em linguagem natural)"])
        UC5(["Investigação 360° (Due Diligence)"])
        UC6(["Gerenciar perfil / clientes (LGPD)"])
    end
    subgraph Fiscal["Módulo Fiscal"]
        UC7(["Enviar/processar SPED"])
        UC8(["Apurar tributos (ICMS/PIS/COFINS)"])
        UC9(["Gerar/validar PER/DCOMP"])
        UC10(["Retificar escrituração"])
        UC11(["Transmitir ao e-CAC"])
    end
    subgraph Admin["Administração"]
        UC12(["Aprovar/Rejeitar ações (HITL)"])
        UC13(["Auditar Ledger de decisões"])
        UC14(["Configurar autonomia (DMN)"])
        UC15(["Treinar agentes / A-B test"])
        UC16(["Gerir credenciais (Vault)"])
        UC17(["Descobrir agentes (MCP)"])
    end

    Adv --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6
    Op --> UC12 & UC7 & UC8 & UC9 & UC10 & UC11
    Aud --> UC13 & UC5
    Adm --> UC14 & UC15 & UC16 & UC17 & UC12

    UC4 -. "«include»" .-> UC12
    UC5 -. "«include»" .-> UC12
    UC5 -. "«extend» (risco≥70)" .-> UC12
    UC9 -. "«include»" .-> UC12
    UC4 -. "«include»" .-> UC2
    UC5 --> Contrib
    UC4 & UC3 -. "«include»" .-> LLMx
    UC1 & UC2 & UC5 --> Trib
    UC11 --> ECACx
```

**Notas de design:**
- O gate **HITL** (`UC12`) é `«include»` de vários fluxos e `«extend»` da investigação 360°
  quando `risk_score ≥ 70` (limiar em `RiskEngine`) — o núcleo do padrão *Human-in-the-Loop*.
- A autorização é **por permissão** (`recurso:ação`), não por ator rígido; um `ADMIN` acumula as
  permissões de `OPERATOR`+`AUDITOR`. O ator "Contribuinte" é passivo (objeto da investigação).
- **Ponto de atenção:** `routes/retificacao.py` documenta `retificacao:read/write` mas **não
  aplica** a dependência de auth — `UC10` está sem controle de acesso efetivo (ver §9).

---

## 3. Diagrama de Pacotes

**Objetivo:** organização lógica e dependências direcionadas entre pacotes Python + o pacote JS.
**Escopo:** `src/**` + `frontend/`. Setas = "depende de / importa".

```mermaid
graph TD
    subgraph Apresentacao["Apresentação"]
        frontend["frontend/ (React SPA)"]
        api["src.api (FastAPI, RBAC, GraphQL)"]
    end
    subgraph Aplicacao["Aplicação / Orquestração"]
        agents["src.agents"]
        orchestration["src.orchestration"]
        consensus["src.consensus"]
        planning["src.planning"]
        evaluation["src.evaluation"]
        hitl["src.hitl"]
        routing["src.routing"]
        training["src.training"]
    end
    subgraph Dominio["Domínio"]
        fiscal["src.fiscal"]
        integrations["src.integrations"]
        documents["src.documents"]
        contracts["src.contracts"]
        profiles["src.profiles"]
        governance["src.governance"]
    end
    subgraph Infra["Infraestrutura"]
        protocols["src.protocols (A2A/MCP)"]
        memory["src.memory + src.rag"]
        db["src.db (ORM)"]
        utils["src.utils (cache/CB/ledger)"]
        services["src.services (HTTP ext.)"]
        safety["src.safety"]
        storage["src.storage"]
        workers["src.workers (Celery)"]
        modules["src.modules"]
    end

    frontend -->|HTTP| api
    api --> agents & orchestration & hitl & routing & integrations & fiscal & profiles & modules & training
    api --> db & utils & protocols
    agents --> routing & consensus & protocols & memory & safety & utils
    agents --> integrations
    orchestration --> agents & planning & consensus & evaluation & hitl
    hitl --> utils
    routing --> services
    integrations --> governance & utils & db & storage & safety
    fiscal --> db & utils & storage & workers & integrations
    fiscal --> documents
    contracts --> documents
    documents --> hitl
    workers --> fiscal & storage & db
    memory --> safety
    training --> evaluation & routing & utils
    profiles --> memory & utils
```

**Notas de design:**
- Estratificação **em camadas** clara (Apresentação → Aplicação → Domínio → Infra), com poucas
  violações. `src.utils` e `src.db` são "sorvedouros" saudáveis (só recebem setas).
- **Acoplamento de atenção:** `src.agents → src.integrations` cria uma dependência da camada de
  agentes para o domínio de integrações (via `FiscalAgent`/`IntelligenceAgent`), resolvida com
  *lazy import* para evitar ciclos. `src.documents → src.hitl` idem.
- `src.modules` é o **seam de plugin**: manifestos declarativos que a API expõe como slots ao
  frontend, permitindo estender navegação sem recompilar a SPA.

---

## 4. Diagrama de Componentes

**Objetivo:** componentes executáveis e suas interfaces de comunicação (HTTP/WS/SSE/GraphQL/Redis/SOAP).
**Escopo:** runtime completo.

```mermaid
flowchart TB
    SPA["🖥️ SPA React<br/>«component»"]

    subgraph FastAPI["⚙️ Processo FastAPI (uvicorn) — «container»"]
        direction TB
        MW["Middleware<br/>(RequestContext→SecurityHeaders→CORS)"]
        REST["REST Routers /api/v1/*<br/>«controller»"]
        GQL["GraphQL Router<br/>(Strawberry)"]
        WS["WebSocket /hitl/ws"]
        SSEc["SSE /slots/stream"]
        AUTH["AuthManager + RBAC<br/>«policy»"]

        SUP["SupervisorAgent<br/>«orchestrator»"]
        UNI["UnifiedOrchestrator<br/>«orchestrator»"]
        IORCH["IntelligenceOrchestrator<br/>«orchestrator»"]
        HQ["HITLQueue + Autonomy<br/>«service»"]
        REG["AgentRegistry (MCP)<br/>«service»"]
        A2A["A2AChannel<br/>«gateway»"]
        FISCSVC["Fiscal services<br/>(apuração/PER-DCOMP/writer)"]
        CB["CircuitBreaker + CacheManager<br/>«service»"]
        LEDG["DecisionLedger<br/>«repository»"]
        VMEM["VectorMemory<br/>«repository»"]
    end

    subgraph Workers["⚙️ Celery Worker — «container»"]
        CELERY["process_sped_file / analyze_document"]
    end

    PG[("PostgreSQL")]
    RD[("Redis")]
    CH[("ChromaDB")]
    S3[("MinIO/S3")]
    PROM[("Prometheus")]
    CNJ["CNJ DataJud"]:::ext
    CAM["Câmara"]:::ext
    RF["Receita/TSE"]:::ext
    ECAC["e-CAC SOAP"]:::ext
    LLME["OpenAI/Ollama"]:::ext

    SPA -->|"HTTPS REST+JWT"| MW --> REST & GQL
    SPA -->|"WSS"| WS
    SPA -->|"SSE"| SSEc
    REST --> AUTH
    REST --> SUP & UNI & HQ & REG & FISCSVC
    GQL --> IORCH
    SUP --> A2A & CB & VMEM & LEDG
    UNI --> HQ
    IORCH --> CB & LEDG
    HQ -->|"push"| WS
    SUP -->|"classify"| LLME
    IORCH --> CNJ & RF
    SUP --> CNJ
    REST -->|"legislativo"| CAM
    FISCSVC -->|"transmitir"| ECAC
    FISCSVC -.->|"delay()"| CELERY
    CELERY --> S3 & PG
    CB --> RD
    A2A --> RD
    VMEM --> CH
    LEDG --> PG
    FastAPI -->|"/metrics"| PROM

    classDef ext fill:#fde,stroke:#a06;
```

**Interfaces de comunicação (contratos de runtime):**

| De | Para | Protocolo | Detalhe |
|---|---|---|---|
| SPA | FastAPI | REST/JSON + `Bearer JWT` | base `/api/v1`, 401→limpa token |
| SPA | HITLQueue | WebSocket | `/api/v1/hitl/ws?token=` (JWT no handshake) |
| SPA | ModuleRegistry | SSE | `/api/v1/slots/stream` (push de mudança de menu) |
| SPA | IntelligenceOrchestrator | GraphQL | `/api/v1/intelligence/graphql` (só investigação) |
| Supervisor↔Tribunal | A2AChannel | Redis pub/sub | fallback in-memory |
| IntelligenceOrchestrator | fontes | HTTP async | protegido por `CircuitBreaker` por-fonte |
| Fiscal | e-CAC | SOAP + cert. A1 | idempotente, `CircuitBreaker` dedicado |
| API | Celery | Redis broker | `process_sped_file.delay()` (fallback síncrono) |

---

## 5. Diagramas de Classes (por camada)

> Divididos por camada para legibilidade, conforme o critério de "quebrar diagramas complexos".

### 5.1 Núcleo de Agentes e Hierarquias

**Objetivo:** as **duas linhagens de agentes** distintas + os agentes standalone (duck-typed).

```mermaid
classDiagram
    class BaseAgent {
        <<abstract·agent>>
        +agent_type: str
        +agent_id: str
        +confidence_threshold: float = 0.7
        +memory: Any
        +execute(task: Dict)* Dict
        +validate_input(task) bool
        +log_decision(decision) Dict
        +attach_memory(memory)
    }
    class AuditorAgent { <<agent>> +validate_results(results) Dict }
    class DeveloperAgent { <<agent>> +react_loop(task) Dict }
    class DesignerAgent { <<agent>> +create_design(task) Dict }
    class OpsAgent { <<agent>> +plan_deployment(task) Dict }
    class ExplorationAgent { <<agent>> +arun(instruction) str }
    class RecoveryAgent { <<agent>> +arun(incident) str }

    class A2ACapable {
        <<mixin·protocol>>
        +a2a_channel: A2AChannel
        +send_to_agent(...)
        +request_from_agent(...)
        +register_handler(...)
    }
    class SupervisorAgent {
        <<orchestrator>>
        +process_task(desc) Dict
        +process_task_advanced(desc) Dict
    }
    class TribunalAgent {
        <<agent>>
        +tribunal_code: str
        +execute_task(task) Dict
        +collaborate_with_tribunal(...)
    }

    class ArchitectAgent { <<agent·strategy>> +reason_with_cot(task) Dict }
    class FiscalAgent { <<agent·service>> +get_fiscal_profile(cnpj) Dict }
    class IntelligenceAgent { <<agent·service>> +investigate(id) Dict }

    class SafeAgentBase {
        <<agent·service>>
        +guardrails: GuardrailSuite
        +execute(task, context) Dict
        +add_capability(...)
    }
    class GuardrailSuite { <<strategy>> +validate_pattern_safety(p) bool }

    BaseAgent <|-- AuditorAgent
    BaseAgent <|-- DeveloperAgent
    BaseAgent <|-- DesignerAgent
    BaseAgent <|-- OpsAgent
    BaseAgent <|-- ExplorationAgent
    BaseAgent <|-- RecoveryAgent
    A2ACapable <|-- SupervisorAgent
    A2ACapable <|-- TribunalAgent
    SafeAgentBase *-- GuardrailSuite
    SupervisorAgent o-- TribunalAgent : active_delegates
    SupervisorAgent o-- ArchitectAgent
```

**Notas de design (rastreabilidade):** `BaseAgent` (`src/agents/base_agent.py`) e `SafeAgentBase`
(`src/core/safe_agent_base.py`) são **duas bases não relacionadas**. `SafeAgentBase` (com guardrails)
é usado **apenas** por `AgentOrchestrator`; os agentes concretos herdam de `BaseAgent` ou do mixin
`A2ACapable`. `ArchitectAgent`, `FiscalAgent` e `IntelligenceAgent` **não herdam de nenhuma base** —
são duck-typed (expõem `execute`/`process_task`). **Ponto de atenção:** três "contratos de agente"
coexistem (ver §9).

### 5.2 Orquestração, Consenso, Planejamento e Avaliação

```mermaid
classDiagram
    class SupervisorAgent {
        <<orchestrator>>
        +consensus_engine: WeightedConsensusEngine
        +intent_classifier: IntentClassifier
        +tribunal_identifier: TribunalIdentifier
        +memory_system: AgentMemorySystem
    }
    class UnifiedOrchestrator {
        <<orchestrator>>
        +planner: AdaptivePlanner
        +consensus: WeightedConsensusEngine
        +autonomy: ProgressiveAutonomyManager
        +evaluator: ContinuousEvaluator
        +agents: Dict~str,Agent~
        +execute_complex_task(task) Dict
    }
    class AgentOrchestrator {
        <<orchestrator>>
        +base_agent: SafeAgentBase
        +rag_tool: RAGTool
        +mcp_server: MCPServer
        +execute_with_monitoring(task) Tuple
    }
    class WeightedConsensusEngine {
        <<service·strategy>>
        +DEFAULT_WEIGHTS: Dict
        +reach_consensus(proposals, type) Dict
        +set_weight(agent, w)
    }
    class AgentVote { <<value-object>> +agent +score +confidence +weight }
    class AdaptivePlanner {
        <<service·factory>>
        +create_adaptive_plan(task) Dict
        +replan_from_point(plan, step, refl) Dict
    }
    class ContinuousEvaluator {
        <<service>>
        +evaluate(agent_type, metrics, ctx) Dict
    }
    class ParallelResourceManager {
        <<service>>
        +execute_parallel_with_limits(tasks) List
    }
    class ResilientPromptChain { <<service>> +execute_with_checkpoints(input) Any }

    UnifiedOrchestrator o-- AdaptivePlanner
    UnifiedOrchestrator o-- WeightedConsensusEngine
    UnifiedOrchestrator o-- ContinuousEvaluator
    UnifiedOrchestrator o-- ParallelResourceManager
    UnifiedOrchestrator o-- ResilientPromptChain
    UnifiedOrchestrator o-- ProgressiveAutonomyManager
    SupervisorAgent o-- WeightedConsensusEngine
    WeightedConsensusEngine ..> AgentVote
    UnifiedOrchestrator ..> SupervisorAgent : DI opcional
```

**Notas de design:** `WeightedConsensusEngine` e `ArchitectAgent` são os **únicos componentes
compartilhados** entre os dois mundos de orquestração (tribunal vs squad). **Débito técnico
sinalizado:** existem **dois** `ContinuousEvaluator` (um é *alias* de `TrajectoryEvaluator` em
`continuous_eval.py`; o "real" async está em `continuous_evaluator.py`) e **dois** `AdaptivePlanner`
(um é *alias* de `AdaptiveReplanner`). Os orquestradores ligam a versão *async* e a *não-aliased*.
Plano/proposta/resultado trafegam como `Dict[str,Any]` não-tipado entre as camadas.

### 5.3 HITL e Autonomia Progressiva

```mermaid
classDiagram
    class ProgressiveAutonomyManager {
        <<manager>>
        +consensus_threshold: float = 0.6
        +trust_full_threshold: float = 0.8
        +trust_supervised_threshold: float = 0.6
        +agent_trust_scores: Dict
        +execute_with_autonomy(agent, action)* Dict
        -_requires_human_review(agent, action, consensus) bool
        -_get_autonomy_level(agent) str
        +update_trust_score(agent, delta) float
    }
    class HITLQueue {
        <<queue>>
        +timeout_seconds: int = 300
        +add_request(agent, action, ctx) HITLRequest
        +wait_for_decision(request_id)* Dict
        +record_decision(id, approved, mods, feedback, op) bool
        +register_websocket_callback(cb)
    }
    class HITLRequest {
        <<entity>>
        +request_id: str
        +agent: str
        +action: Dict
        +status: str «pending|approved|rejected|timeout»
        +decision: Dict
    }
    class HITLStore { <<interface>> +put() +get() +all() +shared: bool }
    class MemoryHITLStore { <<store>> shared=False }
    class RedisHITLStore { <<store>> shared=True }
    class DecisionMetricsCollector { <<metrics>> +record_hitl_request() +update_hitl_queue_depth() }

    HITLStore <|.. MemoryHITLStore
    HITLStore <|.. RedisHITLStore
    HITLQueue *-- HITLStore
    HITLQueue ..> HITLRequest
    HITLQueue ..> DecisionMetricsCollector
    ProgressiveAutonomyManager ..> HITLQueue : get_hitl_queue()
```

**Notas de design:** Autonomia é uma função do **trust score**: `full` (≥0.8), `supervised`
(0.6–0.8), `restricted` (<0.6). Revisão humana é exigida se a ação é `critical`, se `consensus <
0.6`, ou se o nível é `restricted`. O `HITLStore` tem backend plugável (`HITL_BACKEND=memory|redis`)
com **espera híbrida**: `asyncio.Event` local + *polling* Redis (0.5s) entre réplicas — habilita
escala horizontal *stateless*.

### 5.4 Integrações Jurídicas — Due Diligence 360°

```mermaid
classDiagram
    class LegalDataAdapter {
        <<abstract·adapter>>
        +service_name: str
        +zone: SourceZone
        +data_type: str
        +supported_identifiers: Set
        +query(q: IdentifierQuery) AdapterResult
        +fetch_real(q)* List
        +fetch_mock(q) List
    }
    class DataJudAdapter { <<adapter>> }
    class DjenAdapter { <<adapter>> }
    class ReceitaCnpjAdapter { <<adapter>> }
    class TseAdapter { <<adapter>> }
    class CrcProtestosAdapter { <<adapter>> mock-only }
    class CadinAdapter { <<adapter>> mock-only }
    class OnrImoveisAdapter { <<adapter>> mock-only }

    class IntelligenceOrchestrator {
        <<orchestrator>>
        +investigate(id, sources, expand_qsa) ConsolidatedReport
        -_query_with_cache(adapter, q) AdapterResult
        -_expand_qsa(results, q) List~RelatedPartyFinding~
    }
    class AdapterRegistry {
        <<registry>>
        +register(cls) LegalDataAdapter
        +for_identifier(type) List
    }
    class RiskEngine {
        <<engine>>
        +score(results, related) Tuple
        +requires_hitl(score) bool
    }
    class DataSourcePolicy {
        <<policy>>
        +assert_source(data_type, source)
        +authorized_source(data_type) str
    }
    class ConsolidatedReport {
        <<dto·aggregate>>
        +identifier_masked: str
        +risk_score: float
        +risk_dimensions: List
        +related_parties: List
        +hitl_status: HitlStatus
    }
    class AdapterResult { <<dto>> +source +status +data_mode +items +from_cache }

    LegalDataAdapter <|-- DataJudAdapter
    LegalDataAdapter <|-- DjenAdapter
    LegalDataAdapter <|-- ReceitaCnpjAdapter
    LegalDataAdapter <|-- TseAdapter
    LegalDataAdapter <|-- CrcProtestosAdapter
    LegalDataAdapter <|-- CadinAdapter
    LegalDataAdapter <|-- OnrImoveisAdapter
    IntelligenceOrchestrator o-- AdapterRegistry
    IntelligenceOrchestrator o-- RiskEngine
    IntelligenceOrchestrator o-- DataSourcePolicy
    AdapterRegistry o-- LegalDataAdapter
    IntelligenceOrchestrator ..> ConsolidatedReport : produz
    LegalDataAdapter ..> AdapterResult : produz
    IntelligenceOrchestrator ..> AdapterResult
```

**Notas de design:** padrão **Template Method** (`LegalDataAdapter.query` nunca lança; ramifica
mock/real e converte `NotImplementedError`→`FAILED+MOCK`). As 3 fontes RESTRITAS são mock-only. A
**política CJ-001** (`DataSourcePolicy.assert_source`) é um *hard block*: LLM jamais é fonte
normativa; o `RiskEngine` é 100% determinístico (config YAML, sem LLM). Padrão **Registry** +
**Singleton factory** (`get_intelligence_orchestrator`). Segregação LGPD: identificadores são
mascarados/hashados; resultados crus são **retidos** enquanto `hitl_status ∈ {PENDING, REJECTED}`.

### 5.5 Subsistema Fiscal — SPED / PER-DCOMP

```mermaid
classDiagram
    class SpedParser {
        <<parser>>
        -_handlers: Dict~str,RecordHandler~
        +register_handler(tipo, handler)
        +parse(data: bytes) ParseResult
    }
    class SpedEfdIcmsParser { <<parser>> }
    class SpedEfdContribParser { <<parser>> }
    class SpedRecord { <<entity>> +bloco +tipo_registro +campos +numero_linha }
    class ParseResult { <<dto>> +records: List~SpedRecord~ }

    class FiscalRulesEngine {
        <<engine>>
        +regime: str
        +apply_rules(record) List~RuleResult~
        +validate(records) ApuracaoResult
    }
    class FiscalRule { <<strategy>> +id +tipo_registro +check: Callable +severidade }
    class ApuracaoEngine {
        <<engine>>
        +calcular(records, tipo) ResultadoApuracao
        +calcular_icms(records) ItemApuracao
        +calcular_pis(records) ItemApuracao
    }
    class ResultadoApuracao { <<dto>> +aprovado +items: List~ItemApuracao~ }

    class PERDCOMPFactory {
        <<factory>>
        +create_from_apuracao(apuracao, ...) FichaPERDCOMP
        +create_dcomp(...) FichaPERDCOMP
    }
    class FichaPERDCOMP { <<entity·aggregate>> +ficha_id +tipo +credito +debitos +status }
    class PERDCOMPValidator { <<validator>> +validate(ficha) FichaPERDCOMP }
    class SpedWriter { <<writer>> +gerar(records, ind_ret) bytes }

    SpedParser <|-- SpedEfdIcmsParser
    SpedParser <|-- SpedEfdContribParser
    SpedParser ..> ParseResult
    ParseResult *-- SpedRecord
    FiscalRulesEngine o-- FiscalRule
    FiscalRulesEngine ..> SpedRecord
    ApuracaoEngine ..> SpedRecord
    ApuracaoEngine ..> ResultadoApuracao
    PERDCOMPFactory ..> FichaPERDCOMP
    PERDCOMPValidator ..> FichaPERDCOMP
    ResultadoApuracao ..> PERDCOMPFactory : alimenta
```

**Notas de design:** `get_parser(tipo)` (Factory) despacha o parser por tipo de arquivo. As **regras
fiscais são compiladas de YAML** por um *mini-DSL seguro* (`rule_loader._compile_check`, sem `eval`)
que produz closures `FiscalRule.check` — extensível por dados (ADR-016). Fluxo:
`UploadGuard` → `get_parser` → `FiscalRulesEngine` + `ApuracaoEngine` → `PERDCOMPFactory` →
`PERDCOMPValidator` → `serializer.to_xml`. `Severidade` e `_normaliza_valor` (em `reconciliation.py`)
são o **kernel compartilhado** de vocabulário. **Ponto de atenção:** helpers (`_zip_campos`,
`_parse_date`) estão **duplicados** entre os dois parsers SPED (ver §9).

### 5.6 Infraestrutura Transversal (resiliência, cache, auditoria)

```mermaid
classDiagram
    class CircuitBreaker {
        <<circuit-breaker>>
        -_state: CircuitState
        +call(func, *a) Any
        +protect() ContextManager
        +get_state() Dict
    }
    class CircuitState { <<enum>> CLOSED OPEN HALF_OPEN }
    class CacheManager {
        <<cache>>
        +circuit_breaker: CircuitBreaker
        +set_cached(...) 
        +get_cached(...) Any
    }
    class DecisionLedger {
        <<repository>>
        +log_decision(agent, type, meta) str
        +get_entries(...) List
        +anonymize_entries(field, value) int
    }
    class LedgerStore { <<interface>> +append() +load_all() +shared: bool }
    class FileLedgerStore { <<store>> }
    class RedisLedgerStore { <<store>> }
    class PostgresLedgerStore { <<store>> }
    class InputSanitizer { <<sanitizer>> +sanitize_text(t) str }
    class PIIDetector { <<service>> +detect(text) List~PIIMatch~ +redact(text) str }

    CircuitBreaker *-- CircuitState
    CacheManager *-- CircuitBreaker
    DecisionLedger *-- LedgerStore
    LedgerStore <|.. FileLedgerStore
    LedgerStore <|.. RedisLedgerStore
    LedgerStore <|.. PostgresLedgerStore
```

**Notas de design:** `CircuitBreaker` é uma **máquina de estados** thread-safe (RLock) com registry
global e métricas Prometheus, reutilizada por `CacheManager` (proteção Redis) e por-tribunal em
`TribunalAPIAdapter` e por-fonte no `IntelligenceOrchestrator`. `CacheManager` faz *double-write*
(memória + Redis) com cifragem Fernet opcional. `DecisionLedger` tem **3 backends** plugáveis e um
*seam* de anonimização LGPD (append-only, reescrito via `replace_all`). O `redis_client` é o **hub
de conexão único** (cache, HITL, ledger, A2A, rate-limit) — um ponto de swap para escala.

### 5.7 Protocolos A2A / MCP

```mermaid
classDiagram
    class A2AChannel {
        <<gateway>>
        +send_message(msg)* 
        +receive_messages(agent_id)* List
        +request_response(msg, timeout)* Dict
        +health_check()* Dict
    }
    class A2AMessage { <<dto>> +message_id +sender_id +receiver_id +message_type +payload +correlation_id }
    class A2ACapable { <<mixin>> +a2a_channel: A2AChannel +send_to_agent(...) }
    class AgentCard {
        <<dto>>
        +agent_id +agent_type +capabilities +tools +specialization
        +from_tribunal_agent(a)$ AgentCard
        +from_supervisor_agent(a)$ AgentCard
    }
    class AgentRegistry {
        <<service>>
        +agents: Dict~str,AgentCard~
        +register(card)
        +to_mcp_format() Dict
    }
    class MCPServer { <<gateway>> +discover_capabilities() +handle_request(req) }
    class SafetyProtocol { <<policy>> +validate_output(d) Dict +enforce_data_source(dt, src) }

    A2AChannel ..> A2AMessage
    A2ACapable o-- A2AChannel
    AgentRegistry o-- AgentCard
    AgentCard ..> A2ACapable : from_*()
    SafetyProtocol ..> DataSourcePolicy : assert_source
```

**Notas de design:** o **MCP** (Model Context Protocol) é implementado como um *registry* de
`AgentCard`s (`AgentRegistry.to_mcp_format()` expõe `protocol: "MCP/1.0"`), populado por
`state.initialize_agent_registry()` e consumido por `routes/agents.py`. O **A2A** dá comunicação
agente-a-agente via Redis (fallback in-memory); `A2ACapable` é o mixin que injeta a capacidade nos
agentes Supervisor/Tribunal. `SafetyProtocol` reforça a política CJ-001 na saída.

### 5.8 Camada de API (FastAPI) — Segurança

```mermaid
classDiagram
    class create_app { <<factory>> +create_app() FastAPI }
    class AuthManager {
        <<service>>
        +ALGORITHM = "HS256"
        +create_token(user, roles) str
        +verify_token_payload(creds) Dict
    }
    class Role { <<enum>> ADMIN OPERATOR AUDITOR READONLY }
    class Principal { <<dto>> +user_id +roles: List~Role~ +permissions +has_permission(p) }
    class RateLimiter { <<service>> +__call__(request)* }
    class RequestContextMiddleware { <<middleware>> +dispatch()* }
    class SecurityHeadersMiddleware { <<middleware>> +dispatch()* }
    class GraphQLQuery { <<controller>> +intelligence(id, ...)* ConsolidatedReportType }

    create_app ..> RequestContextMiddleware
    create_app ..> SecurityHeadersMiddleware
    AuthManager ..> Principal : issue
    Principal o-- Role
    Role ..> Principal : ROLE_PERMISSIONS
    GraphQLQuery ..> Principal : require intelligence:query
```

**Notas de design:** autorização é **por rota** (`Depends(require_permissions(...))`), não por
middleware global. Permissões no formato `recurso:ação`; `ADMIN ⊇ OPERATOR ⊇ ...`. Tokens de papéis
privilegiados têm expiração curta (15 min). REST e GraphQL **compartilham a mesma dependência de
authz** (`current_principal`). **Ponto de atenção:** `routes/fiscal.py`/`analytics.py` gateiam só
autenticação (`verify_token`), não as permissões finas; `routes/retificacao.py` não gateia nada.

### 5.9 Modelo de Dados (Persistência SQLAlchemy)

```mermaid
classDiagram
    class Tenant { <<entity>> +id: UUID +name +document_masked }
    class Module { <<entity>> +id: str +version }
    class License { <<entity>> +tenant_id +module_id +valid_from +valid_until }
    class LedgerEntry { <<entity>> +id +agent_type +decision_type +metadata +timestamp }
    class FiscalAudit { <<entity>> +id +tenant_id +operation +entity_type +status +details }
    class PeriodoFiscal { <<entity>> +ano +mes +tipo }
    class EscrituracaoFiscal { <<entity>> +tenant_id +periodo_id +parent_id +tipo +status +cnpj_masked }
    class RegistroFiscal { <<entity>> +escrituracao_id +bloco +tipo_registro +dados }
    class DocumentoFiscal { <<entity>> +escrituracao_id +tipo +chave_acesso }
    class ApuracaoFiscal { <<entity>> +escrituracao_id +tributo +situacao +divergencias }
    class NotaCorrecao { <<entity>> +escrituracao_original_id +escrituracao_retificada_id +motivo }

    Tenant "1" o-- "*" License
    Module "1" o-- "*" License
    Tenant "1" o-- "*" FiscalAudit
    PeriodoFiscal "1" o-- "*" EscrituracaoFiscal
    EscrituracaoFiscal "1" *-- "*" RegistroFiscal
    EscrituracaoFiscal "1" *-- "*" DocumentoFiscal
    EscrituracaoFiscal "1" *-- "*" ApuracaoFiscal
    EscrituracaoFiscal "1" o-- "0..1" NotaCorrecao
    EscrituracaoFiscal ..> EscrituracaoFiscal : parent_id (retificação)
```

**Notas de design:** `EscrituracaoFiscal` é o **agregado central** do domínio fiscal (auto-FK
`parent_id` para retificações; `NotaCorrecao` liga original↔retificada). Convenção LGPD: apenas
CNPJs/documentos **mascarados** são persistidos; valores monetários como `String` (preserva
precisão). `Tenant×Module×License` é o modelo **multi-tenant** de licenciamento (usado por
`license_gate`).

### 5.10 Frontend SPA (React)

```mermaid
classDiagram
    class App { <<component·root>> +mode: user|admin +route: str +screens: Map }
    class store { <<singleton·state>> +selectedRequest +consultaProcesso }
    class ToastProvider { <<context>> +push +success +error }
    class apiClient { <<gateway>> +request(path, opts) +login +submitTask +hitlDecision }
    class hitlSocket { <<gateway>> +connectHitl(cbs) WebSocket }
    class useSlots { <<hook>> +GET /slots + SSE /slots/stream }
    class HitlScreen { <<screen>> }
    class Invest360Screen { <<screen>> }
    class EscrituracaoScreen { <<screen·hub>> }

    App o-- store
    App o-- useSlots
    App *-- ToastProvider
    App ..> HitlScreen
    App ..> Invest360Screen
    App ..> EscrituracaoScreen
    HitlScreen ..> apiClient
    HitlScreen ..> hitlSocket
    Invest360Screen ..> apiClient : GraphQL
    HitlScreen ..> store : handoff → HitlDetailScreen
```

**Notas de design:** **sem** react-router, Redux ou TypeScript. Roteamento é um `screens` map
indexado por `route`; dois espaços (`user`/`admin`). Estado cross-screen é um **singleton mutável**
(`store`) + prop `go()`. O único Context é `ToastProvider`. `apiClient.request` injeta `Bearer JWT`
e trata 401. `useSlots` liga o registro de módulos do backend à navegação (via SSE) — o contrato
dinâmico Python↔JS. `EscrituracaoScreen` é a "golden thread" fiscal (job→achados→apuração→PER/DCOMP→transmissão).

---

## 6. Diagramas de Sequência

### 6.1 Consulta com Revisão Humana (HITL) — fluxo autonomia

**Objetivo:** o ciclo *Human-in-the-Loop* completo, síncrono do lado do humano, assíncrono do agente.

```mermaid
sequenceDiagram
    autonumber
    participant U as SPA (Advogado)
    participant API as tasks router
    participant SUP as SupervisorAgent
    participant PAM as ProgressiveAutonomy
    participant Q as HITLQueue
    participant WS as WebSocket
    participant Op as SPA (Operador)
    participant L as DecisionLedger

    U->>API: POST /api/v1/tasks (JWT)
    API->>SUP: process_task(desc)
    SUP->>SUP: sanitize + classify_intent
    SUP->>PAM: execute_with_autonomy(action)
    PAM->>PAM: _requires_human_review? (critical/consensus<0.6/restricted)
    alt requer revisão
        PAM->>Q: add_request(agent, action, ctx)
        Q->>L: (métricas hitl_requests_total)
        Q-->>WS: notify "new_request"
        WS-->>Op: push (fila atualiza)
        PAM->>Q: await wait_for_decision(id) [bloqueia]
        Op->>API: POST /api/v1/hitl/decisions (aprovar+mods)
        API->>Q: record_decision(approved, mods, operator_id)
        Q->>L: log_decision(HITL_DECISION)
        Q-->>PAM: Event.set() → decisão liberada
        PAM->>PAM: aplica modifications
    else autônomo
        PAM->>PAM: executa direto
    end
    PAM-->>SUP: resultado
    SUP->>L: log_decision(TASK_COMPLETED)
    SUP-->>U: resposta
```

### 6.2 Jurisprudência Multi-Tribunal (Consenso Ponderado)

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário
    participant SUP as SupervisorAgent
    participant IC as IntentClassifier
    participant A2A as A2AChannel
    participant T1 as TribunalAgent STF
    participant T2 as TribunalAgent TJSP
    participant WCE as WeightedConsensusEngine

    U->>SUP: "comparar jurisprudência LGPD STF e TJSP"
    SUP->>IC: classify(input)
    IC-->>SUP: ClassifiedIntent(op=comparison, tribunais=[STF,TJSP])
    SUP->>A2A: send_to_agent (consultation_request) ×2
    par asyncio.gather
        SUP->>T1: execute_task() [run_in_executor]
        T1-->>SUP: proposta + confiança
    and
        SUP->>T2: execute_task()
        T2-->>SUP: proposta + confiança
    end
    SUP->>WCE: reach_consensus(propostas)
    WCE-->>SUP: decisão + consensus_strength + dissidências
    alt consensus_strength < 0.6
        SUP-->>U: status=pending_human_review (→ HITL)
    else
        SUP-->>U: resultado comparado
    end
```

### 6.3 Investigação 360° (Due Diligence via GraphQL)

```mermaid
sequenceDiagram
    autonumber
    participant U as SPA (Invest360)
    participant GQL as GraphQL Query
    participant IO as IntelligenceOrchestrator
    participant POL as DataSourcePolicy
    participant REG as AdapterRegistry
    participant AD as LegalDataAdapter(s)
    participant CB as CircuitBreaker
    participant RE as RiskEngine
    participant L as DecisionLedger

    U->>GQL: POST /intelligence/graphql (identifier, expand_qsa)
    GQL->>GQL: principal.has_permission("intelligence:query")
    GQL->>IO: investigate(id, expand_qsa)
    IO->>IO: classify_identifier + mask + audit_hash
    IO->>REG: for_identifier(type) → candidatos
    loop cada adapter candidato
        IO->>POL: authorized_source(data_type) (CJ-001)
        Note over IO,POL: descarta adapter se fonte == "llm"
    end
    par asyncio.gather (fan-out)
        IO->>CB: protect() → adapter.query(q)
        CB->>AD: fetch_real / fetch_mock
        AD-->>IO: AdapterResult
    end
    opt expand_qsa
        IO->>AD: _consult_socio (djen/tse/receita)
        AD-->>IO: RelatedPartyFinding[]
    end
    IO->>RE: score(results, related_parties)
    RE-->>IO: risk_score + dimensões + fatores
    alt risk_score >= 70
        IO->>IO: hitl_status=PENDING (retém resultados crus)
    end
    IO->>L: log_decision (hash, nunca PII crua)
    IO-->>GQL: ConsolidatedReport
    GQL-->>U: ConsolidatedReportType (JSON)
```

### 6.4 Pipeline Fiscal SPED (upload → apuração, assíncrono via Celery)

```mermaid
sequenceDiagram
    autonumber
    participant U as SPA (Escrituração)
    participant UP as upload router
    participant UG as UploadGuard
    participant S3 as MinIO/S3
    participant CEL as Celery Worker
    participant PR as get_parser
    participant RE as FiscalRulesEngine
    participant AP as ApuracaoEngine
    participant DB as Repositories (ORM)

    U->>UP: POST /fiscal/upload (arquivo)
    UP->>UG: validate(filename, data) [zip/xml-bomb guard]
    UG-->>UP: UploadResult(sha256, file_type)
    UP->>S3: upload_file
    UP->>DB: EscrituracaoRepository.save (status=processando)
    UP->>CEL: process_sped_file.delay(...)
    UP-->>U: 202 Accepted (escrituracao_id)
    Note over CEL: assíncrono
    CEL->>S3: download_from_storage
    CEL->>PR: get_parser(tipo).parse(bytes)
    PR-->>CEL: ParseResult(records)
    CEL->>RE: validate(records) → ApuracaoResult(achados)
    CEL->>AP: calcular(records, tipo) → ResultadoApuracao
    CEL->>DB: persiste registros + achados + apuração (idempotente)
    U->>UP: GET /fiscal/escrituracoes/{id}/achados (polling)
    UP-->>U: achados + apuração
```

**Notas:** sem `CELERY_BROKER_URL` o `process_sped_file` roda **síncrono inline** (fallback dev/test).
`analyze_document` e `process_sped_file` são as únicas tasks permitidas (allowlist em `JobRequest`).

### 6.5 Orquestração Squad (UnifiedOrchestrator — tarefa complexa)

```mermaid
sequenceDiagram
    autonumber
    participant API as tasks/advanced
    participant UO as UnifiedOrchestrator
    participant PL as AdaptivePlanner
    participant SQ as Squad (architect/developer/auditor)
    participant WCE as WeightedConsensus
    participant PAM as ProgressiveAutonomy
    participant EV as ContinuousEvaluator
    participant AUD as AuditorAgent

    API->>UO: execute_complex_task(task)
    UO->>PL: create_adaptive_plan(task)
    PL-->>UO: plan(steps)
    UO->>SQ: _get_squad_proposals(plan)
    SQ-->>UO: propostas
    UO->>WCE: reach_consensus(propostas)
    alt consensus < 0.7
        UO->>PAM: execute_with_autonomy (pode abortar/HITL)
    end
    loop cada step
        UO->>SQ: _select_agent_for_step → execute
        SQ-->>UO: resultado
        UO->>EV: evaluate(step)
        alt score < 0.6
            UO->>PL: replan_from_point(plan, step)
        end
    end
    UO->>AUD: validate_results(execution_results) [gate final]
    AUD-->>UO: approved + confidence
    UO-->>API: resultado
```

---

## 7. Diagramas de Atividades

### 7.1 Máquina de Estados do Circuit Breaker

**Objetivo:** o padrão de resiliência central (`CircuitState`), reusado em cache/tribunais/fontes.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN : falhas ≥ failure_threshold
    OPEN --> HALF_OPEN : após recovery_timeout
    HALF_OPEN --> CLOSED : sucessos ≥ success_threshold
    HALF_OPEN --> OPEN : qualquer falha
    CLOSED --> CLOSED : sucesso (reset contador)
    note right of OPEN
        Rejeita chamadas →
        CircuitBreakerOpenError
        (retry_after)
        Consumidor cai no fallback
        (memória / mock / DataJud)
    end note
```

### 7.2 Gate de Autonomia Progressiva (decisão HITL)

```mermaid
flowchart TD
    A["execute_with_autonomy(agent, action)"] --> B{"action.critical?"}
    B -- sim --> H["Revisão humana obrigatória"]
    B -- não --> C{"consensus < 0.6?"}
    C -- sim --> H
    C -- não --> D{"trust_score do agente"}
    D -- "< 0.6 (restricted)" --> H
    D -- "0.6–0.8 (supervised)" --> E{"ação sensível?"}
    D -- "≥ 0.8 (full)" --> G["Executa autônomo"]
    E -- sim --> H
    E -- não --> G
    H --> I["HITLQueue.add_request"]
    I --> J["await wait_for_decision"]
    J --> K{"decisão"}
    K -- aprovado --> L["aplica modifications → executa"]
    K -- rejeitado --> M["aborta + registra"]
    K -- timeout(300s) --> N["status=timeout, approved=False"]
    G --> O["update_trust_score(+Δ)"]
    L --> O
    O --> P["_record_action → Ledger + métricas"]
```

### 7.3 Processamento SPED com Retificação (caminhos e exceções)

```mermaid
flowchart TD
    Start(["Upload arquivo fiscal"]) --> Guard{"UploadGuard.validate<br/>zip/xml-bomb OK?"}
    Guard -- não --> Err["HTTPException 4xx"]
    Guard -- sim --> Detect{"file_type?"}
    Detect -- sped_txt --> SP["get_parser → SpedParser.parse"]
    Detect -- xml --> XP["get_xml_parser → NFe/CTe/NFSe"]
    Detect -- pdf --> PP["get_pdf_parser → DANFE/DACT"]
    SP --> Rules["FiscalRulesEngine.validate"]
    Rules --> Apur["ApuracaoEngine.calcular"]
    XP --> Recon["reconciliar_c100_nfe / d100_cte"]
    Apur --> Div{"divergências ERRO?"}
    Div -- sim --> NotApr["aprovado=False → achados"]
    Div -- não --> Apr["aprovado=True"]
    Apr --> PerDcomp{"gerar PER/DCOMP?"}
    PerDcomp -- sim --> Ficha["PERDCOMPFactory → Validator → to_xml"]
    NotApr --> Retif{"retificar?"}
    Retif -- sim --> Comp["comparar_registros (antes/depois)"]
    Comp --> Layout["validar_layout"]
    Layout --> Writer["SpedWriter.gerar(ind_ret=True)"]
    Writer --> ECAC["Transmissão e-CAC (opcional)"]
    Ficha --> End(["Persistência + Ledger"])
    Recon --> End
    ECAC --> End
```

**Nota:** paralelismo real do sistema é `asyncio` (fan-out de adapters, consulta multi-tribunal),
`asyncio.Semaphore` (`ParallelResourceManager`) e `threading.RLock` (CircuitBreaker/CacheManager) —
não há concorrência estilo Rust; os diagramas acima cobrem os pontos de sincronização relevantes.

---

## 8. Diagrama de Implantação (Deployment)

**Objetivo:** nós, containers e protocolos (extraído de `docker-compose.yml` + `Dockerfile`).
**Escopo:** stack completo turnkey (perfis `chromadb`/`storage`/`workers`/`llm`).

```mermaid
flowchart TB
    subgraph Client["📱 Cliente"]
        BROWSER["Navegador (SPA React)"]
    end
    subgraph Ingress["btv-prod-net (rede externa)"]
        NGINX["Ingress nginx (TLS)"]
    end
    subgraph Node["🖥️ Host Docker — rede cij_internal"]
        APP["container: agent-system<br/>«uvicorn FastAPI»<br/>read-only FS, cap_drop ALL<br/>expose 8000 (N réplicas)"]
        CELERY["container: celery-worker<br/>«Celery» profile=workers"]
        PG[("postgres:15<br/>volume postgres_data")]
        REDIS[("redis:7<br/>requirepass")]
        CHROMA[("chromadb:0.4.24<br/>profile=chromadb")]
        MINIO[("minio<br/>profile=storage :9000/:9001")]
        OLLAMA["ollama<br/>profile=llm :11434"]
        PROM[("prometheus:v2.54")]
        ALERT["alertmanager:v0.27"]
        GRAF["grafana:11.2 :3000"]
        JAEGER["jaeger (profile=tracing)"]
        MIGRATE["migrate (alembic, one-shot)"]
    end
    subgraph External["☁️ Serviços Externos"]
        CNJ["CNJ DataJud (HTTPS)"]
        CAMARA["Câmara (HTTPS)"]
        RFB["Receita/BrasilAPI · TSE"]
        ECAC["e-CAC (SOAP+cert A1)"]
        OPENAI["OpenAI (opcional)"]
    end

    BROWSER -->|HTTPS/WSS| NGINX -->|HTTP :8000| APP
    APP -->|SQLAlchemy async| PG
    APP -->|cache/A2A/HITL/rate| REDIS
    APP -->|VectorMemory| CHROMA
    APP -->|boto3| MINIO
    APP -->|CoT/intenção| OLLAMA
    APP -->|scrape /metrics| PROM
    APP --> CNJ & CAMARA & RFB & OPENAI
    CELERY --> REDIS & PG & MINIO
    APP -.transmissão.-> ECAC
    PROM --> ALERT
    GRAF --> PROM
    MIGRATE --> PG
```

**Notas de design:**
- **Stateless-ready:** com `RATE_LIMIT_BACKEND=redis`, `LEDGER_BACKEND=redis`, `HITL_BACKEND=redis`
  o container `agent-system` fica sem estado local → escala horizontal (`--scale agent-system=3`).
- **Hardening:** `read_only: true` + `tmpfs /tmp` + `cap_drop: ALL` + `no-new-privileges` +
  usuário não-root; Redis/Postgres/Grafana **exigem** senha via `.env` (falha se ausente).
- **Perfis opcionais** (`chromadb`, `storage`, `workers`, `llm`, `tracing`, `migrate`) permitem
  subir de "mínimo" (app+PG+Redis+obs.) a "tudo real". Sem ChromaDB, `VectorMemory` degrada
  graciosamente (modo `local`/`none`).
- **Migração** é um container one-shot (`alembic upgrade head`).

---

## 9. Análise Crítica: Coesão, Acoplamento e Oportunidades de Refatoramento

### 9.1 Pontos fortes (o que preservar)

1. **Estratificação limpa** (Apresentação→Aplicação→Domínio→Infra) com `utils`/`db` como
   sorvedouros. Poucas violações de camada.
2. **Padrões de resiliência consistentes**: `CircuitBreaker` (state machine) + fallback gracioso
   reutilizado uniformemente (cache, tribunais, fontes de integração, e-CAC).
3. **Governança de dados forte (CJ-001)**: `DataSourcePolicy.assert_source` bloqueia LLM como fonte
   normativa; `RiskEngine` 100% determinístico; segregação LGPD (mascaramento/hash no ledger, PII
   redigida na `VectorMemory`, retenção de resultados crus sob HITL).
4. **Extensibilidade por dados**: tribunais (`tribunals.yaml`), regras fiscais (mini-DSL YAML sem
   `eval`), personas (`config/personas/*.yaml`), módulos/slots (manifests) — adicionar domínio sem
   tocar código de fluxo.
5. **Backends plugáveis** para estado compartilhado (HITL/Ledger/RateLimit: memory|redis|postgres|file)
   habilitando escala horizontal real.

### 9.2 Débitos técnicos e riscos (priorizados)

| # | Achado | Arquivo(s) | Severidade | Recomendação |
|---|---|---|---|---|
| R1 | **Autorização ausente** em `routes/retificacao.py` (documenta `retificacao:*` mas não aplica `Depends`) | `src/api/routes/retificacao.py` | 🔴 Alta (segurança) | Adicionar `Depends(require_permissions("retificacao:write"))` |
| R2 | `routes/fiscal.py` e `analytics.py` gateiam só **autenticação** (`verify_token`), não permissões finas | `src/api/routes/fiscal.py`, `analytics.py` | 🟠 Média | Migrar para `require_permissions(...)` coerente com `ROLE_PERMISSIONS` |
| R3 | **Identificadores duplicados/aliased**: dois `ContinuousEvaluator`, dois `AdaptivePlanner` | `src/evaluation/*`, `src/planning/*` | 🟠 Média | Renomear para eliminar colisão; documentar qual é canônico |
| R4 | **Três "orquestradores"** com composição não-sobreposta (`AgentOrchestrator`, `SupervisorAgent`, `UnifiedOrchestrator`) | `src/orchestrator.py`, `src/orchestration/`, `src/agents/` | 🟠 Média | Clarificar limites; possivelmente unificar `AgentOrchestrator` (legado SafeAgentBase) |
| R5 | **Três contratos de agente** (`BaseAgent` ABC, `A2ACapable` mixin, duck-typed) sem interface comum | `src/agents/*`, `src/core/*` | 🟠 Média | Consolidar em torno de `AgentInterface` (Protocol já existe em `protocols/agent_interface.py`) |
| R6 | **Helpers SPED duplicados** (`_zip_campos`, `_parse_date`, `_apply_dec`) entre os dois parsers | `src/fiscal/parser/sped_efd_icms.py`, `sped_efd_contrib.py` | 🟡 Baixa | Extrair para `parser/_helpers.py` compartilhado |
| R7 | **Tipagem fraca inter-camada**: planos/propostas/resultados como `Dict[str,Any]` | orquestração inteira | 🟡 Baixa | Introduzir DTOs (`Plan`/`Proposal`/`StepResult`) — há esqueleto não-usado em `safe_agent_base.py` |
| R8 | **Duas hierarquias de adapter** sem base comum (`LegalDataAdapter` vs `EcacTransmissaoAdapter`) | `src/integrations/base.py`, `ecac/adapter.py` | 🟡 Baixa | Aceitável (domínios distintos) — apenas documentar a intenção |
| R9 | `SafeAgentBase` (com guardrails) **não é usado** pelos agentes concretos, só por `AgentOrchestrator` legado | `src/core/safe_agent_base.py` | 🟡 Baixa | Avaliar aplicar guardrails na base ativa (`BaseAgent`) ou remover |
| R10 | **Fragilidade de dependências**: pinos apertados (`pydantic<2.10`, `httpx<0.28`) por conflito strawberry/ollama/openai | `requirements.txt` | 🟡 Baixa | Isolar cliente LLM/GraphQL; monitorar upgrades |

### 9.3 Métricas qualitativas de acoplamento

- **Fan-in alto (núcleos de reúso, saudável):** `src/utils` (cache/CB/ledger/métricas),
  `src/integrations/models.py` (DTOs), `src/db/models.py` (ORM), `redis_client` (hub de conexão).
- **Fan-out alto (coordenadores, esperado):** `SupervisorAgent`, `UnifiedOrchestrator`,
  `IntelligenceOrchestrator`, `app_factory.create_app` (compõe ~30 routers + middleware).
- **Acoplamento aferente notável:** `src.agents → src.integrations` (via Fiscal/Intelligence agents)
  e `src.documents → src.hitl` — ambos mitigados por *lazy imports* (evita ciclos), mas indicam que
  a fronteira "agentes vs domínio" poderia ser mediada por uma interface.

### 9.4 Recomendação de sequência de refatoramento

1. **Segurança primeiro (R1, R2):** fechar as lacunas de autorização — impacto direto e baixo custo.
2. **Desambiguação de nomes (R3):** elimina confusão perigosa em manutenção.
3. **Consolidação de contratos de agente (R5)** em torno do `AgentInterface` existente, o que
   naturalmente clarifica os papéis dos três orquestradores (R4).
4. **Higiene de código (R6, R7):** extrair helpers e introduzir DTOs tipados nas fronteiras quentes.

---

> **Rastreabilidade:** cada classe nos diagramas §5 mapeia para o arquivo indicado na §1.2 e nos
> rótulos. A superfície REST/GraphQL completa é auto-documentada pelo app em `/docs` (Swagger) e
> `/openapi.json` (versionado em `docs/API/openapi.json`). Este documento complementa — não
> substitui — o [`ARCHITECTURE_C4.md`](ARCHITECTURE_C4.md) (visão C4 + 4+1).
