---
id: DEC-2026-12-20-006
tipo: decisao-editorial
data: 2026-12-20
status: APROVADA
responsavel: responsável editorial HNK-MAV
evidencia: aprovação explícita do responsável — resposta AS no fluxo de revisão do pacote operacional
---

# DEC-2026-12-20-006 — Aprovação da especificação operacional TE, TD, FE e modalidade FE-NA

## 1. Deliberação

Em 2026-12-20, o responsável respondeu **AS** à revisão consolidada REV-PACOTE-ESTUDOS-HNK-001. Fica aprovada a especificação operacional `SPEC-ESTUDOS-HNK-001`, versão **0.1.2**, e o pacote documental alinhado, observados os limites desta decisão.

## 2. Arquitetura aprovada

1. **TE — Teológico-Espiritual:** estudo matriz e fundamento teológico.
2. **TD — Terapêutico-Devocional:** deriva diretamente do TE aprovado.
3. **FE oficial — Focado para Espiritualidade:** deriva diretamente do TD aprovado e mantém vínculo explícito com o TE aprovado. Destina-se ao público geral, com duração máxima de 20 minutos.
4. **FE-NA:** modalidade contextual opcional para clínicas e ambientes de recuperação. Não é quarto modelo-base obrigatório e não substitui o FE oficial. Deriva do TE aprovado e pode dialogar com o TD.

A cadeia dos modelos-base é **TE → TD → FE oficial**.

## 3. Representação de FE-NA no modelo de dados

A FE-NA será registrada com:
- `study_model: FOCADO_ESPIRITUALIDADE`
- `delivery_context: NA_RECOVERY`
- `content_variant: FE-NA`

A modalidade conserva `content_id`, `version`, `status`, fontes, template e aprovação próprios. Esses campos de contexto/variante não criam um quarto valor de `study_model`.

## 4. Semântica de TEMPLATE

`TEMPLATE` identifica exclusivamente um artefato-modelo. Não é status editorial de estudo instanciado nem significa APROVADO.

Cada estudo instanciado a partir de template deve possuir `content_id`, `version`, status editorial controlado, proveniência e aprovação próprios. Template aprovado como padrão não aprova automaticamente o conteúdo produzido a partir dele.

## 5. Identidade e versão dos textos canônicos existentes

A reconciliação dos textos canônicos legados será feita por migração documental rastreável:
- localizar evidência editorial primária;
- preservar identificadores históricos como `legacy_id`;
- manter tabela de correspondência e proveniência;
- não inferir `content_id` ou `version` a partir de nome de arquivo, `passage_id`, data de commit ou status;
- quando a evidência for insuficiente, registrar `PENDENTE_DE_IDENTIFICACAO` e/ou `VERSAO_NAO_DETERMINADA` e submeter a pendência ao responsável;
- não alterar a redação do texto bíblico durante a migração.

A aprovação deste procedimento não significa que os IDs/versões individuais de Salmo 23 ou Salmo 91 já estejam resolvidos.

## 6. Portões e limites preservados

- TE precisa ser revisado e aprovado antes de iniciar TD ou FE oficial.
- TD precisa ser revisado e aprovado antes de iniciar FE oficial.
- FE-NA exige TE aprovado e aprovação individual própria; TD pode ser consultado quando pertinente.
- Cada modelo/modalidade exige aprovação individual.
- A aprovação desta especificação não inicia estudos automaticamente.
- Salmo 23 e Salmo 91 permanecem com TE, TD, FE oficial e FE-NA em NÃO_INICIADO até decisão/início formal específico.
- Nenhum texto bíblico foi alterado.
- Esta decisão não concede direitos de reprodução/distribuição ao CODEX-HNK, Portal HNK ou terceiros.
- Nenhum conteúdo é automaticamente admitido no catálogo CODEX-HNK.

## 7. Documentos alcançados

- `02_ESTUDOS/ESPECIFICACAO_OPERACIONAL_TE_TD_FE.md` — v0.1.2, APROVADA.
- `02_ESTUDOS/REVISAO_CONSOLIDADA_PACOTE_OPERACIONAL_TE_TD_FE_2026-12-20.md` — APROVADO_PELO_RESPONSAVEL.
- `02_ESTUDOS/TEMPLATE_FE_NA.md` — metadados harmonizados com a representação de modalidade contextual.
- `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md` — campos contextuais documentados.
- `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md` — semântica de TEMPLATE e migração rastreável documentadas.
- Checklist, protocolo, README, fluxo de produção e modelo de referência FE já alinhados na etapa anterior.

## 8. Histórico

| Data | Registro |
|---|---|
| 2026-12-20 | Aprovação explícita do responsável (AS) após auditoria e revisão consolidada. |
