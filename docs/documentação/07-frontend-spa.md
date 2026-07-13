# 07 — Dicionário de Dados: Frontend SPA (React)

Cobre `frontend/` (React 18 + Vite, **JavaScript/JSX — sem TypeScript**). Estado do cliente, payloads
de API por tela, WebSocket, SSE. Ver [legenda global](README.md#classificação-de-cada-dado).

---

## 1. Dados persistidos no cliente + Auth (`api/auth.js`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `TOKEN_KEY` = `'cij.token'` | const | persistido | chave do localStorage | auth.js:5 |
| JWT token (localStorage) | str JWT | persistido | login `access_token` → localStorage → getToken | auth.js:9-18 |
| JWT payload `sub`→userId, `roles`, `exp` | mix | intermediário | atob(token[1]) → principal (**sem verificar assinatura**) | auth.js:41-54 |
| `hasRole`/`isAdmin`(admin\|auditor)/`operatorId`(def "operator") | bool/str | intermediário | roles → App mode / hitlDecision | auth.js:56-70 |

## 2. Cliente de API (`api/client.js`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `BASE` = `import.meta.env.VITE_API_BASE \|\| ''` | str | intermediário | prefixo fetch | client.js:7 |
| `Authorization: Bearer <token>` | header | intermediário | getToken → fetch | :19-20 |
| 401 → `setToken(null)` | side-effect | persistido | limpa token | :31-34 |
| `ApiError {message, status}` | Error | intermediário | request → toast | :9-15 |
| `wsUrl(path)` → `?token=<enc>` | str (ws/wss) | intermediário | getToken → WebSocket | :52-59 |

### Payloads por função `api.*` (request → response consumida)
| Função | Request | Response |
|---|---|---|
| `login(username, password)` | POST /auth/login | access_token |
| `submitTask(task_description)` | POST /api/v1/tasks | supervisor_result, intent, tribunals_used, processos, data.*, metadata.* |
| `history(limit)` | GET /api/v1/history?limit | history[]{timestamp, task, operation, status} |
| `jurisprudencia({tribunal,q,tema,assunto[],grau,size})` | GET /api/v1/jurisprudencia | processos[], total, source, fallback, error |
| `legislativeBills(q,{pagina,itens})` | GET /api/v1/proposicoes-legislativas | dados[], links[]{rel} |
| `legislativeAnalysis(tema)` | POST /api/v1/analises-legislativas | analise_ia/analysis |
| `hitlPending()` / `hitlStats()` | GET /api/v1/hitl/pending, /stats | requests[]; pending, approved_today, rejected_today |
| `hitlDecision(payload)` | POST /api/v1/hitl/decisions {request_id, approved, modifications?, feedback, operator_id} | (ignorado) |
| `trainingStats/History/Active/Train` | GET/POST /api/v1/training/* | stats, sessions/history, active_count, improvements |
| `agents/agentDetail/agentInvoke/updateAgentTrust` | GET/POST/PATCH /api/v1/agents/* | agents[], trust_score, autonomy_level |
| `ledger(params)` / `ledgerExportUrl` | GET /api/v1/ledger[.csv] | entries[], count |
| `autonomyConfig/updateAutonomyConfig` | GET/PUT /api/v1/autonomy/config | config, decision_table |
| `monitoringHealth()` | GET /api/v1/monitoring/health | circuit_breakers[], a2a, hitl_queue_depth |
| `getProfile/updateProfile/deleteProfile/…Area/…Clientes` | GET/PUT/DELETE/POST /api/v1/profile[/area,/clientes] | profile, cliente[] |
| `intelligence360(identifier, expandQsa)` | POST /api/v1/intelligence/graphql {query, variables} | ver GraphQL abaixo |
| `fiscalJob/Achados/Registros/Lote/Apuracao` | GET/POST /api/v1/fiscal/escrituracoes/{id}/* | status, achados/items, registros, resumo/hitl, apuracoes/tributos |
| `retificacaoComparar/ValidarLayout/Gerar` | POST /api/v1/fiscal/retificacao/* {escrituracao_id} | diff/alteracoes/changes |
| `perDcompTipos/Gerar/Validar` | GET/POST /api/v1/fiscal/per-dcomp/* | tipos[], ficha |
| `transmissaoCircuit/Enviar/Status` | GET/POST /api/v1/fiscal/transmissao/* | open, status, protocolo/protocol/id, recibo |
| `get/post/put/del(path)` | genérico | vários (fiscal analytics, workbench, vault, consultoria) |

**GraphQL `intelligence360`** (campos consumidos): queryId, identifierMasked, identifierType, riskScore,
riskDimensions{name,score}, riskFactors{code,description,weight,source,dimension},
relatedParties{nome,vinculo,tipo,fonte,totalOcorrencias,homonimoPossivel,resumo}, recommendations,
summary, hitlStatus, results{source,status,dataMode,latencyMs,totalAvailable,items,error}.

## 3. WebSocket HITL (`api/hitlSocket.js`)
- URL `/api/v1/hitl/ws`; status `connecting`/`connected`/`disconnected`; frame `JSON.parse(e.data)`;
  reconnect backoff `min(1000*2^retry, 15000)`ms.
- Eventos: `new_request`/`pending_request` → append; `decision_made` → filter-out (por `request_id`).

## 4. SSE Slots (`hooks/useSlots.js`)
- `slots[]` (GET `/api/v1/slots` → `data.slots`), slot `{screen_id, label, icon}`;
  EventSource `/api/v1/slots/stream` → mensagem não-`:` → re-`loadSlots()`.

## 5. Estado global (`state.js`)
| Dado | Tipo | Classe | Fluxo |
|---|---|---|---|
| `store.selectedRequest` | obj? | intermediário | HitlScreen → HitlDetail (read/clear) |
| `store.consultaProcesso` | str CNJ? | intermediário | Invest360 → ProcessScreen (consume+clear) |
| `humanizeAction(req)` → `{critical, consensus, label, target, tribunal, why, agentName, autonomy}` | obj | intermediário | req.action/context → HITL cards (regras DMN #1-3) |
| `fmt(n)` (pt-BR 2 casas) | fn | transiente | display |

## 6. App shell (`App.jsx`)
`authed`, `mode`(user/admin), `route`(screen id), `pendingCount`, `dynamicSlots`, `principal`,
`crumb`(TITLES[route]), `NAV`/`TITLES` (maps estáticos). Login form: `username`, `password`, `error`,
`busy`. Contexto `ToastProvider` (`toasts[]{id,kind,message,action}`, helpers push/success/error/info).

## 7. Formulários e dados por tela

### User
| Tela | Entradas (usuário) | Saídas (renderizadas) |
|---|---|---|
| AssistantScreen | draft (textarea), SUGGESTIONS | messages[]{role,text/data/error}, intent/tribunals/confidence, jurisResults[]{processos} |
| ProcessScreen | numero (CNJ, de store) | data.*{orgao_julgador,classe_processual,grau,situacao,data_ajuizamento,ultima_movimentacao,valor_causa,assunto}, meta.source, movimentos[] |
| JurisScreen | tema, sel[] (tribunais) | results por tribunal {processos[], total, source, fallback, error}; ProcessoCard fields |
| LegisScreen | tema, temaMais, pagina | bills{dados[],links[]}, analysis{analise_ia} |
| HistoryScreen | (nenhuma) | rows[]{timestamp, task, operation, status} |
| ProfileScreen | name, oab_number, preferred_language, preferred_formality, nivel_tecnicidade, notify_enabled, privacidade_enviar_llm, especialidades[]; newCliente{nome, nivel_tecnicidade_saida, tipo_pessoa, consentimento_lgpd} | profile, clientes[] |
| Invest360Screen | query, expandQsa | report (normalizeGqlReport: query_id, risk_score, risk_dimensions[], risk_factors[], recommendations[], summary, hitl_status, results{}, related_parties[]) |
| PrivacyScreen | (estática, sem fluxo) | texto LGPD Art.18 |

### Fiscal
| Tela | Entradas | Saídas |
|---|---|---|
| EscrituracaoScreen (wizard 8 passos, sessionStorage f_step/f_max/f_eid) | file, regime, uf, periodo; edições de lote | escrit{cnpj_masked, periodo, regime, total_registros/erros/avisos, status}; achados; registros; apuração; diff; ficha; protocolo |
| RetificacaoScreen | inputId (UUID) | diff[]{tipo_registro, original, retificado} |
| PERDCOMPScreen | inputId, tipo(dcomp) | tipos[], ficha{tipo, numero, periodo, credito, selic, situacao, total} |
| TransmissaoScreen | inputId?, ambiente(homologacao/producao) | circuit{open,status,latencia_ms}, protocolo, recibo |
| DueDiligenceScreen | cnpj | report{risk_score, razao_social, situacao_cadastral, fatores_risco[], partes_relacionadas[], recomendacoes[]} |
| ConsultoriaScreen | regime, cnae, porte, pergunta, nCitacoes | parecer{texto, citacoes[{fonte,trecho,url}]} |
| FiscalDashboardScreen | (nenhuma) | kpis, dist, anomalias[], historico[] (4 GETs analytics) |
| ReportsWorkbenchScreen | selectedTipo/tributo/periodo (reports); query_id/tributo/operation/sqlValidar (workbench) | resultado{total_linhas, dados[]}, CSV blob, validacaoResult{seguro, mensagem} |

### Admin
| Tela | Entradas | Saídas |
|---|---|---|
| HitlScreen | filter, reject{feedback}, focusIdx (teclado j/k/a/r/m) | list[] (pending + WS), stats{pending, approved_today, rejected_today}; decisão {request_id, approved, feedback, operator_id}; optimistic undo (6s, pendingUndo) |
| HitlDetailScreen | form{type, processo, tribunal, deadline}, justify | decisão {request_id, approved, modifications, feedback, operator_id}; context (h.agentName/consensus/autonomy/why) |
| MonitorScreen | (poll 15s) | health{circuit_breakers[]{name,state,failure_count}, a2a{status,healthy}, hitl_queue_depth} |
| LedgerScreen | agentFilter | data{entries[]{id,timestamp,decision_type,agent_type,metadata{operator_id,agent,modifications,approved,action,rule}}, count}; CSV href |
| DmnScreen | draft (consensus/trust thresholds, vírgula pt-BR) | cfg, table[] (decision_table) |
| VaultScreen | source, tenant, payload(JSON), certPath, newPayload, payloadB64 | slot_id, meta{slot_id,source,tenant_id,created_at,rotated_at,has_cert_path}, sign{is_stub,algorithm,subject_cn,serial_number,signature_b64} |
| TrainingScreen | sel (agente) | stats{total_sessions,total_feedback}, history[]{session_id,agent_type,start_time,status}, active_count, improvements |
| AgentsScreen | capFilter, task (invoke), trustDraft | agents[]{agent_id,name,type,version,status,endpoint,specialization,capabilities[],tools[],trust_score,autonomy_level,metadata{}}; result invoke; trust update {trust_score, autonomy_level} |

## 8. Notas transversais do frontend
- **JWT decodificado no cliente sem verificar assinatura** (só UX; o backend revalida).
- **localStorage** só `cij.token`; **sessionStorage** só o wizard EscrituracaoScreen (`f_step`, `f_max`, `f_eid`).
- **Optimistic UI + undo:** HitlScreen approve (janela 6s, `pendingUndo`); AgentsScreen trust update.
- **Polimorfismo de nomes de campo:** telas fiscais/processo/juris leem múltiplos aliases defensivamente
  (`severidade||sev`, `original||orig`, `credito||valor_credito`, `protocolo||protocol||id`) — os
  contratos de resposta são frouxamente acoplados.
- **Bugs notados (não corrigidos):** `ReportsWorkbenchScreen` desestrutura `showToast` de `useToast()`
  (o contexto expõe `{push, success, error, info}` — `showToast` é `undefined`); `JurisScreen._toggle`
  é código morto (`x !== x`), superado pelo handler inline.
