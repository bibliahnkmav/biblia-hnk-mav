# Status dos documentos normativos

**Atualizado em:** 20/12/2026  
**Fonte oficial:** repositório GitHub do projeto, bibliahnkmav/biblia-hnk-mav.

| Documento/conteúdo | Fonte conhecida | Status de origem | Status consolidado no projeto |
| Especificação operacional TE/TD/FE e pacote GPT | DEC-2026-12-19-003; templates e guia operacional criados em 20/12/2026 | Minuta operacional v0.1.1 | EM_REVISAO até aprovação formal do responsável; pacote consolidado v0.1.1, manifesto e relatório de revisão de qualidade preparados para upload nas Fontes GPT. Não iniciar estudos antes da aprovação do pacote. |
|---|---|---|---|
| PDD editorial | PDD atualizado, 15/12/2026; minuta PDD 2.0 revisada em 19/12/2026 | PDD de 15/12/2026 preservado como fonte histórica aprovada; versão 2.0 ainda não aprovada | PDD 2.0 em EM_REVISAO. A minuta consolida princípios e decisões posteriores, mas não substitui o PDD histórico até aprovação formal. |
| Documento Mestre de Estudos | Versão 1.0, 17/12/2026; minuta 2.0 revisada em 19/12/2026 | v1.0 preservada como versão histórica aprovada em seu escopo | Documento Mestre 2.0 em EM_REVISAO. Consolida público geral, TE/TD/FE obrigatórios por passagem e salvaguardas científicas, clínicas e de NA; aguarda aprovação formal. |
| Manual de Publicação | Minuta operacional 1.0 revisada em 19/12/2026 | Minuta existente, sem aprovação formal | Manual 1.0 em EM_REVISAO; define arquitetura impressa/digital, comentários, status, publicação, direitos, acessibilidade e sincronização. Aguarda aprovação formal. |
| Plano Mestre | Plano Mestre HNK-MAV v0.1.0 | Base de governança em consolidação | Direção estratégica vigente como documento de trabalho; não aprova automaticamente normas específicas nem conteúdos individuais. |
| Banco Mestre — modelo conceitual | Issue #36, PR #37 e documentação em 05_BANCO_MESTRE/MODELO_DE_DADOS | Decisão conceitual aprovada | Identidade, versionamento, content_type e study_model formalizados. A regra obrigatória TE/TD/FE por passagem é explicitada nesta atualização. Implementação técnica e migração integral continuam pendentes. |
| Banco Mestre histórico integral | `BANCO_MESTRE_COMPLETO_INICIAL.md` no backup ZIP; 300.526 bytes | Fonte histórica preservada no backup; contém o SRC-006 integral incorporado | Publicação integral bloqueada. Não migrar nem carregar nas Fontes GPT. Preparar cópia derivada sem SRC-006, com revisão humana do conteúdo restante. |
| Salmo 23 — texto bíblico | TEXTO_HNK_MAV_APROVADO.md e histórico editorial | Redação editorial aprovada | TEXTO APROVADO E CONSOLIDADO. TE, TD e FE oficiais: NÃO_INICIADOS. O arquivo exploratório anterior foi reclassificado como material histórico não oficial; não existe minuta oficial de TE em revisão. Comentários vinculados permanecem pendentes. |
| Salmo 91 — texto bíblico | TEXTO_HNK_MAV_APROVADO.md e STATUS_E_AUDITORIA.md | Aprovação editorial individual dos vv. 1–16 | TEXTO INTEGRAL CONSOLIDADO; vv. 1–16 com aprovação individual registrada. TE, TD e FE oficiais: NÃO_INICIADOS. O estudo e o manuscrito históricos pertencem ao formato antigo e são apenas fontes de pesquisa. Comentários vinculados permanecem pendentes. |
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

## Retificação metodológica e estado inicial dos estudos — 20/12/2026

O responsável esclareceu que nenhum Estudo Teológico-Espiritual oficial foi iniciado para qualquer passagem. Registros anteriores que classificavam o material exploratório do Salmo 23 como “primeira minuta do TE em EM_REVISAO” ficam retificados. O material foi reclassificado como levantamento exploratório não oficial e preservado em fontes históricas.

O estudo existente do Salmo 91 foi produzido no formato antigo. É fonte histórica e não corresponde ao TE, TD ou FE da arquitetura atual.

| Passagem | Texto bíblico | TE oficial | TD oficial | FE oficial |
|---|---|---|---|---|
| Salmo 23 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO |
| Salmo 91 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO |

A DEC-2026-12-19-003 mantém a obrigatoriedade dos três modelos por passagem. A especificação operacional detalhada, templates e checklist estão preparados em pacote próprio, com status EM_REVISAO até aprovação formal.


## Atualização — DEC-2026-12-20-005 (20/12/2026)

A decisão DEC-2026-12-20-005 foi aprovada e estabelece duas modalidades de pregação: FE oficial, derivado do TD aprovado para o público geral com teor devocional-profético-pastoral; e FE-NA, modalidade própria para clínicas e contextos de recuperação, contextualizada com NA/12 Passos quando pertinente. O TE aprovado permanece fundamento obrigatório. Os dois materiais possuem templates, registros, status e aprovações independentes e duração máxima de 20 minutos. O uso de “Poder Superior” é contextual à linguagem de NA e não substitui mecanicamente “Deus” no texto bíblico.

A decisão está APROVADA. A especificação operacional e o pacote GPT permanecem EM_REVISAO até validação integral específica; esta decisão não inicia estudos. O novo template FE-NA foi criado em `02_ESTUDOS/TEMPLATE_FE_NA.md`.
