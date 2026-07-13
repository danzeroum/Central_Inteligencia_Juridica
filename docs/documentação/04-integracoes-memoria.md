# 04 — Dicionário de Dados: Integrações, Memória e Perfis

Cobre `src/integrations/**`, `src/governance/`, `src/memory/`, `src/rag/`, `src/tools/rag_tool.py`,
`src/datasus/`, `src/saude/`, `src/profiles/`. Ver [legenda global](README.md#classificação-de-cada-dado).

---

## 1. Identificador (`identifiers.py`, `models.py`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `value` (CPF/CNPJ/OAB/CNJ/nome bruto) | str | entrada | usuário/agente → classify/investigate | identifiers.py:70 |
| `IdentifierType` (CPF, CNPJ, OAB, NUMERO_PROCESSO, NOME) | Enum | intermediário | classify → query/report | models.py:15-20 |
| DV CPF (mod 11) / DV CNPJ (pesos) / CNJ MOD 97-10 | int calc | transiente | validação interna | identifiers.py:26-67 |
| `id_masked` CPF `***.***.{d6:9}-{d9:11}` / CNPJ `{d0:2}.***.***/****-{d12:14}` / PROCESSO / NOME `{parts[0]} ***` | str | saída/persistido | mask → ledger/report | identifiers.py:110-121 |
| `audit_hash` = SHA-256(value.strip().lower()) | str(64) | intermediário/persistido | → ledger + chave cache (nunca valor bruto) | identifiers.py:124-126 |

## 2. Consulta / Resultado (`models.py`, `base.py`, `orchestrator.py`)

### IdentifierQuery (entrada) / AdapterResult (saída)
| Campo | Tipo | Fonte |
|---|---|---|
| IdentifierQuery: `identifier, identifier_type, limit(20), offset(0), extra` | mix | models.py:53-57 |
| AdapterResult: `source, status(success/failed/skipped), data_mode(real/mock), items[], total_available, error, latency_ms, from_cache, metadata` | mix | models.py:159-167 |

### Itens normalizados (item_model por adapter)
| Modelo | Campos | Fonte externa |
|---|---|---|
| **ProcessoNormalizado** | numero_processo, tribunal, grau, data_ajuizamento, assuntos[], movimentos[], partes[], classe, orgao_julgador | DataJud |
| **Publicacao** | numero_processo, data_disponibilizacao, texto (PII redigida), tribunal, tipo, destinatario | DJEN |
| **SocioQSA** | nome, qualificacao, tipo(PF/PJ), identificador_mascarado, data_entrada | BrasilAPI QSA |
| **EmpresaCadastro** | cnpj, razao_social, nome_fantasia, situacao_cadastral, data_abertura, capital_social, porte, cnae_principal{codigo,descricao}, cnaes_secundarios[], opcao_simples, opcao_mei, uf, municipio, natureza_juridica{}, qsa[SocioQSA] | BrasilAPI CNPJ |
| **CandidaturaTSE** | nome, cpf (mascarado), partido, cargo, ano_eleicao, uf, municipio, situacao | TSE CKAN |
| **Protesto** | cartorio, data_protesto, valor, credor, tipo, situacao | mock CRC |
| **PendenciaCadin** | orgao, tipo_pendencia, valor, data_inscricao, situacao | mock Cadin |
| **Imovel** | matricula, cartorio, tipo_imovel, municipio, area, data_registro, proprietario([REDACTED]), uf | mock ONR |

### Adaptadores — metadados de fonte
| Adapter | service_name | zone | data_type | supported_identifiers | endpoint |
|---|---|---|---|---|---|
| DataJud | datajud | PUBLICA | processo_por_numero | {NUMERO_PROCESSO} | DataJudClient / CNJ ES |
| DJEN | djen | PUBLICA | publicacao_dje | {NUMERO_PROCESSO,NOME,OAB} | comunicaapi.pje.jus.br |
| Receita | receita_cnpj | PUBLICA | cadastro_empresa | {CNPJ} | brasilapi.com.br/api/cnpj/v1 |
| TSE | tse | PUBLICA | eleitoral | {CPF,NOME} | dadosabertos.tse.jus.br |
| CRC | crc_protestos | RESTRITA | protesto | {CPF,CNPJ} | mock (captcha) |
| Cadin | cadin | RESTRITA | cadin | {CPF,CNPJ} | mock |
| ONR | onr_imoveis | RESTRITA | imovel | {CPF,CNPJ} | mock |

## 3. Risco (`risk_engine.py`, `models.py`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| RiskFactor (`code, description, weight, source, dimension`) | BaseModel | intermediário/saída | `_factor` → report.risk_factors | risk_engine.py:170-178 |
| RiskDimension (`name, score 0-100`) | BaseModel | saída | juridico/fiscal/patrimonial/societario | :154-157 |
| RelatedPartyFinding (`nome, vinculo, tipo, fonte, resumo, total_ocorrencias, homonimo_possivel`) | BaseModel | intermediário/saída | `_consult_socio` → report | :orchestrator.py:394 |
| fatores (transientes): protesto_ativo, cadin_pendencia, processos_total_gt_5, execucoes_gt_2, publicacao_execucao_recente, empresa_situacao_irregular, qsa_socio_com_processos, qsa_socio_com_publicacoes | flag | transiente | score() | :77-147 |
| `total` (min(Σweight, 100)) | float | saída | → report.risk_score, consensus | :159-160 |
| `requires_hitl` (score≥70) | bool | intermediário | gate HITL | :risk_scoring.yaml |

### ConsolidatedReport (saída agregada)
`query_id(uuid4), identifier_masked, identifier_type, results({source:AdapterResult.model_dump()} —
**{} se HITL PENDING/REJECTED**), risk_score, risk_dimensions[], risk_factors[], related_parties[],
recommendations[], summary, hitl_status(not_required/pending/approved/rejected),
metadata{qsa_expanded, socios_consultados, sources_queried}` (models.py:206-217).

## 4. Transmissão e-CAC (`ecac/models.py`, `adapter.py`, `observer.py`)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| SolicitacaoTransmissao (`ficha_id, tipo_ficha, cnpj_masked, xml_content, correlation_id`) | dataclass | entrada | caller → transmitir() | ecac/models.py:40-47 |
| `transmissao_id` = `tx_` + SHA-256(`ficha_id:xml_content`)[:24] | str | intermediário/chave idempotência | idem store, resultado, evento | :49-55 |
| ResultadoTransmissao (`transmissao_id, ficha_id, situacao, protocolo, mensagem, is_stub, enviado_em, atualizado_em, detalhes{circuit_state,retry_after}`) | dataclass | saída/persistido | → caller/historico | :59-87 |
| EventoTransmissao (`tipo, transmissao_id, ficha_id, situacao, protocolo, mensagem, timestamp, metadados`) | dataclass | evento | _emit → observers | :91-103 |
| SOAP envelope (`per:transmitirPERDCOMP` + xml_content) | bytes | transiente | _transmitir_real → e-CAC | adapter.py:187-210 |
| FiscalAudit (operation="transmit", entity_type="per_dcomp", entity_ref=tx_id, details) | ORM row | persistido | AuditObserver | observer.py:63-82 |

## 5. Vault / Credenciais / Assinatura

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| VaultEntry (`slot_id, source, tenant_id, encrypted_payload, created_at, rotated_at, cert_path`) | dataclass | persistido | store/retrieve/rotate | vault.py:66-83 |
| `slot_id` = SHA-256(`source:tenant_id`).hex[:16] | str | chave | _slot_id | :163-164 |
| `encrypted_payload` (Fernet; chave = SHA-256(master) base64url) | token | persistido | _encrypt/_decrypt | :40-58 |
| payload (`api_key, client_id, client_secret, token, extra`) | Dict | entrada→cifrado / saída→decifrado | store ↔ SourceCredentials | :166-200 |
| `master_key` (env VAULT_MASTER_KEY) | bytes | entrada/segredo | _load_master_key | :105-120 |
| Redis key `vault:slot:{slot_id}`, TTL 86400*365 | str | persistido | _save | :138-149 |
| metadata() (`slot_id, source, tenant_id, created_at, rotated_at, has_cert_path` — sem payload) | Dict | saída | metadata() | :247-260 |
| SignatureResult (`signature_b64, algorithm "RSA-PSS/SHA-256", subject_cn, serial_number, is_stub`) | dataclass | saída | sign_payload | digital_signature.py:33-39 |
| env CERT_A1_PATH / CERT_A1_PASSPHRASE | str/segredo | entrada | sign/verify | :29-30 |

## 6. Memória Vetorial / RAG

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `interaction_id` (uuid4) | str | chave | remember → collection.add | vector_memory.py:337 |
| `task` (redigido PII) / `result` → `result_for_storage` (redação recursiva) | str/Dict | entrada→persistido | remember | :296-348 |
| document (embedding text: "User Task / Tribunals / Operation / Result[:500]") | str | intermediário | → collection | :489-513 |
| metadata `result_snapshot` = json.dumps(result_redigido) | str | persistido | cache longo prazo | :355-361 |
| metadata (`timestamp, original_task[:200], _embedding_mode, _json_fields, tribunals, intent_operacao, confidence`) | mix | persistido | _prepare_metadata_for_storage | :367-387 |
| embedding vector (dim **1536**; OpenAI `text-embedding-3-small` OU HashEmbeddingFunction SHA-256 L2) | List[float] | intermediário | add/query | :32-68,257-269 |
| `distance` (L2) → `similarity = max(0, 1 - distance/2)` | float | intermediário/saída | recall_similar | :449,469 |
| `similarity_score` (limiar 0.7; hash mode env `VECTOR_CACHE_MIN_SIMILARITY` 0.35) | float | saída | recall | :428,463 |
| collections `tribunal_interactions` (cache) / `{area_key}_kb` (KB cosine) | str | persistido | get_or_create_collection | :83,591 |
| delete_by_metadata (LGPD erasure) | int | operação | collection.delete | :275-294 |
| JSONL episódico (`timestamp, task[:200], metadata, result_status`) | Dict/linha | persistido | AgentMemorySystem → `logs/memory/agent_memories.jsonl` | agent_memory.py:96-104 |
| Chunk (`text, metadata{chunk_type article/section/semantic}`); max 1024, overlap 64 | Dict/int | intermediário | chunker → KB | chunker.py:17-88 |
| KB doc (id `{doc_id}_chunk_{idx}`, text, metadata{area, doc_id, chunk_index, tipo_documento, namespace}) | Dict | persistido | ingest_document | knowledge_manager.py:57-74 |
| RAG query result (`text, metadata, score(1-dist/2)`, peso 1.5× áreas específicas) | Dict | saída | query_with_filter/query_rag | rag_tool.py:191-240 |

## 7. DATASUS / Saúde

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| `_COLS_PRODUTO` (MUNIC_RES, MUNIC_MOV, DIAG_PRINC, DT_INTER, ANO_CMPT, MES_CMPT) | List[str] | entrada | fetch_competencia (omite NASC/CPF_AUT/GESTOR_CPF — LGPD) | fetcher.py:67-74 |
| arquivo `RD{UF}{AAMM}.dbc` FTP anônimo SIHSUS | binário | entrada externa | _download_dbc | fetcher.py:32-33 |
| DBC header (uint16-LE), compressed_body (PKWARE Blast) | bytes | transiente | expand_dbc_to_dbf | decompress.py:31-95 |
| `mes_intern` (DT_INTER[:6]) / `munic_res_6` (MUNIC_RES[:6]) | str | intermediário | process | sih_rd.py:68-77 |
| filtro DIAG_PRINC starts_with "J" (CID-10 respiratórias) | filtro | transiente | process | sih_rd.py:65 |
| `internacoes` (contagem AIH group_by munic×mes) | int? | saída | agregação | sih_rd.py:80-84 |
| `suprimido` (k-anonimato, contagem<k → None; k=5) | bool | saída | suppress_k | kanon.py:16-36 |
| `parcial` (mes_intern ≥ ref−2 meses) | bool | saída | process | sih_rd.py:88 |
| DataFrame final (`munic_res_6, mes_intern, internacoes, suprimido, parcial`) | polars.DataFrame | saída | calcular | resp_internacoes_j.py:63-68 |
| resumo() (`indicador, total_aih, municipios, meses, celulas_suprimidas, celulas_parciais, min/max_internacoes`) | Dict | saída | resumo | resp_internacoes_j.py:75-104 |
| INDICADOR_ID="saude.resp.internacoes_j" | const | metadado | módulo | resp_internacoes_j.py:34 |

## 8. Perfis (`profiles/`)

| Modelo | Campos | Persistência |
|---|---|---|
| **GenericUserProfile** | user_id, profile_version(1), name, oab_number, role, preferred_language("pt-BR"), preferred_formality(formal/accessible/technical), nivel_tecnicidade(1-5=3), formato_saida_padrao("texto"), privacidade_enviar_llm, notify_enabled, especialidades[AreaJuridica], created_at, updated_at | Redis `cij:profile:{user_id}` TTL 30d |
| **LegalAreaProfile** | area_key, name, persona_prompt, autores_referencia[], legislacao_principal[], tribunal_preferencial, analise_info[], interaction_style_default(detailed/concise/step_by_step), response_format_hints[] | YAML `config/personas/*.yaml` |
| **ClienteProfile** | cliente_id, advogado_id, nome, nivel_tecnicidade_saida(1-5=3), tipo_pessoa(fisica/juridica), consentimento_lgpd, created_at | Redis `cij:cliente:{adv}:{cliente}` |

`AreaJuridica` (17 valores); `Role` (advogado/paralegal/estudante/consultor/admin/viewer);
system prompt composto (persona + tecnicidade + formality + cliente + format hints) via `PromptBuilder`;
migração v1→v2 (`areas_atuacao`→`especialidades`) via `ProfileMigrator`.

## 9. Cache, circuit e política de fontes (transversais das integrações)

| Dado | Tipo | Classe | Fluxo | Fonte |
|---|---|---|---|---|
| Cache key integrações (namespace `ci_integrations`, source, `identifier=audit_hash(q.identifier)`) | str | chave | _query_with_cache; TTL=cache_ttl_seconds | orchestrator.py:260-306 |
| Cache value = `AdapterResult.model_dump()` (recarregado com `from_cache=True`) | Dict | persistido cache | " | :270-273 |
| Per-source CB `_source_circuit_breakers[source]` (name `integration_{source}`, ft=5, timeout=60, st=2) | obj | transiente/global | _get_source_cb | :35-49 |
| QSA expansion `socios[:max_socios]` (max 5), findings paralelos | List | transiente | _expand_qsa/_consult_socio | :352-359 |
| exposed_results (**{}** retido se HITL PENDING/REJECTED) | Dict | intermediário | _investigate_inner | :220-225 |
| Ledger log (agent_type, INTELLIGENCE_QUERY, metadata{identifier_hash, identifier_type, query_id, risk_score, hitl_status, principal_id}) | Dict | persistido | _log_to_ledger | :455-480 |
| SourceSettings (`name, enabled, mode(real/mock), timeout_seconds 10, rate_limit_per_minute 30, cache_ttl_seconds 900, zone, data_type, extra`) | dataclass | config | YAML + env | settings.py:25-37 |
| DataSourceRule / CJ-001 (`data_type, fonte, llm, critico, cache_ttl, zone`) — filtra adapters `fonte==llm` | dataclass | política | data_source_policy.py:36-68 |
| métricas: integrations_queries_total, integrations_latency_seconds, integrations_cache_hits_total, circuit_breaker_state, integrations_risk_score, integrations_hitl_triggered_total | Counter/Gauge/Histogram | persistido | metrics.py:15-71 |

> **PII/segurança:** identificador bruto nunca persiste (vira `audit_hash` + `id_masked`); DJEN `texto`
> e vector-memory `task`/`result` são redigidos antes de gravar; e-CAC usa `cnpj_masked`; vault guarda
> só `cert_path` (nunca conteúdo do certificado); SIH-RD omite quasi-identificadores + k-anonimato (k≥5).
> **Env vars** desta camada: INTEGRATIONS_{SOURCE}_*, VAULT_MASTER_KEY, CERT_A1_PATH/PASSPHRASE,
> ECAC_HOMOLOGACAO_URL, OPENAI_API_KEY, VECTOR_MEMORY_MODE/PERSIST_PATH, VECTOR_CACHE_MIN_SIMILARITY,
> CHROMA_HOST/PORT, DATAJUD_DEFAULT_ALIAS, TSE_CKAN_RESOURCE_ID (ver [catálogo global](00-catalogo-global.md)).
