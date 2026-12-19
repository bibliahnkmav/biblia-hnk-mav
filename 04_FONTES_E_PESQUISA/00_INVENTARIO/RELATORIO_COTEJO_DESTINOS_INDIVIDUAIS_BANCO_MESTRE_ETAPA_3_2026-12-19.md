---
id: AUD-BM-DESTINOS-003
tipo: relatorio-de-cotejo-de-destinos-individuais
fonte: BANCO_MESTRE_HISTORICO_SEM_SRC006_RASCUNHO_PARA_REVISAO.md
status: auditoria documental de caminhos, representação e status; não certifica migração textual integral nem aprova conteúdo
data: 2026-12-19
versao: 1.0.0
---

# Relatório de cotejo dos destinos individuais — Banco Mestre derivado

## 1. Objetivo

Verificar, na árvore atual da branch `main`, quais unidades do Banco Mestre histórico possuem arquivo próprio, quais aparecem apenas como conteúdo de fonte histórica/transcrição, quais têm representação parcial e quais permanecem sem migração individual demonstrada.

Esta etapa aprofunda a matriz de cobertura e a decomposição por linhas. Não altera textos bíblicos, não aprova estudos e não declara concluída a migração integral da fonte-mãe.

## 2. Escopo e método

Foram consultados:
- árvore recursiva do repositório `bibliahnkmav/biblia-hnk-mav`, branch `main`;
- conteúdo e status dos destinos centrais de governança, modelo conceitual, modelos de estudo e Salmos 23 e 91;
- transcrições de PDD e Documento Mestre v1.0;
- arquivos-fonte individuais SRC-001 a SRC-005 e SRC-007 a SRC-010;
- relatórios anteriores de cotejo binário e estrutural.

**Limite essencial:** esta etapa confirma existência, caminho, função e status dos destinos identificados. Não realiza comparação integral de cada linha dos 300.526 bytes da fonte-mãe contra todos os destinos. A fonte-mãe contém SRC-006 integral e permanece excluída de publicação. O cotejo de existência de um arquivo relacionado não significa que todo o conteúdo da unidade histórica foi transposto.

## 3. Resultado por seções centrais 1–16

| Unidade | Destino individual ou representação localizada na main | Resultado do cotejo |
|---|---|---|
| 1. Finalidade e autoridade | `01_BANCO_MESTRE/README.md`; `00_GOVERNANCA/GUIA_MESTRE_GPT_E_HISTORICO_HNK_MAV.md`; DEC-2026-12-18-001 | **Representada em documentos atuais de governança.** Não existe necessidade de copiar a seção histórica como norma paralela. |
| 2. Princípios editoriais | `00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md`; `00_GOVERNANCA/PLANO_MESTRE/PLANO_MESTRE_HNK_MAV.md`; transcrição histórica do PDD | **Representada.** A redação atual deve prevalecer; a fonte histórica conserva proveniência. |
| 3. Hierarquia metodológica | Plano Mestre; Guia Mestre; `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md`; DEC-2026-12-19-003 | **Representada com atualização.** As três bases históricas de integração (Bíblia, NA e abordagem terapêutica) não são os três modelos TE/TD/FE. |
| 4. Arquitetura de conteúdo | `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md`; modelos TE, TD e FE em `04_FONTES_E_PESQUISA/03_MODELOS_DE_ESTUDO/` | **Representação conceitual localizada.** Os templates existem; isso não demonstra cadastro de todos os conteúdos nem implementação técnica. |
| 5. Documentos normativos e status | `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md`; PDD 2.0, Documento Mestre 2.0 e Manual 1.0 em `02_MINUTAS_E_DOCUMENTOS_EM_REVISAO/` | **Representada e atualizada.** PDD 2.0, Documento Mestre 2.0 e Manual 1.0 continuam EM_REVISAO. PDD de 15/12 e Documento Mestre v1.0 permanecem fontes históricas em seus escopos. |
| 6. Registro principal da passagem | Seção 1 do esquema conceitual do Banco Mestre | **Representado conceitualmente.** Não há comprovação de implementação técnica ou cadastro integral. |
| 7. Registro individual de conteúdo | Seção 2 do esquema conceitual | **Representado conceitualmente.** Campos documentados; registros operacionais completos não demonstrados. |
| 8. Identificadores | Esquema conceitual; decisão Issue #36 / PR #37 | **Decisão conceitual reconciliada.** `content_id` permanente, `version` independente e `legacy_id` para legado; o padrão histórico não deve ser reintroduzido como chave permanente. |
| 9. Estados editoriais | `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md`; `STATUS_DOS_DOCUMENTOS.md` | **Representada e atualizada.** Status deve ser comprovado por item/versão; presença no repositório ou merge não equivale a aprovação. |
| 10. Histórico e rastreabilidade | Política de Status e Versões; esquema conceitual; decisões e relatórios de auditoria | **Representada conceitualmente.** Não foi demonstrado o preenchimento operacional de todos os registros históricos. |
| 11. Fontes e evidências | Princípios Editoriais Consolidados; Plano Mestre; Guia Mestre | **Representada em nível normativo.** A regra geral não substitui fontes específicas por afirmação/conteúdo. |
| 12. Projeto-piloto — Salmo 91 | `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/TEXTO_HNK_MAV_APROVADO.md`; `NOTA_DE_STATUS_DA_CONSOLIDACAO.md`; `STATUS_E_AUDITORIA.md`; `AUDITORIA_E_RECUPERACAO_DO_ESTUDO_HISTORICO.md`; SRC-001 transcrita | **Possui conjunto documental próprio.** Texto canônico aprovado nos vv. 1–16. O estudo histórico foi auditado como fonte; TE, TD, FE e comentários vinculados permanecem pendentes. |
| 13. Salmo 23 | `01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO.md`; `TEXTO_HNK_MAV_APROVADO_HISTORICO.md`; nota de status; minuta TE | **Possui conjunto documental próprio.** Texto atual aprovado; versão histórica preservada; TE em revisão; TD, FE e comentários vinculados pendentes. A antiga afirmação de ausência de texto aprovado está superada. |
| 14. Estrutura recomendada do repositório | Árvore atual da `main`; README e Plano Mestre | **Proposta histórica superada como instrução operacional.** Não recriar a árvore antiga. |
| 15. Regras para GitHub | DEC-2026-12-18-001; DEC-2026-12-18-002; Política de Backup e Continuidade; políticas atuais | **Representada e atualizada.** Repositório público e Markdown canônico; salvaguardas de privacidade, direitos e backup continuam válidas. |
| 16. Pendências da primeira consolidação | `STATUS_DOS_DOCUMENTOS.md`; matriz consolidada; relatórios e Issues atuais | **Lista histórica superada como backlog corrente.** As pendências atuais devem ser acompanhadas nos documentos/Issues controlados. |

