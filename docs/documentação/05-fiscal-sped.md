# 05 — Dicionário de Dados: Fiscal (SPED / Apuração / PER-DCOMP)

Cobre `src/fiscal/**`, `src/documents/`, `src/contracts/`. É o subsistema mais denso em dados
(campos SPED por bloco). Ver [legenda global](README.md#classificação-de-cada-dado).

**Fluxo global:** `bytes` → **UploadGuard** → **SpedParser/XmlParser/PdfParser** →
`SpedRecord[]`/`XmlParseResult`/`PdfParseResult` → **ApuracaoEngine** + **FiscalRulesEngine** +
**reconciliation.*** → `ResultadoApuracao`/`ApuracaoResult`/`ReconciliationResult` →
**PERDCOMPFactory** → **Validator** → **serializer**.

---

## 1. Estruturas base (`parser/base.py`)

| Dado | Tipo | Classe | Fluxo |
|---|---|---|---|
| `SpedRecord` (`bloco, tipo_registro, campos:Dict, numero_linha, raw`) | dataclass | persistido | handler → apuracao/rules/reconciliation |
| `ParseResult` (`records[], total_linhas, total_registros, registros_por_bloco, registros_por_tipo, erros[]`) | dataclass | saída | → engines |
| `RecordHandler = Callable[[List[str]], Dict]` | tipo | — | contrato de handler por registro |
| `_parse_line`: `campos_raw = partes[2:-1]`; tipo desconhecido → `{"_raw": campos_raw}` | — | transiente | dispatch |

## 2. Campos SPED EFD-ICMS/IPI (`parser/sped_efd_icms.py`)

Decimais mantidos como **string** (vírgula preservada). ⟨D⟩ = campo decimal.

| Registro | Campos |
|---|---|
| **0000** | cod_ver, cod_fin, dt_ini*, dt_fin*, nome, cnpj, cpf, uf, ie, cod_mun, im, suframa, ind_perfil, ind_ativ |
| **0150** | cod_part, nome, cod_pais, cnpj, cpf, ie, cod_mun, suframa, end, num, compl, bairro |
| **0200** | cod_item, descr_item, cod_barra, cod_ant_item, unid_inv, tipo_item, cod_ncm, ex_ipi, cod_gen, cod_lst, aliq_icms⟨D⟩, cest |
| **C100** (28) | ind_oper, ind_emit, cod_part, cod_mod, cod_sit, ser, num_doc, chv_nfe, dt_doc*, dt_e_s*, vl_doc⟨D⟩, ind_pgto, vl_desc⟨D⟩, vl_abat_nt⟨D⟩, vl_merc⟨D⟩, ind_frt, vl_frt⟨D⟩, vl_seg⟨D⟩, vl_out_da⟨D⟩, vl_bc_icms⟨D⟩, vl_icms⟨D⟩, vl_bc_icms_st⟨D⟩, vl_icmsst⟨D⟩, vl_ipi⟨D⟩, vl_pis⟨D⟩, vl_cofins⟨D⟩, vl_pis_st⟨D⟩, vl_cofins_st⟨D⟩ |
| **C170** (35) | num_item, cod_item, descr_compl, qtd⟨D⟩, unid, vl_item⟨D⟩, vl_desc⟨D⟩, ind_mov, cst_icms, cfop, cod_nat, vl_bc_icms⟨D⟩, aliq_icms⟨D⟩, vl_icms⟨D⟩, vl_bc_icms_st⟨D⟩, aliq_st⟨D⟩, vl_icmsst⟨D⟩, ind_apur, cst_ipi, cod_enq, vl_bc_ipi⟨D⟩, aliq_ipi⟨D⟩, vl_ipi⟨D⟩, cst_pis, vl_bc_pis⟨D⟩, aliq_pis⟨D⟩, quant_bc_pis⟨D⟩, vl_pis⟨D⟩, cst_cofins, vl_bc_cofins⟨D⟩, aliq_cofins⟨D⟩, quant_bc_cofins⟨D⟩, vl_cofins⟨D⟩, cod_cta, vl_abat_nt⟨D⟩ |
| **D100** | ind_oper, ind_emit, cod_part, cod_mod, cod_sit, ser, sub, num_doc, chv_cte, dt_doc*, dt_a_p*, tp_ct_e, chv_cte_ref, vl_doc⟨D⟩, vl_desc⟨D⟩, ind_frt, vl_serv⟨D⟩, vl_bc_icms⟨D⟩, vl_icms⟨D⟩, vl_nt⟨D⟩, cod_inf, cod_cta, ind_glb |
| **E110** (todos ⟨D⟩) | vl_tot_debitos, vl_aj_debitos, vl_tot_aj_debitos, vl_estornos_cred, vl_tot_creditos, vl_aj_creditos, vl_tot_aj_creditos, vl_estornos_deb, vl_sld_credor_ant, vl_sld_apurado, vl_tot_ded, vl_icms_recolher, vl_sld_credor_transp, deb_esp |
| **E111** | cod_aj_apur, descr_compl_aj, vl_aj_apur⟨D⟩ |
| **E112** | cod_aj_apur, num_da, num_acj, descr_compl, valor |
| **E113** | cod_aj_apur, ser, sub, num_doc, dt_doc, cod_item, vl_aj_item, vl_bc_icms, aliq_icms, vl_icms, vl_outros |
| **E200** | uf, dt_ini*, dt_fin* |
| **E210** | ind_mov_st, vl_sld_cred_ant_st, vl_devol_st, vl_ressarc_st, vl_out_cred_st, vl_aj_creditos_st, vl_retencao_st, vl_out_deb_st, vl_aj_debitos_st, vl_sld_dev_ant_st, vl_deducoes_st, vl_icms_recol_st, vl_sld_cred_st_transportar, deb_esp_st (todos ⟨D⟩ exceto ind_mov_st) |
| **E520** (todos ⟨D⟩) | vl_sd_ant_ipi, vl_deb_ipi, vl_cred_ipi, vl_od_ipi, vl_oc_ipi, vl_sc_ipi, vl_sd_ipi |
| **E530** | cod_aj, ind_aj (0=débito/1=crédito, direto), vl_aj_ipi⟨D⟩, cod_item, num_da, num_proc, ind_proc, descr_compl_aj, cod_cta |

**Handlers registrados:** 0000, 0001, 0150, 0200, 0990 · C001, C100, C170, C990 · D001, D100, D990 ·
E001, E110, E111, E112, E113, E200, E210, E520, E530, E990 · 9001, 9900, 9990, 9999.

## 3. Campos SPED EFD-Contribuições (`parser/sped_efd_contrib.py`)

| Registro | Campos |
|---|---|
| **0000** | cod_ver, cod_fin, dt_ini*, dt_fin*, nome, cnpj, uf, ie, cod_mun, suframa, ind_natur_pj, ind_ativ |
| **0110** | cod_inc_trib, ind_apro_cred, cod_tipo_cont, ind_reg_cum |
| **0200** | cod_item, descr_item, cod_barra, cod_ant_item, unid_inv, tipo_item, cod_ncm, ex_ipi, cod_gen, cod_lst, aliq_icms⟨D⟩ |
| **A100** (22) | ind_oper, ind_emit, cod_part, cod_sit, ser, sub, num_doc, chv_nfse, dt_doc*, dt_exc*, vl_doc⟨D⟩, vl_desc⟨D⟩, vl_bc_pis⟨D⟩, aliq_pis⟨D⟩, vl_pis⟨D⟩, vl_bc_cofins⟨D⟩, aliq_cofins⟨D⟩, vl_cofins⟨D⟩, vl_bc_pis_ret⟨D⟩, vl_pis_ret⟨D⟩, vl_bc_cofins_ret⟨D⟩, vl_cofins_ret⟨D⟩ |
| **C100** (28) | idêntico ao ICMS C100 |
| **C181** (PIS item) | cst_pis, cfop, vl_item⟨D⟩, vl_desc⟨D⟩, vl_bc_pis⟨D⟩, aliq_pis⟨D⟩, quant_bc_pis⟨D⟩, aliq_pis_qt⟨D⟩, vl_pis⟨D⟩ |
| **C185** (COFINS item) | cst_cofins, cfop, vl_item⟨D⟩, vl_desc⟨D⟩, vl_bc_cofins⟨D⟩, aliq_cofins⟨D⟩, quant_bc_cofins⟨D⟩, aliq_cofins_qt⟨D⟩, vl_cofins⟨D⟩ |
| **D100** | (como ICMS D100, sem ind_glb — 22 campos) |
| **F100** (18) | ind_oper, cod_part, cod_item, dt_oper*, vl_oper⟨D⟩, cst_pis, vl_bc_pis⟨D⟩, aliq_pis⟨D⟩, vl_pis⟨D⟩, cst_cofins, vl_bc_cofins⟨D⟩, aliq_cofins⟨D⟩, vl_cofins⟨D⟩, nat_bc_cred, ind_orig_cred, cod_cta, cod_cent_cust, desc_doc_oper |
| **M100** (crédito PIS, 17) | cod_cred, ind_cred_ori, vl_bc_pis, aliq_pis, quant_bc_pis_t, aliq_pis_t, vl_cred, vl_cred_aut_anu, vl_cred_desc_pa_ant, vl_cred_apr, vl_cred_infor_pr_ant, vl_tot_cred_rec, vl_cred_desc_pa, vl_cred_desc_pa_inf, vl_cred_sub, vl_cred_ced, vl_cred_ori_f |
| **M200** (consolidação PIS, todos ⟨D⟩) | vl_tot_cont_nc_per, vl_tot_cred_desc, vl_tot_cred_desc_nao_apr, vl_tot_cred_mantenr, vl_tot_cred_a_desc, vl_tot_cred_desc_ant, vl_tot_cred_desc_per, vl_cred_fin_aprop, vl_ret_nc, vl_out_ded_nc, vl_cont_nc_rec, vl_cred_ref, vl_tot_cont_nc_dev, vl_ret_nc_dev, vl_out_ded_nc_dev, vl_cont_nc_rec_dev, vl_cred_ref_dev |
| **M210** | cod_cont, vl_rec_brt, vl_bc_cont, aliq_pis_cont, quant_bc_pis_cont, aliq_pis_cont_t, vl_cont_apr, vl_cred_exc_apur, vl_cont_per_apur, vl_exc |
| **M500** (crédito COFINS, 17) | espelha M100 (vl_bc_cofins, aliq_cofins, quant_bc_cofins_t, aliq_cofins_t nos slots 3-6) |
| **M600** (consolidação COFINS, todos ⟨D⟩) | mesmos nomes que M200 |
| **M610** | cod_cont, vl_rec_brt, vl_bc_cont, aliq_cofins_cont, quant_bc_cofins_cont, aliq_cofins_cont_t, vl_cont_apr, vl_cred_exc_apur, vl_cont_per_apur, vl_exc |
| **P100** (contrib. previdenciária) | dt_ini*, dt_fin*, vl_rec_tot_est⟨D⟩, cod_ativ_econ, vl_rec_ativ_estab_princ⟨D⟩, vl_rec_demais_ativ⟨D⟩, aliq_princ⟨D⟩, val_contrib_aprop⟨D⟩, vl_contrib_previdenc⟨D⟩ |
| **P200** | per_ref, vl_cont_apurada⟨D⟩, vl_ded_folha⟨D⟩, vl_out_ded⟨D⟩, vl_cont_dev⟨D⟩, vl_out_rec⟨D⟩ |

**Handlers:** 0000,0001,0110,0150,0200,0990 · A001,A100,A990 · C001,C100,C181,C185,C990 ·
D001,D100,D990 · F001,F100,F990 · M001,M100,M200,M210,M500,M600,M610,M990 · P001,P010,P100,P200,P990 ·
9001,9900,9990,9999. Registry `get_parser(tipo)` seleciona ICMS (`efd_icms`/`efd_icms_ipi`) ou
Contrib (`efd_contrib`/`efd_contribuicoes`).

## 4. XML (`parser/xml_fiscal.py`) — `XmlParseResult` (`tipo, chave, campos, itens[], erros[]`, defusedxml)

- **NFe**: `chave` (infNFe/@Id − "NFe"); ide (n_nf, serie, dt_emis, nat_op, tp_nf, tp_amb, tp_emis, cod_mun_fg);
  emit (emit_cnpj, emit_cpf, emit_nome, emit_ie, emit_crt, emit_uf); dest (dest_cnpj, dest_cpf, dest_nome,
  dest_ie, dest_uf); total/ICMSTot (vnf, vprod, vdesc, vicms, vicmsst, vipi, vpis, vcofins, vfrete, vseg,
  voutro); **itens[]** por det (c_prod, x_prod, ncm, cfop, u_com, q_com, v_un_com, v_prod, cest; ICMS
  cst_icms/v_bc_icms/aliq_icms/v_icms; PIS; COFINS).
- **CTe**: chave (infCte/@Id − "CTe"); ide (n_ct, serie, dh_emi, modal, tp_cte, cfop, nat_op, tp_amb);
  emit/rem/dest CNPJ; vPrest (vl_tprest, vl_rec); imp/ICMS (cst_icms, v_bc, aliq_icms, v_icms).
- **NFSe** (ABRASF): numero, competencia, dt_emissao, status, prest_cnpj, prest_inscricao, tom_cnpj,
  tom_cpf, tom_nome, discriminacao, cod_serv, vl_servicos, vl_deducoes, vl_base_calc, aliq_iss, vl_iss,
  vl_liquido, vl_pis, vl_cofins, vl_inss, vl_ir, vl_csll.

## 5. PDF (`parser/pdf_fiscal.py`) — `PdfParseResult` (`tipo, texto, paginas, campos, erros`, pypdf)

- **DANFE**: chave_nfe, emit_cnpj, dest_cnpj, dt_emissao, vl_total, num_nf.
- **DACT** (CT-e): chave_cte, emit_cnpj, rem_cnpj, dest_cnpj, dt_emissao, vl_total_prestacao.
- **Genérico**: chave, cnpjs[], cpfs[], datas[], valores[].
- Regexes: `_RE_CHAVE_NFE` (44 díg), `_RE_CNPJ`, `_RE_CPF`, `_RE_DATE_BR`, `_RE_VALUE`, `_RE_NF_NUMERO`.

## 6. Apuração (`apuracao.py`) — confronto computado × declarado

| Dado | Tipo | Classe |
|---|---|---|
| `DivergenciaApuracao` (`campo, valor_computado, valor_declarado, diferenca, severidade`) | dataclass | persistido |
| `ItemApuracao` (`tributo, periodo, total_debitos, total_creditos, saldo_credor_anterior, saldo_apurado, situacao(devedor/credor/equilibrado/ausente), divergencias[], detalhes, ajustes_debito, ajustes_credito`) | dataclass | persistido/saída |
| `ResultadoApuracao` (`aprovado(bool = sem ERRO), items[], resumo`) | dataclass | saída |
| `_SITUS_CANCELADOS` {5,6,7,8,02,05,06,07,08}; `_TOLERANCIA` Decimal("1.00") | const | transiente |

**Quais registros alimentam cada tributo:**
| Tributo | Fonte débito/crédito | Confronto (declarado) | Ajustes |
|---|---|---|---|
| ICMS | C100/D100 `vl_icms` (ind_oper 1=débito/0=crédito, skip cancelados) | E110 (vl_tot_debitos, vl_tot_creditos, vl_sld_credor_ant, vl_sld_apurado) | E111 via `_decode_aj_apur` (4º char) |
| ICMS-ST | C100/D100 `vl_icmsst` | E200(uf,dt) + E210 (retenção/débitos/créditos ST); E210-sem-E200→ERRO | — |
| IPI | C100/D100 `vl_ipi` | E520 (vl_deb_ipi, vl_cred_ipi, vl_sd_ipi) | E530 `ind_aj` direto |
| PIS | cumulativo M100 / não-cumul M210 | não-cumul confronto M200 `vl_tot_cont_nc_per` | — |
| COFINS | cumulativo M500 / não-cumul M610 | não-cumul confronto M600 `vl_tot_cont_nc_per` | — |

ICMS saldo = `debitos - creditos + ajustes_debito - ajustes_credito - saldo_credor_anterior`.
Alíquotas cumulativas de `config/fiscal/rules/base.yaml` → `apuracao_config` (pis_cumulativo_aliq 0.0065,
cofins_cumulativo_aliq 0.03).

## 7. Reconciliação (`reconciliation.py`) — cruzamento SPED × XML

| Dado | Tipo | Classe |
|---|---|---|
| `Severidade` (ERRO="erro", AVISO="aviso", INFO="info") — vocabulário compartilhado | Enum | — |
| `ReconciliationIssue` (`severidade, campo, valor_a, valor_b, descricao`) | dataclass | persistido |
| `ReconciliationResult` (`aprovado, issues[], resumo` + `.erros`/`.avisos`) | dataclass | saída |

Reconcilers: `reconciliar_c100_nfe` (chv_nfe↔chave_nfe, cod_part↔emit_cnpj, vl_doc↔vnf, vl_icms↔vicms,
vl_pis↔vpis, vl_cofins↔vcofins); `reconciliar_d100_cte`; `reconciliar_a100_nfse`;
`reconciliar_m200_totais` (Σ C100 vl_pis vs M200 vl_tot_cont_nc_per). Tolerância `_diff_valor` 0.005;
diff≤1.0→AVISO senão ERRO.

## 8. Regras determinísticas (`rules_engine.py` + `rule_loader.py`)

| Dado | Tipo | Classe |
|---|---|---|
| `RuleResult` (`regra_id, severidade, campo, descricao, tipo_registro, numero_linha, valor_encontrado, dica`) | dataclass | persistido |
| `ApuracaoResult` (`aprovado, resultados[], resumo, total_registros` + `.erros/.avisos/.infos`) | dataclass | saída |
| `FiscalRule` (`id, tipo_registro("*"=any), campo, descricao, severidade, check(Callable→bool), dica, regimes(FrozenSet), uf?`) | dataclass | intermediário |

Regimes válidos: lucro_real, lucro_presumido, simples_nacional. Regras compiladas de YAML por
mini-DSL sem `eval`. **Operadores DSL:** `all/any/not`; `negative, positive, zero_not_none, missing,
not_missing, gt(value), lt(value), eq_str, ne_str, in_set, not_in_set, starts_with, not_starts_with,
starts_with_any, not_starts_with_any, str_len_ne`; dois campos `gt_field, lt_field,
not_in_numeric_list(values, tolerance=0.1), pct_divergence(base_field, rate_field, threshold=0.01)`.
> As regras concretas (30 em `base.yaml` + SP/RJ) estão catalogadas no
> [documento 08 §4](08-configuracao-yaml.md#4-fiscal-rules--configfiscalrules).

## 9. Upload (`upload.py`) — `UploadGuard`

| Dado | Tipo | Classe |
|---|---|---|
| `UploadResult` (`data:bytes, sha256, size_bytes, file_type(sped_txt/xml/pdf), original_filename`) | dataclass | saída/persistido |
| `_MAX_SIZE_SPED` 500 MB / `_MAX_SIZE_XML` 50 MB | const | limite |
| `_MAX_UNCOMPRESSED_RATIO` 1000 / `_MAX_UNCOMPRESSED_BYTES` 500 MB (zip-bomb) | const | limite |
| `_ALLOWED_CONTENT_TYPES` (text/plain, application/xml, text/xml, application/zip, ...) | set | validação |

`validate`: 415 tipo inválido → extrai zip (1 único arquivo, senão 400) → cap tamanho (413) → detecta XML
→ `_validate_xml` (defusedxml, fallback billion-laughs `<!ENTITY`+`&`>100 → 400) → detecta tipo → sha256.

## 10. PER/DCOMP (`per_dcomp/`)

### Enums / mapas
| Enum/Mapa | Valores |
|---|---|
| `TipoFicha` | per_restituicao, per_ressarcimento, per_saldo_negativo_irpj, per_saldo_negativo_csll, dcomp_credito_apuracao, dcomp_pagamento_indevido |
| `TipoTributo` | PIS, COFINS, IRPJ, CSLL, IPI |
| `StatusFicha` | gerada, validada, invalida, transmitida |
| `CODIGO_RECEITA` | PIS→8109, COFINS→7987, IRPJ→0190, CSLL→2484, IPI→1097 |
| `TRIBUTOS_APURACAO_EFD` | {PIS, COFINS} |

### Dataclasses (entrada → intermediário → saída)
| Dado | Campos |
|---|---|
| `IdentificacaoContribuinte` | cnpj_masked, nome_empresarial, periodo_apuracao (AAAA-MM) |
| `CreditoTributario` | tributo, periodo_apuracao, valor_credito(Decimal), codigo_receita(auto), origem("apuracao_sped"), numero_processo?, descricao? |
| `DebitoCompensacao` | tributo, periodo_apuracao, valor_debito(Decimal), codigo_receita(auto), descricao? |
| `FichaPERDCOMP` (aggregate) | ficha_id(uuid), tipo, identificacao, credito, debitos[], status(GERADA), correlation_id?, gerado_em, erros_validacao[], avisos_validacao[], metadados{} |

`PERDCOMPFactory`: `create_per_restituicao`, `create_dcomp`, `create_per_ressarcimento`,
`create_from_apuracao` (lê `tributo, periodo_competencia→periodo, saldo_apurado→valor_credito`;
débitos presentes→DCOMP senão PER; guarda `metadados["apuracao_origem"]`).

`PERDCOMPValidator`: `validate_sintatica` (cnpj mascarado LGPD, período `^\d{4}-(0[1-9]|1[0-2])$`,
crédito ≥0, codigo_receita, débitos); `validate_semantica` (crédito>0, período não futuro, tributo
elegível PIS/COFINS, DCOMP requer débitos e Σdébitos≤crédito, prescrição >5 anos→erro); `validate` seta
`status` INVALIDA/VALIDADA + `erros_validacao`/`avisos_validacao`.

`serializer`: `_CODIGO_TIPO` (PER_RESTITUICAO→"21", PER_RESSARCIMENTO→"22", saldos→"30"/"31",
DCOMP→"71"/"72"); namespace `http://www.sped.fazenda.gov.br/perdcomp` versão 6.0; `to_xml` (cabecalho,
ideDeclarante, credito, debitoCompensacao); `to_xml_b64`. Período XML: AAAA-MM→MMAAAA.

## 11. Retificação (`retificacao/comparador.py`) e Writer (`writer/`)

| Dado | Tipo | Classe |
|---|---|---|
| `DiferencaRegistro` (`tipo_registro, numero_linha, campos_alterados{campo:(orig,ret)}`) | dataclass | intermediário |
| `ComparacaoRetificacao` (`adicionados[], removidos[], modificados[]` + `tem_diferencas`, `total_alteracoes`) | dataclass | saída |
| `resumo_mudancas()` (`total_adicionados/removidos/modificados, tipos_afetados`) | Dict | → nota_correcao.resumo_mudancas (persistido) |
| `SpedWriter.gerar(records:[{tipo_registro, dados(+_raw?)}], ind_ret=True)` → bytes (pipe `\r\n` UTF-8); ind_ret marca `0000.cod_fin="1"`; reescreve `9999` totalizador | — | entrada→saída |
| `_CAMPOS_ESPERADOS` (mapa registro→qtd de campos esperados, Blocos 0/C/D/E/G/H/K/1/9; ex.: 0000:16, C100:26, C170:24, D100:24, E110:15, E210:14, E520:8, 9999:2) | Dict[str,int] | intermediário |
| `ErroLayout` (`tipo_registro, numero_linha, mensagem, campos_encontrados, campos_esperados`) | dataclass | saída |
| `ResultadoValidacaoLayout` (`valido, erros[], avisos[], total_registros, registros_validados`) | dataclass | saída |

## 12. Documentos (`documents/`) e Contratos (`contracts/`)

### Peças jurídicas
| Dado | Campos |
|---|---|
| `PecaTemplate` (frozen) | tipo, nome, base_legal, campos_obrigatorios[], template (de `config/templates/pecas.yaml`) |
| `PostcheckResult` | ok, findings[], base_legal? |
| `PecaResult` | tipo, nome, base_legal, conteudo, postcheck, **requires_human_review(True — invariante)**, disclaimer(DISCLAIMER_OAB), hitl_request_id? |
| `DISCLAIMER_OAB` | constante (Lei 8.906/94), compartilhada com contratos |

`PecaService.gerar`: registry.get(tipo) → preenche `{campo}` (ou `[FALTANTE: campo]`) via `_preencher`
ou `gerador` (LLM) → `run_postcheck` → `PecaResult(requires_human_review=True)` → opcional
`hitl_queue.add_request(agent="AgenteDocumentos", action.type="peca_review")` → `hitl_request_id`.

### Análise de contratos
| Dado | Campos |
|---|---|
| `ContractRule` (frozen) | id, categoria, base_legal, severidade("media" def), recomendacao, padroes(regex IGNORECASE) — de `config/contracts/clausulas_risco.yaml` |
| `Achado` | clausula_indice, trecho(≤200 chars), categoria, base_legal, severidade(alta/media/baixa), recomendacao |
| `ContractAnalysisResult` | total_clausulas, achados[], score_risco(Σ SEVERITY_WEIGHT), nivel_risco(alto/medio/baixo/sem_apontamentos), requires_human_review(True), disclaimer(DISCLAIMER_OAB) |
| `SEVERITY_WEIGHT` | alta:5, media:3, baixa:1 |

## 13. Serviços fiscais

| Serviço | Entrada | Saída |
|---|---|---|
| `ConsultoriaService.gerar_parecer` | regime, cnae, porte, pergunta, n_citations(3) | `{regime, cnae, porte, pergunta, recomendacao, citacoes[{texto,metadata,score}], guardrail, status:"preliminar", module}` |
| `TaxRAGService.query` | query, n_results(3), min_score | List[Dict] (namespace "tributario", seed corpus lc_116/lei_12546/decreto_3000/in_1700/lei_9430/lc_123) |
| `DueDiligenceService.generate_report` | cnpj, principal_id? | `{cnpj_masked, overall_risk_score(avg fiscal+legal), fiscal(profile), legal(risk_score/summary/recommendations/hitl_status), module, version}` |

**Métricas fiscais** (Prometheus): fiscal_escrituracoes_processadas_total (tipo, status),
fiscal_apuracoes_realizadas_total (tributo, situacao), fiscal_achados_registrados_total (severidade,
regra_id), fiscal_retificacoes_geradas_total (tipo), fiscal_lotes_hitl_aprovados_total,
fiscal_escrituracoes_pendentes (Gauge), fiscal_saldo_apurado_abs (Histogram, tributo).

**Repositórios** (`repository.py`): cache `_CACHE_TTL` 300s, key `"repo:"+sha256(namespace:parts)[:32]`;
repos sobre ORM EscrituracaoFiscal, DocumentoFiscal, PeriodoFiscal, RegistroFiscal, ApuracaoFiscal
(get, list, save, save_batch ≤5000, update_status, delete_by_escrituracao).

> **Discrepâncias notadas (bugs latentes de dados):**
> 1. `apuracao.calcular_pis/_cumulativo` lê `vl_cont`/`vl_bc`/`aliq_pis_ou_pasep` de M100, mas
>    `_M100_CAMPOS` não define essas chaves (define `vl_cred`/`vl_bc_pis`/`aliq_pis`) → `.get()` retorna
>    None/`Decimal("0")` em runtime. Idem COFINS/M500.
> 2. `reconciliation` lê `nfe_campos["vnf"/"chave_nfe"]`, mas `XmlParseResult` guarda a chave em `.chave`
>    (não em `campos["chave_nfe"]`); os reconcilers também sondam `_chave`, que os parsers nunca setam.
> 3. `contrib._apply_dec` **não** normaliza separadores (diferente de `icms._dec`); os decimais ficam
>    como string com vírgula, normalizados depois por `apuracao._to_dec`/`reconciliation._normaliza_valor`.
