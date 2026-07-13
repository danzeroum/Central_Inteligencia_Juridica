# Arquitetura Completa — Central de Inteligência Jurídica

> Documento **abrangente de arquitetura** de todo o repositório, produzido sob a ótica das skills
> de recomendação de arquitetura do usuário (bases: *"Arquitetura de Softwares"* — Adriano Carezzato;
> *"Algoritmos e Padrões de Projetos"* — Renan de Oliveira; *"API Design"* — Rafael Lachi/Weber Ress).
> Estrutura seguindo **C4 (4 níveis) + 4+1 (Kruchten)** e organizada por **atributos de qualidade
> (ISO/IEC 25010)** com as **táticas arquiteturais** correspondentes.
>
> Todos os diagramas são **Mermaid** (renderizam no GitHub). Complementa:
> - [`UML_ANALYSIS.md`](UML_ANALYSIS.md) — diagramas UML (classes/sequência/casos de uso).
> - [`ARCHITECTURE_C4.md`](ARCHITECTURE_C4.md) — visão C4 resumida original.
> - [`../ARCHITECTURE.md`](../ARCHITECTURE.md) — tabela de componentes.

Os blocos **`[RECOMENDAÇÃO]`** ao longo do texto sintetizam os princípios das skills aplicados a cada decisão.

---

## Índice

