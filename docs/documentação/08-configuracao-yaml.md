# 08 — Dicionário de Dados: Configuração, Migrações e HTML

Cobre `config/**` (YAML que dirige comportamento em runtime), `alembic/versions/*.py` (colunas de
migração), `.env*` (catálogo de env vars) e o HTML estático servido. Ver
[legenda global](README.md#classificação-de-cada-dado).

> Árvore: `config/{contracts,fiscal,governance,integrations,memory,personas,routing,templates,tools}`.
> `config/memory/` e `config/tools/` estão **vazias**; **não há** `config/agents/`.

---

## 1. Routing — `config/routing/tribunals.yaml`

`default_tribunal` = TJSP. Por tribunal: `core` (true→`identify_all`; false→só `identify_relevant`),
`keywords` (substring), `aliases` (palavra inteira), `reasoning_keywords`. `regions`: sudeste
[TJSP,TJMG,TJRJ], sul [TJRS], nordeste [TJBA,TJPE,TJCE] (últimos 3 sem agente).

| Tribunal | core | keywords | aliases |
|---|---|---|---|
| TJSP | true | tjsp, são/sao paulo, sp | paulista |
| TJMG | true | tjmg, minas gerais, minas, mg | mineiro |
| TJRS | true | tjrs, rio grande do sul, gaúcho, rs | sul |
| TJRJ | true | tjrj, rio de janeiro, fluminense, rj | — |
| STF | true | stf, supremo, federal | — |
| STJ | false | stj, superior tribunal de justiça, superior | — |
| TST | false | tst, tribunal superior do trabalho, trabalho | — |

## 2. Governance — `config/governance/data_sources.yaml` (regra CJ-001)

Por `data_type`: `fonte`, `llm` (analise/sumarizacao/nao/nunca/exclusivo), `critico` (hard block se
true), `cache_ttl`, `zone`.

| data_type | fonte | llm | critico | cache_ttl | zone |
|---|---|---|---|---|---|
| legislacao | Planalto/LexML | analise | true | 7d | — |
| jurisprudencia | CNJ DataJud | sumarizacao | true | 24h | — |
| indice_economico | BCB/IBGE | nao | true | 1h | — |
| honorarios | Tabela OAB | nao | true | 30d | — |
| prazo_processual | CPC/CLT local | nao | true | infinito | — |
| dado_mercado_financeiro | Alpha Vantage/Finnhub | nunca | true | 5min | — |
| interpretacao | LLM | exclusivo | **false** | n/a | — |
| processo_por_numero | CNJ DataJud | sumarizacao | true | 1h | publica |
| publicacao_dje | DJEN/Comunica PJe | sumarizacao | true | 30min | publica |
| cadastro_empresa | Receita/BrasilAPI | analise | true | 24h | publica |
| eleitoral | TSE | analise | true | 24h | publica |
| protesto | CRC/CENPROT | nao | true | 15min | **restrita** |
| cadin | CADIN/Receita | nao | true | 15min | **restrita** |
| imovel | ONR/SREI | nao | true | 15min | **restrita** |
| sped_regularidade | SPED/Receita | nao | true | 24h | **credenciada** |
| internacoes_respiratorias | DATASUS/SIH-RD (ftp) | nao | **false** | 30d | publica |

`internacoes_respiratorias` extras: colunas_produto [MUNIC_RES, MUNIC_MOV, DIAG_PRINC, DT_INTER,
ANO_CMPT, MES_CMPT]; colunas_excluidas [CPF_AUT, GESTOR_CPF, NASC] (PII); supressao_k_anonimato 5.

## 3. Personas — `config/personas/*.yaml` (17 áreas)

Schema: area_key, name, persona_prompt, autores_referencia[], legislacao_principal[],
tribunal_preferencial, analise_info[], interaction_style_default (detailed/accessible/step_by_step),
response_format_hints[].

| area_key | tribunal_preferencial | style |
|---|---|---|
| juridico_generico | — | accessible |
| civil / contratual / empresarial / tributario | STJ | detailed |
| trabalhista | TST | detailed |
| penal / servidor_publico | STJ | step_by_step |
| constitucional | STF | detailed |
| administrativo / imobiliario / ambiental / digital | STJ | detailed |
| consumidor / familia_sucessoes / saude | STJ | accessible |
| previdenciario | TNU | detailed |

## 4. Fiscal Rules — `config/fiscal/rules/`

Schema: id, tipo_registro (bloco SPED), campo, descricao, severidade (erro/aviso), regimes[]
(lucro_real/lucro_presumido/simples_nacional), dica, check (DSL), uf?.

### `base.yaml` — 30 regras (amostra completa)
| id | registro | campo | sev | check |
|---|---|---|---|---|
| ICMS-001/002 | C100 | vl_bc_icms/vl_icms | erro | negative |
| ICMS-003 | C100 | vl_icms | erro | vl_icms>vl_bc_icms |
| ICMS-004 | C100 | vl_bc_icms | aviso | vl_bc_icms>vl_doc |
| ICMS-005 | C100 | aliq_icms | aviso | pct_divergence(vl_icms,vl_bc_icms,aliq_icms,0.01) |
| PIS-001/COFINS-001 | C100 | vl_pis/vl_cofins | erro | negative |
| PIS-002/COFINS-002 | C100 | vl_pis/vl_cofins | erro | >vl_doc |
| COD-SIT-001 | C100 | cod_sit | aviso | in_set cancelados & positive(vl_doc) |
| ICMS-D-001/002/003 | D100 | vl_icms/vl_bc_icms | erro | negative / vl_icms>vl_bc_icms |
| PIS-M-001 | M200 | vl_tot_cont_nc_per | erro | negative (real,presumido) |
| ICMS-E-001/002 | E110 | vl_tot_debitos/vl_tot_creditos | erro | negative |
| C170-001/002/003 | C170 | vl_bc_icms/vl_icms/aliq_icms | erro/aviso | negative / pct_divergence |
| CST-001 | C170 | cst_icms | aviso | in_set[00,10,20,70,90] & positive(vl_bc_icms) & zero_not_none(vl_icms) |
| CFOP-001 | C170 | cfop | aviso | not_missing & not_starts_with_any[1,2,3,5,6,7] |
| DT-DOC-001/NUM-DOC-001 | C100 | dt_doc/num_doc | aviso | missing |
| CHV-NF-001 | C100 | chv_nfe | erro | eq_str(cod_mod,55) & (missing OR str_len_ne 44) |
| PIS-M210-001/002 | M210 | vl_bc_cont/aliq_pis_perc | erro/aviso | negative / pct_divergence |
| COFINS-M610-001/002 | M610 | vl_bc_cont/aliq_cofins_perc | erro/aviso | negative / pct_divergence |
| D-COD-SIT-001 | D100 | cod_sit | aviso | in_set cancelados & positive |
| M600-001 | M600 | vl_tot_cont_nc_per | erro | negative |
| ST-001/002/003 | C100 | vl_icmsst/vl_bc_icms_st | erro/aviso | negative / vl_icmsst>vl_bc_icms_st |
| IPI-001/002/003 | C100 | vl_ipi/vl_bc_ipi | erro/aviso | negative / vl_ipi>vl_bc_ipi |
| E520-001/002 | E520 | vl_deb_ipi/vl_sd_ipi | erro/aviso | negative |

`apuracao_config`: pis_cumulativo_aliq "0.0065" (0.65%), cofins_cumulativo_aliq "0.03" (3%).

### `uf/SP.yaml` (alíquotas 18/4/7/12) e `uf/RJ.yaml` (20/22/4/7/12)
ICMS-SP-001/002 (C100/C170 aliq_icms, `not_in_numeric_list` tol 0.1); ICMS-SP-003 (zero_not_none).
ICMS-RJ-001/002/003 análogo com 20/22% (luxo).

## 5. Risk Scoring — `config/integrations/risk_scoring.yaml`

Por factor: peso, dimension, janela_anos?.

| factor | peso | dimension |
|---|---|---|
| protesto_ativo | 30 | patrimonial |
| cadin_pendencia | 15 | fiscal |
| processos_total_gt_5 | 15 | juridico |
| execucoes_gt_2 | 10 | juridico |
| imovel_transferencia_recente | 10 | patrimonial (janela 2 anos) |
| empresa_situacao_irregular | 10 | fiscal |
| publicacao_execucao_recente | 5 | juridico |
| qsa_socio_com_processos | 10 | societario |
| qsa_socio_com_publicacoes | 5 | societario |

Escalares: max_score 100; hitl.enabled true; hitl.threshold 70. Recomendação por factor + `score_gte_70`.

## 6. Integrations — `config/integrations/sources.yaml`
`defaults`: enabled true, mode real, timeout 10, rate_limit_per_minute 30, cache_ttl 900. Fontes:
datajud (ttl 3600, rate 60), djen (ttl 1800), receita_cnpj (ttl 86400), tse (ttl 86400), crc_protestos/
cadin/onr_imoveis (**mode mock**, restrita, ttl 900). qsa_expansion.enabled true, max_socios 5.
Precedência: env `INTEGRATIONS_{SOURCE}_{KEY}` > arquivo.

## 7. Contracts — `config/contracts/clausulas_risco.yaml`
| regra | categoria | base_legal | severidade |
|---|---|---|---|
| exoneracao_responsabilidade | Exoneração de responsabilidade | CDC 51,I; CC 424 | alta |
| renuncia_direitos | Renúncia de direitos | CDC 51,I | alta |
| alteracao_unilateral | Alteração unilateral | CDC 51,XIII | alta |
| foro_eleicao | Foro de eleição | CPC 63; CDC 51,IV | media |
| clausula_penal | Cláusula penal | CC 412,413 | media |
| rescisao_imotivada | Rescisão unilateral | CC 473 | media |
| dados_pessoais_lgpd | Dados pessoais (LGPD) | LGPD 7,18 | baixa |

## 8. Templates de peças — `config/templates/pecas.yaml`
| peça | base_legal | campos_obrigatorios |
|---|---|---|
| peticao_inicial | CPC 319 | juizo, qualificacao_autor, qualificacao_reu, fatos, fundamentos, pedido, valor_causa |
| contestacao | CPC 335-342 | juizo, processo, qualificacao_reu, merito, pedido |
| procuracao | CPC 105 | outorgante, outorgado, poderes |

## 9. Migrações Alembic — `alembic/versions/`

Cadeia linear 0001→0002→0003→0004. `env.py`: injeta `DATABASE_URL`, converte `postgres://`→
`postgresql://`, remove `+asyncpg` (psycopg2 síncrono); `target_metadata = Base.metadata`.

- **0001** (initial schema): tenant, module, license, ledger_entry, fiscal_audit.
- **0002** (canonical fiscal): periodo_fiscal, escrituracao_fiscal, registro_fiscal, documento_fiscal.
- **0003** (apuração): apuracao_fiscal (tributo, periodo_competencia, total_debitos/creditos,
  saldo_credor_anterior, saldo_apurado, situacao, divergencias, detalhes).
- **0004** (retificação): ALTER escrituracao_fiscal +`parent_id`(FK self, idx); CREATE nota_correcao
  (escrituracao_original_id, escrituracao_retificada_id unique, motivo, resumo_mudancas, aprovado_por).

> Colunas completas por tabela em [documento 06 §4](06-infra-persistencia.md#4-modelo-orm-dbmodelspy--todas-as-colunas).

## 10. Catálogo de env vars (`.env.example` / `.env.docker.example`)

Consolidado no [documento 00 §1](00-catalogo-global.md#1-catálogo-consolidado-de-variáveis-de-ambiente).
Grupos: Segurança/JWT (JWT_SECRET obrigatório ≥32; AUTH_REQUIRED; JWT_EXPIRY/PRIVILEGED; AUTH_USERS;
ENABLE_HSTS), PostgreSQL (POSTGRES_DB/USER/PASSWORD; DATABASE_URL), Redis (REDIS_HOST/PORT/DB/PASSWORD/URL;
RATE_LIMIT/LEDGER/HITL_BACKEND), Observabilidade (LOG_FORMAT/LEVEL; SERVICE_NAME; OTEL), Cache encryption
(CACHE_ENCRYPTION_ENABLED/KEY; KEY_PROVIDER), Vector memory (VECTOR_MEMORY_MODE/PERSIST_PATH; CHROMA_HOST/
PORT), Integrações (INTEGRATIONS_{SOURCE}_MODE/ENABLED/API_KEY; DATAJUD_API_KEY; DATAJUD_CB_*; TJSP/TJMG
tokens; TSE_CKAN_RESOURCE_ID; QSA), LLM (OPENAI_API_KEY; OLLAMA_MODEL/BASE_URL; ARCHITECT_COT_LLM),
Celery/MinIO (CELERY_BROKER/RESULT; MINIO_*), Grafana (GF_SECURITY_ADMIN_USER/PASSWORD).

## 11. HTML servido — `src/api/static/`

Servidos: `index.html`, `hitl.html`, `training-dashboard.html` (+ `spa/index.html`). Bases hardcoded
`http://localhost:8000`.

| Arquivo | Papel | Endpoints/dados |
|---|---|---|
| `index.html` | Submissão de tarefa | `POST /api/v1/tasks {task_description}` → success/error |
| `hitl.html` | Console HITL | WS `/api/v1/hitl/ws` (new_request, pending_request, decision_made); `GET /hitl/pending`; `POST /hitl/decisions {request_id, approved, modifications, feedback, operator_id:"hitl_console_user"}`; exibe action (flag critical) + context (JSON escapado — anti-XSS) |
| `training-dashboard.html` | Dashboard de treino | `GET /training/stats`, `/training/history?limit=100`, `/training/active-sessions`; `POST /training/train`; métricas total_sessions, total_feedback, active_count |

## 12. OpenAPI — `docs/API/openapi.json`
Title "Central Inteligência Jurídica" v0.1.0, **38 paths**. Grupos por operação (contagem): Auth(1),
HITL(3), Training(7), Ledger(2), LGPD(3), Autonomy(2), Monitoring(1), Jurisprudência(1), MCP(6), A2A(5),
Advanced AI Agent(2), Consultas(3), Análises de IA(2), sem-tag(2).
