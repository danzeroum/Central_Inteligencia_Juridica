# Auditoria LGPD & Privacy by Design — Central de Inteligência Jurídica

**Data:** 30/07/2026
**Escopo:** repositório completo (243 arquivos Python + SPA React + infra + CI + documentação)
**Normas de referência:** Lei 13.709/2018 (LGPD), GDPR (quando aplicável), 7 Princípios de Privacy by Design (Cavoukian)
**Método:** checklist sistemático de 13 categorias (~90 itens), com verificação de evidência em primeira mão para cada achado

---

## Resumo Executivo

Foram identificados **35 issues**: **6 P0 (crítico)**, **16 P1 (alto)** e **13 P2 (médio)**.

Os P0 são: (1) os direitos do titular são **inertes** — o campo `subject_id` que os três endpoints LGPD consultam nunca é gravado por nenhum produtor, então acesso e eliminação sempre retornam vazio com `"status": "completed"`; (2) três endpoints fiscais **sem autenticação alguma**, um deles gravando no Postgres; (3) a consulta do titular vai **crua** para LLM e embeddings de terceiro no exterior, sem DPA e sem redação; (4) CPF, nome e endereço de terceiros gravados **em claro** no Postgres, contra a convenção declarada no próprio schema; (5) chave mestra do vault **hardcoded**, falhando aberto; (6) credenciais `admin/admin` ativas no ambiente **default**.

O padrão dominante é o mesmo que a auditoria de segurança anterior (`docs/AUDITORIA_CONFORMIDADE.md`, 31/05/2026) nomeou — **"implementado ≠ aplicado"** — agora na camada de privacidade. O sistema possui detector de PII, vault Fernet, endpoints de Art. 18, RBAC `lgpd:read/write`, k-anonimato para dado de saúde e uma convenção documentada de "só gravar documento mascarado". Vários desses controles estão furados exatamente no ponto de uso, e **três deles têm zero call-sites em `src/`** (`GuardrailSystem`, `SafetyProtocol`, `PromptBuilder` com gate de consentimento).

> **Nota de escopo.** Esta é uma auditoria **documental**: nenhum arquivo em `src/` foi alterado. O status de operação em produção do sistema não foi informado; onde a exposição sancionatória depende disso, o RIPD registra **"Informação não fornecida — pendente de levantamento"** em vez de presumir. As severidades técnicas dos issues não dependem dessa informação.

### Contagem por categoria do checklist

| # | Categoria | Issues |
|---|---|---|
| 1 | Consentimento e Interface do Usuário | 1 |
| 2 | Minimização de Dados e Limitação de Finalidade | 3 |
| 3 | Segurança de Endpoints e PII | 6 |
| 4 | Autenticação, Sessão e Tokens | 3 |
| 5 | Frontend, Scripts de Terceiros e CSP | 2 |
| 6 | Logging, Auditoria e Observabilidade | 4 |
| 7 | Criptografia, Chaves e Backup | 3 |
| 8 | Retenção, Expurgo e Ciclo de Vida | 3 |
| 9 | Catálogo de Dados, ROPA e Linhagem | 3 |
| 10 | Governança de ML/AI e LLMs | 3 |
| 11 | Gestão de Fornecedores e Transferência Internacional | (coberto em Risco-003) |
| 12 | Direitos dos Titulares | 4 |
| 13 | Incidentes de Segurança | (coberto em Risco-022) |

---

# PARTE 1 — Relatório Técnico para Desenvolvedores

## P0 — Crítico

---

### Risco-001 — Direitos do titular são inertes contra dados reais

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P0** |
| **Localização** | `src/api/lgpd_endpoints.py:33,49-56,60-69,126-146` (endpoints `GET /lgpd/data/{subject_id}`, `GET .../export`, `DELETE .../data/{subject_id}`) |
| **Categoria** | 12 — Direitos dos Titulares |
| **Base legal violada** | Art. 18, II (acesso), V (portabilidade), VI (eliminação); Art. 37 (accountability). GDPR Art. 15, 17, 20 |
| **Princípio PbD** | 3 — Privacidade no Design |
| **Impacto** | **Alto.** O titular exerce o direito, o sistema responde `"status": "completed"` e **nada acontece**. Pior que a ausência do endpoint: produz prova documental falsa de atendimento. |

**Descrição.** Os três endpoints identificam o titular por `metadata["subject_id"]`, mas **nenhum produtor no sistema grava esse campo**. A varredura retorna apenas o próprio consumidor:

```
$ grep -rn "subject_id" src/ --include=*.py
src/api/lgpd_endpoints.py:33:SUBJECT_FIELD = "subject_id"
src/api/lgpd_endpoints.py:56:        if (entry.get("metadata") or {}).get(SUBJECT_FIELD) == subject_id
src/api/lgpd_endpoints.py:69:        return memory.delete_by_metadata({SUBJECT_FIELD: subject_id})
...  (nenhum outro arquivo)
```

Nenhuma das 35 chamadas a `log_decision` no repositório preenche `subject_id`. Em produção, `_entries_for_subject` sempre retorna lista vazia → `record_count: 0`; `anonymize_entries` sempre retorna `0`; e a resposta segue afirmando conclusão:

```python
# src/api/lgpd_endpoints.py:156-160
    return {
        "status": "completed",
        "subject_id": subject_id,
        "ledger_entries_anonymized": anonymized,   # sempre 0
        "vector_records_deleted": vector_deleted,  # sempre 0
```

Os testes passam porque `tests/unit/test_lgpd.py:35-37` injeta o campo à mão — a suíte valida o consumidor contra dados fabricados, nunca o contrato produtor↔consumidor.

**Recomendação.** Gravar `subject_id` na origem, não no consumidor. Adicionar o campo ao `get_audit_context()` (`src/api/audit_context.py`) derivado do identificador consultado, e propagá-lo em `log_decision` no `orchestrator`, `supervisor_agent` e nos writers fiscais. Enquanto o produtor não existir, os endpoints devem retornar **`501 Not Implemented`** em vez de `"completed"` — responder sucesso para uma operação que não ocorreu é o risco maior. Adicionar teste de integração que grave por um fluxo real e depois exerça o `DELETE`.

---

### Risco-002 — Três endpoints fiscais sem autenticação alguma

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P0** |
| **Localização** | `src/api/routes/retificacao.py:17,25,95,140,181,225-236`; montagem em `src/api/app_factory.py:128-130` |
| **Categoria** | 3 — Segurança de Endpoints e PII |
| **Base legal violada** | Art. 46 (segurança); Art. 6º, VII (segurança) |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Alto.** Qualquer requisição não autenticada compara escriturações fiscais, valida layouts e **grava nota de correção no Postgres** com o campo `aprovado_por` — atribuindo autoria a quem o chamador escolher. |

**Descrição.** O router é criado sem `dependencies`, e o módulo **nem sequer importa `Depends`**:

```python
# src/api/routes/retificacao.py:17-25
from fastapi import APIRouter, HTTPException, status      # ← sem Depends
from pydantic import BaseModel, field_validator
...
router = APIRouter(prefix="/api/v1/fiscal/retificacao", tags=["Retificação SPED"])
```

```
$ grep -n "Depends" src/api/routes/retificacao.py
(nenhum resultado — exit 1)
```

O docstring do módulo (linhas 3-5) documenta exigência de `retificacao:read` / `retificacao:write` — a intenção existe, a implementação não. Os handlers `comparar` (:95), `validar_layout_retificado` (:140) e `criar_nota_correcao` (:181) não recebem principal. O router é montado sem dependência global:

```python
# src/api/app_factory.py:128-130
    from src.api.routes.retificacao import router as retificacao_router
    app.include_router(retificacao_router)
```

**Recomendação.** Correção de uma linha, no padrão já usado pelos demais routers do projeto:

```python
router = APIRouter(
    prefix="/api/v1/fiscal/retificacao",
    tags=["Retificação SPED"],
    dependencies=[Depends(require_permissions("retificacao:read"))],
)
```

e `require_permissions("retificacao:write")` no handler `criar_nota_correcao`. Adicionar teste que assegure `401` sem token para cada rota do router — e, de forma geral, um teste de app-factory que **falhe** se qualquer router montado não declarar dependência de autorização.

---

### Risco-003 — Consulta do titular vai crua para LLM e embeddings de terceiro no exterior

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P0** |
| **Localização** | `src/routing/intent_classifier.py:121,228-236`; `src/agents/architect_agent.py:254`; `src/memory/vector_memory.py:260-264,441`; `src/utils/input_sanitizer.py:41-45` |
| **Categoria** | 10 — Governança de ML/AI e LLMs (+ 11 — Transferência Internacional) |
| **Base legal violada** | Art. 33 (transferência internacional); Art. 7º (base legal); **Art. 11** (quando a consulta envolver saúde); Art. 37. GDPR Art. 44-49 |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Alto.** Texto livre do usuário — que na prática carrega CPF, nome de parte, número de processo e, no fluxo DATASUS, contexto de saúde — é transmitido a operador nos EUA sem DPA, sem opt-out de treino, sem controle de residência e **sem registro da chamada**. |

**Descrição.** Três caminhos enviam entrada não redigida:

```python
# src/routing/intent_classifier.py:228-236
                messages=[
                    {
                        "role": "user",
                        "content": self.CLASSIFICATION_PROMPT.format(
                            user_input=user_input          # ← interpolação crua
                        ),
                    }
                ],
```

`src/agents/architect_agent.py:254` faz o mesmo com `task_description`. Em `src/memory/vector_memory.py:441`, a query do *recall* vai ao `OpenAIEmbeddingFunction` (`:260-264`) — note a assimetria: o `remember` **redige** antes de indexar (`:345-348`), o `recall` **não** redige antes de consultar.

O caminho externo **liga sozinho** quando existe chave no ambiente, sem gate de privacidade:

```python
# src/routing/intent_classifier.py:121
        inferred_enabled = bool(os.getenv("OPENAI_API_KEY"))
```

`src/safety/pii.py` **não é chamado em nenhum ponto do caminho LLM** (`redact_pii` aparece só em `supervisor_agent`, `vector_memory.remember`, `safety_protocol` e `djen_adapter`). O `InputSanitizer` não substitui isso: a allowlist de `src/utils/input_sanitizer.py:41-45` preserva `.`, `-` e `@`, então CPF (`123.456.789-00`) e e-mail atravessam intactos.

**Recomendação.** Pela hierarquia de proporcionalidade (**não coletar > mascarar na escrita > reter pouco > criptografar**), a correção é de uma linha por call-site, não troca de provedor: aplicar `redact_pii()` ao texto **antes** da interpolação no prompt e antes de gerar embedding no `recall`. Em seguida: (a) gate explícito `LLM_EXTERNAL_ENABLED` que **não** derive da mera presença da chave; (b) bloqueio incondicional do caminho externo quando o fluxo carrega dado do Art. 11 (DATASUS) — para esse caso, modelo on-prem; (c) log de auditoria por chamada externa com preview do prompt e tipos de PII detectados; (d) DPA com opt-out de treino assinado antes de habilitar em produção.

---

