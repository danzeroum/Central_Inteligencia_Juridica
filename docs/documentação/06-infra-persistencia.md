# 06 — Dicionário de Dados: Infraestrutura e Persistência

Cobre `src/utils/`, `src/db/`, `src/storage/`, `src/workers/`, `src/services/`, `src/protocols/`.
Ver [legenda global](README.md#classificação-de-cada-dado).

---

## 1. Cache (`cache_manager.py`, `key_provider.py`, `redis_client.py`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `namespace` ("ci_cache") / `default_ttl` (300) | str/int | config | make_key/set_cached | cache_manager.py:44-45 |
| `raw_key` = `namespace:tribunal:category[:identifier]` → `digest` SHA-256 → key `{namespace}:{digest}` | str | transiente/intermediário | make_key | :89-94 |
| `_memory_store` entry = `(value, expires_at)` (`time.monotonic()+ttl`) | tuple | persistido(proc) | _write/_read_memory | :68,262-268 |
| `payload` = json.dumps(value); token Fernet (se cifra) | str | transiente/persistido(redis) | _serialize → Redis SET | :114,305-309 |
| `health()` (`redis_available, redis_enabled, memory_items, circuit_breaker`) | Dict | saída | health | :191-196 |
| Fernet key (32-byte urlsafe b64 = `b64(sha256(secret))`) | bytes | transiente | KeyProvider → cipher | key_provider.py:47-61 |
| Redis client (decode_responses=False) | redis.Redis | intermediário | create_redis_client | redis_client.py:27 |

## 2. Ledger (`ledger.py`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `id` = `decision_{len:06d}` | str | persistido | log_decision | ledger.py:275 |
| entry (`agent_type, decision_type, metadata(PII possível), timestamp(ISO), timestamp_readable`) | dict | entrada→persistido | log_decision | :276-280 |
| JSONL (File) / Redis list `ledger:decisions` / Postgres LedgerEntry (`metadata_`) | multi | persistido | store.append | :51,89,164 |
| `get_agent_stats` (`total_entries, decision_counts, first_entry, last_entry, agent_types`) | dict | saída | stats | :320-326 |
| anonymized value = `"[ANONYMIZED]"` (LGPD) | str | persistido | anonymize_entries | :341 |
| `LEDGER_BACKEND` (file/redis/postgres) | env | entrada | _build_store | :217 |

## 3. Métricas Prometheus

### `decision_metrics.py`
| Métrica | Tipo | Labels |
|---|---|---|
| agent_decisions_total | Counter | agent, decision_type, outcome |
| agent_decision_confidence | Histogram | agent, decision_type |
| agent_decision_duration_seconds | Histogram | agent, decision_type |
| consensus_attempts_total | Counter | decision_type, outcome |
| consensus_strength | Histogram | decision_type |
| consensus_participants | Gauge | decision_type |
| consensus_decision_maker_total | Counter | winning_agent, decision_type |
| hitl_requests_total | Counter | agent, status |
| hitl_approval_rate | Gauge | agent |
| hitl_response_time_seconds | Histogram | agent, outcome |
| hitl_queue_depth | Gauge | — |
| agent_autonomy_level | Gauge | agent |
| agent_trust_score | Gauge | agent |
| autonomy_escalations_total | Counter | agent, reason |
| agent_trajectory_steps | Histogram | agent, task_type |
| agent_trajectory_success_rate | Gauge | agent |
| agent_reasoning_depth | Histogram | agent, reasoning_type |
| agent_active_patterns | Gauge | agent, pattern_family |
| pattern_activation_total | Counter | pattern, agent |
| pattern_failure_total | Counter | pattern, agent, failure_reason |
| fallback_triggers_total | Counter | from_pattern, to_pattern, reason |
| fallback_success_rate | Gauge | strategy |

### `metrics_collector.py`
| Métrica | Tipo | Labels |
|---|---|---|
| tribunal_tasks_total | Counter | tribunal, operation |
| tribunal_task_duration_seconds | Histogram | tribunal, operation |
| active_tribunal_agents | Gauge | tribunal |
| cache_hits_total | Counter | tribunal, operation |
| api_errors_total | Counter | tribunal, error_type (task_failure/exception) |

`snapshot()` (`tasks_total, cache_hits_total, api_errors_total, active_agents`) → `/health?verbose`.
Métricas fiscais e de integrações: ver [documento 05](05-fiscal-sped.md) e [04](04-integracoes-memoria.md).

## 4. Modelo ORM (`db/models.py`) — todas as colunas

Convenção: `_utcnow` default; PKs `Uuid(as_uuid)` default uuid4; valores monetários como `String`
(precisão); CNPJ/documentos apenas mascarados.

**tenant**: id(PK), name(255), document_masked(18), is_active(bool), created_at, updated_at.
**module**: id(String128 PK), version(32), name(255), is_active, created_at.
**license**: id(PK), tenant_id→tenant(idx), module_id→module(idx), valid_from, valid_until(null), created_at.
**ledger_entry**: id(String64 PK `decision_NNNNNN`), agent_type(128, idx), decision_type(128, idx),
metadata_(col `metadata`, JSON, null), timestamp(idx), timestamp_readable(32, null).
**fiscal_audit**: id(PK), tenant_id→tenant(null, idx), operation(64, idx), entity_type(64, null),
entity_ref(255, idx), status(32 def pending, idx), details(JSON, null), created_at(idx).
**periodo_fiscal**: id(PK), ano(int, idx composto ano+mes), mes(int null), tipo(16 def mensal), created_at.
**escrituracao_fiscal**: id(PK), tenant_id→tenant(null, idx), periodo_id→periodo_fiscal(idx),
parent_id→escrituracao_fiscal(null, idx, retificação), tipo(32, idx), origem(32), status(32 def pendente,
idx), storage_key(512, null), cnpj_masked(18, null), checksum_sha256(64, null), file_size_bytes(BigInt,
null), details(JSON, null), created_at(idx), updated_at.
**registro_fiscal**: id(PK), escrituracao_id→escrituracao_fiscal(idx), bloco(8, idx), tipo_registro(16,
idx), numero_linha(int), dados(JSON, null), created_at.
**documento_fiscal**: id(PK), escrituracao_id→escrituracao_fiscal(null, idx), tenant_id→tenant(null, idx),
tipo(32, idx), numero_documento(64, null), chave_acesso(64, null, idx), status(32 def pendente, idx),
valor_total(String20, null), storage_key(512, null), details(JSON, null), created_at.
**apuracao_fiscal**: id(PK), escrituracao_id→escrituracao_fiscal(idx), periodo_id→periodo_fiscal(idx),
tributo(16, idx), periodo_competencia(7, null), total_debitos/total_creditos/saldo_credor_anterior/
saldo_apurado(String24 def "0"), situacao(16 def equilibrado, idx), divergencias(JSON), detalhes(JSON),
created_at(idx).
**nota_correcao**: id(PK), escrituracao_original_id→escrituracao_fiscal(idx),
escrituracao_retificada_id→escrituracao_fiscal(idx, **unique**), motivo(1000),
resumo_mudancas(JSON: registros_alterados/adicionados/removidos), aprovado_por(128, null), created_at.

## 5. Request-context (`request_context.py`, `logging_config.py`)

`REQUEST_ID_HEADER`="X-Request-ID"; ContextVars `_correlation_id`/`_client_ip`/`_user_agent`;
`correlation_id`=uuid4.hex; `get_audit_context()` (`correlation_id, client_ip, user_agent`) → metadata do
ledger (BACEN). Log JSON: campos `timestamp, level, logger, correlation_id, service` (`SERVICE_NAME`).

## 6. A2A / MCP (`protocols/`)

| Dado | Tipo | Classe | Fonte |
|---|---|---|---|
| `A2AMessage` (`message_id(uuid4), sender_id, receiver_id, message_type, payload, timestamp(ISO), priority(1-3,def1), requires_response(F), correlation_id?`) | dataclass | intermediário | a2a_channel.py:22-36 |
| Redis pub/sub `agent:{receiver_id}`; lista `agent_queue:{receiver_id}` (lpush, ltrim 0-99) | str/list | intermediário/persistido | _publish_redis | :208-214 |
| `InMemoryChannel` (queues, handlers, message_history max 1000) | dict/list | persistido(proc) | publish/get | :68-88 |
| `health_check()` (`backend, status, message_history_size, active_queues`) | dict | saída | health | :315-335 |
| `AgentCard` (`agent_id, agent_type, name, description, capabilities[], tools[], specialization, status("active"), endpoint?, version("1.0.0"), metadata{}, created_at`) | dataclass | intermediário | register/get | agent_card.py:10-27 |
| `to_mcp_format()` (`protocol "MCP/1.0", service, version, total_agents, agents[], capabilities_summary, timestamp`) | dict | saída | registry → API | agent_card.py:151-161 |
| `MCPServer.publish_agent_card` (`name, skills, endpoint`); handle_request (type discover/execute) | dict/Any | saída/entrada | MCP | mcp_server.py:36-67 |
| `SafetyProtocol` MAX_FIELD_LENGTH 10_000; validate_output (dict PII-redigido, truncado) | int/dict | intermediário/saída | agent output | safety_protocol.py:31-36 |

## 7. Serviços externos (`services/`)

### DataJud Query DSL (`datajud_query_builder.py`)
| Método → campo DSL | Cláusula ES |
|---|---|
| with_numero_processo → numeroProcesso | must.match |
| with_texto → assuntos.nome / classe.nome (boosts 4.0/2.0/1.5) | must.bool.should |
| with_assuntos → assuntos.codigo | filter.terms |
| with_classe → classe.codigo | filter.match |
| with_municipio → orgaoJulgador.codigoMunicipioIBGE | filter.match |
| with_grau → grau (G1/G2/JE/TR/ST) | filter.match |
| ajuizado_entre → dataAjuizamento (gte/lte) | filter.range |
| atualizado_nas_ultimas_horas → dataHoraUltimaAtualizacao | filter.range |
| excluir_movimentos → movimentos.codigo | must_not.terms |
| pagina → size, search_after · ordenar_por → sort (def `@timestamp asc`) | top-level |
| build() → `{size, query.bool{must,must_not,filter}, sort, [search_after]}` | dict |

`DataJudProcesso` (extra="allow"): numeroProcesso, tribunal, grau, dataAjuizamento,
dataHoraUltimaAtualizacao, classe, orgaoJulgador, assuntos[], movimentos[]. `DataJudSearchResult`:
total, processos[], source("real_api"/"simulated"), fallback, alias, reason, circuit_breaker.
Auth header `Authorization: APIKey {DATAJUD_API_KEY}`; base `api-publica.datajud.cnj.jus.br`.

Câmara: params keywords, ordem(DESC), ordenarPor(ano), pagina, itens(1-100); erro `{"error":...}`.
Ollama: request `{model, messages[{role:user, content:prompt}]}`; response `["message"]["content"]`;
host `OLLAMA_BASE_URL` (def http://localhost:11434), modelo `llama3`.

## 8. Workers (`workers/tasks.py`, `celery_app.py`)

`process_sped_file` args: file_key (`fiscal/2025/1/{uuid}/efd.txt`), tenant_id, cnpj_masked, competencia,
escrituracao_id?, tipo("efd_icms"), regime("lucro_real"), uf?, correlation_id(uuid4).
`_execute_processing` result: `{status, correlation_id, escrituracao_id, total_registros,
registros_por_bloco, total_erros_regras, total_avisos_regras, apuracao, submitted_at}`.
Persiste: RegistroFiscal batch (max 5000), ApuracaoFiscal, escrit.details (achados[], apuracao_resumo).
achado item: `{regra_id, severidade, campo, descricao, tipo_registro, numero_linha, valor_encontrado, dica}`.
`analyze_document` result: `{document_id, tenant_id, status:"analyzed", summary, completed_at}`.
Celery conf: json serializer, tz America/Sao_Paulo, result_expires 3600; task name `cij.{func_name}`.

## 9. Storage (`storage/s3_client.py`)

S3 key; bucket (`MINIO_BUCKET` def cij-documents); content_type (def application/octet-stream);
presigned URL (ExpiresIn def 3600); downloaded bytes; endpoint `{http|https}://{MINIO_ENDPOINT}`;
signature_version s3v4.

## 10. Transientes recorrentes de infra

| Dado | Tipo | Classe | Fonte |
|---|---|---|---|
| SHA-256 cache digest / Fernet key derivation / checksum_sha256 fiscal | hex/bytes/str | transiente/persistido | cache_manager, key_provider, models |
| trace_id (uuid4.hex); SpanRecord (`operation, metadata, start_time, reasoning_log[], end_time`) | str/dataclass | transiente/intermediário | observability.py |
| InputSanitizer suspicious_patterns/allowed_chars; validate_and_sanitize (`original, sanitized, is_safe, was_modified`) | list/dict | intermediário/saída | input_sanitizer.py |
| `[REMOVED]` / `[ANONYMIZED]` markers | str | transiente | sanitize / anonymize |
| MemoryStore._storage (dict) | dict | persistido(proc) | memory_utils.py |

> **Env vars** desta camada: CACHE_ENCRYPTION_ENABLED/KEY, KEY_PROVIDER, REDIS_*, LEDGER_BACKEND,
> DATABASE_URL, ENVIRONMENT, LOG_FORMAT/LEVEL, SERVICE_NAME, OTEL_EXPORTER_OTLP_ENDPOINT, MINIO_*,
> CELERY_*, DATAJUD_API_KEY, DATAJUD_CB_*, OLLAMA_BASE_URL (ver [catálogo global](00-catalogo-global.md)).
