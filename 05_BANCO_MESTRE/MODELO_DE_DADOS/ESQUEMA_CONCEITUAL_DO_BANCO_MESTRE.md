# Esquema conceitual do Banco Mestre HNK-MAV

- **Origem:** Banco Mestre Central — HNK-MAV, seções 6 a 10.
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

- `content_id` único.
- `content_type`: TB, NE, CB, ATE, EA, MP, REF, GUIA, PDD, DOC-MESTRE, MANUAL ou DEV.
- `passage_id` e referência bíblica.
- Título e conteúdo integral.
- Objetivo editorial e relação com o texto bíblico.
- Fontes e referências verificáveis.
- Autor/responsável.
- Data de criação e revisão.
- Versão e status.
- Histórico de alterações.
- Aprovação: responsável, data e evidência.
- Itens relacionados ou substituídos.

## 3. Padrão de identificadores

Padrão sugerido no Banco Mestre:

`TIPO-LIVRO-CAPITULO-VERSICULOS-VERSAO`

Exemplos registrados:
- `TB-SAL-091-001-V1.0`
- `CB-SAL-091-001-002-V1.0`
- `EA-SAL-091-COMPLETO-V1.0`
- `MP-SAL-091-ESTUDO-01-V1.0`

Os códigos são estáveis; uma nova revisão incrementa a versão, sem apagar a anterior.

## 4. Estados editoriais controlados

- `RASCUNHO`
- `EM_REVISAO`
- `AGUARDANDO_APROVACAO`
- `APROVADO`
- `PUBLICADO`
- `EM_ATUALIZACAO`
- `SUBSTITUIDO`
- `ARQUIVADO`

Somente `APROVADO` pode alimentar uma publicação oficial. `PUBLICADO` identifica que a versão aprovada foi efetivamente liberada em uma plataforma ou edição.

## 5. Rastreabilidade

Toda alteração relevante deve registrar:
- item;
- versão anterior e nova versão;
- autor e data;
- motivo;
- resumo da alteração;
- aprovação;
- vínculo com a decisão que autorizou a alteração.

Uma versão aprovada anterior não deve ser apagada: deve ser marcada como substituída, mantendo seu conteúdo.

## 6. Limites e decisões técnicas pendentes

O Banco Mestre inicial recomenda definir o esquema técnico definitivo (JSON/JSONL ou banco relacional) antes de implementar o aplicativo. Este documento preserva o modelo conceitual; não escolhe silenciosamente uma tecnologia nem declara implementação.

## 7. Proveniência

Fonte-base: `01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`, seções 6 a 10, no backup V1.0. Arquivo-base: 300.526 bytes; SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

Esta é uma extração organizada, não uma cópia integral do arquivo-base.
