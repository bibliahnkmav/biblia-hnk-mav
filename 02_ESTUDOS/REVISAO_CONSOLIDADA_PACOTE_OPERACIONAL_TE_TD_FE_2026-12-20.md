---
id: REV-PACOTE-ESTUDOS-HNK-001
tipo: revisao-consolidada-para-decisao-editorial
data: 2026-12-20
status: APROVADO_PELO_RESPONSAVEL
escopo: pacote-operacional-te-td-fe-e-modalidade-fe-na
especificacao-base: SPEC-ESTUDOS-HNK-001
versao-da-especificacao: 0.1.2
---

# Revisão consolidada do pacote operacional TE, TD, FE e FE-NA

## 1. Finalidade e limite

Este documento consolida a auditoria dos documentos operacionais. Foi aprovado explicitamente pelo responsável em 2026-12-20 (AS), conforme DEC-2026-12-20-006. A aprovação não inicia estudos bíblicos nem substitui aprovações individuais de conteúdo.

A arquitetura conceitual aprovada permanece:
- TE — Teológico-Espiritual: matriz exegética e teológica.
- TD — Terapêutico-Devocional: derivado diretamente do TE aprovado.
- FE oficial — Focado para Espiritualidade: derivado diretamente do TD aprovado, mantendo vínculo explícito com o TE.
- FE-NA — modalidade contextual opcional para clínicas e contextos de recuperação; deriva do TE aprovado e pode dialogar com o TD. Não substitui o FE oficial e não é quarto modelo-base obrigatório.

A especificação operacional `SPEC-ESTUDOS-HNK-001` está na versão **0.1.2** e está **APROVADA**.

## 2. Documentos examinados

Foram examinados o texto integral da especificação, a DEC-2026-12-20-005, os quatro templates, o checklist, o protocolo de produção, o README da área de estudos, o fluxo legado e os três modelos de referência.

| Documento | Estado após auditoria |
|---|---|
| `ESPECIFICACAO_OPERACIONAL_TE_TD_FE.md` | v0.1.2 — APROVADA pela DEC-2026-12-20-006 |
| `TEMPLATE_TE.md` | TEMPLATE — auditado, sem alteração necessária nesta etapa |
| `TEMPLATE_TD.md` | TEMPLATE — auditado, sem alteração necessária nesta etapa |
| `TEMPLATE_FE.md` | TEMPLATE — auditado; dependência TD e linhagem TE já explícitas |
| `TEMPLATE_FE_NA.md` | TEMPLATE — auditado; modalidade contextual separada |
| `CHECKLIST_PRODUCAO_REVISAO_APROVACAO.md` | Alinhado à dependência TE → TD → FE oficial |
| `PROTOCOLO_PRODUCAO_ESTUDOS_HNK_MAV.md` | v1.0.1 — APROVADO_PELO_RESPONSAVEL / PUBLICADO TECNICAMENTE |
| `02_ESTUDOS/README.md` | Alinhado e atualizado |
| `FLUXO_DE_PRODUCAO.md` | Alinhado; texto bíblico não é adaptado durante a produção de estudos |
| `MODELO_FOCADO_ESPIRITUALIDADE.md` | Alinhado à finalidade e dependência do FE oficial |

Os modelos de referência TE e TD também foram lidos e não exigiram mudança nesta correção.

## 3. Alinhamentos concluídos

1. A cadeia dos modelos-base está expressa sem ambiguidade: **TE → TD → FE oficial**.
2. O TD exige TE aprovado.
3. O FE oficial exige TE e TD aprovados, deriva imediatamente do TD e mantém a linhagem do TE.
4. O FE oficial destina-se ao público geral, com teor devocional-profético-pastoral e duração máxima de 20 minutos.
5. “Profético” significa proclamação e exortação fundamentadas nas Escrituras, não previsão ou revelação particular.
6. FE-NA permanece modalidade contextual opcional, separada, derivada do TE e com registro/aprovação próprios.
7. A terminologia “Poder Superior” pode dialogar com a linguagem de NA, sem substituir mecanicamente Deus no texto bíblico nem afirmar equivalência universal.
8. A produção de estudos não altera nem adapta o texto bíblico aprovado. Qualquer proposta de alteração textual segue processo editorial separado.
9. Texto bíblico, evidência, interpretação, hipótese, aplicação e contribuição terapêutica devem permanecer distinguíveis.
10. Aprovação de um modelo ou modalidade não aprova automaticamente os demais.

## 4. Pendências que exigem decisão ou validação do responsável

### 4.1. Representação documental da FE-NA no modelo de dados

O esquema conceitual do Banco Mestre lista três valores controlados de `study_model`: `TEOLOGICO_ESPIRITUAL`, `TERAPEUTICO_DEVOCIONAL` e `FOCADO_ESPIRITUALIDADE`. O template FE-NA, por sua vez, utiliza `study_model: FE-NA`.

