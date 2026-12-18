# Esquema conceitual do Banco Mestre HNK-MAV

- **Origem:** Banco Mestre Central — HNK-MAV, seções 6 a 10, complementado pela decisão registrada na Issue #36.
- **Status:** modelo conceitual inicial; não equivale a esquema técnico definitivo nem a banco implementado.
- **Finalidade:** orientar o cadastro rastreável de passagens e conteúdos.

## 1. Registro principal da passagem

Cada passagem bíblica terá um registro de entidade com os seguintes campos:

| Campo | Finalidade |
|---|---|
| `passage_id` | Identificador único da passagem (ex.: `PASS-SAL-091`) |
| Livro, capítulo e versículos | Localização bíblica |
| Tema central | Assunto central da passagem |
| Imagens e expressões principais | Elementos textuais e literários relevantes |
| Eixo espiritual | Tema espiritual da passagem |
| Eixo terapêutico-espiritual | Relações possíveis com experiência humana e aplicação |
| Público/contextos relevantes | Contextos pertinentes sem restringir indevidamente o público |
| Status editorial agregado | Situação editorial do conjunto |
| Fontes de origem | Proveniência do material |
| `content_id` relacionados | Relação com registros individuais |
| Observações e pendências | Auditorias e questões em aberto |

## 2. Registro individual de conteúdo

Cada texto, nota ou estudo é um item independente. Campos previstos:

| Campo | Regra |
|---|---|
| `content_id` | Identificador permanente da unidade editorial; não muda a cada revisão |
| `content_type` | Tipo editorial: TB, NE, CB, ATE, EA, MP, REF, GUIA, PDD, DOC-MESTRE, MANUAL ou DEV |
| `study_model` | Classificação independente do tipo editorial, aplicável aos estudos; ver seção 3 |
| `passage_id` | Passagem relacionada, quando aplicável |
| Referência bíblica | Livro, capítulo e intervalo de versículos, quando aplicável |
| Título e conteúdo integral | Identificação e conteúdo do item |
| Objetivo editorial | Finalidade do item |
| Relação com o texto bíblico | Distinguir texto, interpretação, aplicação e hipótese |
| Fontes e referências verificáveis | Proveniência e suporte documental |
| Autor/responsável | Responsabilidade editorial |
| Datas de criação e revisão | Histórico temporal |
| `version` | Versão editorial específica, independente do `content_id` |
| `status` | Estado editorial da versão |
| Aprovação | Responsável autorizado, data e evidência |
| Histórico de alterações | Registro de mudanças e justificativas |
| Itens relacionados/substituídos | Relações entre conteúdos e versões |

## 3. Modelos oficiais de estudo

O campo `study_model` utiliza valores controlados e não substitui `content_type`:

| Valor de `study_model` | Abreviação de exibição | Finalidade |
|---|---|---|
| `TEOLOGICO_ESPIRITUAL` | TE | Análise profunda, fundamento textual, linguístico, histórico e teológico |
| `TERAPEUTICO_DEVOCIONAL` | TD | Estudo oficial para leitura individual, reflexão e aplicação espiritual |
| `FOCADO_ESPIRITUALIDADE` | FE | Material enxuto de apoio ao pregador para palestras de até 20 minutos |

O Teológico-Espiritual fundamenta os outros dois. A versão simplificada ou devocional complementa o fundamento bíblico, sem substituí-lo nem reduzir seu significado. Não presumir que todo conteúdo de estudo necessariamente possua os três modelos: a relação deve ser cadastrada conforme o escopo aprovado para cada passagem.

## 4. Identidade, versão e legado

A identidade permanente é separada da versão editorial:

- `content_id`: identifica a unidade editorial ao longo de sua existência.
- `version`: identifica uma revisão específica (por exemplo, `1.0`, `1.1`, `2.0`).
- `status`: informa o estado editorial daquela versão.
- `legacy_id`: preserva um identificador histórico que incorporava a versão.

Exemplo conceitual:

| Campo | Valor |
|---|---|
| `content_id` | `CB-SAL-091-001-002` |
| `version` | `1.0` |
| `status` | `EM_REVISAO` |
| `legacy_id` | `CB-SAL-091-001-002-V1.0` |

O padrão histórico `TIPO-LIVRO-CAPITULO-VERSICULOS-VERSAO` permanece válido como referência legada. Não renomear em massa identificadores existentes. A atribuição de IDs permanentes a itens históricos deverá ocorrer por migração rastreável, mantendo os códigos anteriores.

## 5. Estados editoriais controlados

- `RASCUNHO`
- `EM_REVISAO`
- `AGUARDANDO_APROVACAO`
- `APROVADO`
- `PUBLICADO`
- `EM_ATUALIZACAO`
- `SUBSTITUIDO`
- `ARQUIVADO`

Somente `APROVADO` pode alimentar uma publicação oficial. `PUBLICADO` identifica que a versão aprovada foi efetivamente liberada em uma plataforma ou edição. O status pertence à versão, não substitui a identidade permanente do conteúdo.

## 6. Rastreabilidade

Toda alteração relevante deve registrar:
- item e `content_id`;
- versão anterior e nova versão;
- autor e data;
- motivo;
- resumo da alteração;
- aprovação e sua evidência;
- vínculo com a decisão que autorizou a alteração.

Uma versão aprovada anterior não deve ser apagada: deve ser marcada como substituída, mantendo seu conteúdo. Um novo `content_id` só deve ser criado quando houver uma nova unidade editorial, não por mera revisão do mesmo item.

## 7. Limites e decisões técnicas pendentes

Este documento define conceitos e campos, não escolhe tecnologia de armazenamento nem especifica implementação física. YAML, JSON/JSONL ou banco relacional exigem validação dos requisitos de consumo antes da implementação do aplicativo.

## 8. Proveniência

Fonte-base: `01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`, seções 6 a 10, no backup V1.0. Arquivo-base: 300.526 bytes; SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

Decisão complementar: Issue #36 — separação entre identidade permanente, versão editorial e modelo de estudo.

Esta é uma extração organizada e atualizada por decisão posterior, não uma cópia integral do arquivo-base.