### Risco-004 — CPF, nome e endereço de terceiros gravados em claro, contra a própria convenção do schema

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P0** |
| **Localização** | `src/workers/tasks.py:86-92`; `src/fiscal/parser/sped_efd_icms.py:102-116`; `src/db/models.py:16-17,305` |
| **Categoria** | 2 — Minimização de Dados e Limitação de Finalidade |
| **Base legal violada** | Art. 6º, III (necessidade); Art. 46 (segurança) |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Nome + CPF + endereço completo de **todo participante** de cada escrituração — pessoas que nunca interagiram com o sistema — persistidos em coluna `JSON` sem cifra. Um dump da tabela `registro_fiscal` é um vazamento em massa de titulares terceiros. |

**Descrição.** O schema declara a convenção explicitamente:

```python
# src/db/models.py:16-17
Convenção LGPD: CNPJs e documentos são armazenados apenas na forma mascarada
(``document_masked`` / ``cnpj_masked``). O valor real nunca deve ser gravado.
```

O worker grava o dicionário de campos **inteiro**, sem filtro:

```python
# src/workers/tasks.py:86-92
                        RegistroFiscal(
                            escrituracao_id=escrit_uuid,
                            bloco=record.bloco,
                            tipo_registro=record.tipo_registro,
                            numero_linha=record.numero_linha,
                            dados=record.campos,          # ← sem allowlist
                        )
```

E `record.campos` do registro 0150 é exatamente a ficha cadastral do participante:

```python
# src/fiscal/parser/sped_efd_icms.py:102-116
_0150_CAMPOS = [
    "cod_part", "nome", "cod_pais", "cnpj", "cpf", "ie",
    "cod_mun", "suframa", "end", "num", "compl", "bairro",
]
```

A coluna de destino é `JSON` sem cifra (`src/db/models.py:305`).

**Recomendação.** Aplicar a hierarquia: **não coletar** vem antes de criptografar. Filtrar os campos de PII no ponto de escrita (`src/workers/tasks.py:86-92`), persistindo `cpf`/`cnpj` apenas mascarados e descartando `nome`/`end`/`num`/`compl`/`bairro` — que não são necessários para apuração fiscal. Reaproveitar `_mask_campos` (`src/api/routes/fiscal.py:565-579`), que já existe e já é usada na leitura. Cifra de coluna é segunda linha, aplicável ao que sobrar de fato necessário. Adicionar teste que falhe se `RegistroFiscal.dados` contiver chave `cpf` com 11 dígitos.

---

### Risco-005 — Chave mestra do vault hardcoded, falhando aberto

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P0** |
| **Localização** | `src/integrations/vault.py:113-120` |
| **Categoria** | 7 — Criptografia, Chaves e Backup |
| **Base legal violada** | Art. 46 (segurança); Art. 47 (responsabilidade dos agentes) |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** O vault guarda credenciais e-CAC e senha de certificado A1. Com a chave pública no repositório, "cifrado" é indistinguível de texto puro para qualquer um com acesso ao dump. |

**Descrição.** Faltando `VAULT_MASTER_KEY`, o sistema **não para** — deriva uma chave constante e conhecida:

```python
# src/integrations/vault.py:116-120
        logger.warning(
            "VAULT_MASTER_KEY não definida — credenciais ficam em memória não cifradas. "
            "Defina para produção."
        )
        return b"dev-only-insecure-key-" + b"0" * 10
```

O warning é, além de insuficiente, **factualmente errado**: as credenciais não ficam "não cifradas" — ficam cifradas com uma chave que está no controle de versão, o que é pior porque produz falsa confiança. O contraste dentro do próprio repositório mostra que o padrão correto já é conhecido pelo time: `src/api/auth.py:47-52` falha **fechado** para `JWT_SECRET`.

Agravante de configuração: `.env.docker.example` — o preset que o README apresenta como produção — **omite** `VAULT_MASTER_KEY`.

**Recomendação.** Falhar fechado, no mesmo padrão de `auth.py`: levantar `RuntimeError` na ausência de `VAULT_MASTER_KEY` quando `ENVIRONMENT != "test"`. Manter apenas o ramo `ENVIRONMENT == "test"` com chave efêmera determinística (já existe em `:113-115`). Corrigir o texto do warning. Acrescentar `VAULT_MASTER_KEY` a `.env.docker.example` como valor obrigatório sem default.

---

### Risco-006 — Credenciais `admin/admin` ativas no ambiente default

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P0** |
| **Localização** | `src/api/auth_endpoints.py:56-63,80`; `src/api/config.py:29` |
| **Categoria** | 4 — Autenticação, Sessão e Tokens |
| **Base legal violada** | Art. 46 (segurança) |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Quem define `JWT_SECRET` (obrigatório, falha-rápido) mas esquece `ENVIRONMENT=production` sobe em produção com admin trivial detentor de `lgpd:write` + `vault:write` — ou seja, com poder de ler o vault e de acionar a rotina de "eliminação" LGPD. |

**Descrição.** As credenciais estáticas são liberadas em `development` **e** `test`:

```python
# src/api/auth_endpoints.py:56-63
    env = os.getenv("ENVIRONMENT", "development").strip().lower()
    if env in ("development", "test"):
        return {
            "admin": {"password": "admin", "roles": ["admin"]},
            "operator": {"password": "operator", "roles": ["operator"]},
            "auditor": {"password": "auditor", "roles": ["auditor"]},
        }
```

E o default do ambiente é justamente `development`:

```python
# src/api/config.py:29
ENVIRONMENT: str = os.getenv("ENVIRONMENT", "development").strip().lower()
```

O default é **inseguro por omissão**: a falha de configuração mais provável (esquecer uma variável) leva ao estado mais permissivo. Some-se a ausência de rate limit em `POST /auth/login` (`auth_endpoints.py:80`) e o fato de a senha ser comparada em claro.

**Recomendação.** Inverter o default: `ENVIRONMENT` deve ser `production` quando não informado, ou o boot deve exigir a variável explicitamente. Restringir as credenciais estáticas a `test` apenas. Aplicar `enforce_rate_limit` em `POST /auth/login`. Como defesa em profundidade, um *startup check* que aborte se `ENVIRONMENT != "test"` e ainda houver usuários de demonstração carregados.

---

## P1 — Alto

---

### Risco-007 — A camada de saída documentada não existe

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/safety/guardrails.py:15,41-47`; `src/protocols/safety_protocol.py:17,33-36`; documentação em `docs/ARQUITETURA_COMPLETA.md:446,459` |
| **Categoria** | 10 — Governança de ML/AI e LLMs |
| **Base legal violada** | Art. 46; Art. 6º, VIII (responsabilização e prestação de contas) |
| **Princípio PbD** | 5 — Transparência |
| **Impacto** | **Alto.** Nenhuma redação de PII ocorre na saída. Agrava-se por ser um risco *documentado como mitigado*: um auditor que leia a arquitetura concluirá que existe controle onde não há. |

**Descrição.** `GuardrailSystem` (com `check_no_pii` em `:41-47`) e `SafetyProtocol` (redação recursiva em `:33-36`) estão implementados e testados, mas **nunca são invocados**:

```
$ grep -rn "GuardrailSystem\|SafetyProtocol" src/ --include=*.py
src/safety/guardrails.py:15:class GuardrailSystem:
src/protocols/safety_protocol.py:17:class SafetyProtocol:
src/protocols/safety_protocol.py:60:   "SafetyProtocol truncou um campo de %d para %d caracteres",
```

Apenas as definições e uma string de log interna — **zero call-sites**. Enquanto isso, `docs/ARQUITETURA_COMPLETA.md:446,459` descreve a "camada 7" que redige PII na saída como parte do desenho corrente.

**Recomendação.** Ligar `SafetyProtocol.apply()` na fronteira de resposta — middleware de saída no `app_factory` ou no ponto de serialização do `supervisor_agent`. Enquanto não estiver ligado, **corrigir a documentação** para descrever a camada como planejada, não implementada: divergência entre doc e código é, por si, achado de accountability. Adicionar teste de arquitetura que falhe se a classe voltar a ficar sem call-site.

---

### Risco-008 — Eliminação não cascateia e engole erro

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/api/lgpd_endpoints.py:60-72,126-146,157` |
| **Categoria** | 12 — Direitos dos Titulares |
| **Base legal violada** | Art. 18, VI; Art. 18, §6º (comunicação aos agentes com quem houve compartilhamento) |
| **Princípio PbD** | 3 — Privacidade no Design |
| **Impacto** | **Alto.** Mesmo que o Risco-001 seja corrigido, a eliminação alcança apenas 2 dos ~8 repositórios que guardam dado do titular. |

**Descrição.** `delete_subject_data` toca **somente** ledger e ChromaDB (`:130-131`). Não alcança: Postgres (`RegistroFiscal.dados` — ver Risco-004), MinIO/S3 (`src/api/routes/upload.py:151-157`), cache Redis, chaves `cij:profile:*` e `cij:cliente:*`, fila HITL, broker Celery nem o vault.

Além disso, a falha é silenciosa e ambígua:

```python
# src/api/lgpd_endpoints.py:60-72
def _try_delete_vector_memory(subject_id: str) -> int:
    try:
        ...
        return memory.delete_by_metadata({SUBJECT_FIELD: subject_id})
    except Exception:
        return 0                      # ← indistinguível de "não havia registros"
```

E a resposta segue `"status": "completed"` (`:157`) mesmo quando a exclusão falhou por exceção.

**Recomendação.** Implementar o expurgo como orquestração explícita sobre um **registro de repositórios** (ledger, Chroma, Postgres, MinIO, Redis, HITL, vault), cada um retornando contagem ou erro. A resposta deve ser `"partial"` / `"failed"` quando qualquer repositório falhar, com detalhamento por repositório. Diferenciar "0 registros" de "erro ao excluir" — nunca colapsar os dois em `0`.

---

### Risco-009 — `anonymize_entries` é raso e torna o registro inalcançável

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/utils/ledger.py:336-345` |
| **Categoria** | 12 — Direitos dos Titulares |
| **Base legal violada** | Art. 18, VI; Art. 16 (eliminação após término do tratamento) |
| **Princípio PbD** | 3 — Privacidade no Design |
| **Impacto** | **Médio-Alto.** A "anonimização" remove a chave de busca e preserva o resto do PII — resultado exatamente inverso ao pretendido. |

**Descrição.** A função substitui **apenas** a chave `subject_id`:

```python
# src/utils/ledger.py:339-343
            metadata = entry.get("metadata") or {}
            if metadata.get(field_name) == value:
                metadata[field_name] = "[ANONYMIZED]"
                entry["metadata"] = metadata
                affected += 1
```

Todo o restante do `metadata` permanece — incluindo `client_ip` e `user_agent` injetados por `get_audit_context()`, além de `original_task`/`sanitized_task` (ver Risco-010). Como o único identificador foi apagado, o registro fica **inalcançável** por pedidos futuros do mesmo titular: o dado pessoal remanescente não pode mais ser encontrado nem eliminado.

**Recomendação.** Aplicar `redact_pii()` recursivamente sobre todo o `metadata` da entrada (o `SafetyProtocol:33-36` já implementa exatamente essa varredura recursiva — reutilizar), e substituir o `subject_id` por um **tombstone determinístico** (ex.: HMAC com sal do servidor) que preserve a capacidade de reencontrar o registro sem reidentificar o titular.

---

### Risco-010 — PII redigido e reintroduzido na mesma entrada de ledger

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/agents/supervisor_agent.py:416-428`; repete em `:163-167,604,608,630,761,864,885,907` |
| **Categoria** | 6 — Logging, Auditoria e Observabilidade |
| **Base legal violada** | Art. 6º, III (necessidade); Art. 46 |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** O controle de redação é anulado pela linha imediatamente seguinte, em 9 pontos do mesmo arquivo. |

