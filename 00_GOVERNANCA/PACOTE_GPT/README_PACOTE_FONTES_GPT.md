# Pacote de fontes GPT — Bíblia de Estudos HNK-MAV

**Versão do pacote:** 0.1.2  
**Data:** 20/12/2026  
**Status:** EM_REVISAO — aguarda aprovação do responsável.  
**Fonte oficial:** GitHub, branch main após merge da PR correspondente.

## 1. Arquivo consolidado para upload

**Arquivo principal recomendado para as Fontes do GPT:**

- PACOTE_COMPLETO_ESTUDOS_HNK_MAV_PARA_FONTES_GPT.md

Ele reúne instruções operacionais, especificação detalhada TE/TD/FE, os três templates e checklist. Se preferir fontes separadas, use os arquivos indicados na seção 2.

## 2. Fontes canônicas individuais

| Ordem | Arquivo | Finalidade |
|---|---|---|
| 1 | GUIA_OPERACIONAL_GPT_ESTUDOS_HNK_MAV.md | Regras de comportamento e estado atual do projeto. |
| 2 | 02_ESTUDOS/ESPECIFICACAO_OPERACIONAL_TE_TD_FE.md | Especificação detalhada dos três modelos e do fluxo. |
| 3 | 02_ESTUDOS/TEMPLATE_TE.md | Estrutura do estudo matriz. |
| 4 | 02_ESTUDOS/TEMPLATE_TD.md | Estrutura do estudo devocional. |
| 5 | 02_ESTUDOS/TEMPLATE_FE.md | Estrutura da pregação oficial para público geral, derivada do TD. |
| 6 | 02_ESTUDOS/TEMPLATE_FE_NA.md | Estrutura da pregação contextualizada para clínicas e recuperação. |
| 7 | 02_ESTUDOS/CHECKLIST_PRODUCAO_REVISAO_APROVACAO.md | Critérios de revisão e aprovação. |

## 3. Documentos de governança complementares

Recomenda-se manter também nas Fontes do GPT:
- 00_GOVERNANCA/GUIA_MESTRE_GPT_E_HISTORICO_HNK_MAV.md
- 00_GOVERNANCA/DECISOES/DEC-2026-12-19-003-OBRIGATORIEDADE-TE-TD-FE-POR-PASSAGEM.md
- 00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md
- 04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md
- 04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md

PDD de 15/12/2026 e Documento Mestre v1.0 são fontes históricas aprovadas em seus escopos originais; a vigência consolidada do PDD permanece em revisão. Aplicar diretrizes não conflitantes com decisões posteriores e sinalizar divergências. Não confundir o foco histórico em recuperação com o público geral atual nem as três bases de integração antigas com os três modelos TE/TD/FE.

Para iniciar estudos de uma passagem, adicionar também o texto HNK-MAV canônico e a nota de status daquela passagem. Exemplos:
- 01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO.md
- 01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/NOTA_DE_STATUS_DA_CONSOLIDACAO.md
- 01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/TEXTO_HNK_MAV_APROVADO.md
- 01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/NOTA_DE_STATUS_DA_CONSOLIDACAO.md
- 01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/AUDITORIA_E_RECUPERACAO_DO_ESTUDO_HISTORICO.md

## 4. Fontes que NÃO podem ser carregadas integralmente

- SRC-006: histórico de conversas integral, DOCX, Markdown e extrações.
- BANCO_MESTRE_COMPLETO_INICIAL.md: incorpora o SRC-006 integralmente.
- Qualquer cópia ou pacote que contenha conteúdo restrito, dados pessoais ou material de terceiros sem revisão e liberação.

O levantamento exploratório do Salmo 23 reclassificado como não oficial não deve ser usado como TE, nem como fundamento de TD/FE. Pode permanecer no repositório como fonte histórica, mas não é necessário carregá-lo nas Fontes do GPT.

## 5. Estado de produção que o GPT deve repetir corretamente

Nenhum TE oficial foi iniciado para qualquer passagem.

| Passagem | Texto bíblico | TE | TD | FE |
|---|---|---|---|---|
| Salmo 23 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO |
| Salmo 91 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO |

O estudo histórico do Salmo 91 pertence ao formato antigo. O material exploratório anterior do Salmo 23 foi reclassificado como fonte não oficial. Nenhum deles é TE oficial.

## 6. Sequência de ativação

1. Revisar e aprovar formalmente a especificação operacional e os templates.
2. Atualizar este pacote para a versão aprovada.
3. Fazer upload do arquivo consolidado ou das fontes separadas nas Fontes do GPT.
4. Atualizar as instruções do GPT com as regras curtas do Guia Operacional.
5. Confirmar que o GPT recupera corretamente os status e não confunde materiais históricos com estudos oficiais.
6. Somente então iniciar o primeiro TE oficial, conforme escolha do responsável.

**Nota:** a publicação no GitHub não carrega automaticamente arquivos nas Fontes do GPT. O upload e a atualização das instruções do GPT precisam ser realizados pelo responsável na interface de configuração do GPT.


## 7. Segmentação das modalidades de pregação — DEC-2026-12-20-005

O FE oficial é a versão do TD voltada à pregação para o público geral, com teor devocional-profético-pastoral. O FE-NA é uma modalidade própria para clínicas e contextos de recuperação, com uso contextualizado da terminologia e dos princípios de NA/12 Passos quando pertinentes. Ambos têm limite de 20 minutos, TE aprovado como fundamento obrigatório e aprovação independente. O FE oficial deriva diretamente do TD aprovado; o FE-NA tem desenvolvimento contextual próprio e utiliza literatura oficial de NA efetivamente consultada. Preservar “Deus” no texto e na interpretação bíblica; “Poder Superior” é usado no diálogo com a linguagem de NA, sem substituição mecânica.

**Atenção:** o pacote continua EM_REVISAO até aprovação integral. A aprovação da DEC-2026-12-20-005 não aprova automaticamente todos os templates e a especificação operacional, nem inicia estudos.
