# 00 — Catálogo Global de Dados Transversais

Dados que atravessam múltiplos módulos: variáveis de ambiente, claims de token, identificadores de
correlação, tipos de PII, enums de domínio e o ciclo de vida do dado pessoal.

---

## 1. Catálogo consolidado de variáveis de ambiente

Toda configuração vem do ambiente (12-Factor). O sistema funciona sem chaves (fallback/mock).

### Segurança / Autenticação
| Env var | Default | Papel | Lido em |
|---|---|---|---|
| `JWT_SECRET` | — (obrigatório ≥32 chars fora de test; senão RuntimeError) | Chave de assinatura JWT (HS256) | auth.py |
| `AUTH_REQUIRED` | `ENVIRONMENT!="test"` | Liga/desliga exigência de JWT+RBAC | config.py |
| `JWT_EXPIRY_MINUTES` | 30 | Expiração de token | auth.py |
| `JWT_PRIVILEGED_EXPIRY_MINUTES` | 15 | Expiração curta p/ admin/operator/auditor | rbac.py |
| `AUTH_USERS` | defaults dev/test | Store de usuários (JSON `{user:{password,roles}}`) | auth_endpoints.py |
| `ENABLE_HSTS` | false | Header HSTS (só com TLS à frente) | security_headers.py |
| `CONTENT_SECURITY_POLICY` | `_DEFAULT_CSP` | Header CSP | security_headers.py |
| `KEY_PROVIDER` | env | Fonte da chave de cifra (env → futuro kms/vault) | key_provider.py |
| `CACHE_ENCRYPTION_ENABLED` | false | Cifra Fernet de valores no Redis | cache_manager.py |
| `CACHE_ENCRYPTION_KEY` | — | Chave Fernet | key_provider.py |
| `VAULT_MASTER_KEY` | — | Chave mestra do CredentialVault; seleciona VaultProvider | vault.py |
| `CERT_A1_PATH` / `CERT_A1_PASSPHRASE` | — | Certificado A1 (assinatura e e-CAC) | digital_signature.py, ecac/adapter.py |

### Rede / CORS / Rate-limit
| Env var | Default | Papel |
|---|---|---|
| `CORS_ALLOW_ORIGINS` | localhost:5173,127.0.0.1:5173 | Origens CORS |
| `CORS_ALLOW_METHODS` | GET,POST,PUT,DELETE,OPTIONS | Métodos CORS |
| `CORS_ALLOW_HEADERS` | Authorization,Content-Type | Headers CORS |
| `RATE_LIMIT_PER_MINUTE` | 60 (100000 em test) | Limite req/IP/min |
| `RATE_LIMIT_BACKEND` | memory | `memory`\|`redis` |

### Estado / Persistência
| Env var | Default | Papel |
|---|---|---|
| `DATABASE_URL` | — (vazio → modo file/redis) | URL Postgres (app + Alembic) |
| `REDIS_URL` | redis://localhost:6379/0 | URL Redis (alternativa a HOST/PORT/…) |
| `REDIS_HOST`/`REDIS_PORT`/`REDIS_DB`/`REDIS_PASSWORD` | localhost/6379/0/— | Conexão Redis |
| `LEDGER_BACKEND` | file | `file`\|`redis`\|`postgres` |
| `HITL_BACKEND` | memory | `memory`\|`redis` (fila HITL) |
| `VECTOR_MEMORY_MODE` | local | `auto`\|`remote`\|`local`\|`none` (ChromaDB) |
| `VECTOR_MEMORY_PERSIST_PATH` | .vector_memory | Path persistência local Chroma |
| `VECTOR_CACHE_MIN_SIMILARITY` | 0.35 | Limiar de recall (modo hash) |
| `CHROMA_HOST`/`CHROMA_PORT` | localhost/8000 | ChromaDB remoto |
| `MINIO_ENDPOINT`/`MINIO_ACCESS_KEY`/`MINIO_SECRET_KEY`/`MINIO_BUCKET`/`MINIO_USE_SSL` | —/—/—/cij-documents/false | Storage S3/MinIO |
| `CELERY_BROKER_URL`/`CELERY_RESULT_BACKEND` | — (vazio → síncrono) | Broker/result Celery |

