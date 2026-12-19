# DEC-2026-12-19-003 — Obrigatoriedade dos modelos TE, TD e FE por passagem

- **Data:** 19/12/2026
- **Status:** APROVADA pelo responsável pelo projeto.
- **Escopo:** arquitetura editorial e modelo conceitual do Banco Mestre da Bíblia de Estudos HNK-MAV.

## Decisão

Toda passagem bíblica incorporada à Bíblia de Estudos HNK-MAV deverá possuir os três modelos oficiais:

1. **TE — Teológico-Espiritual:** estudo matriz, com fundamento textual, linguístico, histórico, literário e teológico.
2. **TD — Terapêutico-Devocional:** estudo oficial para leitura individual, reflexão e aplicação espiritual, desenvolvido a partir do TE.
3. **FE — Focado para Espiritualidade:** material de apoio ao pregador para palestras de até 20 minutos, desenvolvido a partir do TE.

O TE fundamenta TD e FE. A simplificação, a aplicação devocional ou a adaptação para palestra não substitui nem reduz o fundamento bíblico.

## Regra de cadastro

A obrigatoriedade é aplicada ao conjunto de estudos relacionado a cada passagem. TE, TD e FE são três unidades editoriais distintas, cada uma com content_id, version, status, autoria, fontes e evidência de aprovação próprios. Não se exige que um único registro individual contenha os três modelos.

A passagem não será considerada completa no eixo de estudos enquanto algum dos três modelos estiver ausente ou sem o status correspondente registrado. A ausência de um modelo é pendência de produção, não opção editorial.

## Relação com decisões anteriores

Esta decisão esclarece a regra de completude e resolve a redação contraditória anteriormente existente no esquema conceitual. Não altera a distinção entre content_type e study_model, nem a identidade permanente e o versionamento formalizados na Issue #36 e na PR #37.

## Impactos

- Esquema conceitual do Banco Mestre, README, Plano Mestre e quadro de status documental atualizados nesta revisão para refletir a decisão.
- Para os Salmos 23 e 91, manter os textos bíblicos aprovados e registrar TE, TD e FE como etapas de produção pendentes.
- Não considerar a aprovação do texto bíblico como aprovação automática dos estudos.

## Salvaguardas

Esta decisão não altera redação bíblica canônica, não aprova automaticamente estudos existentes e não declara implementação técnica do Banco Mestre. Toda produção dos três modelos deverá respeitar as fontes, a hierarquia documental e a política de aprovação e versões.