# 02 — Dicionário de Dados: Agentes e Orquestração

Cobre `src/agents/`, `src/core/`, `src/orchestrator.py`, `src/orchestration/`, `src/consensus/`,
`src/planning/`, `src/parallel/`, `src/evaluation/`, `src/chains/`, `src/routing/`, `src/prompts/`.
Ver [legenda global](README.md#classificação-de-cada-dado).

---

## 1. Classificação de Intenção — `ClassifiedIntent` / `IntentClassifier`

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `tribunais` | List[str] | saída | LLM/keyword → Supervisor | intent_classifier.py:36 |
| `operacao` | str | saída | LLM/keyword → routing | :40 |
| `parametros` | Dict (`numero_processo`, `tema`, `periodo`) | saída | extração → intent | :44 |
| `confidence` | float 0-1 | saída | LLM/heurística → threshold | :48 |
| `reasoning` | str | saída/persistido | → ledger INTENT_CLASSIFIED | :54 |
| `valid_codes` | set (TJSP,TJMG,TJRS,TJRJ,STF,STJ,TST) | transiente | validator | :62 |
| `CLASSIFICATION_PROMPT` | str template `{user_input}` | intermediário | → `_call_llm` | :69 |
| `llm_enabled` | bool | intermediário | gate LLM vs keyword | :125 |
| `raw_output` / `parsed` | str/Dict | transiente | LLM JSON → model_validate | :162-163 |
| `elapsed` / `estimated_cost` | float | transiente | log (≈$0.00002/token) | :172-173 |
| `keywords_complexos` / `tribunals_mentioned` | List/int | transiente | `should_use_llm` (len>50, ≥2 tribunais) | :187,207 |
| `lowered` / operações heurísticas | str/List | transiente | `_keyword_classify` fallback | :279-311 |
| `numero_processo`/`tema`/`periodo` | str | intermediário | `_extract_parameters` | :401-419 |
| `inferred` (`.8.26.`→TJSP, `.8.13.`→TJMG, `.8.21.`→TJRS) | str | transiente | infer tribunal do nº processo | :340,423 |

## 2. Dados de Tarefa — `SupervisorAgent.process_task`

### Entrada e perfil
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `task_description` | str | entrada | caller → Supervisor | supervisor_agent.py:370 |
| `user_profile` | GenericUserProfile? | entrada | modula formalidade/área | :372 |
| `cliente_profile` | ClienteProfile? | entrada | linguagem cliente (gate LGPD) | :373 |
| `cliente_profile.consentimento_lgpd` | bool | intermediário | gate A9 (omite dados) | :387 |
| `effective_areas`/`effective_formality`/`effective_tecnicidade` | List/str/int | intermediário | → ledger metadata | :397-405 |
| `sanitized_task` | str | intermediário | sanitizer → todo o fluxo | :413 |
| `start_time` | float | transiente | duração total | :409 |

### Memória (recall)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `recalled_memories` | List[Dict] | intermediário | `memory.recall_similar(k=3)` → cache | :431 |
| `memory_cache_hit` | bool | intermediário | gate reuso | :433 |
| `cached_result` | Dict? | intermediário | JSON snapshot deserializado | :434,478 |
| memory entry: `original_task, similarity_score, tribunals, result_snapshot` | keys | persistido | VectorMemory → recall | :452-464 |
| `cache_threshold` (0.85 / 0.1 manual) | float | transiente | gate cache | :466-467 |
| `similarity_override_threshold` (0.5 / 0.1) | float | transiente | override intent.tribunais | :522 |

### Roteamento / consenso (locais intermediários e transientes)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `intent` | ClassifiedIntent | intermediário | `_classify_intent` → routing | :498 |
| `tribunal_codes` | List[str] (upper) | intermediário | → delegação/consenso | :532 |
| `requires_consensus` | bool | intermediário | gate consenso | :543 |
| `final_result` | Dict | intermediário | delegação/agregação → response | :576,730,844 |
| `consensus_payload` / `consensus_used` | Dict?/bool | intermediário | `_process_with_consensus` → response | :711-712 |
| `consultation_responses` | Dict[str,Dict] | intermediário | consulta paralela → consenso | :713,722 |
| `consensus_strength_value` | float | intermediário | → HITL gate/metrics | :747 |
| `single_source` (≥2 esperados, <2 resp.) | bool | intermediário | HITL gate C1 | :781 |
| `weak_consensus` (<0.6) | bool | intermediário | HITL gate | :784 |
| `reason` (`weak_consensus`/`single_source_consensus`) | str | transiente | → ledger/response | :791 |
| `delegated_tasks` / `results` / `errors` | List | transiente | asyncio.gather | :826-839 |
| `correlation_id` (uuid4 hex) | str | transiente | mascaramento de erro (advanced) | :235 |

### `task_record` (persistido em `task_history`)
`task, tribunals, intent(model_dump), recalled_memories, result, execution_time, recall_time, parallel,
memory_cache_hit, consensus_used, consensus, consensus_strength, consensus_decision, consensus_acceptable,
timestamp` — Dict, persistido em `self.task_history` (supervisor_agent.py:607-623, 884-900).
`active_delegates: Dict[str,TribunalAgent]` — cache de agentes por tribunal (persistido, :36).

### Response payload (saída)
`status` (`success`/`weak_consensus`/`pending_human_review`/`error`), `supervisor_result`,
`tribunals_used`/`tribunals_consulted`, `intent{operacao,confidence}`, `memory{recalled_count,recall_time,
cache_hit}`, `task_id` (`task_%04d`), `execution_time`, `parallel`, `timestamp`,
`consensus{strength,decision_maker,dissenting_opinions,acceptable,decision}` (supervisor_agent.py:920-962).

### Propostas e estimativa de confiança
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `propostas` (`{agent:{confidence,proposal}}`) | Dict | intermediário | → `reach_consensus` | :199,1162 |
| `_estimate_response_confidence` (base 0.8 ± status/source `real_api`/`simulated`/`fallback`) | float | transiente | ajuste de confiança | :1129-1152 |
| A2A `send_tasks`: `query, consultation_id (consult_{n}), requires_response` | Dict | transiente | send_to_agent | :1089-1096 |
| `_aggregate_results`: `status(no_results/multiple_results), count, tribunals, tribunals_queried` | Dict | intermediário/saída | → final_result | :1218-1235 |

**Ledger decision_types emitidos:** ADVANCED_TASK_RECEIVED, TASK_RECEIVED, INTENT_CLASSIFIED,
MEMORY_RECALLED, MEMORY_CACHE_HIT, MEMORY_STORED, DELEGATED_TO_INTELLIGENCE,
MULTI_TRIBUNAL_DECOMPOSITION, AGENT_CREATED, CONSULTATION_ERROR, CONSENSUS_REACHED, CONSENSUS_WEAK,
HITL_REQUIRED, TASK_COMPLETED, TASK_ERROR (PII sempre redigida antes de persistir).

## 3. Consenso — `WeightedConsensusEngine` / `AgentVote`

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `AgentVote.agent/score/confidence/weight/proposal` | mix | intermediário | vote → cluster | weighted_voting.py:15-19 |
| `DEFAULT_WEIGHTS` (tjsp 1.0, tjmg 0.95, tjrs 0.9, tjrj 0.92, stf 1.1, primary_tribunal 1.0, secondary_tribunal 0.85, auditor 0.8) | Dict | config | pesos por agente | :24 |
| `proposals` (entrada `{agent:{confidence,proposal}}`) | Dict | entrada | → reach_consensus | :56 |
| `cluster_scores` / `cluster_members` | Dict | transiente | acumulação por proposta | :76-77 |
| `cluster_key` (JSON serial. determinística) | str | transiente | agrupamento | :95,190 |
| `consensus_strength` (min(1, winning_score)) | float | saída | → Supervisor | :147 |
| `dissenting` (`{agent,score,proposal}`) | List[Dict] | saída | dissenting_opinions | :134-145 |
| `agreement_ratio` / `participant_count` / `agreeing_count` | float/int | saída | métricas concordância | :153-156 |
| result: `decision_type, decision_maker, decision, consensus_strength, dissenting_opinions, confidence_distribution, participant_count, agreeing_count, agreement_ratio, single_source` | Dict | saída | → Supervisor/Orchestrator | :165-176 |

## 4. Raciocínio CoT — `ArchitectAgent`

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `_use_llm` (env `ARCHITECT_COT_LLM`) | bool | config | enrich gate | architect_agent.py:43 |
| `reasoning_history` | List[Dict] | persistido | append de payloads CoT | :46 |
| `analysis_steps` (5 passos) | List[str] | intermediário/saída | → chain_of_thought | :122 |
| `detected` / `unique_tribunals` | List[str] | transiente/intermediário | tribunais brutos → identificados | :159,179 |
| `recommendation` (`Consultar tribunais: ...`) | str | saída | → Supervisor extract | :193 |
| `confidence` (`0.6+0.1×min(n,3)`) | float | saída | reasoning payload | :199 |
| `reasoning_payload` (`problem_analysis, chain_of_thought, recommendation, identified_tribunals, confidence, timestamp`) | Dict | saída/persistido | reason_with_cot → history | :201-208 |
| `create_plan` output (`goal, architecture, components, patterns, risks, mitigations, estimated_effort`) | Dict | saída | plano arquitetural | :313-321 |

## 5. Planejamento

### `AdaptivePlanner` (adaptive_planner.py)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `plan_history` | List[Dict] | persistido | planos criados/replanejados | :17 |
| `failure_patterns` (`{action}_{reason}`→count) | Dict[str,int] | persistido | tracking de falha | :19,105 |
| plan: `plan_id(uuid), task_id, goal, steps, estimated_duration, created_at, adaptive, confidence` | Dict | saída | create_adaptive_plan | :22-31 |
| step: `step, action(analyze/design/implement/validate), description, estimated_time, dependencies, can_fail` | Dict | intermediário | `_decompose_task` | :37-77 |
| `estimated_duration` (base 60 ×1.5 alta prio ×2 complexo) | int | intermediário | `_estimate_duration` | :80-86 |
| `confidence` (0.8, −0.1 se >5 steps/>120 dur, min 0.3) | float | intermediário | `_calculate_plan_confidence` | :88-94 |
| recovery step: `step, action(diagnose/fix), recovery, retry` | Dict | intermediário | `_create_recovery_steps` | :144-170 |
| `analyze_failure` (`error_type, error_message, failed_at, plan_id, reason(timeout/memory_limit/unknown), suggestion`) | Dict | saída | diagnóstico | :182-189 |

`AdaptiveReplanner`: `failure_history` (persistido), `execute_with_replanning` (`plan, result, attempts`).
`HierarchicalPlanner`: root (`goal, steps, alternatives, confidence 0.8`), step (`description, depth,
confidence 0.7, substeps, alternatives`).

## 6. Orquestração

### `UnifiedOrchestrator` (unified_orchestrator.py)
| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `task` (`{task_id, description, priority, complexity}`) | Dict | entrada | execute_complex_task | :57 |
| `plan` | Dict | intermediário | planner → steps/proposals | :63 |
| `proposals` (`architect/developer/auditor`→`{confidence,proposal}`) | Dict | intermediário | `_get_squad_proposals` → consensus | :64,112-145 |
| `consensus` | Dict | intermediário | reach_consensus, gate 0.7 | :65 |
| `approval` | Dict | intermediário | autonomy gate | :68 |
| `execution_results` | List[Dict] | intermediário | `_execute_plan_steps` → validation | :80 |
| `final_validation` (`approved, confidence, issues, agent_scores`) | Dict | saída | auditor.validate_results | :81 |
| memory decision: `task_id, task, plan, results, validation, context_recall, duration_seconds` | Dict | persistido | remember_decision("orchestrator") | :85-97 |
| `technical_score` (aggregates.confidence) | float | transiente | replan gate <0.6 | :178 |
| `agent_name` (analyze→architect, design→designer, implement→developer, validate→auditor, deploy→ops) | str | transiente | `_select_agent_for_step` | :152,188-196 |
| result: `success, task_id, plan, consensus, results, validation, confidence` | Dict | saída | → caller | :102-110 |

`AgentOrchestrator` (orchestrator.py): `task` (str), `rag_context` (Optional[str]),
`execution` (AgentExecution), `evaluation` (Dict) — pipeline SafeAgentBase/RAG/MCP.

## 7. SafeAgentBase — dados transientes de guardrail

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `_recent_tasks` (Deque, maxlen `max_repeated_tasks*2`) | Deque[str] | transiente/persistido | loop protection | safe_agent_base.py:132 |
| `_tools_in_use` (Counter) | Counter[str] | persistido | contagem de uso de tool | :134 |
| `task_fingerprint` (SHA-256 hex) | str | transiente | `_fingerprint_task` → loop check | :187,237-239 |
| execute output: `task, context, completed, output(executed::{task}), guardrail_violations, capability` | Dict | saída | → orchestrator | :196-207 |
| `AgentExecution` (`task, context, completed, resource_usage, guardrail_violations, output`) | dataclass | saída/persistido | telemetria → evaluator | :265-283 |
| InputSanitizerGuard `_suspicious_patterns` (XSS/SQLi/path traversal) | List[tuple] | config | validate | :56-67 |
| EthicalBoundaryGuard `blocked_terms` (senha, password, credencial, private_key) | List | config | validate | :97 |
| ResourceLimitGuard `MAX_TASK_LENGTH` (5000) | int | config | validate | :109 |

## 8. TribunalAgent — execução e resultado

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `task` (entrada) → `sanitized_task` | str | entrada→intermediário | execute_task | tribunal_agent.py:41-45 |
| `operation` (status/process_query/jurisprudencia/generic) | str | intermediário | dispatch | :46,216-234 |
| `result`: `tribunal, operation, status, data, metadata, task, latency` | Dict | saída/persistido | → Supervisor | :68-72 |
| process_query: `process_number, rag_query, rag_context(documents/metadatas), processo_payload` | mix | intermediário | RAG + API | :255-318 |
| jurisprudencia: `tema, total, processos, metadata` | Dict | saída | `_jurisprudencia_search` | :358-366 |
| A2A `_handle_data_request`: `query, process_number, success, data, error` | Dict | entrada/saída | mensagem A2A | :86-125 |
| `_generate_process_number` (`{rand}-00.2024.8.26.0100`) | str | transiente | fallback nº | :397-399 |

## 9. Agentes Squad — proposta/resultado

| Agente | Output (saída) | Fonte |
|---|---|---|
| **Auditor** | `success, agent, initial, reflection, final, confidence`; `validate_results`→`approved, confidence, issues, agent_scores`; `score_agent_result` (0.5 base + bônus) | auditor_agent.py:77-214 |
| **Developer** | ReAct: `history[{iteration,thought,action,observation}]`, `final{status,history,final_output,confidence 0.9/0.4}` | developer_agent.py:67-135 |
| **Designer** | `success, agent, pattern, theme, components, colors, typography, responsive, accessibility, confidence 0.85` | designer_agent.py:60-89 |
| **Ops** | `success, agent, deployment{strategy,stages,rollback_plan,health_checks,scaling}, monitoring{metrics,alerts,dashboards,logging}, confidence 0.9` | ops_agent.py:60-91 |
| **Exploration** | `success, agent, report` | exploration_agent.py:56 |
| **Recovery** | `success, agent, actions` | recovery_agent.py:51 |

## 10. Agentes legado (workers de fila) e clientes

- `agente_jurisprudencia`: `tarefa {id_tarefa, descricao}` (Redis brpop) → `resultado {id_tarefa,
  agente:"jurisprudencia", status:"concluido", dados}` (Redis `fila:resultados`).
- `agente_legislativo`: `tema` (entrada) → `dados_projetos` (Câmara) → `contexto` → `prompt`/`resultado`
  (OpenAI→Ollama→fallback).
- `TribunalAPIClient`: `API_ENDPOINTS` (TJSP/TJMG base_url/auth/rate_limit), `_rate_limit_tracker`
  (Deque[datetime] maxlen 1000), respostas/`{error, status_code, fallback}`, auth via env `{code}_API_TOKEN`/`_API_KEY`.

## 11. Paralelismo, cadeias, avaliação, roteamento

| Dado | Tipo | Classe | Fonte |
|---|---|---|---|
| `ParallelResourceManager.limits` (`{max_concurrent:5}`) → `semaphore` | Dict/Semaphore | config/transiente | resource_manager.py:16-25 |
| `ChainStep` (`name, execute`); `current` (input rolante); `max_retries` (3) | dataclass/Any/int | config/intermediário | resilient_chain.py:11-24 |
| `EvaluationRecord` (`agent_type, metrics, timestamp, context`); evaluate → `{agent_type, timestamp, metrics, aggregates(mean últimos 50)}` | dataclass/Dict | persistido/saída | continuous_evaluator.py:13-62 |
| `TrajectoryEvaluator` scores (`task_completion, efficiency, safety`) | Dict | saída | continuous_eval.py:23-28 |
| `RouteStats` (`success, failure, total_latency` + `calls, success_rate, average_latency`); `_routes` (`Dict[(agent,route),RouteStats]`) | dataclass/Dict | persistido | learning_router.py:11-46 |
| `ABTestResult` (`winner, scores, statistical_significance, samples`) | dataclass | saída/persistido | ab_testing.py:19-33 |

## 12. TribunalIdentifier e ContextAssembler

- `TribunalSpec` (frozen: `code, core, keywords, aliases, reasoning_keywords`) de `tribunals.yaml`;
  `identify_all/primary/relevant/extract_from_reasoning` → List[str] de códigos.
- `ContextAssembler`: `_MAX_CONTEXT_CHARS` (16000), `_TECNICIDADE_INSTRUCTIONS` (1-5),
  `_FORMALITY_INSTRUCTIONS`; `build_context_block` (retrieved_docs metadata/text/score → prompt truncado);
  `_format_source_label` (tipo_documento, doc_id, tribunal, data_vigencia, ementa).

> **Observações de fluxo:** os "trust scores" concretos usados no consenso são os `DEFAULT_WEIGHTS`;
> não há score de confiança aprendido por agente nestes arquivos (o análogo é `success_rate` por rota
> no `LearningRouter`). Planos/propostas/resultados trafegam como `Dict[str,Any]` não-tipado entre
> planner → orchestrator → agentes → consenso.