- [A. Sumário Arquitetural](#a-sumário-arquitetural)
- [B. Visão C4](#b-visão-c4)
  - [C1 — Contexto](#c1--contexto-do-sistema)
  - [C2 — Contêineres](#c2--contêineres)
  - [C3 — Componentes](#c3--componentes)
  - [C4 — Código](#c4--código-subsistemas-chave)
- [C. Visão 4+1 (Kruchten)](#c-visão-41-kruchten)
  - [C.1 Lógica](#c1-visão-lógica) · [C.2 Processo](#c2-visão-de-processo) · [C.3 Desenvolvimento](#c3-visão-de-desenvolvimento) · [C.4 Física](#c4-visão-física-deployment) · [C.5 Cenários](#c5-cenários)
- [D. Arquitetura por Atributo de Qualidade (ISO 25010)](#d-arquitetura-por-atributo-de-qualidade-iso-25010)
  - [D.1 Resiliência](#d1-confiabilidade--resiliência) · [D.2 Escalabilidade](#d2-desempenho--escalabilidade) · [D.3 Segurança](#d3-segurança-security-by-design) · [D.4 LGPD](#d4-privacidade--lgpd) · [D.5 Observabilidade](#d5-observabilidade) · [D.6 Governança de Dados](#d6-governança-de-dados-cj-001)
- [E. Arquitetura de Integração e APIs](#e-arquitetura-de-integração-e-apis)
- [F. Arquitetura DevOps / CI-CD](#f-arquitetura-devops--cicd)
- [G. Decisões Arquiteturais (ADRs) e Táticas](#g-decisões-arquiteturais-adrs-e-táticas)
- [H. Avaliação Arquitetural e Roadmap](#h-avaliação-arquitetural-e-roadmap-de-evolução)

---

## A. Sumário Arquitetural

| Dimensão | Decisão | Racional |
|---|---|---|
| **Estilo arquitetural** | **Monólito Modular** (agentes in-process) com **prontidão cloud** (estado externalizável) | Simplicidade operacional + evolução para distribuído sem reescrita |
| **Padrão de domínio** | **Multiagente + HITL** (Supervisor→Tribunal/Squad) coordenado por consenso ponderado | Autonomia progressiva auditável |
| **Camadas** | Apresentação → Aplicação → Domínio → Infraestrutura | Baixo acoplamento, alta coesão |
| **Backend** | Python 3.11 · FastAPI · SQLAlchemy 2 (async+sync) | Async I/O, tipagem Pydantic |
| **Frontend** | React 18 + Vite (JS puro, **sem TS**) servido pelo próprio FastAPI (`/app`) | Same-origin, sem pipeline Node em prod |
| **Estado** | Postgres (canônico) · Redis (cache/fila/A2A) · ChromaDB (vetorial) · MinIO/S3 (docs) | Backends plugáveis por env |
| **IA** | LLM opcional (OpenAI/Ollama) com **fallback determinístico** | Nunca dependência dura de LLM |
| **Governança** | CJ-001: LLM nunca é fonte normativa; RiskEngine determinístico | Conformidade jurídica |

> **[RECOMENDAÇÃO — Leis da Arquitetura]** *"Tudo em arquitetura é um trade-off"* e *"o porquê importa
> mais que o como"*. Este sistema escolhe **monólito modular** conscientemente: paga o custo de um
> processo único (limite de escala vertical do núcleo de agentes) para ganhar **coesão transacional**
> e **simplicidade de deploy**, mitigando o trade-off com **estado 100% externalizável** — a fronteira
> exata que permitiria extrair microsserviços depois (ver [H](#h-avaliação-arquitetural-e-roadmap-de-evolução)).

---

## B. Visão C4

### C1 — Contexto do Sistema

```mermaid
graph TB
    subgraph users["Atores"]
        ADV["👤 Advogado / Consulente"]
        OP["👤 Operador HITL"]
        AUD["👤 Auditor / Compliance"]
        ADM["👤 Administrador"]
    end
    SYS["⚖️ Central de Inteligência Jurídica<br/><b>Plataforma multiagente + HITL</b>"]
    subgraph ext["Sistemas Externos"]
        CNJ["🏛️ CNJ DataJud<br/>(jurisprudência/processos)"]
        CAM["🏛️ Câmara dos Deputados<br/>(projetos de lei)"]
        RFB["🏢 Receita/BrasilAPI · TSE<br/>(cadastro/eleitoral)"]
        ECAC["🏛️ e-CAC / SPED<br/>(transmissão fiscal)"]
        LLM["🤖 LLM OpenAI/Ollama<br/>(classificação/CoT)"]
    end

    ADV -->|consulta em linguagem natural| SYS
    OP -->|aprova/modifica/rejeita ações| SYS
    AUD -->|audita ledger + due diligence| SYS
    ADM -->|configura autonomia/treino/vault| SYS
    SYS -->|processos, jurisprudência| CNJ
    SYS -->|proposições| CAM
    SYS -->|due diligence 360°| RFB
    SYS -->|transmite PER/DCOMP SPED| ECAC
    SYS -->|classifica intenção / raciocínio| LLM
```

> **[RECOMENDAÇÃO — Documentação C4]** O nível de **Contexto** responde *"quem usa e com o que conversa"*
> sem detalhe interno — o público é não-técnico (stakeholders). Cada sistema externo é uma **fronteira
> de confiança**: todas as integrações à direita são potencialmente indisponíveis e por isso protegidas
> por *Circuit Breaker* + *fallback* (ver [D.1](#d1-confiabilidade--resiliência)).

### C2 — Contêineres

```mermaid
graph TB
    subgraph browser["Navegador"]
        SPA["<b>SPA React+Vite</b><br/>«container: JS»<br/>servida em /app"]
    end
    subgraph server["Servidor de Aplicação"]
        API["<b>FastAPI (uvicorn)</b><br/>«container: Python»<br/>REST + WS + SSE + GraphQL<br/>núcleo de agentes in-process"]
        WORKER["<b>Celery Worker</b><br/>«container: Python»<br/>jobs SPED assíncronos"]
    end
    subgraph state["Estado / Dados"]
        PG[("<b>PostgreSQL</b><br/>canônico fiscal + ledger + licenças")]
        RD[("<b>Redis</b><br/>cache · fila HITL · A2A · rate-limit")]
        CH[("<b>ChromaDB</b><br/>memória vetorial (RAG)")]
        S3[("<b>MinIO/S3</b><br/>documentos SPED")]
    end
    subgraph obs["Observabilidade"]
        PROM[("Prometheus")]
        GRAF["Grafana"]
        ALERT["Alertmanager"]
        JAEG["Jaeger (opcional)"]
    end
    LLMC["Ollama (IA local)<br/>«container»"]

    SPA -->|"REST/JSON+JWT · WSS · SSE · GraphQL"| API
    API -->|"SQLAlchemy async"| PG
    API -->|"redis-py"| RD
    API -->|"chromadb client"| CH
    API -->|"boto3"| S3
    API -->|"HTTP"| LLMC
    API -.->|"delay() via broker"| WORKER
    WORKER --> PG & S3 & RD
    API -->|"/metrics"| PROM
    PROM --> ALERT
    GRAF --> PROM
    API -.->|"OTLP (opcional)"| JAEG
```

**Contratos de comunicação (fronteira front↔back):**

| Canal | Endpoint | Uso | Autenticação |
|---|---|---|---|
| REST | `/api/v1/**` | CRUD, tarefas, fiscal, agentes | `Bearer JWT` (header) |
| WebSocket | `/api/v1/hitl/ws` | Fila HITL em tempo real | JWT em `?token=` |
| SSE | `/api/v1/slots/stream` | Push de mudança de módulos/menu | (público) |
| GraphQL | `/api/v1/intelligence/graphql` | Investigação 360° (grafo de risco) | `intelligence:query` |
| Static | `/app` | SPA (mesma origem) | — |

> **[RECOMENDAÇÃO — Atributos de Qualidade]** O contêiner FastAPI é *stateless-ready*: com
> `RATE_LIMIT_BACKEND=redis`, `LEDGER_BACKEND=redis`, `HITL_BACKEND=redis` **nenhum estado vive no
> processo**, habilitando **N réplicas** atrás do ingress. Este é o *deployability + scalability* como
> atributo de projeto, não como reforma posterior.

### C3 — Componentes

**C3.a — Componentes do contêiner FastAPI (núcleo de aplicação):**

```mermaid
flowchart TB
    subgraph edge["Borda HTTP"]
        MW["Middleware pipeline<br/>RequestContext→SecurityHeaders→CORS"]
        RT["~30 Routers REST<br/>«controller»"]
        GQ["GraphQL Router (Strawberry)"]
        AUTHZ["AuthManager + RBAC<br/>«policy»"]
    end
    subgraph app["Aplicação (orquestração)"]
        SUP["SupervisorAgent<br/>«orchestrator»"]
        UNI["UnifiedOrchestrator<br/>«orchestrator»"]
        IO["IntelligenceOrchestrator<br/>«orchestrator»"]
        HITL["HITLQueue + Autonomy<br/>«service»"]
        ROUTE["IntentClassifier + TribunalIdentifier<br/>«router»"]
        CONS["WeightedConsensusEngine<br/>«service»"]
    end
    subgraph domain["Domínio"]
        AGENTS["Agentes (Tribunal/Squad/Fiscal)<br/>«agent»"]
        FISC["Serviços Fiscais (SPED/PER-DCOMP)<br/>«service»"]
        ADAPT["Adapters de Fontes Jurídicas<br/>«adapter»"]
    end
    subgraph infra["Infraestrutura transversal"]
        CB["CircuitBreaker + CacheManager"]
        LEDG["DecisionLedger"]
        VMEM["VectorMemory"]
        A2A["A2AChannel + AgentRegistry(MCP)"]
        VAULT["CredentialVault"]
    end

    MW --> RT & GQ
    RT --> AUTHZ
    RT --> SUP & UNI & HITL & FISC
    GQ --> IO
    SUP --> ROUTE & CONS & AGENTS & A2A
    UNI --> AGENTS & CONS & HITL
    IO --> ADAPT & CB
    AGENTS --> CB & VMEM & LEDG
    HITL --> LEDG
    FISC --> VAULT
```

**C3.b — Componentes do subsistema de Integrações (Due Diligence):**

```mermaid
flowchart LR
    IO["IntelligenceOrchestrator"] --> REG["AdapterRegistry"]
    IO --> POL["DataSourcePolicy<br/>(CJ-001 gate)"]
    IO --> RISK["RiskEngine<br/>(determinístico)"]
    IO --> RL["AsyncRateLimiter"]
    REG --> A1["DataJudAdapter"] & A2["DjenAdapter"] & A3["ReceitaCnpjAdapter"] & A4["TseAdapter"]
    REG --> A5["Crc/Cadin/Onr (mock)"]
    IO --> CBs["CircuitBreaker por-fonte"]
    IO --> LG["DecisionLedger (hash)"]
    IO --> RPT["ConsolidatedReport"]
    RISK -.->|"score≥70"| HITLg["HITL gate"]
```

> **[RECOMENDAÇÃO — SOLID/OCP + Padrões]** A camada de adapters aplica **Template Method**
> (`LegalDataAdapter.query`) + **Registry** + **Strategy** por fonte. Adicionar uma nova fonte é
> *aberto para extensão, fechado para modificação* (OCP): nova subclasse + entrada de config, sem tocar
> no orquestrador. O `AdapterRegistry.for_identifier` é o ponto de **inversão de dependência** (DIP).

### C4 — Código (subsistemas-chave)

Os diagramas de código (classes com atributos/métodos) estão detalhados em
[`UML_ANALYSIS.md §5`](UML_ANALYSIS.md#5-diagramas-de-classes-por-camada). Abaixo, os **três padrões
arquiteturais estruturantes** em nível de código:

```mermaid
classDiagram
    class CircuitBreaker {
        <<state-machine>>
        -_state: CircuitState
        +call(func) Any
        +protect() ctx
    }
    class CircuitState { <<enum>> CLOSED OPEN HALF_OPEN }
    class LedgerStore { <<interface>> +append() +shared }
    class FileLedgerStore
    class RedisLedgerStore
    class PostgresLedgerStore
    class HITLStore { <<interface>> +put() +shared }
    class MemoryHITLStore
    class RedisHITLStore

    CircuitBreaker *-- CircuitState
    LedgerStore <|.. FileLedgerStore
    LedgerStore <|.. RedisLedgerStore
    LedgerStore <|.. PostgresLedgerStore
    HITLStore <|.. MemoryHITLStore
    HITLStore <|.. RedisHITLStore
```

> **[RECOMENDAÇÃO — Strategy + DIP]** `LedgerStore`/`HITLStore` são **portas** (interfaces) com
> **adaptadores** intercambiáveis selecionados por env — o mesmo *Ports & Adapters* que sustenta a
> prontidão cloud. `CircuitBreaker` é uma **máquina de estados** explícita (não flags esparsos),
> facilitando teste e observabilidade.

---

## C. Visão 4+1 (Kruchten)

> **[RECOMENDAÇÃO — Documentação 4+1]** As 4 visões (Lógica, Processo, Desenvolvimento, Física) são
> amarradas pela 5ª (Cenários). Cada visão serve um público: Lógica→dev, Processo→performance/infra,
> Desenvolvimento→build/CI, Física→operações.

### C.1 Visão Lógica

Organização em camadas e módulos (pacotes). Ver diagrama de pacotes completo em
[`UML_ANALYSIS.md §3`](UML_ANALYSIS.md#3-diagrama-de-pacotes). Resumo das responsabilidades:

```mermaid
flowchart TD
    P["Apresentação<br/>frontend + src.api"] --> AP["Aplicação<br/>agents · orchestration · hitl · routing · consensus · planning · training"]
    AP --> D["Domínio<br/>fiscal · integrations · documents · contracts · profiles · governance"]
    D --> I["Infraestrutura<br/>db · utils · protocols · memory · services · safety · storage · workers · modules"]
```

### C.2 Visão de Processo

Modelo de concorrência em runtime (o equivalente Python ao que o prompt pedia sobre Rust):

```mermaid
flowchart TB
    subgraph loop["Event Loop (asyncio) — processo FastAPI"]
        REQ["Request handler async"]
        GATHER["asyncio.gather<br/>(fan-out multi-tribunal / multi-fonte)"]
        SEM["asyncio.Semaphore<br/>(ParallelResourceManager: max_concurrent=5)"]
        EVT["asyncio.Event<br/>(HITL wait_for_decision)"]
    end
    subgraph threads["Thread pool"]
        EXEC["run_in_executor<br/>(TribunalAgent.execute_task síncrono)"]
        LOCK["threading.RLock<br/>(CircuitBreaker, CacheManager)"]
    end
    subgraph procs["Processos separados"]
        CELERY["Celery worker(s)<br/>(SPED pesado)"]
        REPL["Réplicas do app<br/>(estado no Redis)"]
    end

    REQ --> GATHER --> SEM
    REQ --> EVT
    REQ --> EXEC --> LOCK
    REQ -.->|"delay()"| CELERY
    REPL -.->|"poll 0.5s"| EVT
```

**Pontos de sincronização críticos:**
- **HITL entre réplicas:** `asyncio.Event` local + *polling* Redis (0.5s) — decisão feita numa réplica libera espera em outra.
- **CPU-bound isolado:** parsing SPED e execução síncrona de tribunais saem do event loop (`run_in_executor` / Celery).
- **Seções críticas:** `RLock` protege estado mutável do CircuitBreaker/CacheManager (thread-safe).

### C.3 Visão de Desenvolvimento

```mermaid
flowchart LR
    subgraph repo["Monorepo"]
        src["src/ (backend Python)"]
        fe["frontend/ (SPA JS)"]
        tests["tests/ (unit + integration + rag_quality)"]
        cfg["config/ (YAML: routing, governance, personas, regras fiscais)"]
        alem["alembic/ (migrações)"]
        mon["monitoring/ (prometheus, grafana, alerts)"]
    end
    fe -->|"vite build"| static["src/api/static/spa (versionado)"]
    src --> static
    cfg -.->|"carregado em runtime"| src
    alem -->|"upgrade head"| DB[("Postgres")]
    tests --> CI["GitHub Actions"]
```

> **[RECOMENDAÇÃO — 12-Factor]** *Config no ambiente* (`.env`, não no código): fontes, credenciais,
> backends e modo (real/mock) são variáveis. *Build/release/run* separados: o build da SPA é
> versionado; migrações são um passo de release explícito (`alembic upgrade head`). *Dev/prod parity*
> via Docker Compose com os mesmos serviços do prod.

### C.4 Visão Física (Deployment)

```mermaid
flowchart TB
    subgraph edge["btv-prod-net (rede externa)"]
        NGINX["Ingress nginx (TLS)"]
    end
    subgraph host["Host Docker — rede cij_internal"]
        direction TB
        APP["agent-system ×N<br/>read_only · cap_drop ALL · no-new-privileges<br/>expose 8000"]
        WORK["celery-worker (profile workers)"]
        PG[("postgres:15")]
        RD[("redis:7 requirepass")]
        CH[("chromadb:0.4.24 (profile chromadb)")]
        MIN[("minio (profile storage)")]
        OLL["ollama (profile llm)"]
        PROM[("prometheus:v2.54")]
        AM["alertmanager:v0.27"]
        GRAF["grafana:11.2"]
        MIG["migrate (one-shot alembic)"]
    end
    EXT["CNJ · Câmara · Receita/TSE · e-CAC · OpenAI"]:::e

    NGINX -->|HTTP :8000| APP
    APP --> PG & RD & CH & MIN & OLL
    APP --> EXT
    WORK --> RD & PG & MIN
    APP --> PROM --> AM
    GRAF --> PROM
    MIG --> PG
    classDef e fill:#fde,stroke:#a06;
```

**Hardening físico (defense-in-depth):** `read_only: true` + `tmpfs /tmp`, `cap_drop: ALL`,
`no-new-privileges`, usuário não-root, imagens pinadas (sem `:latest`), senhas obrigatórias via `.env`
(compose falha sem elas), sem host-port no app (só via ingress).

### C.5 Cenários

Os cenários dirigem a validação das 4 visões. Sequências completas em
[`UML_ANALYSIS.md §6`](UML_ANALYSIS.md#6-diagramas-de-sequência):
1. Consulta com revisão humana (HITL) · 2. Jurisprudência multi-tribunal (consenso) ·
3. Investigação 360° (GraphQL) · 4. Pipeline fiscal SPED (Celery) · 5. Orquestração squad.

---

## D. Arquitetura por Atributo de Qualidade (ISO 25010)

> **[RECOMENDAÇÃO — Atributos de Qualidade]** Um atributo de qualidade só é arquitetural se houver uma
> **tática** que o realize e um **cenário** que o meça (estímulo→resposta). Abaixo, cada atributo é
> mapeado à sua tática concreta no código.

| Atributo (ISO 25010) | Tática arquitetural | Realização no código |
|---|---|---|
| **Confiabilidade** | Circuit Breaker, retry, fallback, bulkhead | `CircuitBreaker`, `tenacity`, mock/DataJud fallback |
| **Desempenho** | Cache, paralelismo, async I/O | `CacheManager`, `asyncio.gather`, `Semaphore` |
| **Escalabilidade** | Stateless + estado externalizado | backends redis/postgres plugáveis |
| **Segurança** | Auth+RBAC, sanitização, guardrails, sandbox, vault | camadas em [D.3](#d3-segurança-security-by-design) |
| **Privacidade** | Máscara, hash, redação, anonimização | pipeline LGPD [D.4](#d4-privacidade--lgpd) |
| **Observabilidade** | Métricas, logs estruturados, tracing, correlation-id | [D.5](#d5-observabilidade) |
| **Manutenibilidade** | Camadas, Ports&Adapters, config-as-data | YAML-driven, DIP |
| **Auditabilidade** | Ledger append-only imutável | `DecisionLedger` (3 backends) |

### D.1 Confiabilidade / Resiliência

```mermaid
flowchart TD
    CALL["Chamada a dependência externa"] --> CB{"CircuitBreaker<br/>estado?"}
    CB -->|CLOSED| TRY["Executa com retry (tenacity, backoff exp.)"]
    CB -->|OPEN| FB["Fallback imediato"]
    CB -->|HALF_OPEN| PROBE["1 chamada de prova"]
    TRY -->|sucesso| OK["Resposta + registra sucesso"]
    TRY -->|falha ≥ threshold| TRIP["→ OPEN"]
    PROBE -->|sucesso ×N| CLOSE["→ CLOSED"]
    PROBE -->|falha| TRIP
    FB --> ALT{"Tipo de fallback"}
    ALT -->|cache| MEM["CacheManager memória"]
    ALT -->|tribunal| MOCK["Mock / DataJud"]
    ALT -->|integração| DEGR["AdapterResult FAILED+MOCK"]
    TRIP --> METRIC["circuit_breaker_state=1 → alerta CircuitBreakerOpen"]
```

**Cenário de qualidade:** *quando* a API de um tribunal fica indisponível por 60s, *então* o
CircuitBreaker abre após 5 falhas, serve fallback (mock/DataJud/cache) sem propagar erro ao usuário,
e reabre a prova após `recovery_timeout` — degradação graciosa, não indisponibilidade.

### D.2 Desempenho / Escalabilidade

```mermaid
flowchart LR
    subgraph vertical["Táticas intra-processo"]
        A["Cache (Redis+memória, Fernet opcional)"]
        B["asyncio.gather (fan-out fontes/tribunais)"]
        C["Semaphore (limite de concorrência)"]
        D["Celery (offload CPU-bound SPED)"]
    end
    subgraph horizontal["Táticas de escala horizontal"]
        E["App stateless (N réplicas)"]
        F["Estado compartilhado: Redis/Postgres/Chroma/MinIO"]
        G["Ingress → réplicas"]
    end
    vertical --> horizontal
```

> **[RECOMENDAÇÃO — Big-O + Cache]** O `RiskEngine` e a apuração fiscal são O(n) sobre registros;
> o gargalo real é **I/O de rede** (fontes externas), atacado com **fan-out paralelo + cache**. A
> memória vetorial usa *similarity threshold adaptativo* para limitar recall custoso.

### D.3 Segurança (Security by Design)

```mermaid
flowchart TB
    REQ["Requisição"] --> L1["1. SecurityHeaders MW<br/>(CSP, HSTS, X-Frame DENY)"]
    L1 --> L2["2. RequestContext MW<br/>(correlation-id, IP, UA)"]
    L2 --> L3["3. AuthManager<br/>(JWT HS256, expiry curto p/ privilegiado)"]
    L3 --> L4["4. RBAC require_permissions<br/>(recurso:ação)"]
    L4 --> L5["5. InputSanitizer<br/>(XSS/SQLi/path traversal)"]
    L5 --> L6["6. Lógica de negócio"]
    L6 --> L7["7. GuardrailSystem<br/>(saída: sem PII/código nocivo)"]
    L6 --> L8["8. SecureToolSandbox → DockerSandbox<br/>(exec isolada, network off)"]
    L6 --> L9["9. CredentialVault (Fernet)<br/>+ SafetyProtocol (CJ-001)"]
    L7 --> RESP["Resposta"]
```

**Camadas de defesa (defense-in-depth):**
1. **Rede/cabeçalhos:** TLS no ingress, `SecurityHeadersMiddleware` (OWASP).
2. **Identidade:** `AuthManager` (JWT HS256, `JWT_SECRET`≥32 chars obrigatório, expiração 15 min para papéis privilegiados).
3. **Autorização:** RBAC por permissão (`ROLE_PERMISSIONS`), `Principal.has_permission`.
4. **Entrada:** `InputSanitizer` + validadores Pydantic + `UploadGuard` (zip/xml-bomb).
5. **Execução:** `SecureToolSandbox`/`DockerSandbox` (rede desabilitada, cap_drop), `SecurityConfig` (padrões proibidos).
6. **Segredos:** `CredentialVault` (Fernet), `KeyProvider` (env→KMS/Vault), gitleaks no CI.
7. **Saída:** `GuardrailSystem` + `SafetyProtocol` (redige PII, trunca, bloqueia LLM como fonte).

> **[RECOMENDAÇÃO — Security by Design + Anti-Patterns de API]** Segurança é **camada**, não *feature*:
> autorização é aplicada por rota via `Depends`. ⚠️ **Achado:** `routes/retificacao.py` documenta
> permissões mas **não as aplica**, e `routes/fiscal.py`/`analytics.py` gateiam só autenticação — a
> vulnerabilidade de *broken access control* (OWASP A01) está localizada e é o item #1 do roadmap
> ([H](#h-avaliação-arquitetural-e-roadmap-de-evolução)). Erros nunca vazam `str(exc)` (anti-pattern
> CWE-209 evitado com RFC-7807).

### D.4 Privacidade / LGPD

Ciclo de vida do dado pessoal (PII) — arquitetura de minimização:

```mermaid
flowchart LR
    IN["Entrada com PII<br/>(CPF/CNPJ/OAB/nome)"] --> SAN["InputSanitizer"]
    SAN --> CLASS["classify_identifier"]
    CLASS --> MASK["mask_identifier<br/>(exibição)"]
    CLASS --> HASH["audit_hash SHA-256<br/>(ledger — nunca PII crua)"]
    MASK --> PROC["Processamento"]
    PROC --> STORE["VectorMemory<br/>redact_pii antes de persistir"]
    PROC --> LEDG["DecisionLedger<br/>(identifier_hash)"]
    subgraph rights["Direitos do titular (Arts. 17-22)"]
        ACC["Acesso/Portabilidade<br/>GET /lgpd/data/{id}"]
        ERASE["Eliminação<br/>ledger.anonymize_entries +<br/>VectorMemory.delete_by_metadata +<br/>profile.delete (Art.18)"]
    end
    LEDG --> ACC
    STORE --> ERASE
    LEDG --> ERASE
```

**Táticas LGPD adicionais:** k-anonimidade (`kanon.suppress_k`, k=5) no pipeline de saúde SIH-RD;
retenção de resultados crus **bloqueada** enquanto `hitl_status ∈ {PENDING, REJECTED}` na investigação;
CNPJs/documentos apenas mascarados no ORM fiscal.

### D.5 Observabilidade

```mermaid
flowchart TB
    subgraph app["Instrumentação no app"]
        M1["DecisionMetricsCollector<br/>(HITL, consenso, autonomia, trust)"]
        M2["MetricsCollector<br/>(tribunal tasks, cache, erros)"]
        M3["integrations/metrics<br/>(queries, latência, circuit, risco)"]
        M4["fiscal/metrics<br/>(escriturações, apurações, achados)"]
        LOG["Logs JSON + correlation_id<br/>(CorrelationIdFilter)"]
        TR["Tracing OTLP opcional<br/>(inerte sem endpoint)"]
    end
    EP["GET /metrics"]
    PROM[("Prometheus<br/>scrape 15s")]
    AM["Alertmanager"]
    GRAF["Grafana<br/>(5 dashboards)"]
    JAEG["Jaeger"]

    M1 & M2 & M3 & M4 --> EP --> PROM
    PROM --> AM
    PROM --> GRAF
    TR -.-> JAEG
    LOG -.-> STDOUT["stdout (agregável)"]
```

**Alertas configurados** (`monitoring/alert_rules.yml`): `APITargetDown`, `HighErrorRate`,
`CircuitBreakerOpen`, `HITLQueueBacklog` (>10), `HITLSlowResponse`, `IntegrationSourceDown`,
`IntegrationHighFailureRate`, `IntegrationHighLatency`, `IntegrationMockInProduction` (detecta fonte
rodando em mock silenciosamente em produção).

> **[RECOMENDAÇÃO — Observabilidade (3 pilares)]** Métricas (Prometheus), Logs (JSON estruturado com
> `correlation_id` propagado por `ContextVar`) e Traces (OTLP opcional) — os **três pilares**. O
> `correlation_id` é o fio que costura os três, injetado no middleware mais interno e propagado a
> logs, ledger e spans. Dashboards de negócio (decisões de agentes, auditoria fiscal) além dos técnicos.

### D.6 Governança de Dados (CJ-001)

```mermaid
flowchart TD
    Q["Consulta a data_type"] --> POL["DataSourcePolicy.assert_source"]
    POL --> CHK{"fonte autorizada<br/>para data_type crítico?"}
    CHK -->|"fonte == llm"| BLOCK["🚫 DataSourceViolation<br/>(hard block)"]
    CHK -->|"fonte oficial"| ALLOW["Adapter executa"]
    ALLOW --> RISK["RiskEngine determinístico<br/>(YAML weights, sem LLM)"]
    RISK --> RPT["ConsolidatedReport"]
```

> **[RECOMENDAÇÃO — Leis da Arquitetura]** A regra CJ-001 (*"LLM nunca é fonte normativa jurídica"*) é
> uma **restrição arquitetural** (não uma preferência): materializada como *policy* verificável
> (`assert_source`) carregada de `config/governance/data_sources.yaml`. Restrições assim devem ser
> **executáveis**, não apenas documentadas.

---

## E. Arquitetura de Integração e APIs

> **[RECOMENDAÇÃO — API Design Principles]** APIs REST versionadas (`/api/v1`), *problem+json* (RFC-7807)
> para erros, exemplos em `json_schema_extra` (ADR-003), OpenAPI auto-gerado. GraphQL restrito à
> investigação (query com grafo de risco, `QueryDepthLimiter(max_depth=10)` contra *deep-query DoS*).

```mermaid
flowchart LR
    subgraph styles["Estilos de API (por adequação)"]
        REST["REST<br/>CRUD, comandos, recursos"]
        GQL["GraphQL<br/>consulta agregada (risco 360°)"]
        WS["WebSocket<br/>push tempo real (HITL)"]
        SSE["SSE<br/>eventos unidirecionais (slots)"]
    end
    subgraph out["Integração de saída"]
        HTTPX["httpx (async/sync)"]
        SOAP["SOAP + cert A1 (e-CAC)"]
        FTP["FTP anônimo (DATASUS)"]
        BROKER["Redis broker (Celery)"]
    end
    REST & GQL & WS & SSE --> CORE["Núcleo"]
    CORE --> HTTPX & SOAP & FTP & BROKER
```

**Anti-patterns de API evitados:** versionamento explícito; sem *chatty API* (agregação via GraphQL/
investigação); rate-limiting (sliding window memory/redis); *idempotência* em transmissão e-CAC
(`transmissao_id = SHA-256`) e em jobs SPED (delete-then-rewrite); paginação por cursor no histórico.
**Ponto de atenção:** endpoints legados duplicados (`/tasks` vs `/api/v1/tasks`) mantidos por
compatibilidade — marcar `deprecated` e planejar remoção.

---

## F. Arquitetura DevOps / CI-CD

```mermaid
flowchart TB
    PR["Push / PR (master·main·develop)"] --> CI["CI - ci.yml"]
    subgraph CI
        direction TB
        J1["lint-and-test<br/>(matrix 3.11/3.12 + Postgres)<br/>compileall · alembic · bandit · black · mypy<br/>pytest cov≥50% · integração"]
        J2["docker-build (validação)"]
        J3["secret-scan (gitleaks)"]
        J4["dependency-scan (pip-audit + Trivy)"]
        J5["frontend (eslint + vitest + vite build)"]
    end
    RAG["ci-rag-quality.yml<br/>(gate p/ mudanças em rag/memory)<br/>ChromaDB + Ollama services"]
    CD["cd-deploy.yml (workflow_dispatch)<br/>docker build+push → seed KB staging"]

    PR --> RAG
    CI -->|verde| CD
    CD --> REG["Registry"] --> DEPLOY["staging → produção"]
```

**Quality gates (barreiras anti-regressão):**

| Gate | Ferramenta | Bloqueia build? |
|---|---|---|
| Sintaxe | `compileall` | ✅ |
| Migrações | `alembic upgrade head` | ✅ |
| Segurança (código) | Bandit (severidade alta) | ✅ |
| Formatação | `black --check` | ✅ |
| Cobertura | pytest `--cov-fail-under=50` | ✅ |
| Segredos | gitleaks | ✅ |
| Tipagem | mypy | ⚠️ advisory |
| Deps vulneráveis | pip-audit + Trivy | ⚠️ advisory |
| RAG quality | métricas RAG | ✅ (em paths RAG) |

> **[RECOMENDAÇÃO — DevOps/CI-CD + 12-Factor]** Pipeline com *fail-fast* nas barreiras de segurança e
> qualidade, e *advisory* onde a adoção é incremental (mypy, deps) — pragmatismo alinhado à maturidade.
> ⚠️ **DT-13:** o CD está *gated* em `workflow_dispatch` até haver registry/staging configurados —
> dívida de infra explicitamente documentada, não esquecida.

---

## G. Decisões Arquiteturais (ADRs) e Táticas

O repositório mantém **17 ADRs** em `docs/ADRs/`. Mapa das decisões estruturantes:

```mermaid
mindmap
  root((Decisões Arquiteturais))
    Resiliência
      ADR-005 Paralelização
      ADR-011 Sandbox
      Circuit Breaker + fallback
    Dados
      ADR-002 Banco (Postgres)
      ADR-007 Memória vetorial
      ADR-012 Constraint numpy
      ADR-013 DataJud fonte judicial
      ADR-017 FTP DATASUS
    Governança
      ADR-008 APIs reais
      ADR-016 Regras fiscais deterministas
      CJ-001 LLM não-normativo
    API/Design
      ADR-003 Padrões de API
      ADR-004 API design
      ADR-010 Orquestrador
    Domínio Jurídico
      ADR-014 Geração de peças
      ADR-015 Análise de contratos
    Performance
      ADR-001 Meta de performance
```

---

## H. Avaliação Arquitetural e Roadmap de Evolução

> **[RECOMENDAÇÃO — Refatoração + Avaliação Arquitetural]** Avaliar arquitetura é medir a distância
> entre *atributos desejados* e *realizados*, priorizando por **risco × esforço**. Abaixo, a síntese
> (detalhe por classe em [`UML_ANALYSIS.md §9`](UML_ANALYSIS.md#9-análise-crítica-coesão-acoplamento-e-oportunidades-de-refatoramento)).

### H.1 Matriz de saúde arquitetural

| Atributo | Nota | Evidência |
|---|---|---|
| Modularidade / Camadas | 🟢 Forte | Estratificação limpa, `utils`/`db` como sorvedouros |
| Resiliência | 🟢 Forte | Circuit Breaker + fallback uniforme |
| Escalabilidade | 🟢 Boa | Stateless-ready, estado externalizável |
| Observabilidade | 🟢 Forte | 3 pilares + dashboards de negócio |
| Governança/LGPD | 🟢 Forte | CJ-001 executável, pipeline PII |
| **Segurança (authz)** | 🔴 **Lacuna** | rotas fiscais/retificação sem RBAC fino |
| Consistência de contratos | 🟠 Média | 3 orquestradores, 3 contratos de agente, nomes duplicados |
| Tipagem inter-camada | 🟠 Média | `Dict[str,Any]` entre camadas |
| Maturidade CI/CD | 🟠 Média | CD sem infra (DT-13); mypy/deps advisory |

### H.2 Roadmap priorizado (risco × esforço)

```mermaid
quadrantChart
    title Priorização de Refatoramento
    x-axis "Baixo Esforço" --> "Alto Esforço"
    y-axis "Baixo Impacto" --> "Alto Impacto"
    quadrant-1 "Fazer agora"
    quadrant-2 "Planejar"
    quadrant-3 "Backlog"
    quadrant-4 "Avaliar ROI"
    "R1 authz retificação": [0.15, 0.92]
    "R2 authz fiscal fino": [0.35, 0.85]
    "R3 desambiguar nomes": [0.20, 0.55]
    "R5 unificar contrato agente": [0.70, 0.75]
    "R4 clarear orquestradores": [0.75, 0.70]
    "R6 helpers SPED dup": [0.25, 0.35]
    "R7 DTOs tipados": [0.65, 0.55]
    "DT-13 infra CD": [0.60, 0.60]
```

**Sequência recomendada:**
1. **Segurança primeiro** (R1, R2) — fechar *broken access control*, baixo custo/alto impacto.
2. **Desambiguação** (R3) — eliminar `ContinuousEvaluator`/`AdaptivePlanner` duplicados.
3. **Consolidar contrato de agente** (R5) em torno de `AgentInterface` (já existe como Protocol),
   o que naturalmente clarifica os três orquestradores (R4).
4. **Higiene** (R6, R7) — extrair helpers SPED, introduzir DTOs nas fronteiras quentes.
5. **Fechar DT-13** — registry + staging para habilitar CD.

### H.3 Caminho para microsserviços (se/quando necessário)

```mermaid
flowchart LR
    MONO["Monólito Modular<br/>(hoje)"] -->|"extrair pela fronteira já estabelecida"| MS
    subgraph MS["Candidatos a serviço (fronteiras naturais)"]
        S1["Serviço Fiscal (SPED/PER-DCOMP)<br/>já isolável: Celery + repos próprios"]
        S2["Serviço de Integrações 360°<br/>já isolável: orchestrator + adapters"]
        S3["Serviço de Agentes/HITL<br/>núcleo de decisão"]
    end
    MS --> SHARE["Estado compartilhado já externo<br/>(Redis/Postgres/Chroma/MinIO)"]
```

> **[RECOMENDAÇÃO — Trade-off]** **Não migrar por moda.** O monólito modular atende os atributos hoje.
> A extração só se justifica com *drivers* concretos (escala independente do fiscal, times separados,
> SLA distinto). A boa notícia arquitetural: as **fronteiras já estão desenhadas** (domínios coesos +
> estado externo), então a migração seria *evolução*, não *reescrita* — exatamente o que uma boa
> arquitetura de monólito modular deve garantir.

---

> **Rastreabilidade:** classes → [`UML_ANALYSIS.md`](UML_ANALYSIS.md); C4 resumido →
> [`ARCHITECTURE_C4.md`](ARCHITECTURE_C4.md); ADRs → [`ADRs/`](ADRs/README.md); API viva →
> `/docs` (Swagger) e `docs/API/openapi.json`.
