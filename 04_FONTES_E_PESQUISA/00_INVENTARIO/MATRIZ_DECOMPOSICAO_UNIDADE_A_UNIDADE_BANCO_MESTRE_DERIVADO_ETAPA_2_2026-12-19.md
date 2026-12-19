---
id: AUD-BM-DECOMP-002
tipo: matriz-complementar-de-decomposicao-por-linhas
fonte: BANCO_MESTRE_HISTORICO_SEM_SRC006_RASCUNHO_PARA_REVISAO.md
status: rascunho de auditoria documental; não certifica migração integral nem aprova conteúdo
data: 2026-12-19
versao: 0.1.0
---

# Matriz complementar de decomposição por linhas — Banco Mestre derivado

## 1. Objetivo

Esta matriz detalha a cópia derivada sem SRC-006, localizando cada seção central e cada anexo por intervalo de linhas. Complementa, sem substituir, a MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md.

O propósito é permitir a próxima conferência de origem e destino em unidades menores, sem tratar um documento relacionado como prova de transposição integral. Os destinos citados foram localizados na árvore atual da branch main; a existência de um destino não prova identidade textual nem equivalência integral.

## 2. Identificação da cópia derivada examinada

- Arquivo: BANCO_MESTRE_HISTORICO_SEM_SRC006_RASCUNHO_PARA_REVISAO.md
- Local de inspeção: arquivo de trabalho recebido no ambiente desta conversa.
- Tamanho: 83.789 bytes.
- Linhas: 1.603.
- SHA-256: 5a794da5cb2f762966d96dec3b4acda643bded8adc20d57076aeedebee4cb14b.
- Conteúdo: seções centrais 1–16 e anexos SRC-001 a SRC-005 e SRC-007 a SRC-010.
- SRC-006: o conteúdo integral não está presente; há somente um marcador de restrição nas linhas 1.162–1.172.
- Limite: esta matriz descreve a cópia derivada indicada. Não substitui a comparação byte a byte com a fonte-mãe histórica de 300.526 bytes, nem comprova que todo o conteúdo foi migrado para os destinos atuais.

## 3. Legenda de classificação

- **Representado:** existe documento atual relacionado ao assunto.
- **Conferido:** há cotejo documental registrado, limitado ao escopo descrito no relatório correspondente.
- **Parcial:** existe representação, mas a cobertura ou equivalência integral não foi demonstrada.
- **Histórico:** conteúdo preservado como registro de uma etapa anterior.
- **Superado:** afirmação ou orientação histórica não deve orientar a operação atual.
- **Pendente:** exige cotejo, decisão ou revisão adicional.
- **Restrito:** não publicar nem carregar integralmente nas Fontes GPT.
- **Não migrar como norma:** preservar a proveniência, mas não promover a unidade a regra vigente.

## 4. Decomposição das seções centrais