### LLM / Integrações
| Env var | Default | Papel |
|---|---|---|
| `OPENAI_API_KEY` | — (vazio → fallback heurístico) | Classificação de intenção / embeddings |
| `OPENAI_BASE_URL` | — | Endpoint compatível (DeepSeek) |
| `OLLAMA_MODEL` / `OLLAMA_BASE_URL` | llama3 / http://localhost:11434 | IA local (análises, CoT) |
| `ARCHITECT_COT_LLM` | — | Liga CoT via LLM no ArchitectAgent |
| `INTEGRATIONS_{SOURCE}_MODE` | real (públicas) / mock (restritas) | `real`\|`mock` por fonte |
| `INTEGRATIONS_{SOURCE}_ENABLED` | true | Liga/desliga fonte |
| `INTEGRATIONS_{SOURCE}_API_KEY/_CLIENT_ID/_CLIENT_SECRET` | — | Credenciais por fonte |
| `INTEGRATIONS_QSA_EXPANSION_ENABLED` / `INTEGRATIONS_QSA_MAX_SOCIOS` | true / 5 | Expansão QSA (due diligence) |
| `DATAJUD_API_KEY` | — (vazio → mock) | Auth CNJ DataJud (header `APIKey`) |
| `DATAJUD_CB_FAILURE_THRESHOLD`/`DATAJUD_CB_TIMEOUT_SECONDS` | 3/30 | Circuit breaker DataJud |
| `CIRCUIT_BREAKER_FAILURE_THRESHOLD`/`CIRCUIT_BREAKER_TIMEOUT_SECONDS` | 5/60 | Circuit breaker global |
| `TJSP_API_TOKEN` / `TJMG_API_KEY` | — | Tokens tribunais (vazio → mock) |
| `TSE_CKAN_RESOURCE_ID` | — | resource_id CKAN (muda por ciclo eleitoral) |
| `ECAC_HOMOLOGACAO_URL` | — (vazio → stub) | Endpoint SOAP e-CAC |

### Observabilidade / Runtime
| Env var | Default | Papel |
|---|---|---|
| `ENVIRONMENT` | development | `development`\|`production`\|`test` |
| `LOG_FORMAT` | text (json em prod) | `json`\|`text` |
| `LOG_LEVEL` | INFO | Nível de log |
| `SERVICE_NAME` | central-inteligencia-juridica | Nome do serviço (logs/traces) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | — (vazio → no-op) | Tracing OTLP |
| `GF_SECURITY_ADMIN_USER`/`GF_SECURITY_ADMIN_PASSWORD` | admin/— | Credenciais Grafana |

---

## 2. Claims do token JWT

Emitidos por `AuthManager.create_token` / `rbac.issue_token`; lidos por `verify_token_payload`.

| Claim | Tipo | Origem | Uso |
|---|---|---|---|
| `sub` | str | user_id no login | `Principal.user_id` → `operator_id`, `tenant_id`, audit |
| `roles` | List[str] | store de usuários | `roles_from_payload` → `Role[]` → permissões |
| `exp` | int (epoch) | now + expiry (30 ou 15 min) | expiração; frontend checa client-side |
| `iat` | int (epoch) | now | issued-at |

**Transporte:** REST via header `Authorization: Bearer <jwt>`; WebSocket via query `?token=`; o
frontend decodifica o payload **sem verificar assinatura** (só UX — o backend revalida).

---

## 3. Papéis e permissões (RBAC)

`Role` (`src/api/rbac.py`): `ADMIN`, `OPERATOR`, `AUDITOR`, `READONLY`.
Permissões no formato `recurso:ação`. Exemplos: `hitl:write`, `config:write`, `lgpd:read/write`,
`ledger:read`, `monitoring:read`, `intelligence:query`, `intelligence:zone:credenciada`,
`vault:read/write/rotate`, `per_dcomp:generate/validate`, `reports:read`,
`workbench:execute/admin`, `transmissao:enviar/consultar`, `retificacao:read/write`,
`agents:read/manage`, `modules:write`, `tasks:compare`.
`DEFAULT_ROLES=[OPERATOR]` (tokens sem claim `roles`). `PRIVILEGED_ROLES={ADMIN,OPERATOR,AUDITOR}`.

---

## 4. `correlation_id` — o fio de rastreabilidade

| Dado | Tipo | Classe | Fluxo |
|---|---|---|---|
| `X-Request-ID` (header entrada) | str | entrada | cliente → `RequestContextMiddleware` |
| `correlation_id` | str (header ou `uuid4().hex`) | intermediário | ContextVar → logs + ledger metadata + spans + header de resposta |
| `client_ip` (via `x-forwarded-for`) | str | transiente | ContextVar → `get_audit_context` |
| `user_agent` | str | transiente | ContextVar → `get_audit_context` |
| `get_audit_context()` | `{correlation_id, client_ip, user_agent}` | intermediário | → metadata do ledger (HITL/LGPD) |

Em erro, cada handler expõe apenas `"Referência: {correlation_id}"` — nunca `str(exc)`.

---

## 5. Tipos de PII detectados (`src/safety/pii.py`)

`PIIDetector` compila padrões BR em ordem de prioridade; `PIIMatch = {type, value, start, end}`.

| Tipo | Padrão (resumo) |
|---|---|
| `EMAIL` | `...@...\....` |
| `OAB` | `OAB/UF-nnnnn` |
| `CNPJ` | 14 dígitos (formatado ou não) |
| `CPF` (formatado) | `nnn.nnn.nnn-nn` |
| `PHONE` | `(nn) 9nnnn-nnnn` |
| `CEP` | `nnnnn-nnn` |
| `CPF` (nu) | 11 dígitos |

Redação: `redact(text)` → substitui por `[REDACTED:{type}]`. Usado na entrada (minimização de
auditoria) e na saída (guardrail `check_no_pii`).

---

## 6. Enums de domínio globais