**Descrição.** A entrada grava a versão redigida **e** a versão crua lado a lado:

```python
# src/agents/supervisor_agent.py:420-422
                    "original_task": redact_pii(task_description),
                    "sanitized_task": sanitized_task,          # ← texto original
                    "input_pii_types": pii_types(task_description),
```

O nome `sanitized_task` induz ao erro: o valor vem do `InputSanitizer`, que remove metacaracteres para prevenir injeção — **não** anonimiza. Como visto no Risco-003, a allowlist de `src/utils/input_sanitizer.py:41-45` preserva `.`, `-` e `@`, então CPF e e-mail permanecem íntegros. O campo `input_pii_types` chega a **documentar** quais PIIs estão presentes na entrada gravada.

**Recomendação.** Remover `sanitized_task` das entradas de ledger (o valor sanitizado é relevante para execução, não para auditoria) ou aplicar `redact_pii()` sobre ele. Renomear para `injection_safe_task` a fim de eliminar a ambiguidade semântica que originou o erro. Um teste que varra o ledger produzido em fluxo real e falhe ao encontrar padrão de CPF/e-mail cobre os 9 call-sites de uma vez.

---

### Risco-011 — Identificador cru em log de erro

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/integrations/base.py:103-107` |
| **Categoria** | 6 — Logging, Auditoria e Observabilidade |
| **Base legal violada** | Art. 46; Art. 6º, VII |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Médio-Alto.** CPF/CNPJ/nome em texto puro no log de aplicação a **cada** falha de rede — e falha de rede é o evento mais comum em integração com fontes públicas. Logs costumam ter retenção e público mais amplos que o banco. |

**Descrição.**

```python
# src/integrations/base.py:105-107
            logger.exception(
                "Adapter %s falhou para %s: %s", self.service_name, q.identifier, exc
            )
```

`q.identifier` é o CPF, CNPJ ou nome consultado. A função de máscara já existe, pronta e testada, no módulo vizinho: `mask_identifier()` em `src/integrations/identifiers.py:105-121`.

**Recomendação.** Correção de uma linha: `mask_identifier(q.identifier)`. Estender a varredura aos demais `logger.*` que recebem `identifier` (ex.: `src/integrations/orchestrator.py:452`).

---

### Risco-012 — CPF em query string de requisição GET para API externa

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/integrations/adapters/tse_adapter.py:52-53,65` |
| **Categoria** | 3 — Segurança de Endpoints e PII |
| **Base legal violada** | Art. 46; Art. 33 (transferência/compartilhamento) |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Médio-Alto.** CPF registrado em access log de todo intermediário do caminho — proxy de saída, CDN e servidor do TSE — fora do controle do controlador e sem prazo de expurgo conhecido. |

**Descrição.**

```python
# src/integrations/adapters/tse_adapter.py:52-53
            cpf = re.sub(r"\D", "", q.identifier)
            filters["NR_CPF_CANDIDATO"] = cpf
...
# :65
            resp = await client.get(TSE_CKAN_BASE, params=params)
```

O CPF entra em `params` e, portanto, na URL. O checklist é explícito: PII nunca na URL — usar POST com corpo, ou header.

**Recomendação.** A API CKAN do TSE não oferece POST equivalente, então a mitigação real é **não enviar o CPF**: consultar por `NM_CANDIDATO` e filtrar localmente, ou restringir esse adapter a consultas por nome. Se o envio for indispensável para a finalidade, registrar a transferência no ROPA, documentar a base legal e adicionar o TSE ao inventário de destinatários (Art. 18, VII). Em qualquer cenário, garantir que o CPF não apareça no log **local** do cliente HTTP.

---

### Risco-013 — Sem finalidade e sem base legal em nenhum registro de auditoria

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/integrations/orchestrator.py:465-478` (entrada representativa); `src/api/auth.py:96-104` (claims do JWT) |
| **Categoria** | 6 — Logging, Auditoria e Observabilidade |
| **Base legal violada** | Art. 6º, I (finalidade) e II (adequação); Art. 37 (registro das operações) |
| **Princípio PbD** | 5 — Transparência |
| **Impacto** | **Alto.** Sem propósito registrado, o log prova *que* houve acesso, nunca *se o acesso era legítimo*. É exatamente a prova que a ANPD solicita, e ela não pode ser reconstruída depois. |

**Descrição.** As entradas de auditoria têm ator, recurso e timestamp — nunca `finalidade`, `base_legal` ou campos acessados. Não há claim de propósito no JWT (`src/api/auth.py:96-104`) nem header `X-Purpose` em nenhuma rota.

Confirmação de que os hits de `base_legal` no repositório são de **outro domínio** (análise de cláusulas contratuais — CDC/CPC), e não de base legal LGPD:

```
$ grep -rniE "base_legal" src/ --include=*.py
src/contracts/schemas.py:45: "base_legal": "CDC art. 51, I; CC art. 424"
src/documents/schemas.py:44: "base_legal": "CPC art. 319"
...  (nenhuma ocorrência ligada a tratamento de dado pessoal)
```

**Recomendação.** Tornar o propósito obrigatório na fronteira: header `X-Purpose` validado contra enum fechado (`due_diligence`, `apuracao_fiscal`, `atendimento_titular`, `auditoria_interna`), rejeitando com `400` quando ausente em rota que toca dado pessoal. Propagar `finalidade` + `base_legal` + `campos_acessados` para dentro de `log_decision` e `_log_to_ledger`. Sem isso, o Art. 37 não é demonstrável.

---

### Risco-014 — Não existe retenção nem expurgo

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `alembic/versions/` (4 migrations); ausência de job agendado em todo o `src/` |
| **Categoria** | 8 — Retenção, Expurgo e Ciclo de Vida |
| **Base legal violada** | Art. 15 (término do tratamento); Art. 16 (eliminação); Art. 6º, V (qualidade) |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Ledger JSONL, Postgres, MinIO e ChromaDB crescem indefinidamente. O passivo de dado pessoal aumenta de forma monotônica, e o risco de um eventual incidente cresce junto. |

**Descrição.** A varredura por atributos de ciclo de vida não retorna nenhuma coluna nas 4 migrations nem nenhum job:

```
$ grep -rniE "retencao_ate|retention|expurgo|purge|deleted_at" src/ alembic/ --include=*.py
src/agents/ops_agent.py:49: "log_retention_days": 30,      # ← config sugerida por agente, não implementação
src/agents/ops_agent.py:90: "retention_days": 30,
(nenhuma coluna, nenhum job, nenhuma migration)
```

O que existe é TTL avulso e parcial, sem política unificadora: perfis 30 dias (`src/profiles/profile_store.py:15`), vault 365 dias, caches. Nada cobre os repositórios principais.

**Recomendação.** Tratar retenção como **atributo estrutural**, não tarefa. Migration adicionando `finalidade`, `base_legal`, `retencao_ate` e `status_retentivo` às tabelas com dado pessoal; `retencao_ate` calculado na ingestão por regra de negócio. Job Celery diário de expurgo em batch, com registro de evidência (hash do registro excluído) no ledger. Definir prazo por finalidade — retenção fiscal (5 anos, Art. 173 CTN) difere de log operacional (30 dias) e de log de auditoria (5 anos, sem PII).

---

### Risco-015 — Sem escopo de dono/tenant nas leituras fiscais

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/api/routes/analytics.py:126,142`; `reports.py:102,192`; `fiscal.py:243,517,641,995` |
| **Categoria** | 3 — Segurança de Endpoints e PII |
| **Base legal violada** | Art. 6º, III (necessidade); Art. 46 |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Qualquer operador autenticado lê a escrituração fiscal de **qualquer** cliente. Combinado com o Risco-016, também a baixa em arquivo. |

**Descrição.** `Principal.user_id` é resolvido pelo RBAC, mas nunca se converte em filtro de consulta:

```python
# src/api/routes/analytics.py:126
            escrit_rows = (
                (await session.execute(select(EscrituracaoFiscal))).scalars().all()
            )
```

Não há `.where(EscrituracaoFiscal.owner_id == principal.user_id)`. O checklist exige checagem de posse explícita em toda rota que recebe ID. O contraexemplo **correto** existe no próprio repositório — `src/api/profile_endpoints.py:159` filtra por dono —, o que mostra que o padrão é conhecido e apenas não foi aplicado aqui.

**Recomendação.** Introduzir coluna de propriedade (`owner_id`/`tenant_id`) nas entidades fiscais e aplicar o filtro em todas as 8 consultas listadas. Preferir um *repository* que exija o principal como parâmetro obrigatório, de modo que omitir o escopo não compile. Retornar `404` (não `403`) para recurso de outro dono, conforme o checklist.

---

### Risco-016 — Download de SPED devolve PII sem máscara

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/api/routes/fiscal.py:1028-1039`; máscara existente em `:565-579`, aplicada em `:654` e `:813` |
| **Categoria** | 2 — Minimização de Dados e Limitação de Finalidade |
| **Base legal violada** | Art. 6º, III (necessidade) |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Exfiltração em um clique: o arquivo SPED gerado contém a ficha cadastral completa (nome, CPF, endereço) de todos os participantes, em formato pronto para uso externo. |

**Descrição.** O handler monta o arquivo a partir de `r.dados` **cru**:

```python
# src/api/routes/fiscal.py:1029-1037
                registros = await reg_repo.list_by_escrituracao(eid, limit=50000)
                records = [
                    {
                        "tipo_registro": r.tipo_registro,
                        "dados": dict(r.dados or {}),      # ← sem _mask_campos
                    }
                    for r in registros
                ]
```

A função `_mask_campos` (`:565-579`) existe e é corretamente aplicada em dois outros pontos de leitura (`:654`, `:813`) — a omissão aqui é pontual, não estrutural. O `limit=50000` amplia o alcance.

**Recomendação.** Aplicar `_mask_campos` também neste caminho. Se a finalidade legítima exigir o arquivo sem máscara (retificação a ser transmitida ao fisco), tornar isso exceção explícita: permissão dedicada (`fiscal:export_unmasked`), `X-Purpose` obrigatório e entrada de auditoria com os campos acessados.

---

### Risco-017 — `ENVIRONMENT=test` desliga toda a autorização

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/api/rbac.py:221-225`; `src/api/intelligence_graphql/schema.py:108`; `src/api/hitl_endpoints.py:39-40` |
| **Categoria** | 4 — Autenticação, Sessão e Tokens |
| **Base legal violada** | Art. 46 |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Uma variável de ambiente incorreta remove **toda** a camada de autorização de REST, GraphQL e WebSocket simultaneamente. |

**Descrição.**

```python
# src/api/rbac.py:221-225
    async def dependency(
        principal: Principal = Depends(current_principal),
    ) -> Principal:
        if not AuthManager.REQUIRED:
            return principal          # ← devolve sem checar permissão
```