## 4. Cotejo dos anexos SRC

| Fonte | Destino(s) individual(is) localizado(s) na main | Resultado e limite |
|---|---|---|
| SRC-001 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-001__BIBLIA_HNK_MAV_ESTUDO_SALMO_91.md`; materiais próprios do Salmo 91 | **Transcrição histórica própria localizada.** O DOCX original permanece no backup; 130 parágrafos não vazios foram localizados no TXT extraído após normalização. Não equivale a aprovação do manuscrito ou dos estudos atuais. |
| SRC-002 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-002__Branch_ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt` | **Arquivo próprio localizado e cotejado byte a byte** com o original do ZIP, conforme relatório anterior. É planejamento histórico, não norma autônoma. |
| SRC-003 | `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md`; `Documento_Mestre_v1.0_QUADROS_COMPLEMENTARES.md` | **Transcrição e complemento próprios localizados.** DOCX original preservado no backup. O cotejo estrutural registrou 95 parágrafos não vazios e oito tabelas; cinco quadros de uma célula não aparecem no TXT extraído e são representados na transcrição/complemento. Layout do DOCX não é reproduzido. |
| SRC-004 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-004__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt` | **Arquivo próprio localizado e cotejado byte a byte** com o original do ZIP, conforme relatório anterior. Proposta histórica, não norma vigente por si só. |
| SRC-005 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-005__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO_2.txt`; cópia derivada em `02_FONTES_RECONCILIADAS/` | **Duas representações não idênticas.** O arquivo em FONTES_ORIGINAIS tem 16.979 bytes e é a cópia restaurada byte a byte ao original do ZIP (blob SHA `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`). A cópia em FONTES_RECONCILIADAS tem 16.981 bytes e não contém as duas referências FileCite históricas que aparecem no final do original. Não tratar a cópia reconciliada como substituta integral; referências históricas também não foram revalidadas como links funcionais. |
| SRC-006 | Relatório de restrição, índice temático e reconciliação preliminar, todos em `04_FONTES_E_PESQUISA/00_INVENTARIO/` | **Restrito.** Não há transcrição integral publicada como destino individual. O conteúdo integral continua fora da cópia derivada e não deve ser carregado nas Fontes GPT. |
| SRC-007 | `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md` | **Transcrição própria localizada.** DOCX original preservado no backup; 69 parágrafos não vazios foram localizados no TXT extraído após normalização. A transcrição é fonte histórica, não nova aprovação do PDD 2.0. |
| SRC-008 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-008__Reavaliar_o_esconderijo.txt`; cópia em `02_FONTES_RECONCILIADAS/` | **Duas representações com diferença somente de quebra de linha final** no cotejo de conteúdo realizado nesta etapa. A cópia reconciliada não contém mudança substantiva identificada; conservar o arquivo em FONTES_ORIGINAIS como referência de origem. |
| SRC-009 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-009__Reavaliar_o_esconderijo_2.txt` | **Arquivo próprio localizado e cotejado byte a byte** com o original do ZIP, conforme relatório anterior. Discussão/proposta histórica. |
| SRC-010 | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-010__Reavaliar_o_esconderijo_3.txt` | **Arquivo próprio localizado e cotejado byte a byte** com o original do ZIP, conforme relatório anterior. Discussão/proposta histórica. |

## 5. Versões, duplicações e conteúdos que não devem ser confundidos

1. **SRC-005:** há um arquivo de origem restaurado e uma cópia reconciliada diferente. A cópia reconciliada omite duas referências FileCite presentes no original. A existência dos dois arquivos não representa duas versões editoriais aprovadas.
2. **SRC-008:** há arquivo de origem e cópia reconciliada; a diferença observada foi somente uma quebra de linha final. Não há evidência de nova decisão editorial nessa diferença.
3. **Salmo 23:** `TEXTO_HNK_MAV_APROVADO.md` e `TEXTO_HNK_MAV_APROVADO_HISTORICO.md` são registros distintos. O primeiro é o texto canônico atual; o segundo preserva uma versão anterior. A minuta TE é outro conteúdo e permanece EM_REVISAO.
4. **Salmo 91:** `TEXTO_HNK_MAV_APROVADO.md` é o texto canônico; `TEXTO_HNK_MAV_EM_DESENVOLVIMENTO.md` é um registro de desenvolvimento. A auditoria do estudo histórico não é o TE e não aprova o manuscrito antigo.
5. **PDD:** a transcrição do PDD atualizado em 15/12/2026 é fonte histórica; `PDD_2.0_MINUTA.md` é minuta posterior e continua EM_REVISAO.
6. **Documento Mestre:** a transcrição da versão 1.0 e seus quadros preservam a fonte histórica aprovada em seu escopo; `DOCUMENTO_MESTRE_2.0_MINUTA.md` é minuta posterior, não aprovada.
7. **Manual de Publicação:** existe como minuta 1.0 em revisão, não como manual aprovado.
8. **Modelos TE/TD/FE:** os três templates e o fluxo de produção estão individualizados. Eles são modelos vazios/orientadores, não estudos concluídos para cada passagem.

## 6. Lacunas reais identificadas

- A representação dos assuntos das seções 1–11 existe principalmente em documentos de governança e no esquema conceitual; isso não significa que cada unidade histórica tenha sido transposta literalmente como documento autônomo.
- Os templates TE, TD e FE estão presentes, mas não há conjunto completo desses três estudos para cada passagem.
- O Salmo 23 possui texto canônico e minuta TE em revisão; TD e FE não foram localizados como estudos concluídos.
- O Salmo 91 possui texto canônico e auditoria do estudo histórico; TE, TD e FE não foram localizados como estudos concluídos.
- Não foi demonstrado cadastro individual de todas as categorias editoriais (NE, CB, ATE, EA, MP, REF e GUIA) para todas as passagens.
- O modelo do Banco Mestre continua conceitual; implementação técnica e migração operacional permanecem pendentes.
- A fonte-mãe integral não foi comparada linha a linha com cada destino individual. SRC-006 continua restrito.
- A revisão contextual de privacidade/direitos e a validação das referências FileCite históricas permanecem pendentes.

## 7. Conclusão

O cotejo confirma que os principais destinos de governança, normas históricas, modelo conceitual, templates de estudo e textos canônicos dos Salmos 23 e 91 existem na `main`. Também confirma que os anexos SRC-001 a SRC-005 e SRC-007 a SRC-010 possuem representação individual, com graus diferentes de transcrição e cotejo; SRC-006 permanece restrito.

**A unificação documental ainda não está concluída.** A existência de destinos relacionados não comprova transposição integral de cada unidade, e os estudos TE/TD/FE ainda não estão completos para as passagens-piloto. Não houve alteração de texto bíblico, status editorial ou aprovação teológica nesta etapa.

## 8. Arquivos de referência

- `04_FONTES_E_PESQUISA/00_INVENTARIO/MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/MATRIZ_DECOMPOSICAO_UNIDADE_A_UNIDADE_BANCO_MESTRE_DERIVADO_ETAPA_2_2026-12-19.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/RELATORIO_COTEJO_BINARIO_SRC002_SRC004_SRC005_SRC008_SRC010_2026-12-19.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/RELATORIO_COTEJO_DOCX_SRC001_SRC003_SRC007_2026-12-19.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/RELATORIO_RECONCILIACAO_NORMAS_HISTORICAS_GUIA_E_TEXTOS_CANONICOS_2026-12-19.md`