| Linhas da cópia derivada | Unidade | Conteúdo identificado | Destino atual localizado / relação | Estado e ação |
|---|---|---|---|---|
| 8–14 | 1. Finalidade e autoridade | Função do Banco Mestre, autoridade do GitHub, preservação de originais e regra contra aprovação automática. | 01_BANCO_MESTRE/README.md; 00_GOVERNANCA/GUIA_MESTRE_GPT_E_HISTORICO_HNK_MAV.md; decisões de governança. | **Representado.** Manter como fonte histórica; não duplicar a declaração de autoridade nem substituir documentos atuais. |
| 15–26 | 2. Princípios editoriais centrais | Fidelidade, imagens bíblicas, simplificação explicativa, atualização responsável, distinção entre texto e estudo e não duplicação. | 00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md; 00_GOVERNANCA/PLANO_MESTRE/PLANO_MESTRE_HNK_MAV.md. | **Representado.** Usar documentos controlados atuais; não presumir que cada frase histórica seja norma autônoma. |
| 27–34 | 3. Hierarquia metodológica dos estudos | Bíblia como fundamento, integração terapêutico-espiritual e NA como contribuição complementar quando pertinente. | Plano Mestre e Guia Mestre; regra TE/TD/FE em 00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md. | **Histórico com atualização posterior.** Não confundir essas dimensões de integração com os três modelos TE/TD/FE. |
| 35–53 | 4. Arquitetura de conteúdo | Tipos TB, NE, CB, ATE, EA, MP, REF, GUIA; níveis de publicação; orientação de palestra de até 20 minutos. | 05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md; 00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md. | **Parcialmente representado.** Preservar distinção entre tipo de conteúdo, modelo de estudo e formato de publicação. O limite de 20 minutos refere-se ao FE/palestra, não ao TE ou TD. |
| 54–63 | 5. Documentos normativos e status | Fotografia histórica dos estados do PDD, Documento Mestre, Manual e Banco Mestre. | 00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md; 00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md. | **Superado como quadro de status atual.** Usar o inventário vigente. PDD 2.0, Documento Mestre 2.0 e Manual 1.0 permanecem EM_REVISAO, conforme o status atual consultado. |
| 64–77 | 6. Registro principal da passagem | Campos conceituais de identificação e caracterização de uma passagem. | 05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md. | **Representado conceitualmente.** A existência do esquema não comprova implementação técnica nem cadastro de todos os registros. |
| 78–95 | 7. Registro individual de conteúdo | Campos de identidade, tipo, passagem, versão, status, fontes, autoria, aprovação e relações. | Mesmo esquema conceitual e Política de Status e Versões. | **Representado conceitualmente.** Validar campo a campo antes de qualquer implementação ou migração operacional. |
| 96–107 | 8. Identificadores | Padrão histórico sugerido com tipo, livro, capítulo, versículos e versão. | Decisão da Issue #36 / PR #37; 05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md. | **Decisão conceitual posterior prevalece.** Não reintroduzir o identificador versionado como chave permanente; preservar códigos antigos como legacy_id quando aplicável. |
| 108–119 | 9. Estados editoriais controlados | Vocabulário histórico de estados e regra de aprovação/publicação. | 00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md. | **Representado e atualizado.** Aplicar status por versão e com evidência individual; não inferir aprovação pela presença no repositório. |
| 120–122 | 10. Histórico e rastreabilidade | Registro de versão anterior/nova, autoria, data, motivo e aprovação. | Política de Status e Versões e esquema conceitual. | **Representado conceitualmente.** O preenchimento operacional por item permanece sujeito a verificação. |
| 123–129 | 11. Regras de fonte e evidência | Separação entre texto bíblico, interpretação, aplicação, hipótese, ciência, NA e opinião editorial. | Princípios Editoriais Consolidados; Plano Mestre; documentos de metodologia. | **Representado em princípio.** Exigir fonte específica para afirmações concretas; não tratar a regra geral como citação suficiente. |
| 130–139 | 12. Projeto-piloto: Salmo 91 | Identificação da passagem, resumo do material e pendências de texto, proteção, estudo e referências. | 01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/TEXTO_HNK_MAV_APROVADO.md; STATUS_E_AUDITORIA.md; AUDITORIA_E_RECUPERACAO_DO_ESTUDO_HISTORICO.md; NOTA_DE_STATUS_DA_CONSOLIDACAO.md. | **Representado, com status atualizado.** Texto dos vv. 1–16 aprovado individualmente; TE, TD, FE e comentários vinculados permanecem pendentes. Não importar a descrição histórica como status atual. |
| 140–142 | 13. Salmo 23 | Afirmação histórica de que a redação integral aprovada não havia sido localizada. | 01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO.md; TEXTO_HNK_MAV_APROVADO_HISTORICO.md; NOTA_DE_STATUS_DA_CONSOLIDACAO.md. | **Afirmação superada.** Texto canônico atual está aprovado. A nota histórica deve permanecer contextualizada; TE em revisão e TD/FE pendentes, conforme status atual. |
| 143–167 | 14. Estrutura recomendada do repositório | Árvore de diretórios proposta na consolidação inicial. | Árvore efetiva da main, README e Plano Mestre. | **Superado como instrução operacional.** Não recriar a árvore histórica; preservar somente como registro arquitetural. |
| 168–177 | 15. Regras para GitHub | Recomendação de repositório privado e regras de backup, revisão, versionamento e proteção de dados. | Decisão DEC-2026-12-18-001-GITHUB-COMO-FONTE-OFICIAL.md; Política de Backup e Continuidade; governança atual. | **Parcialmente superado.** A recomendação de repositório privado foi superada pela decisão posterior de repositório público. Salvaguardas de privacidade, direitos, backup e revisão continuam relevantes. |
| 178–186 | 16. Pendências da primeira consolidação | Lista de tarefas do momento em que a fonte foi redigida. | 00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md; matriz consolidada; Issues e relatórios atuais. | **Fotografia histórica.** Não usar como backlog atual sem reconciliação. Identidade/versionamento conceitual já resolvidos; outras pendências devem ser acompanhadas nos registros atuais. |