O mesmo bypass se repete no GraphQL (`schema.py:108`) e no WebSocket HITL (`hitl_endpoints.py:39-40`). Combinado com o Risco-006 (default `development`), a superfície de erro de configuração é grande.

**Recomendação.** Manter o bypass **exclusivamente** sob `ENVIRONMENT == "test"` verificado no momento da chamada (não em flag global mutável), e adicionar *startup check* que aborte o processo se `AuthManager.REQUIRED` for falso com `ENVIRONMENT` diferente de `test`. Alternativa preferível: injetar um principal de teste nos fixtures e eliminar o bypass do código de produção.

---

### Risco-018 — Dado de saúde record-level nunca apagado do disco

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/datasus/decompress.py:94-95`; `src/datasus/fetcher.py:106-108,140-150,152-177` |
| **Categoria** | 8 — Retenção, Expurgo e Ciclo de Vida |
| **Base legal violada** | **Art. 11** (dado sensível); Art. 46; Art. 16 |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Alto.** Dado de saúde identificável de 27 UFs acumulado em disco indefinidamente. Incidente sobre esse volume é qualificado (Art. 11) e o dano ao titular é irreversível — diagnóstico não se troca como se troca senha. |

**Descrição.** O pipeline materializa o DBF **completo** antes de qualquer allowlist:

```python
# src/datasus/decompress.py:94-95
    decompressed = _blast_decompress(compressed_body)
    dbf_path.write_bytes(dbf_header + decompressed)
```

O DBF do SIH-RD tem ~110 colunas, incluindo `CPF_AUT`, `GESTOR_CPF`, `NASC`, `CEP`, `RACA_COR` e `MORTE`. A allowlist só é aplicada depois, na leitura:

```python
# src/datasus/fetcher.py:144-147
        for rec in DBF(str(dbf_path), encoding="latin-1"):
            row = {col: rec.get(col) for col in _COLS_PRODUTO if col in rec}
```

Não há `unlink` do `.dbf` nem do `.dbc` (`:140-150`); `:106-108` trata os arquivos como cache persistente; e `fetch_nacional` (`:152-177`) percorre as 27 UFs, multiplicando o volume. O contraste está no mesmo módulo: `decompress.py:117-119` faz a limpeza corretamente no outro caminho de descompressão — a omissão é pontual.

**Nota de conformidade.** Os controles de **saída** do pipeline DATASUS são corretos e bem construídos: allowlist de colunas, agregação, generalização geográfica e k-anonimato com k=5 (`fetcher.py:65-74`, `sih_rd.py:75-87`, `saude/kanon.py:16`). O problema é exclusivamente o resíduo intermediário em disco.

**Recomendação.** `try/finally` com `unlink` do `.dbf` e do `.dbc` imediatamente após a extração das colunas da allowlist — replicando o padrão de `decompress.py:117-119`. Melhor ainda, pela hierarquia (**não coletar**): ler o DBF em streaming e projetar as colunas da allowlist sem materializar o arquivo completo. Se o cache for necessário por desempenho, cachear o **resultado agregado**, nunca o record-level.

---

### Risco-019 — JWT em `localStorage` e em query string de WebSocket

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `frontend/src/api/auth.js:5,9,17`; `frontend/src/api/client.js:52-56`; bundle versionado `src/api/static/spa/assets/index-ffgJmG-l.js` |
| **Categoria** | 4 — Autenticação, Sessão e Tokens |
| **Base legal violada** | Art. 46 |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Alto.** Qualquer XSS resulta em roubo de sessão com os papéis do usuário (incluindo `lgpd:write`). O token na URL do WS é gravado em access log de servidor e proxy — credencial de sessão persistida em texto puro fora da aplicação. |

**Descrição.**

```javascript
// frontend/src/api/auth.js:5,9
const TOKEN_KEY = 'cij.token';
    return localStorage.getItem(TOKEN_KEY);
```

```javascript
// frontend/src/api/client.js:53-56
  const token = getToken();
  const sep = path.includes('?') ? '&' : '?';
  const auth = token ? `${sep}token=${encodeURIComponent(token)}` : '';
```

O checklist é explícito: `localStorage` apenas para preferências de UI. O comentário no código reconhece o desenho ("H04: o WS HITL valida o JWT no handshake") — a validação está correta, o **transporte** é que não está.

**Recomendação.** Migrar para cookie `HttpOnly` + `Secure` + `SameSite=Strict`, com o token fora do alcance de JavaScript. Para o WebSocket, autenticar via subprotocolo (`Sec-WebSocket-Protocol`) ou ticket de uso único e vida curta obtido por POST — nunca query param. Regerar o bundle versionado após a correção.

---

### Risco-020 — Fila HITL retém payload sem TTL e sem redação

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | `src/hitl/hitl_queue.py:39,122-130,194-197,262-290` |
| **Categoria** | 8 — Retenção, Expurgo e Ciclo de Vida |
| **Base legal violada** | Art. 15; Art. 16 |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Médio-Alto.** O `context` das tarefas de revisão humana carrega o texto integral da consulta — com PII — e permanece no Redis indefinidamente. |

**Descrição.** O `hset` não define expiração:

```python
# src/hitl/hitl_queue.py:124-128
            self._client.hset(
                self._key,
                request.request_id,
                json.dumps(request.to_dict(), ensure_ascii=False),
            )
