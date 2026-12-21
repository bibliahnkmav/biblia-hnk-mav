---
id: REG-MIG-CANONICOS-001
tipo: registro-de-migracao-documental
data: 2026-12-20
status: EM_AUDITORIA
decisao: DEC-2026-12-20-006
---

# Registro de migração — identidade e versão dos textos canônicos

## 1. Finalidade

Aplicar a DEC-2026-12-20-006 e a Política de Status e Versões à reconciliação de identidade permanente (`content_id`), versão editorial e identificadores legados dos textos bíblicos canônicos.

Este registro não altera a redação dos textos, não reaprova seu conteúdo e não inicia estudos TE/TD/FE/FE-NA.

## 2. Regras aplicadas

- Não inferir `content_id` ou `version` por nome de arquivo, `passage_id`, data de commit ou status.
- Preservar qualquer identificador histórico como `legacy_id`.
- Usar SHA do arquivo como identificação técnica exata da versão do arquivo, sem confundi-lo com versão editorial.
- Só preencher `content_id` e `version` quando houver evidência editorial primária.
- Quando a evidência não estiver disponível, manter `PENDENTE_DE_IDENTIFICACAO` e/ou `VERSAO_NAO_DETERMINADA`.
- Registrar caminho, SHA, status, fonte da evidência e decisão.

## 3. Inventário inicial

| Passagem | Arquivo canônico | SHA do arquivo | Estado do texto | passage_id | legacy_id | content_id | version editorial | Resultado |
|---|---|---|---|---|---|---|---|---|
| Salmo 23 | `01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO.md` | `c9b1b769083ae90c1beec254459ab00751ac59f0` | Aprovado; redação consolidada, incluindo revisão de fluidez aprovada em 20/12/2026 | Não identificado no arquivo | Não identificado | PENDENTE_DE_IDENTIFICACAO | VERSAO_NAO_DETERMINADA | Aguardando localizar registro editorial primário que associe a redação consolidada à identidade e versão do item |
| Salmo 91 | `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/TEXTO_HNK_MAV_APROVADO.md` | `5ec89ff30fd5d288e4cf16f987e370c938ac3e6c` | Texto integral consolidado; vv. 1–16 com aprovação editorial individual registrada | `PASS-SAL-091` | Não identificado no arquivo | PENDENTE_DE_IDENTIFICACAO | VERSAO_NAO_DETERMINADA | Aguardar conciliação do histórico individual dos versículos e registro mestre do texto consolidado |

## 4. Próximas verificações documentais

1. Examinar os históricos editoriais próprios de Salmo 23 e Salmo 91, inclusive `STATUS_E_AUDITORIA.md`, decisões individuais e eventuais registros de banco mestre.
2. Localizar identificadores históricos que possam ser preservados como `legacy_id`.
3. Verificar se existe registro explícito de versão editorial para o texto consolidado, distinguindo-o do SHA do Git.
4. Preencher somente os campos sustentados por evidência.
5. Se a evidência permanecer ausente ou contraditória, manter o campo pendente e solicitar decisão do responsável; não criar IDs por conveniência técnica.

## 5. Limites

A aprovação do procedimento de migração não é autorização para inventar metadados. Este registro não declara que os IDs ou versões já foram resolvidos. O texto bíblico aprovado permanece inalterado.

## 6. Histórico

| Data | Registro |
|---|---|
| 2026-12-20 | Inventário inicial dos arquivos canônicos de Salmo 23 e Salmo 91; IDs e versões editoriais permanecem pendentes por ausência de evidência individual inequívoca no arquivo canônico. |
