# RECONCILIAÇÃO PRELIMINAR DO SRC-006 COM A BASE DOCUMENTAL ATUAL

**Projeto:** Bíblia HNK-MAV — ESPIRITUALIDADE LAZARO  
**Data:** 19/12/2026  
**Status:** RECONCILIAÇÃO PRELIMINAR — não valida autoria ou aprovação no histórico.  
**Fonte histórica:** SRC-006, DOCX de 474.333 bytes, SHA-256 `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af`.  
**Índice relacionado:** `INDICE_TEMATICO_PRELIMINAR_SRC006_2026-12-19.md`.

## 1. Objetivo e limites

Este documento confronta os principais temas e propostas identificados no SRC-006 com os documentos e decisões que hoje estão registrados na base do projeto. Seu objetivo é separar o que foi incorporado em minutas, o que recebeu formalização posterior, o que possui status editorial atual e o que permanece sem confirmação.

O SRC-006 não possui marcadores consistentes de autoria/fala. Por isso:

- não se atribuem parágrafos ao usuário ou ao assistente;
- não se considera uma expressão “APROVADO”, “SIGA” ou semelhante como evidência suficiente de aprovação;
- não se presume que uma proposta tenha sido aceita apenas porque reaparece em uma síntese posterior;
- a situação atual é determinada pelos documentos controlados e registros de decisão atuais, não pela ordem em que as frases aparecem no histórico.

O original SRC-006 e suas variantes permanecem restritos. Este documento não contém transcrição do histórico.

## 2. Documentos atuais utilizados no confronto

| Documento atual | Caminho | Status registrado |
|---|---|---|
| PDD 2.0 — minuta | `04_FONTES_E_PESQUISA/02_MINUTAS_E_DOCUMENTOS_EM_REVISAO/PDD_2.0_MINUTA.md` | EM_REVISAO; não substitui o PDD atualizado de 15/12/2026, preservado como fonte histórica aprovada. |
| Documento Mestre 2.0 — minuta | `04_FONTES_E_PESQUISA/02_MINUTAS_E_DOCUMENTOS_EM_REVISAO/DOCUMENTO_MESTRE_2.0_MINUTA.md` | EM_REVISAO; preserva a versão 1.0 como histórica aprovada em seu escopo original. |
| Manual de Publicação 1.0 — minuta | `04_FONTES_E_PESQUISA/02_MINUTAS_E_DOCUMENTOS_EM_REVISAO/MANUAL_DE_PUBLICACAO_1.0_MINUTA.md` | EM_REVISAO; não aprovado como norma de publicação. |
| Status dos documentos | `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md` | Registro atual de aprovação, revisão e pendências. |
| Esquema conceitual do Banco Mestre | `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md` | Modelo conceitual; implementação técnica e migração integral pendentes. |
| Guia Mestre GPT e Histórico | `00_GOVERNANCA/GUIA_MESTRE_GPT_E_HISTORICO_HNK_MAV.md` | Documento aprovado de orientação e continuidade; não substitui normas específicas ou arquivos canônicos. |

## 3. Matriz de reconciliação dos temas e propostas