A decisão DEC-2026-12-20-005 define FE-NA como modalidade contextual adicional, não como quarto modelo-base. A representação técnica ainda precisa ser harmonizada sem apagar sua identidade própria.

**Decisão aprovada:** manter `study_model: FOCADO_ESPIRITUALIDADE`, com `delivery_context: NA_RECOVERY` e `content_variant: FE-NA`. A modalidade preserva content_id, versão, status, fontes e aprovação independentes.

### 4.2. Identidade e versão dos textos bíblicos canônicos existentes

O esquema conceitual e a política de status exigem `content_id` permanente, `version` editorial separada e status por versão. Os arquivos canônicos de Salmo 23 e Salmo 91 consultados nesta auditoria não expõem de forma inequívoca todos esses metadados individuais. O identificador da passagem não deve ser confundido com o content_id do texto.

**Decisão aprovada:** aplicar migração rastreável conforme a Política de Status e Versões: evidência editorial primária, preservação de legacy_id, tabela de correspondência/proveniência e nenhum ID/versão inferido. Itens sem evidência suficiente ficam PENDENTE_DE_IDENTIFICACAO / VERSAO_NAO_DETERMINADA até decisão documentada. Nenhum texto bíblico será alterado.

### 4.3. Semântica de `status: TEMPLATE`

Os templates utilizam `status: TEMPLATE`, enquanto a política editorial lista estados como RASCUNHO, EM_REVISAO, AGUARDANDO_APROVACAO, APROVADO e PUBLICADO.

**Decisão aprovada:** TEMPLATE identifica somente o artefato-modelo. Cada estudo instanciado recebe content_id, versão e status editorial próprios. TEMPLATE nunca é convertido automaticamente em APROVADO.

### 4.4. Referência normativa entre protocolo e especificação

O protocolo v1.0.1 está aprovado pelo responsável e publicado tecnicamente. A especificação detalhada v0.1.2 também foi aprovada explicitamente pela DEC-2026-12-20-006. A publicação técnica dos arquivos, isoladamente, não altera seus estados editoriais.

## 5. Situação das passagens-piloto

| Passagem | Texto bíblico | TE | TD | FE oficial | FE-NA |
|---|---|---|---|---|---|
| Salmo 23 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO |
| Salmo 91 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO |

Nenhum estudo oficial foi iniciado durante esta revisão. A aprovação do texto bíblico não inicia automaticamente TE, TD, FE ou FE-NA.

## 6. Direitos e publicação

A existência pública dos arquivos no GitHub não concede, por si só, direitos de reprodução ou distribuição a outros produtos. Esta revisão não concede licença ao CODEX-HNK, Portal HNK ou terceiros. Qualquer integração/publicação externa continua condicionada à autorização de direitos e às demais verificações de proveniência.

## 7. Decisão solicitada ao responsável

Solicita-se avaliação explícita dos seguintes pontos:

1. Aprovar a especificação operacional v0.1.2 como pacote normativo, rejeitá-la ou solicitar ajustes.
2. Definir a representação de FE-NA no modelo de dados, mantendo-a como modalidade contextual e não como quarto modelo-base.
3. Definir o procedimento de identidade/versionamento dos textos canônicos existentes.
4. Confirmar a semântica de TEMPLATE como estado do artefato-modelo, separado do status editorial dos estudos instanciados.

A especificação v0.1.2 está aprovada conforme DEC-2026-12-20-006. Nenhuma produção oficial de estudos começa automaticamente por esta aprovação; cada estudo depende dos portões individuais definidos na especificação.

## 8. Histórico

| Data | Registro |
|---|---|
| 2026-12-20 | Consolidação inicial após auditoria dos templates, checklist, protocolo, README, fluxo e modelos de referência. Status inicial: AGUARDANDO_DECISAO_DO_RESPONSAVEL; posteriormente aprovado pela DEC-2026-12-20-006. |


## 9. Decisão e aprovação — 2026-12-20

O responsável respondeu **AS**, aprovando esta revisão consolidada e as decisões registradas na DEC-2026-12-20-006. Status atualizado para **APROVADO_PELO_RESPONSAVEL**.

A especificação operacional v0.1.2 passa a APROVADA. FE-NA é representada por `study_model: FOCADO_ESPIRITUALIDADE`, `delivery_context: NA_RECOVERY` e `content_variant: FE-NA`. TEMPLATE é status do artefato-modelo. A reconciliação de IDs/versões canônicos segue migração rastreável, sem inferências e sem alterações no texto bíblico.

A aprovação não inicia estudos, não concede direitos externos e não altera os status individuais de Salmo 23 ou Salmo 91.
