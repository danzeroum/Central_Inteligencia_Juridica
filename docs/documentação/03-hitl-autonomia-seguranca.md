# 03 — Dicionário de Dados: HITL, Autonomia, Segurança e Treino

Cobre `src/hitl/`, `src/safety/`, `src/training/`, `src/modules/`, `src/tools/` (circuit breaker,
sandbox, mcp_registry, tribunal_api_adapter). Ver [legenda global](README.md#classificação-de-cada-dado).

---

## 1. Fila HITL — `HITLRequest` / `HITLQueue`

### `HITLRequest` (dataclass)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `request_id` | str (uuid4) | persistido | add_request → store/WS/agente | hitl_queue.py:36 |
| `agent` | str | entrada→persistido | autonomy → request | :37 |
| `action` | Dict | entrada→persistido | action dict → request/WS/decisão | :38 |
| `context` | Dict | entrada→persistido | autonomy context → request/WS | :39 |
| `created_at` | str (ISO UTC) | persistido | → cálculo response_time | :40-42 |
| `status` | str (pending\|approved\|rejected\|timeout) | intermediário→persistido | record_decision/_mark_timeout | :43 |
| `decision` | Dict? | saída→persistido | record_decision → wait_for_decision | :44 |
| `decided_at` / `decided_by` | str? / str? (operator_id) | persistido | decisão/timeout | :45-46 |

### Payloads de decisão e WebSocket
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| decisão: `approved, modifications?, feedback?, operator_id(def "manual_operator")` | mix | entrada→saída | operador → request.decision → agente | :281-286 |
| `response_time` (decided−created, segundos) | float | transiente | → DecisionMetricsCollector | :275-277 |
| timeout return `{approved:False, reason:"timeout"}` | Dict | saída | _mark_timeout | :260 |
| WS event: `event_type (new_request/decision_made), data(=request.to_dict())` | Dict | saída(WS) | callback | :210,303 |

### Estruturas / store
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `_SHARED_POLL_INTERVAL` (0.5s) | float | const | polling Redis | :29 |
| `timeout_seconds` (300) | int | config | wait_for_decision deadline | :182 |
| `_events` (`Dict[str, asyncio.Event]`) | Dict | transiente | wake-up local por request_id | :186 |
| `MemoryHITLStore._queue` (OrderedDict) / `RedisHITLStore._key` ("hitl:requests") | mix | intermediário/config | fila | :98,118 |
| `HITL_BACKEND` (memory\|redis) | env | entrada(config) | `_build_store` | :165 |
| queue depth (len pending) | int | intermediário | → update_hitl_queue_depth | :205-207 |

## 2. Autonomia Progressiva — `ProgressiveAutonomyManager`

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `consensus_threshold` (0.6) | float | config | `_requires_human_review` | progressive_autonomy.py:26 |
| `default_trust_score` (0.5) | float | config | fallback trust | :27 |
| `trust_full_threshold` (0.8) / `trust_supervised_threshold` (0.6) | float | config | níveis full/supervised | :31 |
| `agent_trust_scores` | Dict[str,float] | persistido(mem) | update_trust_score → nível | :32 |
| `action_history` (Deque maxlen 100) | Deque[Dict] | persistido(mem) | _record_action → context | :33 |
| `action["consensus"]` (def 1.0) / `action["critical"]` | float/bool | entrada | → _requires_human_review | :40,78 |
| `requires_hitl` | bool | intermediário | decide caminho | :41 |
| `final_action` (action.copy + modifications) | Dict | saída | resultado executado | :52-55 |
| autonomy_level (full\|supervised\|restricted) | str | intermediário→saída | trust → nível | :87-95 |
| retorno `{agent, action(final), executed, decision, requires_hitl}` | Dict | saída | → caller | :65-71 |
| human-approval `context` (`agent_name, autonomy_level, trust_score, recent_actions[-5]`) | Dict | intermediário→entrada(HITL) | → queue.add_request | :180-189 |
| action_history entry (`agent, action, approved, requires_hitl, decision`) | Dict | persistido(mem) | → deque | :163-171 |

## 3. PII — `PIIDetector` / `PIIMatch`

| Tipo detectado | Regex (resumo) | Fonte |
|---|---|---|
| EMAIL | `...@...\....` | pii.py:22 |
| OAB | `OAB/UF-nnnnn` | :23 |
| CNPJ | 14 dígitos | :24 |
| CPF (formatado) | `nnn.nnn.nnn-nn` | :25 |
| PHONE | `(nn) 9nnnn-nnnn` | :27 |
| CEP | `nnnnn-nnn` | :28 |
| CPF (nu) | 11 dígitos | :30 |

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `PIIMatch` (`type, value, start, end`) | frozen dataclass | saída | detect → match | pii.py:38-41 |
| `resolved` (sem overlap) | List[PIIMatch] | intermediário→saída | detect retorno | :65-71 |
| `types_found()` | Set[str] | saída | → guardrail check_no_pii | :76-77 |
| redação template `[REDACTED:{type}]` | str | config | redact | :79,89 |
| `_compiled` (List[Tuple[str,Pattern]] IGNORECASE) | List | intermediário | detector pré-compilado | :48-50 |

## 4. Guardrails / SecurityConfig

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `Guardrail` (`Callable[[str,Dict],Tuple[bool,str]]`) | tipo | — | rule signature | guardrails.py:11 |
| rules default (`check_no_pii, check_no_harmful_code, check_business_logic_consistency, check_performance_bounds`) | funções | config | validate_output | :22-27 |
| `dangerous_patterns` (`rm -rf /`, `DROP DATABASE`, `eval(`, `__import__(`) | list regex | const | check_no_harmful_code | :52-57 |
| validate_output → `(ok, violations[])` | Tuple | saída | → caller | :39 |
| `MAX_EXECUTION_TIME_SECONDS` (30) / `MAX_MEMORY_PER_TOOL_MB` (512) / `MAX_CONCURRENT_TOOLS` (5) | int | config | limites | security_config.py:12-14 |
| `FORBIDDEN_PATTERNS` (10: rm -rf, forkbomb, dd, DROP DATABASE, `<script`, `eval(`, `__import__`, `os.system`, `subprocess.`, `socket.`) | list | const | validate_tool_call/sandbox | :16-27 |
| `HIGH_RISK_TOOLS` (`database_write, send_email, make_payment, delete_resource, modify_production_config`) | set | const | requer aprovação humana | :30-36 |
| `validate_tool_call(tool, params)` → `(bool, reason)` | Tuple | entrada→saída | tool → decisão | :38-48 |

## 5. Treino — métricas e sessões

### `MetricDataPoint` / `MetricWindow` / `LearningMetricsCollector` (learning_metrics.py)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `MetricDataPoint` (`timestamp, value, metadata`) | dataclass | persistido(mem) | record → window | :18-20 |
| `MetricWindow.values` (Deque maxlen 100) | Deque | persistido(mem) | rolling window | :29 |
| `mean/std/trend(improving/declining/stable/insufficient_data)/percentile` | float/str | saída | summary/anomalies | :42-93 |
| `metrics` (`Dict[agent→metric→MetricWindow]`) | Dict | persistido(mem) | record/summary | :101 |
| `get_metric_summary` → `{metric, agent, available, data_points, statistics{mean,std,p50,p95,p99}, trend, latest, timestamp}` | Dict | saída | observabilidade | :138-155 |
| `detect_anomalies` (z-score, threshold_std 2.0) → List `{timestamp, value, z_score, deviation_percent, metadata}` | List[Dict] | saída | anomalias | :217-255 |
| `calculate_learning_rate` (Δvalor/hora, janela 24h) | float? | saída | learning rate | :257-287 |

### `TrainingManager` / `TrainingSession` / `AgentTrainingState` (training_manager.py)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `TrainingSession` (`session_id(training_{agent}_{ts}), agent_type, start_time, end_time, metrics, improvements, feedback_count, status(running/completed/failed)`) | dataclass | persistido | ciclo de treino | :23-30 |
| `AgentTrainingState` (`agent_type, total_sessions, total_feedback, current_performance, baseline_performance, learning_rate 0.01, last_training`) | dataclass | persistido | estado do agente | :36-42 |
| `feedback_queue` (defaultdict) — entry `{timestamp, task_result, user_rating, corrections}` | Dict | persistido(mem) | process_feedback | :73,133-138 |
| `min_feedback_for_training` (10) / `training_interval_hours` (24) / `auto_trigger_enabled` (False) | mix | config | gatilhos | :74-76 |
| `_storage_dir` (`/tmp/.training_state`) | Path | persistido(fs) | estado em disco | :78 |
| `train_agent` → `{session_id, status, metrics, improvements, feedback_processed}` | Dict | saída | ciclo | :218-224 |
| `run_ab_test` → `{winner, statistical_significance, ..., simulated}` | Dict | saída | A/B | :273-293 |
| ledger decision_types: TRAINING_SESSION_STARTED, TRAINING_COMPLETED, TRAINING_FAILED, AB_TEST_COMPLETED | str+Dict | persistido | → DecisionLedger | :104-291 |

## 6. Módulos / Slots (plugin)

### `ModuleManifest` (manifest.py) / `FrontendSlot` (slots.py)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `module_id, name, version(1.0.0), description, capabilities[], agent_types[], endpoints[], is_active(True), slot?` | ModuleManifest | entrada→persistido | id/db/list_active | manifest.py:16-24 |
| `FrontendSlot` (`label, icon, route, order(0), enabled(True), screen_id?`) | dataclass | entrada→saída | item de menu SPA | slots.py:12-17 |

### `BUILTIN_MODULES` (core.py) — valores concretos
| module_id | version | capabilities | agent_types | endpoints | slot(label/route/screen_id) |
|---|---|---|---|---|---|
| `juridico_core` | 2.0.0 | process_query, jurisprudence_search, decision_logging | SupervisorAgent, TribunalAgent | /api/v1/tasks, /api/v1/history | Consultas Jurídicas / /app/juridico / assistant |
| `legislativo` | 2.0.0 | legislative_analysis, bills_search | FunctionalService | /api/v1/proposicoes-legislativas, /api/v1/analises-legislativas | Análise Legislativa / /app/legislativo / legis |
| `jurisprudencia` | 2.0.0 | jurisprudencia_search, cnj_datajud | QueueWorker | /api/v1/jurisprudencia | Jurisprudência / /app/jurisprudencia / juris |
| `cadastro_risco` | 1.0.0 | due_diligence_360, fiscal_profile, risk_scoring | FiscalAgent | /api/v1/fiscal/due-diligence/{cnpj} | Due Diligência / /app/fiscal/due-diligence / due-diligence |
| `consultoria_tributaria` | 1.0.0 | tax_advisory, rag_tributario, guardrails_cj001 | FiscalAgent | /api/v1/fiscal/consultoria | Consultoria Tributária / /app/fiscal/consultoria / consultoria |

### `ModuleRegistry` (registry.py)
`_modules` (Dict, persistido), `_subscribers` (List[asyncio.Queue], SSE), `broadcast(event)` → put_nowait,
`sync_to_db` upsert `{id, name, version, is_active, created_at}` (Module ORM, gate `DATABASE_URL`).

## 7. Circuit Breaker (circuit_breaker.py)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `CircuitState` (CLOSED "closed", OPEN "open", HALF_OPEN "half_open") | Enum | — | estado | :25-27 |
| `_CIRCUIT_STATE_VALUE` (0.0/0.5/1.0) | Dict | const | gauge Prometheus | :62-66 |
| `CircuitBreakerConfig` (`name "circuit_breaker", failure_threshold 5, recovery_timeout 60.0, success_threshold 1, half_open_max_calls 1`) | dataclass | config | comportamento | :34-38 |
| `CircuitBreakerOpenError` (`retry_after, name, state`) | Exception | saída | → _metadata retry_after/circuit_state | :49-59 |
| estado interno (`_state, _failure_count, _success_count, _half_open_calls, _opened_at, _last_failure_time`) | mix | intermediário | máquina de estados | :158-165 |
| snapshot `get_state()` (`name, state, failure_count, success_count, half_open_calls, opened_at, last_failure_time, time_until_half_open, can_execute`) | Dict | saída | observabilidade/metadata | :252-262 |
| métricas: circuit_breaker_state, _failures_total, _success_total, _rejections_total, _transitions_total | Gauge/Counter | persistido | monitoramento | :87-107 |
| `_REGISTRY` (Dict[str,CircuitBreaker]) | Dict | intermediário | registro global | :114 |

## 8. Tribunal Adapter (tribunal_api_adapter.py) + schemas

### Schemas Pydantic (tribunal_schemas.py, entrada/saída)
- `TribunalStatusResponse` (`status` Literal operacional/instabilidade/degradado/offline, `ultima_atualizacao` ISO, `mensagem`, `tempo_resposta?`, `servicos_ativos?` 0-100).
- `ProcessoMovimentacao` (`data` ISO, `descricao`, `tipo?`).
- `ProcessoResponse` (`numero_processo` len≥5, `situacao`, `classe_processual?`, `assunto?`, `ultima_movimentacao?`, `orgao_julgador?`, `valor_causa?`, `partes?`, `movimentacoes?`).
- `ProcessoMovimentacoesResponse` (`numero_processo`, `movimentacoes[]`, `total_movimentacoes` validado).

### Adapter (config, respostas, fallback)
| Dado | Tipo | Classe | Fonte |
|---|---|---|---|
| `API_CONFIGS["TJSP"]` (base_url `api.tjsp.jus.br/v2`, auth bearer, timeout 10, rate 100/60) | Dict | config | :98-103 |
| `API_CONFIGS["TJMG"]` (base_url `api5.tjmg.jus.br`, auth api_key, rate 60/60) | Dict | config | :104-109 |
| `TRIBUNAL_CIRCUIT_CONFIGS` (ft=3, rt=30, st=2, homc=2) + env overrides `{PREFIX}_CB_*` | config | config | :76-91,520-531 |
| `RateLimiter._timestamps` (Deque[float] monotonic, sliding window 60s) | Deque | transiente | :37 |
| `get_status`/`get_processo` retorno + `_metadata{source, tribunal, timestamp, circuit_breaker}` | Dict | saída | :136-212 |
| `_metadata.source` (real_api/datajud/simulated), `.fallback`, `.circuit_state`, `.retry_after_seconds` | mix | saída | :148,299,550-552 |
| DataJud query `{query{match{numeroProcesso}}, size:1}`; `normalized` (20 díg zfill); env `DATAJUD_API_KEY` | Dict/str/env | intermediário/secret | :220-231 |
| DataJud processo data (`numero_processo, situacao, classe_processual, assunto, ultima_movimentacao, orgao_julgador, valor_causa, grau, data_ajuizamento, tribunal, movimentos, _metadata`) | Dict | intermediário→saída | :282-305 |
| tenacity retry (stop=3, wait exp min2 max10) | decorator | config | :469-495 |

## 9. Sandbox / MCP

| Dado | Tipo | Classe | Fonte |
|---|---|---|---|
| `DockerSandbox` (`image "python:3.11-slim", network_disabled True`); run(command, environment?, timeout 30) → logs(str) | dataclass | config/saída | docker_sandbox.py:18-44 |
| `SecureToolSandbox` (`execution_timeout 30, memory_limit_mb 512, cpu_quota 0.5`); exec → `{tool, output, sandboxed}` ou `{tool, params, sandboxed:False, message}`; env `{PARAMS: json.dumps(params)}` | dataclass/Dict | config/saída | secure_executor.py:26-53 |
| `_validate_security` → `(is_safe, reason)` via SecurityConfig | Tuple | intermediário | secure_executor.py:55-60 |
| `MCPToolRegistry.tools` (Dict[str,ToolCallable]); core tools `analyze_code_quality`/`generate_tests`/`optimize_performance` | Dict/fns | intermediário/saída | mcp_registry.py:15-43 |

> **Fluxos transversais:** `PIIDetector.types_found` alimenta `GuardrailSystem.check_no_pii`;
> `SecurityConfig.FORBIDDEN_PATTERNS/HIGH_RISK_TOOLS` são consumidos por `SecureToolSandbox`;
> `ProgressiveAutonomyManager` → `HITLQueue` (context com trust + últimas 5 ações);
> `CircuitBreaker.get_state()` embutido em `_metadata.circuit_breaker` das respostas do adapter.