| Enum | Valores | Arquivo |
|---|---|---|
| `Role` | admin, operator, auditor, readonly | api/rbac.py |
| `IdentifierType` | CPF, CNPJ, OAB, NUMERO_PROCESSO, NOME | integrations/models.py |
| `DataMode` | REAL, MOCK | integrations/models.py |
| `AdapterStatus` | SUCCESS, FAILED, SKIPPED | integrations/models.py |
| `SourceZone` | PUBLICA, CREDENCIADA, RESTRITA | integrations/models.py |
| `HitlStatus` | NOT_REQUIRED, PENDING, APPROVED, REJECTED | integrations/models.py |
| `CircuitState` | CLOSED, OPEN, HALF_OPEN | tools/circuit_breaker.py |
| HITL request `status` | pending, approved, rejected, timeout | hitl/hitl_queue.py |
| autonomy level | full (≥0.8), supervised (0.6–0.8), restricted (<0.6) | hitl/progressive_autonomy.py |
| `TipoFicha` | PER_RESTITUICAO, PER_RESSARCIMENTO, PER_SALDO_NEGATIVO_IRPJ/_CSLL, DCOMP_CREDITO_APURACAO, DCOMP_PAGAMENTO_INDEVIDO | fiscal/per_dcomp/models.py |
| `TipoTributo` | PIS, COFINS, IRPJ, CSLL, IPI | fiscal/per_dcomp/models.py |
| `StatusFicha` | GERADA, VALIDADA, INVALIDA, TRANSMITIDA | fiscal/per_dcomp/models.py |
| `SituacaoTransmissao` | PENDENTE, ENVIADA, PROCESSANDO, ACEITA, REJEITADA, ERRO | integrations/ecac/models.py |
| `Severidade` (fiscal) | ERRO, AVISO, INFO | fiscal/reconciliation.py |
| `AreaJuridica` | 17 áreas (civil…juridico_generico) | profiles/schemas.py |
| `TribunalStatusResponse.status` | operacional, instabilidade, degradado, offline | tools/schemas/tribunal_schemas.py |

---

## 7. Ciclo de vida do dado pessoal (LGPD)

```
Identificador bruto (CPF/CNPJ/OAB/nome)
        │
        ├─ classify_identifier → IdentifierType
        ├─ mask_identifier ─────────────→ exibição (report, cnpj_masked)
        ├─ audit_hash SHA-256 ──────────→ DecisionLedger + chave de cache  (NUNCA valor bruto)
        │
        ▼
   Processamento
        ├─ VectorMemory: redact_pii antes de gravar snapshot
        ├─ DJEN: _redact_pii no texto da publicação
        ├─ SIH-RD: omite NASC/CPF_AUT/GESTOR_CPF + k-anonimato (k=5)
        │
        ▼
   Direitos do titular (Arts. 17-22)
        ├─ Acesso/Portabilidade: GET /api/v1/lgpd/data/{subject_id}
        └─ Eliminação (Art.18): ledger.anonymize_entries + VectorMemory.delete_by_metadata + profile.delete
```

Investigação 360°: enquanto `hitl_status ∈ {PENDING, REJECTED}`, os **resultados crus são retidos**
(`results = {}`) — só liberados após aprovação.

---

## 8. Backends plugáveis de estado (mesma informação, backend por env)

| Estado | Interface | Backends | Seletor env |
|---|---|---|---|
| Fila HITL | `HITLStore` | `MemoryHITLStore`, `RedisHITLStore` | `HITL_BACKEND` |
| Ledger de decisões | `LedgerStore` | `FileLedgerStore` (JSONL), `RedisLedgerStore` (lista), `PostgresLedgerStore` | `LEDGER_BACKEND` |
| Rate-limit | — | memória (deque), Redis (ZSET) | `RATE_LIMIT_BACKEND` |
| Cache | — | memória + Redis (dupla escrita) | (sempre ambos) |
| Cifra do cache | `KeyProvider` | `EnvKeyProvider` (futuro KMS/Vault) | `KEY_PROVIDER` |

---

## 9. Fluxos de dados cross-module (resumo)

- **Autonomia → HITL:** `ProgressiveAutonomyManager._request_human_approval` monta `context`
  (trust + últimas 5 ações) → `HITLQueue.add_request` → `HITLRequest.context`; `wait_for_decision`
  devolve `{approved, modifications, feedback}` → `final_action.update(modifications)`.
- **CircuitBreaker → adapters:** `get_state()` é embutido em `_metadata.circuit_breaker` de toda
  resposta de tribunal/fonte; `CircuitBreakerOpenError.retry_after/state` viram
  `_metadata.retry_after_seconds/circuit_state`.
- **HITL → métricas:** `HITLQueue` chama `DecisionMetricsCollector.record_hitl_request` e
  `update_hitl_queue_depth`.
- **Investigação → Ledger:** só `identifier_hash` (SHA-256), `identifier_type`, `query_id`,
  `risk_score`, `hitl_status`, `principal_id` — nunca PII crua.
- **Módulos → SPA:** `ModuleManifest`/`FrontendSlot` (via `to_dict`) → `broadcast` SSE →
  `useSlots` no frontend re-carrega o menu.
