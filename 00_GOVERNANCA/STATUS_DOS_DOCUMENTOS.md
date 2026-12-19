# Status dos documentos normativos

**Atualizado em:** 19/12/2026  
**Fonte oficial:** repositório GitHub do projeto, bibliahnkmav/biblia-hnk-mav.

| Documento/conteúdo | Fonte conhecida | Status de origem | Status consolidado no projeto |
|---|---|---|---|
| PDD editorial | PDD atualizado, 15/12/2026; minuta PDD 2.0 revisada em 19/12/2026 | PDD de 15/12/2026 preservado como fonte histórica aprovada; versão 2.0 ainda não aprovada | PDD 2.0 em EM_REVISAO. A minuta consolida princípios e decisões posteriores, mas não substitui o PDD histórico até aprovação formal. |
| Documento Mestre de Estudos | Versão 1.0, 17/12/2026; minuta 2.0 revisada em 19/12/2026 | v1.0 preservada como versão histórica aprovada em seu escopo | Documento Mestre 2.0 em EM_REVISAO. Consolida público geral, TE/TD/FE obrigatórios por passagem e salvaguardas científicas, clínicas e de NA; aguarda aprovação formal. |
| Manual de Publicação | Minuta operacional 1.0 revisada em 19/12/2026 | Minuta existente, sem aprovação formal | Manual 1.0 em EM_REVISAO; define arquitetura impressa/digital, comentários, status, publicação, direitos, acessibilidade e sincronização. Aguarda aprovação formal. |
| Plano Mestre | Plano Mestre HNK-MAV v0.1.0 | Base de governança em consolidação | Direção estratégica vigente como documento de trabalho; não aprova automaticamente normas específicas nem conteúdos individuais. |
| Banco Mestre — modelo conceitual | Issue #36, PR #37 e documentação em 05_BANCO_MESTRE/MODELO_DE_DADOS | Decisão conceitual aprovada | Identidade, versionamento, content_type e study_model formalizados. A regra obrigatória TE/TD/FE por passagem é explicitada nesta atualização. Implementação técnica e migração integral continuam pendentes. |
| Banco Mestre histórico integral | `BANCO_MESTRE_COMPLETO_INICIAL.md` no backup ZIP; 300.526 bytes | Fonte histórica preservada no backup; contém o SRC-006 integral incorporado | Publicação integral bloqueada. Não migrar nem carregar nas Fontes GPT. Preparar cópia derivada sem SRC-006, com revisão humana do conteúdo restante. |
| Salmo 23 — texto bíblico | TEXTO_HNK_MAV_APROVADO.md e histórico editorial | Redação editorial aprovada | TEXTO APROVADO E CONSOLIDADO. Auditoria comparativa de proveniência pode continuar sem suspender a aprovação registrada. TE do Salmo 23: primeira minuta em EM_REVISAO, ainda sem aprovação. TD e FE pendentes de produção. Comentários vinculados permanecem pendentes. |
| Salmo 91 — texto bíblico | TEXTO_HNK_MAV_APROVADO.md e STATUS_E_AUDITORIA.md | Aprovação editorial individual dos vv. 1–16 | TEXTO INTEGRAL CONSOLIDADO; vv. 1–16 com aprovação individual registrada. Estudos TE, TD e FE e comentários vinculados permanecem pendentes. |
| Guia Mestre GPT e Histórico HNK-MAV | PR #60 e aprovação do responsável em 19/12/2026 | Consolidado e mesclado | APROVADO como documento de orientação e continuidade, versão 1.0.1. Não substitui arquivos canônicos nem normas específicas. |

## Atualização após Issue #36 e PR #37

A PR #37 foi mesclada em 18/12/2026. A documentação formaliza content_id permanente, version independente, status por versão, legacy_id para identificadores históricos e study_model separado de content_type, com três valores oficiais. Isso resolve a pendência conceitual de identidade e versionamento. Não significa que um banco de dados técnico tenha sido implementado, que toda a fonte histórica de 300.526 bytes tenha sido migrada ou que conteúdos tenham sido aprovados.

## Regra obrigatória dos modelos de estudo

Cada passagem bíblica incorporada à Bíblia de Estudos HNK-MAV deverá possuir os três modelos oficiais:

1. **TE — Teológico-Espiritual:** estudo matriz e fundamento textual, linguístico, histórico, literário e teológico.
2. **TD — Terapêutico-Devocional:** estudo oficial de leitura individual, reflexão e aplicação espiritual, derivado do TE.
3. **FE — Focado para Espiritualidade:** material de apoio ao pregador para palestras de até 20 minutos, derivado do TE.

O TE fundamenta TD e FE. A obrigatoriedade diz respeito ao conjunto de estudos de cada passagem; não significa que todo registro individual de conteúdo precise conter os três modelos simultaneamente. Cada modelo é um item próprio, identificado por seu study_model, versão e status. A ausência de um modelo deve ser registrada como pendência de produção, não como opção editorial.

## Regra de aprovação e proveniência

Este quadro não revoga aprovações históricas documentadas. Distingue a aprovação de uma versão em seu escopo original da sua vigência como norma atual. A aprovação do texto bíblico não equivale à aprovação dos estudos TE, TD e FE. Merge técnico, migração e auditoria documental também não equivalem, por si sós, à aprovação editorial, teológica ou clínica.