# Fechamento da auditoria documental — estado das fontes SRC-001 a SRC-010

**Data:** 19/12/2026  
**Escopo:** consolidar o estado conhecido das fontes SRC-001 a SRC-010 após as PRs de preservação, auditoria e reconciliação documental.  
**Natureza:** relatório de controle de migração; não é aprovação editorial, teológica ou clínica.

## 1. Critérios de status

- **Preservada:** fonte histórica ou transcrição está registrada no repositório.
- **Conferida:** houve auditoria específica de conteúdo, estrutura ou integridade, dentro do escopo indicado.
- **Reconciliada:** diferenças pontuais foram corrigidas em cópia derivada, sem sobrescrever o original.
- **Pendente:** ainda falta uma verificação delimitada.
- **Restrita:** publicação integral bloqueada até revisão de privacidade, direitos ou autorização.

Esses estados não devem ser confundidos com aprovação editorial ou teológica.

## 2. Matriz consolidada

| Fonte | Conteúdo / representação | Estado documental atual | Limite ou próxima ação |
|---|---|---|---|
| SRC-001 | Estudo histórico do Salmo 91; DOCX original no backup e transcrição Markdown no repositório | DOCX conferido byte a byte com ZIP; 130/130 parágrafos correspondem ao TXT extraído após normalização | Fonte histórica; migração não aprova o manuscrito nem substitui revisão bíblico-teológica/editorial. |
| SRC-002 | Planejamento de reunião e mensagem de até 20 minutos; TXT preservado | Preservada; equivalência byte a byte com original confirmada (PR #23) | Manter como fonte histórica de planejamento. |
| SRC-003 | Documento Mestre 1.0; DOCX original no backup e transcrição Markdown no repositório | DOCX conferido byte a byte com ZIP; 95/95 parágrafos localizados no TXT. Oito tabelas do DOCX: cinco quadros de uma célula representados como blocos e três tabelas de dados em Markdown. | TXT extraído omite os cinco quadros de uma célula; DOCX permanece fonte primária. Versão 1.0 histórica; atualização metodológica é trabalho editorial futuro. |
| SRC-004 | Discussão sobre integração Bíblia, NA e abordagem terapêutica; TXT preservado | Preservada; equivalência byte a byte com original confirmada (PR #23) | Proposta histórica; aplicar hierarquia estratégica posterior do projeto. |
| SRC-005 | Proposta de palestra e manuscrito do Salmo 91; TXT original preservado e cópia reconciliada | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #77 | Duas referências FileCite históricas foram preservadas como parte do original; destinos `turn9file1` não foram revalidados como links funcionais. A revisão bíblica, terapêutica e editorial do manuscrito continua pendente. |
| SRC-006 | Histórico de conversas e decisões em DOCX; 474.333 bytes no backup | Preservada no backup; publicação integral restrita | Inspeção estrutural do DOCX identificou 2.391 parágrafos não vazios e 18 tabelas. Ainda não houve revisão contextual de privacidade, dados pessoais, conteúdo de terceiros ou direitos. Não publicar a transcrição integral. |
| SRC-007 | PDD atualizado de 15/12/2026; DOCX original no backup e transcrição Markdown | DOCX conferido byte a byte com ZIP; 69/69 parágrafos localizados no TXT extraído após normalização | Fonte histórica aprovada em seu escopo; transcrição não reproduz layout. Vigência normativa atual depende da governança. |
| SRC-008 | Discussão editorial sobre a imagem do esconderijo; TXT original e cópia | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #75 | A frase introdutória foi restaurada literalmente. As propostas da discussão continuam sendo fonte histórica, não aprovação de redação bíblica. |
| SRC-009 | Discussão sobre compreensão e linguagem; TXT preservado | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #77 | Proposta histórica; não é texto bíblico aprovado. |
| SRC-010 | Discussão sobre familiaridade bíblica; TXT preservado | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #77 | Proposta histórica; não é regra vigente por si só. |

## 3. SRC-006 — decisão de contenção

O DOCX SRC-006 é um histórico extenso de conversas, não um documento normativo unitário. A inspeção estrutural encontrou 2.391 parágrafos não vazios e 18 tabelas. Esses números descrevem apenas a estrutura do arquivo.

Não se declara que o documento esteja livre de dados pessoais, informações sensíveis, conteúdo de terceiros ou material protegido. Não foi concluída leitura contextual destinada a autorizar publicação. Por isso:

1. manter o DOCX original no backup controlado;
2. não publicar a transcrição integral nem reproduzir trechos pessoais em relatórios públicos;
3. extrair somente decisões e diretrizes necessárias ao projeto, com referência de proveniência e validação de status;
4. antes de qualquer publicação de excertos, revisar privacidade, dados pessoais, conteúdo de terceiros e direitos autorais;
5. registrar em relatório próprio quais classes de conteúdo foram tratadas, sem expor os dados identificados.

A decisão de restringir a publicação integral é uma medida preventiva, não uma conclusão de que todo o documento contenha dados sensíveis.

## 4. Estado do Banco Mestre completo

A fonte `BANCO_MESTRE_COMPLETO_INICIAL.md` permanece identificada por tamanho de 300.526 bytes e SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

As auditorias das seções 1–16 e dos anexos mapearam cobertura e divergências, mas **não equivalem à migração integral dos 300.526 bytes**. Partes foram representadas em documentos separados, decisões e relatórios. O Banco Mestre continua sendo fonte histórica heterogênea; não deve ser promovido em bloco a norma vigente.

A decomposição deve prosseguir por unidades lógicas, com indicação explícita de:
- transposto integralmente;
- já representado por documento controlado;
- parcialmente representado;
- divergente;
- pendente;
- restrito por privacidade/direitos.

## 5. Próxima frente consolidada

A próxima frente de trabalho recomendada é a **auditoria de cobertura e decomposição do Banco Mestre completo**, em uma única etapa de trabalho, não em pequenas PRs por seção.

Entregáveis planejados para uma PR consolidada:
1. matriz seção a seção 1–16 com o destino atual no repositório;
2. matriz dos anexos SRC-001 a SRC-010, apontando para arquivos existentes e status desta auditoria;
3. lista de lacunas reais, evitando duplicar conteúdo já migrado;
4. distinção entre material histórico, normativo, proposta, estudo, manuscrito e decisão;
5. registro explícito de que SRC-006 permanece restrita e não será reproduzida;
6. relatório de encerramento da migração, sem declarar completa qualquer unidade que não tenha sido comparada com a fonte.

## 6. Limites e salvaguardas

- Hash comprova identidade de bytes apenas entre os objetos efetivamente comparados.
- Auditoria estrutural não certifica equivalência textual.
- Transcrição Markdown não preserva necessariamente paginação, estilos e elementos gráficos do DOCX.
- Reconciliar uma transcrição não altera o status editorial da fonte.
- Nenhum texto bíblico ou estudo é aprovado por ter sido migrado, auditado ou mesclado.
- A fonte histórica não deve ser reescrita para refletir decisões posteriores; decisões posteriores devem ser registradas em documentos controlados próprios.
## 7. Referência à matriz consolidada

A matriz `MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md` reúne a cobertura das seções 1–16 e dos anexos SRC-001 a SRC-010. Ela complementa este fechamento sem alterar os estados documentais aqui registrados.

A matriz não declara migração integral dos 300.526 bytes. SRC-006 permanece restrita e não é reproduzida. Os estados “preservada”, “conferida” e “reconciliada” continuam distintos de aprovação teológica ou editorial.


## 8. Atualização após PRs #75 e #77 — identidade dos SRC TXT

Em 19/12/2026, as PRs #75 e #77 restauraram as cópias na `main` para que correspondam byte a byte aos originais preservados no ZIP:

- **SRC-005:** duas referências FileCite históricas foram repostas e o LF final excedente removido; Git blob SHA `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`.
- **SRC-008:** frase introdutória omitida foi reposta literalmente; Git blob SHA `93bb9b12f969f69772ea0230c347bcac474705b6`.
- **SRC-009:** removido apenas o LF final excedente; Git blob SHA `a1d84b7306ce0472bf24e2899533df1e6ce318bf`.
- **SRC-010:** removido apenas o LF final excedente; Git blob SHA `34cfcb465d62af55e39f5c586229e17be5a873cc`.

A identidade de bytes não significa aprovação editorial. As referências `turn9file1` do SRC-005 foram preservadas por fidelidade histórica, mas seus destinos não foram revalidados como links funcionais. SRC-006 permanece restrito; a migração do Banco Mestre e a reconciliação dos DOCX/transcrições continuam pendentes.


## 9. Cotejo dos DOCX SRC-001, SRC-003 e SRC-007

A conferência estrutural e textual foi concluída e registrada no relatório `RELATORIO_COTEJO_DOCX_SRC001_SRC003_SRC007_2026-12-19.md`.

- Os três DOCX recebidos são binariamente idênticos às respectivas entradas do ZIP, conforme SHA-256.
- SRC-001: 130 parágrafos não vazios, todos localizados no TXT extraído após normalização; não há tabelas.
- SRC-003: 95 parágrafos não vazios, todos localizados no TXT extraído; o DOCX contém 8 tabelas. A extração TXT omite os cinco quadros de uma célula, que estão representados na transcrição Markdown; as três tabelas de dados também foram transpostas.
- SRC-007: 69 parágrafos não vazios, todos localizados no TXT extraído após normalização; não há tabelas.

O cotejo confirma preservação textual no escopo descrito, não identidade de layout nem aprovação editorial/normativa. Os DOCX originais continuam preservados no backup e não foram publicados individualmente na `main` nesta etapa.