## 5. Decomposição dos anexos SRC

| Linhas da cópia derivada | Fonte | Unidade interna / conteúdo | Destino atual localizado | Estado e ação |
|---|---|---|---|---|
| 200–465 | SRC-001 | Texto do Salmo 91 (vv. 1–16), reflexão introdutória “Deus é nosso lugar seguro”, manuscrito “O esconderijo: onde encontrar segurança quando a vida nos ameaça?”, aplicações e material de palestra. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-001__BIBLIA_HNK_MAV_ESTUDO_SALMO_91.md; materiais atuais do Salmo 91. | **Fonte histórica representada.** DOCX original foi conferido byte a byte com o backup e os 130 parágrafos não vazios foram localizados no TXT extraído após normalização. Não promover o texto antigo nem o manuscrito a texto canônico/TE/TD/FE aprovado. Revisão de reaproveitamento permanece separada. |
| 466–512 | SRC-002 | Planejamento de reunião de 50 minutos, preparação da mensagem e aplicação ao Salmo 91; orientação de mensagem de até 20 minutos. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-002__Branch_ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt. | **Histórico/proposta.** Manter como fonte histórica. Relacionar os 20 minutos ao FE/apresentação oral, sem limitar TE ou TD. |
| 513–783 | SRC-003 | Documento Mestre de Estudos Bíblicos v1.0, quadros e estrutura metodológica histórica. | 04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md; Documento_Mestre_v1.0_QUADROS_COMPLEMENTARES.md. | **Fonte histórica representada.** DOCX original conferido byte a byte com o backup; 95 parágrafos não vazios foram localizados no TXT extraído. Cinco quadros de uma célula não estavam no TXT extraído e são representados na transcrição/quadros. A transcrição não reproduz o layout do DOCX. Não corrigir duplicação da Tabela 6 ou síntese editorial silenciosamente. |
| 784–850 | SRC-004 | Bases de integração do estudo HNK, aplicação ao Salmo 91 e regra fundamental. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-004__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt; metodologia atual. | **Proposta histórica.** Preservar; não promover como norma autônoma nem confundir bases de integração com TE/TD/FE. |
| 851–1161 | SRC-005 | Material de palestra do Salmo 91: orientações, manuscrito, introdução, quatro blocos expositivos, conclusão, oração, apoio ao palestrante, perguntas e avaliação editorial. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-005__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO_2.txt; 01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/AUDITORIA_E_RECUPERACAO_DO_ESTUDO_HISTORICO.md. | **Histórico/manuscrito.** TXT original e cópia na main foram restaurados byte a byte segundo a auditoria registrada. As referências FileCite históricas não foram revalidadas. Não classificar como TE, TD ou FE aprovado; revisar conteúdo e fontes antes de qualquer reutilização. |
| 1162–1172 | SRC-006 | Marcador de restrição e aviso de omissão; não contém o anexo integral. | 04_FONTES_E_PESQUISA/00_INVENTARIO/RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md; RECONCILIACAO_PRELIMINAR_SRC006_COM_DOCUMENTOS_ATUAIS_2026-12-19.md. | **Restrito.** O conteúdo integral do SRC-006 não está nesta cópia derivada. Não reconstituir nem publicar o anexo nesta matriz. |
| 1173–1316 | SRC-007 | PDD atualizado em 15/12/2026, transcrito como fonte histórica. | 04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md; 00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md. | **Fonte histórica conferida no escopo registrado.** DOCX original foi conferido byte a byte com o backup; 69 parágrafos não vazios localizados no TXT extraído após normalização. PDD 2.0 permanece EM_REVISAO; não confundir a fonte de 15/12 com a minuta posterior. |
| 1317–1426 | SRC-008 | Discussão sobre a imagem do esconderijo, compreensão da imagem, proposta para Salmo 91:1, proposta de atualização do PDD e princípio editorial. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-008__Reavaliar_o_esconderijo.txt; Princípios Editoriais Consolidados; documentos de governança. | **Discussão histórica.** Cópia na main restaurada byte a byte ao original segundo PR #75. Avaliar propostas conforme decisões posteriores; não tratar cada frase como decisão aprovada. |
| 1427–1514 | SRC-009 | Reavaliação de palavras, proposta para o versículo, regra para o PDD, princípio geral e proposta de decisão editorial. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-009__Reavaliar_o_esconderijo_2.txt; princípios e decisões atuais. | **Discussão/proposta histórica.** Cópia na main restaurada byte a byte ao original segundo PR #77. Não converter proposta em regra vigente sem evidência decisória posterior. |
| 1515–1603 | SRC-010 | Exemplo do Salmo 91:1, proposta de regra para o PDD, três pilares do projeto e frase orientadora. | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-010__Reavaliar_o_esconderijo_3.txt; princípios e decisões atuais. | **Discussão/proposta histórica.** Cópia na main restaurada byte a byte ao original segundo PR #77. Qualquer regra derivada precisa de vínculo com decisão formal vigente. |

