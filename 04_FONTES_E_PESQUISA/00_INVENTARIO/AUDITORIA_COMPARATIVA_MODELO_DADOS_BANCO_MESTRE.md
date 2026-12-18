---
id: AUD-BM-MD-001
tipo: auditoria-comparativa
fonte: "BANCO_MESTRE_COMPLETO_INICIAL.md — seções 6 a 10"
status: "auditoria documental; não aprova nem altera esquema"
data: 2026-12-18
---

# Auditoria comparativa — modelo de dados do Banco Mestre

## 1. Objetivo e proveniência

Comparar as seções 6 a 10 da fonte histórica `BANCO_MESTRE_COMPLETO_INICIAL.md` com os documentos atualmente existentes no repositório:

- `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md`
- `05_BANCO_MESTRE/MODELO_DE_DADOS/README.md`
- `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md`

Fonte no backup `HNK-MAV-BACKUP-DATABASE-V1.0.zip`:

- Caminho: `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`
- Tamanho: 300.526 bytes
- SHA-256: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`

O hash identifica o arquivo-fonte no backup. Este relatório é uma análise comparativa derivada, não uma cópia integral da fonte.

## 2. Resultado por seção

### Seção 6 — Registro principal da passagem

**Fonte histórica:** define `passage_id`, localização bíblica, tema central, imagens e expressões, eixo espiritual, eixo terapêutico-espiritual, público/contextos, status editorial agregado, fontes, conteúdos relacionados e observações/pendências.

**Documento atual:** o esquema conceitual contém todos esses elementos. A localização bíblica foi desdobrada em livro, capítulo e versículos; os demais campos estão representados.

**Resultado:** cobertura conceitual encontrada. Não foi identificada omissão material nesta comparação.

### Seção 7 — Registro individual de conteúdo

**Fonte histórica:** define `content_id`, `content_type`, vínculo com passagem e referência bíblica, título, conteúdo integral, objetivo editorial, relação com o texto bíblico, fontes verificáveis, responsável, datas, versão, status, histórico, aprovação e relações com itens.

**Documento atual:** o esquema conceitual representa esses campos. A lista de tipos inclui TB, NE, CB, ATE, EA, MP, REF, GUIA, PDD, DOC-MESTRE, MANUAL e DEV.

**Resultado:** cobertura conceitual encontrada. A lista de tipos coincide com a fonte nesta seção.

### Seção 8 — Identificadores

**Fonte histórica:** apresenta o padrão sugerido `TIPO-LIVRO-CAPITULO-VERSICULOS-VERSAO` e exemplos versionados, como `TB-SAL-091-001-V1.0`, `CB-SAL-091-001-002-V1.0`, `EA-SAL-091-COMPLETO-V1.0` e `MP-SAL-091-ESTUDO-01-V1.0`. Afirma que os códigos são estáveis e que novas revisões incrementam a versão sem apagar a anterior.

**Esquema conceitual atual:** preserva o padrão e os exemplos versionados.

**README atual:** também apresenta exemplos simplificados, como `TB-SAL-091`, `TE-SAL-091`, `TD-SAL-091`, `FE-SAL-091`, `CB-SAL-091` e `REF-SAL-091`, sem o mesmo detalhamento de intervalo de versículos e versão.

**Resultado:** há duas convenções exemplificadas no repositório. A fonte histórica e o esquema conceitual usam identificadores mais descritivos e versionados; o README usa identificadores curtos e acrescenta siglas TE, TD e FE, que não aparecem na lista de tipos da seção 7 da fonte histórica.

**Pendência:** decisão formal sobre a convenção canônica de identificadores, incluindo relação entre ID estável do item e número de versão editorial. Não escolher uma convenção por inferência nesta auditoria.

### Seção 9 — Estados editoriais controlados

**Fonte histórica:** lista RASCUNHO, EM_REVISAO, AGUARDANDO_APROVACAO, APROVADO, PUBLICADO, EM_ATUALIZACAO, SUBSTITUIDO e ARQUIVADO. Define que somente APROVADO pode alimentar publicação oficial e que PUBLICADO identifica liberação efetiva da versão aprovada.

**Documentos atuais:** o esquema conceitual e a Política de Status e Versões contêm os mesmos oito estados e preservam a distinção entre aprovação e publicação. A política atual acrescenta exigência explícita de evidência de aprovação, identificação de release/edição e regras de histórico.

**Resultado:** correspondência dos estados e da regra central. Os complementos atuais são detalhamentos de governança; não constituem conflito com a formulação da fonte.

### Seção 10 — Histórico e rastreabilidade

**Fonte histórica:** exige registrar item, versão anterior e nova, autor, data, motivo, resumo, aprovação e vínculo com a decisão autorizadora; determina preservar versões aprovadas anteriores, marcando-as como substituídas.

**Documentos atuais:** o esquema conceitual reproduz os elementos de rastreabilidade e a preservação de versões; a política atual acrescenta regras de registro e versionamento.

**Resultado:** cobertura conceitual encontrada.

## 3. Elementos adicionais nos documentos atuais

O README do modelo de dados descreve entidades adicionais **Fonte** e **Decisão**, além de Passagem e Conteúdo, e menciona YAML ou JSON para metadados estruturados.

Esses elementos não estão descritos nas seções 6 a 10 comparadas neste relatório. São extensões presentes na documentação atual do repositório; esta auditoria não determina sua origem completa nem sua aprovação como esquema técnico definitivo.

## 4. Conclusões

1. As seções 6, 7, 9 e 10 estão representadas de forma conceitualmente compatível nos documentos atuais.
2. A principal divergência identificada está na convenção de identificadores: exemplos longos e versionados no esquema conceitual versus exemplos curtos no README.
3. A lista de siglas TE, TD e FE no README precisa ser relacionada formalmente aos tipos TB, NE, CB, ATE, EA, MP, REF e GUIA, sem presumir equivalência.
4. As entidades Fonte e Decisão e a possibilidade de metadados YAML/JSON são extensões documentadas, mas não devem ser confundidas com conteúdo literal das seções 6 a 10.
5. A comparação documental não equivale à aprovação de um esquema técnico, implementação de banco de dados ou validação de requisitos do aplicativo.

## 5. Próximas ações recomendadas

- Abrir decisão editorial/técnica específica para a convenção de identificadores.
- Definir se o identificador permanente do conteúdo será separado do número de versão editorial.
- Formalizar a correspondência entre os tipos de conteúdo da fonte histórica e os modelos oficiais atuais, especialmente TE, TD e FE.
- Manter a escolha de tecnologia de armazenamento (YAML, JSON/JSONL ou banco relacional) pendente até validação dos requisitos de consumo.
- Após decisão, atualizar os documentos relacionados em uma PR própria, mantendo este relatório como registro da comparação histórica.

## 6. Limites

Este relatório não modifica o esquema conceitual, o README ou a política de status. Não cria novos estados, não aprova identificadores e não declara implementado o Banco Mestre. A fonte histórica permanece preservada como evidência de origem.
## 7. Atualização após Issue #36 e PR #37

A pendência descrita na seção 2 e nas conclusões deste relatório foi resolvida conceitualmente pela decisão aprovada na Issue #36 e formalizada na PR #37, mesclada em 18/12/2026. A regra vigente separa `content_id` permanente, `version` editorial, `status` por versão e `legacy_id`; também separa `content_type` de `study_model`, cujos valores oficiais são `TEOLOGICO_ESPIRITUAL`, `TERAPEUTICO_DEVOCIONAL` e `FOCADO_ESPIRITUALIDADE`.

Assim, as conclusões históricas sobre a divergência de convenções e sobre a necessidade de decidir a relação entre TE/TD/FE e tipos documentais devem ser lidas como registro do estado anterior à decisão. Não são pendências atuais de decisão conceitual. TE, TD e FE identificam modelos de estudo, não novos valores de `content_type`.

A PR #37 não implementou banco técnico, não migrou registros nem renomeou em massa identificadores históricos. A implementação e a validação operacional permanecem pendentes. A PR #38 atualizou o status e o plano de governança, sem alterar esse limite.

A matriz consolidada `MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md` reúne a leitura atual das seções 1–16 e dos anexos SRC-001 a SRC-010.
