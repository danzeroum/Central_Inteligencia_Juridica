# 01 — Dicionário de Dados: Camada de API (REST / GraphQL / WS / SSE)

Cobre `src/api/**`. Toda entrada e saída HTTP do sistema. Classes: entrada / saída / intermediário /
transiente / persistido. Linhas aproximadas. Ver [legenda global](README.md#classificação-de-cada-dado).

---

## 1. Bootstrap e Configuração

### `main.py` / `config.py`
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `app` | FastAPI | intermediário | `create_app()` → servidor ASGI | main.py:13 |
| import `config` (side-effect) | — | transiente | dispara `AuthManager.configure(required=AUTH_REQUIRED)` | main.py:9 |
| `ENVIRONMENT` | str env (def "development") | entrada(env) | → AUTH_REQUIRED, rate_limit, licenças | config.py:29 |
| `AUTH_REQUIRED` | bool (def `ENVIRONMENT!="test"`) | entrada(env) | → `AuthManager.configure` → gating RBAC | config.py:32 |
| `_env_flag` / `_csv_env` | fn→bool/List | intermediário | parse env truthy / CSV | config.py:16,23 |

### `app_factory.py`
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `CORS_ALLOW_ORIGINS/METHODS/HEADERS` | env CSV | entrada(env) | → CORSMiddleware | app_factory.py:31-36 |
| `_static_dir`/`spa_dir` | path | intermediário | filesystem → StaticFiles `/app` | app_factory.py:21,154 |
| `correlation_id` (exc handler) | str (ctx ou uuid4.hex) | transiente | → log + `detail` "Referência para suporte" | app_factory.py:136 |
| resposta de exceção não tratada | `{status:500, title, detail}` | saída | handler → cliente | app_factory.py:145-152 |

## 2. Auth / RBAC / Rate-limit / License

### `AuthManager` (`auth.py`)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `JWT_SECRET` | env str (≥32; RuntimeError se ausente e não-test) | entrada(env) | → `SECRET_KEY` → encode/decode | auth.py:46-58 |
| `JWT_EXPIRY_MINUTES` | env int (30) | entrada(env) | → `EXPIRY_MINUTES` → exp | auth.py:38 |
| `ALGORITHM` "HS256" / `REQUIRED` | str/bool | intermediário | const → jwt / gating | auth.py:32-33 |
| JWT payload (criação) | `{sub, exp, iat, roles?}` | saída | create_token → JWT assinado | auth.py:96-107 |
| `credentials` (Bearer) | HTTPAuthorizationCredentials | entrada(header) | HTTPBearer → verify | auth.py:111 |
| payload decodificado | Dict (sub, exp, iat, roles) | intermediário | jwt.decode → RBAC | auth.py:134 |
| verify_token → `sub` (def "anonymous") | str | saída | payload → user_id | auth.py:151 |

### `POST /auth/login` (`auth_endpoints.py`)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `AUTH_USERS` | env JSON `{user:{password,roles}}` | entrada(env) | → `_load_users` | auth_endpoints.py:45 |
| `LoginRequest.username` | str (1-256) | entrada(body) | → `_verify_credentials` | :31 |
| `LoginRequest.password` | str (1-256) | entrada(body) | → `secrets.compare_digest` (constant-time) | :32 |
| `roles` | List[str] (def `["operator"]`) | intermediário | store → `issue_token` | :76,84 |
| `LoginResponse` | `{access_token, token_type:"bearer", user_id, roles}` | saída | → cliente | :36-39 |

### `rbac.py`
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `Role` | Enum {admin,operator,auditor,readonly} | intermediário | claim roles → Role | rbac.py:27 |
| `ROLE_PERMISSIONS` | dict Role→Set[str] `recurso:ação` | intermediário | role → permissões | rbac.py:37-106 |
| `JWT_PRIVILEGED_EXPIRY_MINUTES` | env int (15) | entrada(env) | → expiry privilegiado | rbac.py:122 |
| `Principal.user_id` | str (JWT sub) | intermediário | → handlers/audit | rbac.py:184 |
| `Principal.roles` / `.permissions` | List[Role] / Set[str] | intermediário | → require_permissions | rbac.py:185-189 |
| `Principal.is_anonymous` | bool | intermediário | → fallbacks operator/tenant | rbac.py:194-196 |
| `require_permissions(*perms)` | dependency | intermediário | 403 `missing {perms}` | rbac.py:211-233 |

### Rate-limit / License
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `RATE_LIMIT_PER_MINUTE` | env int (60; 100000 test) | entrada(env) | → RateLimiter | rate_limit.py:20 |
| `RATE_LIMIT_BACKEND` | env (memory/redis) | entrada(env) | → backend | rate_limiter.py:54 |
| `client_ip` | str (`request.client.host`\|"anonymous") | transiente | → chave sliding-window | rate_limiter.py:67 |
| `_requests` | DefaultDict[ip→deque[datetime]] | persistido(proc) | janela in-memory | rate_limiter.py:51 |
| Redis `ratelimit:{ip}` (zset), member `{now}:{uuid4}` | zset | persistido(redis) | zremrangebyscore/zadd | rate_limiter.py:120-140 |
| 429 `detail:"Rate limit exceeded"` | saída | → cliente | rate_limiter.py:92 |
| `module_id` / `manifest.is_active` | str/bool | entrada/intermediário | → registry.get + 503 se inativo | license_gate.py:25,34 |
| `License` query (tenant_id, module_id, valid_from≤now, valid_until>now/null) | ORM row | persistido→intermediário | DB → 403 se ausente | license_gate.py:68-83 |

## 3. Middleware
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `X-Request-ID` (entrada) | header | entrada | → `correlation_id` | request_context.py |
| `correlation_id` (in ou uuid4.hex) | str | intermediário→saída | ctxvar; ecoado na resposta | request_context.py:28-42 |
| `x-forwarded-for` → `client_ip`; `user-agent` | header→str | entrada→transiente | → audit context | request_context.py:33-39 |
| Headers de segurança (saída) | X-Content-Type-Options, X-Frame-Options:DENY, Referrer-Policy, CSP, Permissions-Policy, (HSTS) | saída | middleware → todas respostas | security_headers.py:46-57 |

## 4. Schemas compartilhados

### `schemas/requests.py`
| Modelo.campo | Tipo/Restrição | Classe | Fonte |
|---|---|---|---|
| `TaskRequest.task_description` | str (1-5000; sanitizada via InputSanitizer) | entrada(body) | requests.py:31-48 |
| `TaskRequest.profile_id/cliente_id/output_language` | Optional[str] | entrada(body) | requests.py:37-41 |
| `SuccessfulTaskResponse` | status, supervisor_result, tribunals_used[], task_id, execution_time, parallel, timestamp | saída | requests.py:52-58 |
| `ProblemDetail` | status:int, title, detail | saída | requests.py:61-64 |
| `A2AMessageRequest` | sender_id?, receiver_id, message_type(1-128), payload(≤64KiB), priority(1-3,def1), requires_response(def F) | entrada(body) | requests.py:80-96 |
| `A2ABroadcastRequest` | sender_id, receiver_ids[](1-50), message_type, payload, priority | entrada(body) | requests.py:102-113 |
| `JobRequest` | task(allowlist analyze_document/process_sped_file), payload(def{}), priority(1-3) | entrada(body) | requests.py:131-147 |

### `schemas/responses.py` (todos Pydantic, saída)
`AgentSummary` (agent_id, name, type, status, endpoint?, specialization?, description?, capabilities[],
tools[], version, trust_score(0-1), autonomy_level, metadata{}, created_at?); `AgentDetailResponse`
(+agent_type); `AgentTrustUpdate.trust_score`(0-1, entrada); `AgentTrustResponse`(agent_id, trust_score,
autonomy_level); `AgentListResponse`(total, agents[]); `AgentCapabilityMatch`(agent_id, name, endpoint);
`A2AMessageResponse`(status, message_id, sender, receiver, timestamp); `A2AMessagesResponse`;
`A2AHistoryResponse`; `A2ABroadcastResponse`(status, sender, receivers[], message_ids[], total_sent);
`FrontendSlotResponse`(label, icon, route, order, enabled, screen_id?); `ModuleResponse`; `ModuleListResponse`;
`SlotsResponse`; `JobSubmitResponse`(job_id, task, status, submitted_at, mode); `JobStatusResponse`(job_id,
task, status, result?, error?, submitted_at, completed_at?); `HistoryRecord`(task, operation, tribunals[],
timestamp?, status); `HistoryResponse`(count, total, cursor?, history[]).

## 5. Singletons (`state.py`)
`supervisor_agent` (SupervisorAgent), `unified_orchestrator`, `a2a_channel`, `agent_registry`
(AgentRegistry) — todos persistidos no processo, compartilhados pelos routers.
`AgentCard` funcional (agent_id, agent_type, name, description, capabilities[], tools[], specialization,
endpoint, status) → registry → API.

## 6. Endpoints — entradas, saídas e delegação

### `/api/v1/hitl` (`hitl_endpoints.py`)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `_authorize_ws` token | query `?token=`/header Bearer | entrada | WS handshake → `hitl:write` | hitl:42-60 |
| `HITLDecision` | request_id, approved, modifications?, feedback?, operator_id(def "manual_operator") | entrada(body) | → queue.record_decision + ledger | hitl:66-72 |
| `operator_id` efetivo | str | intermediário | `principal.user_id` se não anon (IAM-003) | hitl:139 |
| ledger metadata | `{request_id, agent, action, approved, modifications, feedback, operator_id, **audit_context}` | persistido | → DecisionLedger | hitl:175-188 |
| GET /pending | `{count, requests[]}` | saída | fila → cliente | hitl:83-86 |
| GET /stats | `{pending, approved_today, rejected_today}` | saída | ledger HITL_DECISION filtrado por `today` | hitl:101-115 |
| POST /decisions | `{success, request_id, status}` | saída | → cliente | hitl:197-201 |
| WS `/ws` mensagens | `{event: new_request/decision_made/pending_request, data}` | saída(WS) | callback fila → cliente | hitl:230-244 |

### `/api/v1/training` (`training_endpoints.py`)
`FeedbackRequest`(agent_type, task_result, user_rating?0-1, corrections?) → process_feedback (202);
`TrainingRequest`(agent_type, force) → train_agent; `ABTestRequest`(agent_a_type, agent_b_type, test_cases[])
→ run_ab_test; GET /stats?agent_type → `{agent_type, stats}`; GET /active-sessions →
`{active_count, sessions{}}`; GET /history?agent_type&limit → `{total_sessions, filtered_count, sessions[]}`;
POST /reset/{agent_type} → `{status, message}`. Todos gated por `agents:read`/`agents:manage`/`config:write`.

### `/api/v1/autonomy` (`autonomy_endpoints.py`)
`AutonomyConfigUpdate`(consensus_threshold?, trust_full_threshold?, trust_supervised_threshold? — 0-1);
GET /config → `{config, decision_table}`; PUT /config → `{config, decision_table}`.
`_decision_table` = List[{rule, critical, consensus, autonomy, requires_hitl}].

### `/api/v1/ledger` (`ledger_endpoints.py`, perm `ledger:read`)
Query: agent_type?, decision_type?, limit(1-1000,def100). GET "" → `{count, stats, entries(reversed)}`.
CSV export: colunas id,timestamp,agent_type,decision_type,approved,operator,agent_alvo → StreamingResponse
`decision_ledger.csv`.

### `/api/v1/lgpd` (`lgpd_endpoints.py`)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `subject_id` (path, regex `^[A-Za-z0-9_.@\-]{1,128}$`) | str | entrada(path) | → ledger metadata filter | lgpd:37-46 |
| GET /data/{id} (perm lgpd:read) | `{subject_id, record_count, records}` | saída | → cliente | lgpd:87-91 |
| GET .../export | `{format:"json", subject_id, exported_at, record_count, records}` | saída | → cliente | lgpd:106-112 |
| DELETE `justification`(query, min3) | str | entrada(query) | → log de deleção | lgpd:121 |
| `anonymized` / `vector_deleted` | int | intermediário | ledger.anonymize_entries / VectorMemory.delete_by_metadata | lgpd:130-131 |
| metadata de deleção | `{subject_id, justification, operator_id, ledger_entries_anonymized, vector_records_deleted, **audit_context}` | persistido | → LGPD_DELETION | lgpd:135-146 |
| DELETE resp | `{status:"completed", subject_id, ledger_entries_anonymized, vector_records_deleted}` | saída | → cliente | lgpd:156-161 |

### Outros endpoints simples
- `GET /api/v1/monitoring/health` (sem auth) → `{circuit_breakers[], hitl_queue_depth, a2a}`.
- `GET /api/v1/intelligence/health` (perm intelligence:query) → `{status, adapters[{source,enabled,mode,zone,data_type}], count}`.
- `GET /api/v1/jurisprudencia` → params: tribunal(req, regex `^[a-z0-9]{2,20}$`), q?, tema?(max200), assunto?(List[int] TPU), grau?(G1/G2/JE/TR/ST), size(1-50,def10) → `DataJudSearchResult`.
- `/api/v1/profile`: `ProfileUpdateRequest`(name, oab_number, preferred_language, preferred_formality, nivel_tecnicidade, formato_saida_padrao, privacidade_enviar_llm, notify_enabled, especialidades[] — todos opcionais); `ClienteCreateRequest`(nome, nivel_tecnicidade_saida:3, tipo_pessoa:"fisica", consentimento_lgpd:False); DELETE "" = LGPD Art.18.

## 7. GraphQL (`intelligence_graphql/`, montado em `/api/v1/intelligence/graphql`)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `intelligence(identifier, sources?, limit(20), offset(0), expand_qsa(F))` | args GQL | entrada | → orchestrator.investigate | schema:98-102 |
| `principal` (do context) | Principal | intermediário | perm `intelligence:query` + principal_id | schema:105-118 |
| `ConsolidatedReportType` | query_id, identifier_masked, identifier_type, risk_score, risk_dimensions[]{name,score}, risk_factors[]{code,description,weight,source,dimension}, related_parties[]{nome,vinculo,tipo?,fonte,resumo?,total_ocorrencias,homonimo_possivel}, recommendations[], summary?, hitl_status, results[] | saída | orch → `_report_to_gql` → cliente | schema:33-82 |
| `intelligence_health` | List[SourceHealthType{source,enabled,mode,zone,circuit_breaker}] | saída | registry + `_source_circuit_breakers` | schema:122-145 |
| `QueryDepthLimiter` | max_depth=10 | intermediário | guard anti-DoS | schema:156 |
| `_ENV_PROD` | bool | intermediário | prod desabilita GraphiQL IDE | schema:30,164 |

## 8. routes/ (god module decomposto)

### `_shared.py`
`validate_agent_id` (regex `^[A-Za-z0-9_.\-]{1,64}$`, 400); `enforce_agent_identity` (sender_id vs
principal.user_id, IAM-002, 403); `encode_cursor(offset)`→base64; `decode_cursor(cursor)`→int (400 inválido).

### `agents.py` (MCP)
GET `/api/v1/agents/capabilities` → `agent_registry.to_mcp_format()`; GET `/api/v1/agents?capability` →
`AgentListResponse` (trust_score round 2, autonomy_level); GET `/api/v1/agents/{id}` →
`AgentDetailResponse`; PATCH `/api/v1/agents/{id}/trust` (perm config:write) → set
`autonomy.agent_trust_scores[id]` → `AgentTrustResponse`; POST `/api/v1/agents/{id}/invoke` →
`{status, agent_invoked, result, timestamp}` (tribunal_code = `id[:-6].upper()`).

### `a2a.py`
POST `/api/v1/a2a/send` (`A2AMessageRequest`, `effective_sender`, valida ids, enforce identity, message_id,
timestamp); GET `/messages/{agent_id}?limit(1-100)`; GET `/history/{agent_id}?limit(1-200)`;
POST `/broadcast` (message_ids[] loop); GET `/health`.

### `tasks.py`
POST `/api/v1/tasks` (`TaskRequest` + user_id + rate_limit) → `SuccessfulTaskResponse` via
`supervisor_agent.process_task`; POST `/tasks/advanced` (task_payload `{task_id:"adv_{user}_{ts}",
description, priority:"high", user_id, requires_consensus:True}`; `api_mode:"advanced"`); POST
`/tasks/compare` (perm `tasks:compare`) → `{comparison:{simple_mode, advanced_mode,
differences:{reasoning_depth, consensus_used, rag_enabled}}, recommendation}`.

### `system.py`
GET `/metrics` → texto Prometheus; GET `/health?verbose` → `{status, timestamp[, details{agents, metrics,
a2a, database}]}` (DB `SELECT 1`); GET `/api/v1/history?limit(1-100)&cursor` → `HistoryResponse`
(ledger TASK_COMPLETED + `pending_actions` HITL; status `em_revisao_humana`|`concluida`; `next_cursor`).

### `legislative.py` / `modules.py` / `slots.py` / `jobs.py`
- Legislativo: GET `/api/v1/proposicoes-legislativas?q(2-200)&pagina&itens(1-100,def15)`;
  POST `/api/v1/analises-legislativas` (tema 3-500) → `{tema_analisado, analise_ia}`.
- Modules: GET "" → `ModuleListResponse`; PATCH `/{id}` (perm modules:write) → toggle + SSE
  `{event:"module_toggled", module_id, is_active}`.
- Slots: GET `/api/v1/slots` (sem auth, ordenado); GET `/api/v1/slots/stream` (SSE:
  `{event:"connected", active_count}`, eventos JSON, `: keepalive` 30s).
- Jobs: POST "" (`JobRequest`) → `JobSubmitResponse` (celery `cij.{task}` ou fallback síncrono uuid4);
  GET `/{job_id}` → `JobStatusResponse` (`AsyncResult.state`).

### Rotas fiscais (`fiscal.py`, `analytics.py`, `per_dcomp.py`, `upload.py`, `vault.py`, `reports.py`, `workbench.py`, `transmissao.py`, `retificacao.py`)
> Detalhe completo de campos fiscais no [documento 05](05-fiscal-sped.md). Resumo dos contratos HTTP:

- **`/fiscal/upload`** (multipart): `file`(UploadFile), `tipo`(Form, allowlist), `ano`(2000-2100),
  `mes`?(1-12), `cnpj_masked`?, `regime`?, `uf`? → `UploadResponse`(correlation_id, filename, file_type,
  size_bytes, sha256, storage_key?, db_id?, message) (202). Persiste `EscrituracaoFiscal` +
  `FiscalAudit(operation="import")`; dispara `process_sped_file.delay(...)` ou inline.
- **`/fiscal/escrituracoes/{id}`**: status, achados (`AchadosResponse`), apuração
  (`ApuracaoTriggerResponse` — reconstrói `SpedRecord[]`, persiste `ApuracaoFiscal`), registros
  (`RegistrosResponse` com `_mask_campos` PII), lote (`LoteRequest`→`LoteResponse` com HITL gate),
  `/retificado` (SPED TXT via `SpedWriter.gerar(ind_ret=True)` + `FiscalAudit`), `/lote/confirmar`.
- **`/fiscal/analytics`** (auth só verify_token): `/kpis` (`KpisResponse`), `/apuracoes/historico`,
  `/achados/distribuicao`, `/anomalias`, `/retificacoes`.
- **`/fiscal/per-dcomp`**: `/tipos` (perm per_dcomp:validate), `/gerar` + `/gerar-de-apuracao` (perm
  per_dcomp:generate) → ficha + `xml_b64`, `/validar` → `{valido, erros_sintaticos[], erros_semanticos[], avisos[]}`.
- **`/vault`**: `/store`(perm write, rejeita conteúdo `-----BEGIN`), `/rotate`(perm rotate), `/metadata`
  (perm read, **nunca** retorna payload), `/delete`(perm write), `/sign`(perm write) →
  `{signature_b64, algorithm, subject_cn, serial_number, is_stub}`.
- **`/fiscal/reports`** (perm reports:read): `REPORT_TYPES` catálogo, `/gerar?formato=json|csv`.
- **`/fiscal/workbench`**: templates parametrizados (`QUERY_TEMPLATES`), `validate_query_safety`
  (`_DDL_DML_PATTERN`/`_INJECTION_PATTERN`), `/executar`, `/validar`, `/registrar`.
- **`/fiscal/transmissao`** (e-CAC): `/enviar` (`EnviarRequest`, `SolicitacaoTransmissao`), `/status/{id}`,
  `/historico`, `/circuit`.
- **`/fiscal/retificacao`** (⚠️ **sem dependência de auth nos handlers**): `/comparar`, `/validar-layout`,
  `/nota-correcao` (persiste `NotaCorrecao` se `DATABASE_URL`).

## 9. Dados transientes recorrentes na API
| Dado | Tipo | Classe | Onde |
|---|---|---|---|
| `correlation_id`/`cid` | str uuid4.hex | transiente | tasks, fiscal, per_dcomp, vault, reports, workbench, analytics, transmissao, retificacao |
| `principal`/`user_id` | Principal/str | intermediário | todo handler autenticado → audit operator_id, tenant_id |
| `get_audit_context()` | `{correlation_id, client_ip, user_agent}` | intermediário | escritas de ledger (HITL/LGPD) |
| `detail` de erro genérico | str | saída | todos handlers — `str(exc)` ocultado (CWE-209) |
| PII mascarada | str | intermediário/saída | `_mask_campos`, GraphQL identifier_masked, cnpj_masked |