## 6. Pontos de atenção por unidade

### 6.1 Seções centrais
1. As seções 1–5 são material de governança/editorial histórico. O destino atual deve prevalecer quando houver divergência.
2. As seções 6–10 são especificação conceitual. Não declarar implementação técnica concluída.
3. As seções 12–13 contêm afirmações históricas sobre Salmos 91 e 23 que precisam ser lidas à luz dos status atuais.
4. As seções 14–15 incluem estrutura e recomendação de privacidade já superadas em parte.
5. A seção 16 é uma lista histórica, não backlog atualizado.

### 6.2 Anexos SRC
1. SRC-001 e SRC-005 são materiais históricos ligados ao Salmo 91, com foco de aplicação que não deve ser generalizado automaticamente para o público da Bíblia.
2. SRC-003 e SRC-007 possuem cotejos estruturais de DOCX documentados; tais cotejos não certificam layout, paginação ou equivalência visual.
3. SRC-008 a SRC-010 registram discussões e propostas; sua presença no arquivo não comprova aprovação.
4. SRC-006 continua fora da cópia derivada e sob restrição específica.

## 7. Pendências objetivas após esta decomposição

| ID | Pendência | Evidência necessária para encerrar |
|---|---|---|
| P-01 | Cotejo da fonte-mãe de 300.526 bytes com cada destino | Comparação verificável por unidade, com diferenças e cobertura explícitas. |
| P-02 | Confirmar a cobertura exata dos anexos SRC-001 a SRC-010 dentro da fonte-mãe | Cotejo linha/unidade a unidade entre a fonte-mãe e os arquivos SRC individuais; não basta semelhança temática. |
| P-03 | Revisar SRC-001 e SRC-005 para eventual reutilização | Revisão bíblico-teológica, editorial, de fontes, direitos e adequação ao público geral. |
| P-04 | Confirmar o estado documental dos normativos | Evidência formal de aprovação para PDD 2.0, Documento Mestre 2.0 e Manual de Publicação 1.0. |
| P-05 | Rever referências históricas do SRC-005 | Identificar e validar os destinos originais; se indisponíveis, registrar como referência não revalidada. |
| P-06 | Revisão contextual de SRC-006 | Processo separado de privacidade, direitos e atribuição de falas; não coberto por esta matriz. |
| P-07 | Validar implementação do Banco Mestre | Especificação técnica, testes, migração de registros e auditoria de integridade; o esquema atual é conceitual. |

## 8. Relação com os documentos anteriores

Esta matriz é complementar e deve ser lida junto com:
- MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md — visão geral de cobertura e lacunas.
- PLANO_DE_DECOMPOSICAO_BANCO_MESTRE_COMPLETO.md — plano operacional de migração.
- RELATORIO_REVISAO_CONTEXTUAL_BANCO_MESTRE_DERIVADO_ETAPA_1_2026-12-19.md — revisão contextual inicial das seções centrais e dos anexos.
- RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md — restrição de SRC-006 e da fonte-mãe integral.
- RELATORIO_COTEJO_DOCX_SRC001_SRC003_SRC007_2026-12-19.md — escopo de conferência estrutural dos DOCX SRC-001, SRC-003 e SRC-007.

## 9. Conclusão de status

A decomposição por linhas está concluída para a cópia derivada identificada na seção 2. Isso **não** encerra a migração do Banco Mestre histórico, não certifica a cobertura integral dos 300.526 bytes da fonte-mãe, não aprova conteúdo editorial e não libera SRC-006. A próxima etapa deve ser o cotejo da fonte-mãe com os destinos por unidade e o fechamento documentado das pendências acima.
