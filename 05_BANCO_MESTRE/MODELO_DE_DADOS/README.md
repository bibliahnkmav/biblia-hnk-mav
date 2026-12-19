# Banco Mestre HNK-MAV — modelo conceitual inicial

O Banco Mestre é a camada lógica de organização e relacionamento do conhecimento. Não é apenas uma pasta de arquivos nem depende de um aplicativo específico. Este documento descreve conceitos; não declara um banco técnico implementado.

## Entidades

- **Passagem:** livro, capítulo, intervalo de versículos, tema, imagens, eixos, público/contextos, status, fontes e conteúdos relacionados.
- **Conteúdo:** identidade permanente, tipo editorial, passagem, referência, título, conteúdo integral, objetivo, relação com o texto bíblico, fontes, autoria, datas, versão, status, aprovação, histórico e relações.
- **Fonte:** identificador, nome original, autor/entidade, edição, ano, URL/identificador, páginas consultadas, licença, localização no repositório, hash e observações.
- **Decisão:** identificador, data, assunto, decisão, status, evidências, itens substituídos e notas.

## Identidade e versão

A identidade de um item não muda a cada revisão:

- `content_id`: identificador permanente da unidade editorial.
- `version`: versão editorial específica, separada do identificador.
- `status`: estado editorial daquela versão.
- `legacy_id`: código histórico preservado quando incorporava a versão no próprio identificador.

Exemplo conceitual:

| Campo | Valor |
|---|---|
| `content_id` | `CB-SAL-091-001-002` |
| `version` | `1.0` |
| `status` | `EM_REVISAO` |
| `legacy_id` | `CB-SAL-091-001-002-V1.0` |

O exemplo é ilustrativo e não cadastra nem aprova um conteúdo real. Identificadores já existentes não serão renomeados em massa; códigos antigos devem ser preservados em `legacy_id` quando aplicável.

## Tipo editorial e modelo de estudo

`content_type` identifica a natureza editorial do item (por exemplo: TB, NE, CB, ATE, EA, MP, REF, GUIA, PDD, DOC-MESTRE, MANUAL ou DEV).

`study_model` é um campo independente, aplicável aos conteúdos de estudo. Valores controlados:

- `TEOLOGICO_ESPIRITUAL` — fundamento textual, linguístico, histórico e teológico; base dos outros dois modelos.
- `TERAPEUTICO_DEVOCIONAL` — leitura individual, reflexão e aplicação espiritual.
- `FOCADO_ESPIRITUALIDADE` — apoio enxuto ao pregador, para palestras de até 20 minutos.

As siglas TE, TD e FE podem ser usadas como abreviações de exibição, mas não são novos valores de `content_type`. O modelo Teológico-Espiritual fundamenta os outros dois; simplificação ou aplicação não substitui nem reduz o conteúdo bíblico.

## Formatos

Markdown é o formato humano primário para conteúdo. YAML ou JSON podem registrar metadados estruturados. A escolha final do esquema técnico será validada antes de automatizar o consumo por sistemas.

## Regra de status

Nenhum metadado transforma automaticamente um rascunho em aprovado. O estado e a evidência de aprovação são explícitos. Merge, migração, auditoria técnica e existência no GitHub não equivalem a aprovação editorial ou teológica.

## Proveniência da decisão

A separação entre identidade e versão, e a distinção entre tipo editorial e modelo de estudo, foram aprovadas na Issue #36. Esta atualização documenta a decisão; não altera retroativamente o status de conteúdos existentes. A obrigatoriedade dos três modelos por passagem foi registrada na DEC-2026-12-19-003.


## Completude obrigatória por passagem

Cada passagem bíblica da Bíblia de Estudos HNK-MAV deverá possuir os três modelos: TE, TD e FE. O TE é a matriz e fundamenta os dois derivados. A passagem não deve ser marcada como completa no eixo de estudos enquanto qualquer um dos três modelos estiver ausente.

Cada modelo será um registro de conteúdo independente, relacionado à mesma passagem e com identidade, versão, status, autoria, fontes e aprovação próprios. A obrigatoriedade é da coleção de estudos por passagem, não de cada item individual conter os três modelos.