| Tema no SRC-006 | Evidência atual localizada | Classificação atual | Tratamento correto |
|---|---|---|---|
| Bíblia HNK-MAV como camada bíblica principal e estudos como camada complementar | PDD 2.0, Documento Mestre 2.0 e Manual 1.0 descrevem a separação entre texto bíblico e conteúdo de estudo. | Representado em minutas EM_REVISAO e na arquitetura de projeto. | Não tratar a minuta como norma aprovada; preservar a separação conceitual e aguardar aprovação formal dos documentos normativos. |
| Preservação das imagens bíblicas | PDD 2.0, seção 3.2, e seção 10, com aprendizados dos Salmos 23 e 91. | Representado em minuta EM_REVISAO; há princípios editoriais anteriores no projeto. | Aplicar somente conforme a versão normativa vigente e decisões específicas já aprovadas para cada passagem. |
| Familiaridade com a linguagem das Escrituras | PDD 2.0, seção 3.3. | Representado em minuta EM_REVISAO. | Não confundir familiaridade bíblica com reprodução obrigatória de formas arcaicas; a redação exige avaliação contextual. |
| Acessibilidade e compreensão imediata | PDD 2.0, seção 3.4, e regras complementares de adaptação. | Representado em minuta EM_REVISAO. | Manter como critério de revisão, sem eliminar palavras ou imagens essenciais. |
| Extensão explicativa e lugar da explicação | PDD 2.0, seções 4–6. | Representado em minuta EM_REVISAO. | Decidir por passagem se a explicação cabe no versículo, em nota ou no estudo; não converter proposta histórica em regra isolada. |
| Público geral, não restrito à recuperação | PDD 2.0, seção 1; Documento Mestre 2.0, seção 1; Guia Mestre. | Diretriz refletida na documentação atual; minutas específicas permanecem EM_REVISAO. | Não pressupor que todo leitor esteja em recuperação ou participe de NA. |
| Bíblia, abordagem terapêutica e NA | Documento Mestre 2.0, seção 4, distingue fundamento bíblico, contribuição específica de NA e abordagem terapêutica multidisciplinar. | Estrutura metodológica presente em minuta EM_REVISAO; a governança atual exige Bíblia como fundamento e contribuições complementares sem confusão de autoridades. | Manter a Bíblia como fundamento; usar conhecimentos terapêuticos com fontes verificáveis e NA quando pertinente, sem atribuir à irmandade interpretações não autorizadas. |
| Três modelos TE, TD e FE por passagem | Documento Mestre 2.0, seção 3; STATUS_DOS_DOCUMENTOS.md e Guia Mestre. | Regra atual do projeto, registrada na governança; a minuta 2.0 que a desenvolve permanece EM_REVISAO. | TE é o estudo matriz; TD e FE derivam dele. Cada modelo é registro próprio com versão e status. Não confundir esses modelos com os antigos níveis de publicação do SRC-006. |
| Antigos níveis “comentário”, “estudo ampliado” e “manuscrito do palestrante” | O SRC-006 usa essa arquitetura em blocos iniciais; documentos atuais distinguem tipo de conteúdo e modelo de estudo. | Taxonomia histórica não equivalente diretamente a TE/TD/FE. | Não fazer conversão automática um-para-um. Aplicar a separação formal entre `content_type` e `study_model` aprovada conceitualmente na PR #37. |
| Publicação impressa e aplicativo | Manual de Publicação 1.0, seções 2, 5 e 9; decisões sobre GitHub como fonte oficial. | Representado em minuta EM_REVISAO; GitHub como fonte oficial é decisão formal posterior. | O aplicativo e a impressão são camadas de apresentação; não podem alterar silenciosamente o conteúdo aprovado. A minuta do Manual aguarda aprovação. |
| Banco Mestre, identificadores e versionamento | Esquema conceitual atual e decisão da PR #37: `content_id` permanente, `version` independente, `legacy_id`, `content_type` separado de `study_model`. | Decisão conceitual aprovada; implementação técnica e migração integral pendentes. | Preservar identificadores históricos e aplicar o modelo em migração controlada. Não declarar banco técnico implementado. |
| Salmo 23 — redação bíblica | STATUS_DOS_DOCUMENTOS.md registra texto aprovado e consolidado; há TE em EM_REVISAO e TD/FE pendentes. | Texto bíblico APROVADO; estudo não aprovado. | Usar o arquivo canônico e seu registro atual. Não usar a transcrição histórica do SRC-006 como substituta. |
| Salmo 91 — redação bíblica | STATUS_DOS_DOCUMENTOS.md registra texto integral consolidado e aprovação individual dos vv. 1–16; estudos e comentários permanecem pendentes. | Texto bíblico APROVADO; estudos não aprovados. | Usar os arquivos canônicos do Salmo 91. O estudo histórico do SRC-006 não altera o status dos estudos atuais. |
| Propostas específicas sobre misericórdia, “prepara”, “unge”, vara e cajado e outras imagens do Salmo 23 | PDD 2.0 registra aprendizados editoriais; STATUS_DOS_DOCUMENTOS.md registra o texto do Salmo 23 aprovado. | O texto está aprovado, mas a presença de cada formulação específica deve ser confirmada diretamente no arquivo canônico; o histórico isolado não comprova quais propostas entraram na redação final. | Qualquer nova alteração exige cotejo com a redação canônica e justificativa editorial. A explicação de misericórdia aprovada vale para a ocorrência registrada, não esgota o conceito bíblico. |
| Aprovações e comandos dentro do histórico | O DOCX não possui marcadores confiáveis de papéis de fala; contém expressões de aprovação também em exemplos, regras e propostas. | Não verificável a partir do SRC-006 isoladamente. | Não promover frases ou versões a APROVADO sem evidência externa rastreável. Usar os registros formais atuais. |

## 4. Diferenças entre os níveis de certeza

Para evitar que a reconciliação produza falsa segurança, os resultados são separados em quatro classes:

1. **Formalizado por decisão posterior:** modelo conceitual de identidade e versionamento, com separação entre `content_type` e `study_model` (PR #37).
2. **Status atual registrado:** textos bíblicos dos Salmos 23 e 91 aprovados; estudos TE/TD/FE têm seus próprios status e pendências (STATUS_DOS_DOCUMENTOS.md).
3. **Representado em minuta ainda em revisão:** PDD 2.0, Documento Mestre 2.0 e Manual de Publicação 1.0. A presença de conteúdo no repositório ou merge de PR não os aprova.
4. **Não validável pelo SRC-006:** autoria de falas, sequência exata das interações, aprovação de cada proposta e intenção por trás de trechos sem identificação.

## 5. Pendências para fechar a reconciliação

- Recuperar, se disponível, a exportação original da conversa com marcadores de papéis e metadados; não presumir que o DOCX atual permita isso.
- Confrontar cada decisão candidata com o registro formal correspondente e apontar o documento, seção ou PR que a sustenta.
- Identificar propostas históricas superadas e manter referência ao motivo e à decisão posterior, sem apagar o registro de origem.
- Fazer revisão humana contextual de privacidade, direitos autorais, dados pessoais e conteúdo de terceiros antes de produzir uma versão saneada do histórico.
- Manter DOCX, TXT extraído, Markdown adicional e extração no Banco Mestre como variantes distintas até que a relação integral entre elas seja esclarecida.

## 6. Conclusão

O SRC-006 contém material valioso para compreender a evolução do projeto, mas não oferece base segura para atribuir autoria ou validar sozinho as aprovações registradas em suas páginas. Parte relevante de seus temas foi incorporada em minutas e decisões posteriores; outras estruturas foram atualizadas ou substituídas. O estado atual deve ser lido nos documentos de governança e nos registros canônicos.

**Conclusão de status:** SRC-006 permanece RESTRITO. Esta reconciliação é preliminar e não libera o original, não aprova minutas e não conclui a unificação das fontes.