```

`record_decision` (`:262-290`) reescreve o item para registrar a decisão, mas **nunca o remove**. Os campos `context` e `action` (`:39`, `:194-197`) entram sem passar por `redact_pii`.

**Recomendação.** `expire` no hash com TTL alinhado à política de retenção de fila de trabalho (sugestão: 90 dias após decisão registrada), e `redact_pii()` sobre `context`/`action` na entrada. A decisão em si — que precisa ser auditável por 5 anos — deve ser gravada no ledger sem o payload, não retida na fila operacional.

---

### Risco-021 — Sem rate limit nos endpoints de dado pessoal; limitador existente é por IP

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | ausência de `enforce_rate_limit` nos 3 endpoints LGPD, 5 do vault, 8 de perfil, upload, reports/analytics/per_dcomp/transmissão, login e GraphQL; `src/api/rate_limiter.py:34,67`; `src/api/middleware/request_context.py:34-38` |
| **Categoria** | 3 — Segurança de Endpoints e PII |
| **Base legal violada** | Art. 46 (medidas contra acesso não autorizado / enumeração) |
| **Princípio PbD** | 1 — Proativo e Preventivo |
| **Impacto** | **Médio-Alto.** Enumeração de titulares sem barreira: um operador legítimo pode varrer a base de perfis ou disparar consultas em massa sem atingir limite. |

**Descrição.** O limitador é declaradamente por IP, nunca por ator:

```python
# src/api/rate_limiter.py:34-35
class RateLimiter:
    """IP-based rate limiter with a one-minute sliding window.
```

O checklist exige **rate limit por ator** em todos os endpoints de listagem. Agravante: o `RequestContextMiddleware:34-38` trata `X-Forwarded-For` como autoritativo, de modo que todos os clientes atrás de um proxy colapsam em um único balde — o limite passa a punir o conjunto e não o abusador.

**Recomendação.** Chavear o limitador por `principal.user_id` quando houver principal, caindo para IP apenas em rota anônima. Aplicar `enforce_rate_limit` nos endpoints listados, com limites por finalidade (mais estritos em LGPD e vault). Só confiar em `X-Forwarded-For` se a origem for um proxy conhecido (allowlist de IPs de borda).

---

### Risco-022 — Ausência total dos artefatos de governança

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P1** |
| **Localização** | ausência em todo o repositório; `SECURITY.md`; `frontend/src/screens/user/PrivacyScreen.jsx:29` |
| **Categoria** | 9 — Catálogo de Dados, ROPA e Linhagem (+ 13 — Incidentes de Segurança) |
| **Base legal violada** | Art. 37 (registro das operações); Art. 41 (encarregado); Art. 48 (comunicação de incidente) |
| **Princípio PbD** | 5 — Transparência |
| **Impacto** | **Alto.** Em fiscalização da ANPD, a conformidade é demonstrada por documento. Nenhum dos documentos exigíveis existe. |

**Descrição.** Não existem no repositório: ROPA / registro de operações de tratamento (Art. 37); DPA com nenhum operador (OpenAI, BrasilAPI, provedor de nuvem); política de retenção; plano de resposta a incidente com SLA de notificação à ANPD; RIPD prévio; nem encarregado nomeado.

`SECURITY.md` cobre apenas *vulnerability disclosure* — processo de recebimento de relato de vulnerabilidade —, que não é plano de resposta a incidente de dado pessoal e não contempla a comunicação do Art. 48.

A interface promete um canal que não existe:

```jsx
// frontend/src/screens/user/PrivacyScreen.jsx:29
   ... solicitações devem ser encaminhadas ao encarregado (DPO)
```

Nome, e-mail ou canal do encarregado não constam em nenhum ponto do repositório.

**Recomendação.** Nomear o encarregado e publicar o contato (Art. 41, §1º). Produzir o ROPA — preferencialmente **gerado** a partir do dicionário de dados existente, com as 3 colunas faltantes do Risco-035, e não escrito à mão. Assinar DPA com OpenAI antes de habilitar o caminho externo (Risco-003). Documentar plano de resposta a incidente com o prazo do Art. 48 e cadeia de evidências. O RIPD da Parte 2 deste documento atende ao requisito de relatório de impacto, e passa a ser artefato vivo a versionar junto ao código.

---

## P2 — Médio

---

### Risco-023 — `audit_hash` sem sal apresentado como anonimização

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/integrations/identifiers.py:124-126` |
| **Categoria** | 7 — Criptografia, Chaves e Backup |
| **Base legal violada** | Art. 13, §4º (pseudonimização); Art. 5º, III (definição de anonimização) |
| **Princípio PbD** | 5 — Transparência |
| **Impacto** | **Médio.** O espaço de CPFs válidos (~10⁹) é pequeno o bastante para força bruta trivial em GPU. O hash é reversível na prática, então o dado permanece **pessoal** — e o ledger que o usa não está anonimizado como o docstring afirma. |

**Descrição.**

```python
# src/integrations/identifiers.py:124-126
def audit_hash(value: str) -> str:
    """SHA-256 do identificador para uso no ledger (nunca PII bruta)."""
    return hashlib.sha256(value.strip().lower().encode("utf-8")).hexdigest()
```

Sem sal e sem KDF, com espaço de entrada enumerável, isto é **pseudonimização** (Art. 13, §4º) — dado pessoal sujeito à lei —, não anonimização (Art. 5º, III), que excluiria o dado do escopo da LGPD. O docstring afirma o contrário e pode induzir decisões de tratamento equivocadas.

**Recomendação.** Trocar por HMAC-SHA256 com chave em secret (rotacionável, permitindo invalidar o vínculo), ou por KDF com sal por instalação. Corrigir o docstring para dizer "pseudonimizado" e registrar no RIPD que o ledger contém dado pessoal pseudonimizado — com as obrigações que isso implica.

---

### Risco-024 — Ledger "append-only" é reescrevível e não tem cadeia de integridade

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/utils/ledger.py:69-75,106-117,193-213,275` |
| **Categoria** | 6 — Logging, Auditoria e Observabilidade |
| **Base legal violada** | Art. 37 (registro fidedigno das operações) |
| **Princípio PbD** | 5 — Transparência |
| **Impacto** | **Médio.** Um log de auditoria alterável não sustenta prova perante a ANPD: não é possível demonstrar que o registro não foi editado após o fato. |

**Descrição.** O backend de arquivo trunca e reescreve o arquivo inteiro:

```python
# src/utils/ledger.py:69-75
    def replace_all(self, entries: List[Dict[str, Any]]) -> None:
        try:
            with open(self.log_file, "w", encoding="utf-8") as handle:   # ← "w" trunca
                for entry in entries:
                    handle.write(json.dumps(entry, ensure_ascii=False) + "\n")
```

Os backends Redis e Postgres fazem `DELETE` + reinsert (`:106-117`, `:193-213`). Não há `prev_hash`, HMAC nem assinatura encadeando as entradas — embora `src/security/digital_signature.py` exista no repositório e pudesse ser reaproveitado. Os IDs são gerados por contador (`:275`), o que permite colisão sob concorrência.

**Recomendação.** Encadear entradas com `prev_hash` (hash da entrada anterior) e assinar o bloco periodicamente com `digital_signature`. Restringir `replace_all` ao uso interno de anonimização (Risco-009), registrando **a própria anonimização** como nova entrada em vez de edição silenciosa. Trocar o contador por UUIDv7 ou ULID.

---

### Risco-025 — Dado pessoal em cache Redis em texto puro por padrão

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/utils/cache_manager.py:213-235`; `src/integrations/orchestrator.py:296-307`; `.env.docker.example` |
| **Categoria** | 7 — Criptografia, Chaves e Backup |
| **Base legal violada** | Art. 46 |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Médio.** O `model_dump()` completo das respostas de adapter — com CPF, nome e vínculos societários — em Redis sem cifra. |

**Descrição.** A cifra é **opt-in** e degrada silenciosamente para texto puro:

```python
# src/utils/cache_manager.py:216-223
        enabled = os.getenv("CACHE_ENCRYPTION_ENABLED", "").strip().lower() in (
            "1", "true", "yes", "on",
        )
        if not enabled:
            return None
```

E, mesmo habilitada, retorna `None` (texto puro) se faltar a biblioteca ou a chave (`:224-235`) — com warning, mas sem interromper. Enquanto isso, `src/integrations/orchestrator.py:296-307` cacheia o payload completo do adapter.

Agravante de configuração: `.env.docker.example` — apresentado pelo README como preset de produção — omite `VAULT_MASTER_KEY` e `CACHE_ENCRYPTION_*`, e traz `MINIO_USE_SSL=false` com credenciais `minioadmin`.

**Recomendação.** Inverter o default para cifra habilitada quando `ENVIRONMENT != "test"`, falhando fechado na ausência de chave (mesmo padrão do Risco-005). Antes disso, porém, aplicar a hierarquia: cachear apenas os campos necessários ao reuso, não o `model_dump()` inteiro — **não coletar** resolve mais barato que cifrar. Corrigir `.env.docker.example`.

---

### Risco-026 — Respostas de API sem allowlist de campos

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/api/lgpd_endpoints.py:87-91,106-112`; `ledger_endpoints.py:46-50`; `profile_endpoints.py:74,145`; `hitl_endpoints.py:83-86`; `src/api/intelligence_graphql/types.py:39,57` |
| **Categoria** | 2 — Minimização de Dados e Limitação de Finalidade |
| **Base legal violada** | Art. 6º, III (necessidade) |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Médio.** Handlers devolvem entidades inteiras; o cliente recebe mais campos do que a finalidade justifica, e cada campo extra amplia a superfície de vazamento. |

**Descrição.** Os endpoints LGPD devolvem entradas de ledger **verbatim**, sem projeção e sem paginação (`:87-91`, `:106-112`); `profile_endpoints.py:74,145` retorna `model_dump()` inteiro. No GraphQL, o escalar `items: JSON` (`types.py:57`) devolve o payload bruto dos adapters, e `RelatedPartyType.nome` (`types.py:39`) expõe nome de sócios — titulares que nunca interagiram com o sistema nem consentiram.

**Recomendação.** DTOs de saída com allowlist explícito por finalidade, em vez de serialização direta de entidade. Paginação obrigatória com hard limit nos endpoints de listagem. No GraphQL, substituir `items: JSON` por tipos com campos declarados. Para `RelatedPartyType.nome`, avaliar se a finalidade de due diligence exige o nome ou se um identificador mascarado basta.

---

### Risco-027 — Identificador natural na URL

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/api/routes/fiscal.py:81-112` (`GET /api/v1/fiscal/due-diligence/{cnpj}`); `src/api/lgpd_endpoints.py:37,76,95,121-123` |
| **Categoria** | 3 — Segurança de Endpoints e PII |
| **Base legal violada** | Art. 46 |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Médio.** CNPJ e, nos endpoints LGPD, potencialmente CPF ou e-mail em path e query string — registrados em access log de aplicação, proxy e navegador. |

**Descrição.** A rota de due diligence recebe o CNPJ no path. Nos endpoints LGPD, o regex de validação admite explicitamente e-mail e CPF nu:

```python
# src/api/lgpd_endpoints.py:37
_SUBJECT_ID_PATTERN = re.compile(r"^[A-Za-z0-9_.@\-]{1,128}$")
```

E a `justification` do `DELETE` trafega como **query param** (`:121-123`) — texto livre que pode conter contexto do titular, gravado em log.

**Recomendação.** Migrar as rotas que recebem identificador natural para `POST` com corpo. Trocar `justification` de query param para campo do corpo. Idealmente, adotar `subject_ref` opaco (UUID) resolvido internamente, mantendo o identificador natural fora de qualquer URL.

---

### Risco-028 — Consentimento é booleano sem lastro e nunca é lido

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/profiles/schemas.py:85`; `src/rag/prompt_builder.py:59` |
| **Categoria** | 1 — Consentimento e Interface do Usuário |
| **Base legal violada** | Art. 8º, §§2º e 5º (prova e revogação do consentimento); Art. 18, IX |
| **Princípio PbD** | 7 — Centrado no Usuário |
| **Impacto** | **Médio.** Não é possível provar *quando*, *para quê* e *sob qual texto* o titular consentiu — e o ônus da prova é do controlador (Art. 8º, §2º). |

**Descrição.**

```python
# src/profiles/schemas.py:85
    consentimento_lgpd: bool = False
```

O default `False` está **correto** (privacy by default ✅), mas o campo é um booleano solto: sem timestamp, sem versão do texto aceito, sem escopo por finalidade e sem registro de revogação. Mais grave, **nada no código o lê antes de tratar**: o único gate encontrado está em `src/rag/prompt_builder.py:59`, dentro de uma classe sem call-sites em `src/`. Não há rota de revogação.

**Recomendação.** Substituir por entidade `Consentimento` (titular, finalidade, versão do texto, timestamp, origem, status, timestamp de revogação), com um registro por finalidade — consentimento granular, não global. Ligar a verificação nos pontos de tratamento que dependem dessa base legal. Implementar `POST /me/consentimento/revogar` com efeito cascata.

---

### Risco-029 — Direitos ausentes, sem prazo e sem prova de identidade

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/api/lgpd_endpoints.py` (os 3 endpoints existentes); `frontend/src/screens/user/PrivacyScreen.jsx:17-25` |
| **Categoria** | 12 — Direitos dos Titulares |
| **Base legal violada** | Art. 18, I, III, VII, IX e §2º; Art. 19 (prazo de 15 dias) |
| **Princípio PbD** | 7 — Centrado no Usuário |
| **Impacto** | **Médio.** Dos direitos do Art. 18, faltam 5. Os 3 existentes não têm prazo, prova de identidade nem, em 2 casos, log de auditoria. |

**Descrição.** Faltam endpoints para: confirmação da existência de tratamento (I), correção (III), oposição (§2º), informação sobre compartilhamento (VII) e revogação de consentimento (IX). Os três implementados são **mediados por DPO**, sem self-service e sem verificação de que o requisitante é o titular — hoje, quem tem `lgpd:read` consulta os dados de **qualquer** pessoa. Não implementam o prazo de 15 dias do Art. 19. Acesso e portabilidade sequer geram entrada de auditoria (só o `DELETE` registra, em `:134-146`).

A própria interface declara o estado: `PrivacyScreen.jsx:17-25` marca os três como "Fase 3 — em desenvolvimento".

**Recomendação.** Implementar os 5 direitos faltantes. Adicionar prova de identidade do titular (o requisitante autenticado deve ser o titular, ou o operador deve registrar o protocolo de solicitação). Registrar todo exercício de direito no ledger, com prazo do Art. 19 rastreado e alerta de vencimento.

---

### Risco-030 — Decisão automatizada: homônimo pontua igual, sem revisão nem aviso

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/integrations/orchestrator.py:404-408,449`; `src/integrations/risk_engine.py:136-147` |
| **Categoria** | 10 — Governança de ML/AI e LLMs |
| **Base legal violada** | Art. 20 (revisão de decisão automatizada); Art. 6º, V (qualidade dos dados) |
| **Princípio PbD** | 7 — Centrado no Usuário |
| **Impacto** | **Médio.** Um homônimo do titular carrega processo judicial e o `risk_score` sobe — com efeito jurídico sobre pessoa errada, sem que ela saiba que houve decisão automatizada nem a quem recorrer. |

**Descrição.** O orquestrador **identifica** o risco de homonímia e o sinaliza corretamente:

```python
# src/integrations/orchestrator.py:447-450
                    # busca por nome tem risco inerente de homônimos
                    homonimo_possivel=True,
```

Mas o motor de risco **ignora o flag** ao pontuar:

```python
# src/integrations/risk_engine.py:136-141
            com_processos = any(
                p.total_ocorrencias > 0 and p.fonte in ("datajud", "djen")
                for p in related_parties        # ← sem checar homonimo_possivel
            )
            if com_processos:
                factors.append(self._factor("qsa_socio_com_processos", "qsa"))
```

```
$ grep -n "homonimo" src/integrations/risk_engine.py
(nenhum resultado — exit 1)
```

Score abaixo de 70 é liberado sem revisão humana; não há aviso ao titular de que a decisão foi automatizada, nem registro de quem revisou quando há revisão.

**Nota de conformidade.** O `RiskEngine` é determinístico, explicável (retorna os fatores que compuseram o score) e **não usa features proxy discriminatórias** — as 9 features de `risk_scoring.yaml` foram auditadas individualmente. A falha é pontual: o flag existente não é consumido.

**Recomendação.** Consumir `homonimo_possivel` no cálculo — descontar peso ou marcar o fator como "não confirmado", nunca somar como certeza. Expor na resposta que houve decisão automatizada, com os fatores e o canal de revisão (Art. 20, §1º). Registrar a revisão humana de forma imutável: decisão original, revisada e justificativa.

---

### Risco-031 — CI sem gate de privacidade

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `.github/workflows/ci.yml:170,179` |
| **Categoria** | 9 — Catálogo de Dados, ROPA e Linhagem |
| **Base legal violada** | Art. 46 (medidas técnicas); Art. 6º, VIII |
| **Princípio PbD** | 1 — Proativo e Preventivo |
| **Impacto** | **Médio.** Nenhuma barreira automatizada impede que os padrões corrigidos nesta auditoria retornem no próximo PR. |

**Descrição.** O pipeline tem controles de segurança bloqueantes e bem configurados (gitleaks, Bandit HIGH, ESLint anti-XSS ✅), mas **nenhum linter de PII** — em URL, log ou prompt — e nenhum teste que assegure que os guardrails estão *ligados* ao fluxo. Os scanners de dependência não bloqueiam:

```yaml
# .github/workflows/ci.yml:170,179
        continue-on-error: true      # pip-audit
        continue-on-error: true      # Trivy
```

**Recomendação.** Adicionar job bloqueante de privacidade: (a) regex de PII em path de rota e em argumento de `logger.*`; (b) teste de arquitetura que falhe se `GuardrailSystem`/`SafetyProtocol` ficarem sem call-site (Risco-007); (c) teste que falhe se algum router montado no `app_factory` não declarar dependência de autorização (Risco-002); (d) verificação de que todo campo novo com dado pessoal consta do catálogo (Risco-035). Remover `continue-on-error` do `pip-audit` ao menos para severidade HIGH/CRITICAL.

---

### Risco-032 — `preconnect` a Google Fonts transfere IP do titular sem necessidade

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/api/static/index.html:7-9` e mais 4 HTMLs; CSP em `src/api/security_headers.py:20-24` |
| **Categoria** | 5 — Frontend, Scripts de Terceiros e CSP |
| **Base legal violada** | Art. 33 (transferência internacional); Art. 7º |
| **Princípio PbD** | 2 — Privacy by Default |
| **Impacto** | **Baixo-Médio.** IP e User-Agent de todo visitante transmitidos a servidor nos EUA antes de qualquer consentimento. Precedente relevante: tribunais europeus já trataram embedding de Google Fonts como transferência ilícita sob GDPR. |

**Descrição.**

```html
<!-- src/api/static/index.html:7-9 -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

**Nuance verificada:** a CSP (`security_headers.py:20-24`) de fato **bloqueia o carregamento do CSS** — a fonte não chega a ser aplicada. Mas o `preconnect` não é coberto por `style-src` e a conexão TCP/TLS ocorre mesmo assim, transferindo IP e User-Agent. Ou seja: o site paga o custo de privacidade sem obter o benefício da fonte.

**Recomendação.** Remover as três tags e **auto-hospedar** a fonte Inter em `static/` (elimina a transferência e ainda corrige a fonte quebrada pela CSP). Aplicar aos 5 HTMLs.

---

### Risco-033 — Páginas estáticas legadas chamam a API sem `Authorization`

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/api/static/hitl.html:391,508`; `src/api/static/training-dashboard.html:319,485` |
| **Categoria** | 5 — Frontend, Scripts de Terceiros e CSP |
| **Base legal violada** | Art. 46 |
| **Princípio PbD** | 6 — Segurança Ponta-a-Ponta |
| **Impacto** | **Médio.** A página HITL carrega o `context` das tarefas — que contém PII (ver Risco-020) — por `fetch` sem cabeçalho de autenticação. Onde a API estiver permissiva (Risco-017), a fila é lida sem credencial. |

**Descrição.** Os `fetch` nas linhas citadas não montam header `Authorization`. São páginas legadas, anteriores à SPA React, ainda servidas pelo backend.

**Recomendação.** Se ainda em uso, adicionar o header nos 4 pontos, alinhado ao mecanismo de sessão adotado no Risco-019. Se substituídas pela SPA, **removê-las do build** — superfície morta que serve dado pessoal é passivo puro.

---

### Risco-034 — Permissão `intelligence:zone:credenciada` nunca é enforçada

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `src/api/rbac.py:51` (definição); `src/api/intelligence_graphql/schema.py:108` (única checagem) |
| **Categoria** | 3 — Segurança de Endpoints e PII |
| **Base legal violada** | Art. 46 |
| **Princípio PbD** | 3 — Privacidade no Design |
| **Impacto** | **Baixo hoje, Alto na virada.** As fontes restritas estão em mock; ao ligar `INTEGRATIONS_*_MODE=real`, a permissão que deveria separar zona credenciada de zona aberta não existe no caminho de execução. |

**Descrição.** A permissão está definida em `rbac.py:51` mas jamais verificada — o resolver GraphQL checa apenas `intelligence:query` (`schema.py:108`). O desenho de ACL progressiva por zona (checklist categoria 9) está declarado e não implementado.

**Recomendação.** Enforçar `intelligence:zone:credenciada` no resolver e nos adapters de fonte restrita, **antes** de qualquer mudança de `INTEGRATIONS_*_MODE` para `real`. Adicionar teste que falhe se um adapter marcado como credenciado for alcançável sem a permissão — para que o gate exista antes de haver dado real por trás.

---

### Risco-035 — Dicionário de dados não é inventário LGPD

| Campo | Conteúdo |
|---|---|
| **Severidade** | **P2** |
| **Localização** | `docs/documentação/` (1.832 linhas, PR #144) |
| **Categoria** | 9 — Catálogo de Dados, ROPA e Linhagem |
| **Base legal violada** | Art. 37 (registro das operações) |
| **Princípio PbD** | 5 — Transparência |
| **Impacto** | **Médio.** Existe rastreabilidade técnica de alta qualidade que **quase** atende ao Art. 37 — faltam 3 colunas para virar o artefato exigível. |

**Descrição.** A documentação de dados é detalhada e bem estruturada (entrada/saída/intermediário), mas **nenhum campo é classificado** como pessoal vs. sensível, e não há coluna de base legal nem de retenção. Como está, serve ao desenvolvedor e não ao encarregado.

**Recomendação.** Acrescentar três colunas a cada campo: `classificacao` (não-pessoal / pessoal / sensível-Art.11), `base_legal` e `retencao`. Feito isso, gerar o ROPA **automaticamente** a partir do dicionário (checklist categoria 9: "ROPA gerado automaticamente a partir do catálogo, não escrito à mão") e ligar o gate de CI do Risco-031 a esse catálogo. É o caminho de menor esforço para o Art. 37, aproveitando trabalho já feito.

---

## Controles conformes — verificados e corretos

Registrados para que a próxima auditoria não os re-litigue e para que não sejam removidos por engano em refatoração:

**Autenticação e sessão.** `JWT_SECRET` com falha-rápido (`src/api/auth.py:45-58`); TTL curto, e menor ainda para papéis privilegiados (`src/api/rbac.py:119-145`); comparação de senha em tempo constante (`src/api/auth_endpoints.py:69-77`).

**Fronteira HTTP.** CORS com allowlist explícito (`src/api/app_factory.py:29-37`); CSP sem `unsafe-inline` em `script-src` e com `frame-ancestors 'none'` (`src/api/security_headers.py:19-23`); erro 500 genérico com `correlation_id`, sem stack trace nem dado do titular.

**Política de fonte de dados.** A política CJ-001 é de fato aplicada no caminho de execução (`src/integrations/data_source_policy.py` → `src/integrations/orchestrator.py:124-137`) — controle documentado **e** ligado, contraexemplo virtuoso do padrão do Risco-007.

**Pipeline DATASUS (saída).** Allowlist de colunas, agregação, generalização geográfica e k-anonimato k=5 (`src/datasus/fetcher.py:65-74`, `sih_rd.py:75-87`, `src/saude/kanon.py:16`). Tratamento tecnicamente correto de dado do Art. 11 na saída — a falha do Risco-018 é só o resíduo intermediário em disco.

**Motor de risco.** Determinístico e explicável, sem features proxy discriminatórias (as 9 features de `risk_scoring.yaml` foram auditadas uma a uma); retenção de resultados brutos apenas enquanto há HITL pendente (`src/integrations/orchestrator.py:221-225`).

**Memória vetorial.** Redige PII antes de indexar (`src/memory/vector_memory.py:339-348`) e expõe `delete_by_metadata`, viabilizando o Art. 18, VI no repositório vetorial.

**Ledger de investigação.** Grava apenas hash do identificador (`src/integrations/orchestrator.py:467-478`) — ver ressalva do Risco-023 quanto ao sal.

**Dados fiscais.** `_mask_campos` aplicada na leitura de registros (`src/api/routes/fiscal.py:654,813`); workbench SQL travado por templates (sem SQL arbitrário); export CSV do ledger com allowlist de colunas.

**Segredos e supply chain.** `mock_data/*.json` 100% sintético; nenhum segredo real no histórico do git (verificado); `.gitignore`, `.dockerignore` e `.gitleaks.toml` coerentes entre si; `data/` montado read-only; gitleaks, Bandit HIGH e ESLint bloqueantes no CI.

**GraphQL.** GraphiQL desabilitado em produção e `QueryDepthLimiter` ativo.

**Vault.** Nunca devolve payload decifrado pela API e rejeita PEM inline — ver ressalva do Risco-005 quanto à chave mestra.

---

## Categorias não avaliadas

| Categoria | Motivo |
|---|---|
| **7 — Backup** (subitens de backup: TTL, chave segregada, destruição auditada, expurgo pós-restore) | **Não avaliado — fora do material fornecido.** Não existe no repositório nenhum artefato de backup: nem script, nem política, nem configuração de snapshot, nem procedimento de restore. Não é possível auditar o que não está representado. Registra-se, porém, que a **ausência** de política de backup para um sistema com dado do Art. 11 é lacuna a endereçar — ver RIPD, seção 5. |

As demais 12 categorias do checklist foram integralmente percorridas, com material correspondente no repositório.

---

# PARTE 2 — RIPD (Relatório de Impacto à Proteção de Dados)

> **Natureza deste documento.** O sistema é **controlador e operador** de dados pessoais de titulares (Art. 5º, VI e VII): mantém banco com PII, pipelines de dados pessoais e usuários autenticados. Não se trata de ferramenta de diagnóstico efêmera. Aplica-se, portanto, o RIPD completo (Art. 38), com as 8 seções obrigatórias.

## 1. Executive Summary

### Visão geral do sistema

A Central de Inteligência Jurídica é uma plataforma multiagente de apoio à atividade jurídico-fiscal, construída em FastAPI com agentes baseados em LLM, banco Postgres, cache Redis, armazenamento de objetos MinIO/S3 e memória vetorial ChromaDB. Consome fontes públicas e semipúblicas brasileiras (Receita/QSA, DataJud, DJEN, TSE, CRC/protestos, CADIN, ONR, DATASUS) e processa escriturações fiscais SPED enviadas por clientes.

### Finalidades de tratamento identificadas

| # | Finalidade | Dados envolvidos |
|---|---|---|
| F1 | **Due diligence** de pessoa física e jurídica | CPF, CNPJ, nome, QSA, processos, protestos, pendências fiscais, dados eleitorais |
| F2 | **Apuração e retificação fiscal** (SPED) | CNPJ do cliente; CPF, nome e endereço de participantes da escrituração |
| F3 | **Escore de risco** (`RiskEngine`) | Fatores derivados de F1 — perfilamento com efeito jurídico |
| F4 | **Pesquisa de saúde pública agregada** (DATASUS) | Internações SIH-RD — **dado sensível, Art. 11** |
| F5 | **Operação da plataforma** (auth, auditoria, HITL) | Credenciais, logs, IP, User-Agent, texto livre de consultas |

### Principais riscos e status de mitigação

| Risco | Status |
|---|---|
| Direitos do titular inertes (Risco-001) | **Não mitigado** |
| Endpoints fiscais sem autenticação (Risco-002) | **Não mitigado** |
| PII crua para LLM de terceiro no exterior (Risco-003) | **Não mitigado** |
| PII de terceiros em claro no Postgres (Risco-004) | **Não mitigado** |
| Chave de vault hardcoded (Risco-005) | **Não mitigado** |
| Credenciais default triviais (Risco-006) | **Não mitigado** |
| Retenção e expurgo (Risco-014) | **Não mitigado** — inexistente |
| Governança documental — ROPA, DPA, DPO (Risco-022) | **Não mitigado** — inexistente |
| Dado sensível DATASUS na **saída** | **Mitigado** — allowlist, agregação, k=5 |
| Dado sensível DATASUS **em disco** (Risco-018) | **Não mitigado** |
| Política de fonte de dados CJ-001 | **Mitigado** — implementada e aplicada |
| Discriminação por feature proxy no escore | **Mitigado** — features auditadas |

**Conclusão da avaliação.** O sistema apresenta arquitetura de privacidade bem concebida em vários pontos e efetivamente implementada em alguns — mas com lacuna sistemática entre **controle implementado** e **controle ligado ao caminho de execução**. Nenhum dos 6 riscos P0 exige redesenho: todos são corrigíveis pontualmente, e vários com alteração de uma linha. A lacuna mais estrutural não é de código, e sim documental (Risco-014 e Risco-022).

---

## 2. Inventário de Dados

### 2.1 Catálogo de campos

| Campo | Classificação | Origem | Onde persiste | Finalidade |
|---|---|---|---|---|
| CPF | **Pessoal** | Consulta do usuário; SPED 0150 | Postgres (`registro_fiscal.dados`, em claro), ledger (hash), cache Redis | F1, F2 |
| CNPJ | Pessoal (PJ) / não-pessoal | Consulta; SPED | Postgres, ledger, cache | F1, F2 |
| Nome | **Pessoal** | Consulta; QSA; SPED 0150 | Postgres (em claro), cache, GraphQL | F1, F2 |
| Endereço (`end`, `num`, `compl`, `bairro`, CEP) | **Pessoal** | SPED 0150; DATASUS | Postgres (em claro), disco (DBF) | F2, F4 |
| E-mail, telefone | **Pessoal** | Perfil do usuário | Redis (`cij:profile:*`, TTL 30d) | F5 |
| Nº OAB, nº de processo | **Pessoal** | DataJud, DJEN | Ledger, memória vetorial, cache | F1 |
| QSA / quadro societário | **Pessoal** | Receita | Postgres, cache, GraphQL | F1, F3 |
| Dados eleitorais (candidaturas) | **Pessoal** | TSE | Cache, ledger | F1 |
| Protestos, CADIN, imóveis (ONR) | **Pessoal** | CRC, CADIN, ONR | Cache, ledger | F1 |
| `DIAG_PRINC` (CID-10) | **SENSÍVEL — Art. 11 (saúde)** | DATASUS SIH-RD | **Disco (DBF completo, sem expurgo)**; saída agregada com k=5 | F4 |
| `RACA_COR` | **SENSÍVEL — Art. 11 (origem racial)** | DATASUS SIH-RD | **Disco (DBF completo)** | F4 |
| `MORTE`, `NASC`, `CPF_AUT`, `GESTOR_CPF` | **SENSÍVEL / Pessoal** | DATASUS SIH-RD | **Disco (DBF completo)** | F4 |
| `risk_score` | **Pessoal — dado inferido** | `RiskEngine` | Resposta de API, ledger | F3 |
| Texto livre da consulta | **Pessoal (conteúdo variável)** | Usuário | Ledger (redigido **e** cru), fila HITL, **OpenAI (cru)** | F1, F5 |
| IP, User-Agent | **Pessoal** | Middleware | Ledger (`get_audit_context`), logs | F5 |
| Credenciais e-CAC, senha de certificado A1 | **Pessoal — credencial** | Usuário | Vault Fernet (chave com fallback hardcoded) | F2 |

### 2.2 Fluxos de dados

**Ingestão →** consulta do usuário (texto livre + identificador) via REST/GraphQL; upload de arquivo SPED; download de `.dbc` do DATASUS.

**Processamento →** `InputSanitizer` (anti-injeção, **não** anonimiza) → `IntentClassifier` (**envia cru à OpenAI**) → `SupervisorAgent` → adapters de integração → `RiskEngine`.

**Armazenamento →** Postgres (escriturações e registros, PII em claro); ledger JSONL/Redis/Postgres (auditoria); ChromaDB (memória vetorial, PII redigido na escrita); Redis (cache, perfis TTL 30d, fila HITL sem TTL); MinIO/S3 (arquivos enviados); disco local (`.dbc`/`.dbf` do DATASUS, sem expurgo); vault (credenciais).

**Expurgo →** **inexistente** como processo. Há TTL avulso em perfis (30d), vault (365d) e caches. Postgres, ledger, MinIO, ChromaDB, fila HITL e arquivos DATASUS crescem indefinidamente (Risco-014, Risco-018, Risco-020).

### 2.3 Transferências internacionais

| Destinatário | Dados | País | Mecanismo | Status |
|---|---|---|---|---|
| OpenAI (chat completions) | Texto livre da consulta, **cru** — pode conter CPF, nome, processo e contexto de saúde | EUA | **Nenhum** | **Irregular** — Art. 33 (Risco-003) |
| OpenAI (embeddings) | Query do *recall*, **crua** | EUA | **Nenhum** | **Irregular** — Art. 33 (Risco-003) |
| Google Fonts | IP, User-Agent do titular | EUA | **Nenhum** | **Irregular** — Art. 33 (Risco-032) |
| TSE (CKAN) | CPF em query string | Brasil | N/A (não é transferência internacional) | Irregular por outro motivo — Risco-012 |

Não há DPA, SCC ou decisão de adequação registrada para nenhum destinatário (Risco-022).

---

## 3. Bases Legais

### 3.1 Por finalidade

| Finalidade | Base legal aplicável | Justificativa | Status no sistema |
|---|---|---|---|
| F1 — Due diligence | Art. 7º, IX (legítimo interesse) ou Art. 7º, V (execução de contrato) | Consulta a fontes públicas para diligência prévia é interesse legítimo do controlador, desde que documentado o teste de balanceamento (LIA) | **Não documentada.** Nenhum LIA no repositório |
| F2 — Apuração fiscal | Art. 7º, II (obrigação legal) e Art. 7º, V (contrato) | Escrituração fiscal decorre de obrigação legal tributária | **Não documentada.** Não abrange, porém, os dados de participantes além do necessário (Risco-004) |
| F3 — Escore de risco | Art. 7º, IX (legítimo interesse) + Art. 20 (direito à revisão) | Perfilamento com efeito jurídico exige salvaguardas adicionais | **Não documentada.** Salvaguardas do Art. 20 ausentes (Risco-030) |
| F4 — Pesquisa DATASUS | Art. 11, II, "c" (estudos por órgão de pesquisa, com anonimização sempre que possível) | Dado sensível não admite legítimo interesse | **Parcialmente sustentada.** A saída é anonimizada (k=5 ✅); a retenção record-level em disco **não é justificável** por esta base (Risco-018) |
| F5 — Operação da plataforma | Art. 7º, V (execução de contrato) e IX | Autenticação, auditoria e HITL são necessários à prestação | **Não documentada** |

### 3.2 Mapeamento campo → finalidade → base legal

**Informação não fornecida — pendente de levantamento.** O mapeamento campo a campo exige o catálogo classificado do Risco-035, que ainda não existe. A tabela da seção 2.1 acima é o insumo para construí-lo, mas não substitui o registro formal do Art. 37.

### 3.3 Observação crítica sobre consentimento

O campo `consentimento_lgpd` (`src/profiles/schemas.py:85`) sugere que o consentimento seria base legal para alguma finalidade. Como demonstrado no Risco-028, ele **nunca é lido antes do tratamento** e não tem lastro probatório. **Nenhuma finalidade pode hoje se apoiar em consentimento** neste sistema — Art. 8º, §2º atribui ao controlador o ônus de provar que o consentimento foi obtido, e essa prova não existe.

---

## 4. Medidas de Segurança

### 4.1 Criptografia

| Controle | Status |
|---|---|
| Envelope encryption (DEK por registro + KEK em KMS) | **Ausente.** Não há KMS; chave única por serviço |
| Chave hardcoded | **Presente** — `src/integrations/vault.py:113-120` (Risco-005) |
| Rotação automática de chave | **Ausente** |
| Chave própria por campo sensível | **Ausente** |
| Auditoria de acesso ao KMS | **Ausente** (não há KMS) |
| Cifra em repouso — Postgres | **Ausente** na camada de aplicação; PII em claro (Risco-004) |
| Cifra em repouso — cache Redis | **Opt-in, default desligado**, degrada em silêncio (Risco-025) |
| Cifra em repouso — vault | **Presente** (Fernet), comprometida pela chave com fallback |
| Dado do Art. 11 em repouso | **Ausente** — DBF em disco sem cifra e sem expurgo (Risco-018) |

### 4.2 Controles de acesso

| Controle | Status |
|---|---|
| RBAC por permissão | **Presente** e bem modelado (`src/api/rbac.py`) |
| Papéis por finalidade | **Ausente** — permissões por recurso, não por propósito |
| Escopo de dono/tenant | **Ausente** nas leituras fiscais (Risco-015) |
| Bypass por ambiente | **Presente** (Risco-017) |
| Credenciais default | **Presentes** no ambiente default (Risco-006) |
| MFA para acesso a dado pessoal | **Ausente** |
| JWT em cookie HttpOnly | **Ausente** — `localStorage` + query string (Risco-019) |
| TTL de token reduzido para papel privilegiado | **Presente** ✅ (`rbac.py:119-145`) |
| Rate limit por ator | **Ausente**; limitador existente é por IP (Risco-021) |

### 4.3 CSP, SRI e linters

CSP presente e bem configurada — sem `unsafe-inline` em `script-src`, com `frame-ancestors 'none'` (`src/api/security_headers.py:19-23`) ✅. CORS com allowlist explícito ✅. SRI **ausente** (sem script de terceiro carregado, mas ver Risco-032 quanto ao `preconnect`). **Nenhum linter de PII** em URL, log ou prompt no CI (Risco-031).

### 4.4 Logging e auditoria

| Controle | Status |
|---|---|
| Log de auditoria existe | **Presente** — ledger com múltiplos backends |
| Append-only real | **Ausente** — reescreve o arquivo (Risco-024) |
| Cadeia de integridade (`prev_hash`/assinatura) | **Ausente** (Risco-024) |
| Ator e timestamp | **Presentes** ✅ |
| **Propósito e base legal** | **Ausentes** (Risco-013) |
| Campos acessados | **Ausentes** (Risco-013) |
| Ausência de PII no log | **Violada** — ledger (Risco-010) e log de erro (Risco-011) |
| Erro sem stack trace ao cliente | **Presente** ✅ — 500 genérico com `correlation_id` |
| k-anonimato em agregação | **Presente** ✅ — k=5 no pipeline DATASUS |
| Retenção de log (30d operacional / 5 anos auditoria) | **Ausente** — sem política (Risco-014) |

---

## 5. Retenção e Expurgo

### 5.1 Regras de retenção por campo

**Informação não fornecida — pendente de levantamento.** Não existe política de retenção no repositório. Nenhuma tabela possui `retencao_ate`, `finalidade`, `base_legal` ou `status_retentivo`; nenhuma das 4 migrations em `alembic/versions/` introduz esses atributos (Risco-014).

O que existe hoje, de forma avulsa e não unificada:

| Repositório | TTL atual |
|---|---|
| Perfis (`cij:profile:*`) | 30 dias (`src/profiles/profile_store.py:15`) |
| Vault | 365 dias |
| Caches de adapter | TTL por adapter |
| Postgres (escriturações, registros) | **Indefinido** |
| Ledger (JSONL/Redis/Postgres) | **Indefinido** |
| MinIO/S3 (arquivos enviados) | **Indefinido** |
| ChromaDB | **Indefinido** |
| Fila HITL | **Indefinido** (Risco-020) |
| Arquivos DATASUS `.dbc`/`.dbf` (**Art. 11**) | **Indefinido** (Risco-018) |

### 5.2 Job de expurgo

**Inexistente.** Não há job agendado, batch ou trigger de expurgo em nenhum ponto do código. Não há, por consequência, evidência de exclusão nem hash de registro excluído.

### 5.3 Backup

**Informação não fornecida — pendente de levantamento.** Não existe no repositório qualquer artefato de backup: script, política, configuração de snapshot ou procedimento de restore. Não é possível avaliar TTL, segregação de chave, destruição auditada ou expurgo pós-restore.

Registra-se que esta lacuna é, por si, achado a endereçar: um sistema que trata dado do Art. 11 sem política de backup documentada não tem como demonstrar o Art. 46 nem executar o Art. 18, VI de forma completa — dados eliminados em produção podem persistir em backup indefinidamente.

---

## 6. Direitos dos Titulares

### 6.1 Endpoints

| Direito (Art. 18) | Endpoint | Autenticação | Prazo | Log | Funciona? |
|---|---|---|---|---|---|
| I — Confirmação de tratamento | **Ausente** | — | — | — | ❌ |
| II — Acesso | `GET /lgpd/data/{subject_id}` | `lgpd:read` (operador, não titular) | Sem prazo | **Não registra** | ❌ **Retorna sempre vazio** (Risco-001) |
| III — Correção | **Ausente** | — | — | — | ❌ |
| IV — Anonimização/bloqueio | Parcial, via `DELETE` | `lgpd:write` | Sem prazo | Registra ✅ | ❌ Rasa (Risco-009) |
| V — Portabilidade | `GET /lgpd/data/{subject_id}/export` | `lgpd:read` | Sem prazo | **Não registra** | ❌ **Retorna sempre vazio** (Risco-001) |
| VI — Eliminação | `DELETE /lgpd/data/{subject_id}` | `lgpd:write` | Sem prazo | Registra ✅ | ❌ **Sempre 0**; não cascateia (Risco-001, Risco-008) |
| VII — Informação sobre compartilhamento | **Ausente** | — | — | — | ❌ |
| VIII — Informação sobre negativa de consentimento | **Ausente** | — | — | — | ❌ |
| IX — Revogação do consentimento | **Ausente** | — | — | — | ❌ (Risco-028) |
| §2º — Oposição | **Ausente** | — | — | — | ❌ |
| Art. 20 — Revisão de decisão automatizada | **Ausente** | — | — | — | ❌ (Risco-030) |

### 6.2 Prazos e fluxo de atendimento

Nenhum endpoint implementa o prazo de 15 dias do Art. 19, e não há rastreamento de solicitação nem alerta de vencimento. O fluxo é **mediado por DPO** — mas o encarregado não está nomeado (Risco-022), e a interface remete o titular a um canal inexistente (`PrivacyScreen.jsx:29`).

Não há prova de identidade do titular: quem detém `lgpd:read` consulta dados de qualquer pessoa, sem vínculo com um pedido formal.

### 6.3 Avaliação

Pela regra do checklist — *"se o direito não tem endpoint com prazo, autenticação e log, ele não existe no sistema"* — **nenhum dos direitos do Art. 18 existe hoje neste sistema**. Os três endpoints implementados têm a forma correta, mas operam sobre um campo que nenhum produtor grava.

---

## 7. Riscos Residuais

Todos os riscos abaixo estão **não mitigados** na data desta auditoria. Para cada P0, a referência do **Art. 52** indica a exposição sancionatória (advertência, multa de até 2% do faturamento limitada a R$ 50 milhões por infração, publicização, bloqueio ou eliminação dos dados).

| ID | Risco residual | Sev. | Art. 52 — exposição | Plano de ação | Prazo sugerido |
|---|---|---|---|---|---|
| Risco-001 | Direitos do titular inertes; resposta afirma conclusão falsa | **P0** | Art. 52, I-II. Agravado pelo Art. 52, §1º, II (má-fé) se a resposta falsa for mantida após ciência | Gravar `subject_id` na origem; até lá, retornar `501` | **Imediato** |
| Risco-002 | Endpoints fiscais sem autenticação, um gravando em banco | **P0** | Art. 52, I-II; risco de incidente comunicável (Art. 48) | Adicionar `dependencies` ao router | **Imediato** |
| Risco-003 | PII crua para operador nos EUA sem DPA | **P0** | Art. 52, I-II + Art. 33 (transferência irregular) | `redact_pii` antes do prompt; gate explícito; DPA | **Imediato** |
| Risco-004 | CPF/nome/endereço de terceiros em claro no Postgres | **P0** | Art. 52, I-II; dano potencial em massa a não-usuários | Filtrar PII na escrita (`tasks.py:86-92`) | **Imediato** |
| Risco-005 | Chave de vault hardcoded, falha aberta | **P0** | Art. 52, I-II; comprometimento de credencial e-CAC | Falhar fechado, padrão de `auth.py` | **Imediato** |
| Risco-006 | `admin/admin` no ambiente default | **P0** | Art. 52, I-II | Inverter default de `ENVIRONMENT`; restringir a `test` | **Imediato** |
| Risco-018 | Dado do **Art. 11** record-level em disco sem expurgo | P1 | Art. 52 agravado — dado sensível (Art. 52, §1º, VII) | `unlink` pós-extração; projetar em streaming | 30 dias |
| Risco-014 | Sem retenção nem expurgo | P1 | Art. 52, I-II (Art. 15/16) | Colunas de ciclo de vida + job diário | 60 dias |
| Risco-022 | Sem ROPA, DPA, DPO nomeado ou plano de incidente | P1 | Art. 52, I-II; impede demonstrar conformidade em fiscalização | Nomear DPO; gerar ROPA do catálogo; assinar DPAs | 60 dias |
| Risco-007 a Risco-021 (demais P1) | Ver Parte 1 | P1 | Art. 52, I-II | Ver recomendação de cada issue | 30-90 dias |
| Risco-023 a Risco-035 | Ver Parte 1 | P2 | Exposição menor; relevantes para defensabilidade | Ver recomendação de cada issue | 90-180 dias |

### Exposição sancionatória agregada

**Informação não fornecida — pendente de levantamento.** A dosimetria do Art. 52 depende de fatores não informados a esta auditoria: se o sistema está em operação com dados reais de titulares, o volume de titulares afetados, o faturamento do controlador e a existência de política de boas práticas (Art. 52, §1º, IX). A auditoria avaliou o **código**; a exposição concreta exige esse levantamento junto ao negócio.

O que se pode afirmar com base no código: **se** o sistema estiver em produção com dados reais, os 6 riscos P0 configuram violações atuais e demonstráveis, e o Risco-001 tem agravante próprio — a resposta `"status": "completed"` para uma operação que não ocorre pode ser lida como obstrução ao exercício de direito, não como mera falha técnica.

### Recomendação de sequenciamento

Pela hierarquia de proporcionalidade (**não coletar > mascarar na escrita > reter pouco > criptografar**), e priorizando correções de menor esforço e maior efeito:

1. **Semana 1 — correções de uma linha:** Risco-002 (`dependencies` no router), Risco-011 (`mask_identifier`), Risco-016 (`_mask_campos`), Risco-005 e Risco-006 (falhar fechado / inverter default).
2. **Semana 2 — redação no caminho de dados:** Risco-003 (`redact_pii` antes do prompt), Risco-010 (remover `sanitized_task`), Risco-004 (filtrar PII na escrita).
3. **Semanas 3-4 — direitos do titular:** Risco-001 (produtor de `subject_id`), Risco-008 (cascata), Risco-009 (anonimização profunda).
4. **Mês 2 — estrutura:** Risco-014 (retenção), Risco-013 (propósito na auditoria), Risco-018 (expurgo DATASUS), Risco-015 (escopo de tenant).
5. **Mês 2-3 — governança:** Risco-022 (DPO, ROPA, DPA), Risco-035 (catálogo classificado), Risco-031 (gates de CI que impedem regressão).

O item 5 é o que converte esta auditoria em conformidade **demonstrável**; os itens 1-4 são o que reduz o risco real ao titular.

---

## 8. Aprovação

Este RIPD reflete o estado do repositório em **30/07/2026**, commit `2132f1b`. Deve ser revisado a cada release que altere tratamento de dados pessoais, e obrigatoriamente após a correção dos riscos P0.

| Papel | Nome | Assinatura | Data |
|---|---|---|---|
| **Encarregado (DPO)** — Art. 41 | _(não nomeado — ver Risco-022)_ | ___________________ | ___/___/______ |
| **Revisor de Engenharia** | ___________________ | ___________________ | ___/___/______ |
| **Responsável pelo negócio** | ___________________ | ___________________ | ___/___/______ |

> **Pendência bloqueante para a aprovação:** o Art. 41 exige encarregado nomeado e com identidade divulgada publicamente. Enquanto não houver, este RIPD não tem signatário legalmente qualificado no campo DPO — o que é, em si, o Risco-022.

---

## Anexo — Rastreabilidade

Todos os 35 issues foram verificados diretamente nos arquivos citados. Quatro âncoras estruturais foram revalidadas imediatamente antes da emissão deste relatório:

| Âncora | Comando | Resultado |
|---|---|---|
| Risco-001 | `grep -rn "subject_id" src/ --include=*.py` | Apenas `src/api/lgpd_endpoints.py` — nenhum produtor |
| Risco-002 | `grep -n "Depends" src/api/routes/retificacao.py` | Vazio (exit 1); router montado em `app_factory.py:130` |
| Risco-007 | `grep -rn "GuardrailSystem\|SafetyProtocol" src/` | Somente as definições — nenhum call-site |
| Risco-030 | `grep -n "homonimo" src/integrations/risk_engine.py` | Vazio (exit 1) — flag produzido e ignorado |

Documentos relacionados: `docs/AUDITORIA_CONFORMIDADE.md` (auditoria de **segurança**, 31/05/2026) — esta auditoria cobre a camada de **privacidade**, não coberta por aquela.
