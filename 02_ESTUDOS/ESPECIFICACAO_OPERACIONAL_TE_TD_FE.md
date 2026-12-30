---
id: SPEC-ESTUDOS-HNK-001
tipo: especificacao-operacional-dos-modelos-de-estudo
versao: 0.1.3
data: 2026-12-30
status: APROVADO — aprovação explícita do responsável em 2026-12-20 (AS)
aplica-se-a: todas as passagens bíblicas da Bíblia HNK-MAV
decisao-estrutural: DEC-2026-12-19-003
---

# Especificação operacional dos estudos bíblicos HNK-MAV — TE, TD e FE

## 1. Finalidade e situação

Este documento transforma a arquitetura aprovada na DEC-2026-12-19-003 em instruções operacionais, modelos de arquivo, critérios de pesquisa, revisão e aprovação. É um pacote de trabalho para uso no repositório e como fonte de conhecimento do GPT.

**Status desta versão:** APROVADO pelo responsável em 2026-12-20 (AS), após revisão consolidada do pacote operacional. A aprovação normativa não substitui a aprovação individual de cada estudo, não inicia automaticamente qualquer passagem e não concede direitos de reprodução ou distribuição externa.

## 2. Correção de estado metodológico — regra obrigatória

Na data desta versão, **nenhum Estudo Teológico-Espiritual (TE) oficial foi iniciado ou concluído para qualquer passagem bíblica**.

- O estudo existente do Salmo 91 foi elaborado no formato antigo, anterior à arquitetura atual TE/TD/FE. É fonte histórica de pesquisa e exposição; não é TE oficial.
- O material de pesquisa e exposição anteriormente nomeado como “Estudo Teológico-Espiritual” do Salmo 23 não constitui TE oficial. Foi reclassificado como levantamento exploratório preliminar, não oficial, e não pode ser tratado como primeira versão do TE.
- Salmos 23 e 91 possuem textos bíblicos aprovados. A aprovação do texto não significa que os estudos tenham começado.
- Para todas as passagens, o estado dos três modelos é **NÃO_INICIADO**, salvo registro posterior, individual e verificável de produção formal.

É vedado ao GPT inferir que um TE começou porque existe um documento com esse título, uma auditoria, uma exposição histórica, um manuscrito de palestra ou material linguístico exploratório.

## 3. Arquitetura obrigatória

Cada passagem deverá possuir três modelos-base, com registros editoriais distintos:

| Modelo | Finalidade | Relação normativa |
|---|---|---|
| TE — Teológico-Espiritual | Matriz exegética, textual, histórica, literária e teológica. | Fundamento dos modelos derivados; deve ser aprovado antes do início de TD, FE oficial ou FE-NA. |
| TD — Terapêutico-Devocional | Leitura individual, reflexão e aplicação espiritual responsável. | Deriva diretamente do TE aprovado. |
| FE — Focado para Espiritualidade (oficial) | Manuscrito devocional-profético-pastoral de apoio ao pregador para mensagem de até 20 minutos, destinado ao público geral. | Deriva diretamente do TD aprovado e mantém vínculo explícito com o TE aprovado. |

A cadeia normativa dos modelos-base é **TE → TD → FE oficial**. A FE oficial não deriva diretamente da TE: sua matriz devocional imediata é a TD validada. A ligação com a TE deve permanecer explícita nos metadados e na proveniência da FE.

Além dos três modelos-base, poderá existir a modalidade contextual opcional **FE-NA**, destinada prioritariamente a clínicas e ambientes de recuperação. A FE-NA deriva da TE aprovada e pode dialogar com a TD, mas possui desenvolvimento, fontes, content_id, versão, status e aprovação próprios. Não constitui um quarto modelo-base e não substitui a FE oficial.

Um modelo não substitui outro. Os registros não devem repetir integralmente o mesmo conteúdo. Cada modelo/modalidade possui content_id, versão, autoria/responsável, fontes, status e evidência de aprovação próprios. A passagem só estará completa no eixo dos três modelos-base quando TE, TD e FE oficial estiverem concluídos e aprovados; a FE-NA deve ter seu estado registrado separadamente quando aplicável.

## 4. Princípios comuns

1. O texto bíblico HNK-MAV aprovado é a base; não o alterar durante a produção do estudo.
2. Distinguir sempre: **texto bíblico**, **evidência textual**, **observação linguística**, **contexto**, **interpretação**, **síntese teológica**, **aplicação** e **opinião editorial**.
3. Não apresentar hipótese como fato nem aplicação como sentido lexical do original.
4. Preservar profundidade, imagens, promessas e força do texto.
5. Usar português brasileiro natural, claro e acessível, sem infantilizar.
6. O público é geral. Não presumir dependência química, participação em NA ou experiência religiosa específica.
7. Bíblia é fundamento espiritual; conhecimentos terapêuticos e NA são contribuições complementares, quando pertinentes.
8. Não inventar fontes, edições, páginas, citações, dados históricos, variantes ou consultas.
9. Registrar fontes efetivamente examinadas, com edição, localização e contribuição.
10. Não usar AMP ou Peshitta como autoridade automática. O Texto Massorético, os testemunhos antigos, a Septuaginta, a Peshitta siríaca e o texto grego do Novo Testamento devem ser considerados conforme a passagem e a pergunta textual; não presumir que todos sejam igualmente pertinentes em toda passagem. A AMP deve ser reconhecida como tradução interpretativa.
11. Não prometer cura, imunidade ao sofrimento, riqueza, ausência de recaída ou resultados que o texto não garante.
12. Não diagnosticar, prescrever tratamento nem substituir acompanhamento profissional.
13. Preservar decisões editoriais aprovadas e registrar divergências sem harmonização silenciosa.
14. Arquivo existente, revisão por GPT ou merge de PR não equivalem a aprovação.

## 5. TE — Teológico-Espiritual

### 5.1. Função
Estudo matriz e fundamento dos demais. Investiga o que a passagem comunica em seu contexto original e canônico, com profundidade textual, linguística, histórica, literária e teológica. Não é devocional ampliado nem palestra.

### 5.2. Estrutura obrigatória
1. **Identificação e metadados:** livro, passagem, título, content_id, versão, data, responsável, status, texto-base e proveniência.
2. **Texto HNK-MAV aprovado:** transcrição exata do arquivo canônico ou referência inequívoca; não reescrever.
3. **Delimitação:** unidade literária, limites e contexto imediato.
4. **Contexto histórico e cultural:** cenário, instituições, práticas e dados sustentáveis; indicar incertezas.
5. **Contexto literário:** gênero, estrutura, paralelismo, progressão, vozes, imagens e recursos.
6. **Contexto canônico:** relações intertextuais; distinguir alusões prováveis, ecos possíveis e conexões temáticas.
7. **Texto original e testemunhos:** hebraico, aramaico e/ou grego conforme a passagem; testemunhos antigos e variantes relevantes.
8. **Análise lexical e gramatical:** forma original, transliteração, morfologia quando necessária, campo semântico, sintaxe, uso contextual e limites de equivalência. Evitar falácia etimológica.
9. **Comparação de traduções:** AMP, Peshitta e versões pertinentes, com edição/localização identificadas e diferenças explicadas.
10. **Exposição por versículo ou unidade:** observações textuais, explicação contextual, interpretação e questões em aberto.
11. **Síntese teológica:** afirmações centrais e temas sustentados pela passagem.
12. **O que o texto afirma e não afirma:** limites contra leituras excessivas, promessas indevidas e aplicações anacrônicas.
13. **Aplicações possíveis:** somente depois da exegese e identificadas como aplicações contemporâneas.
14. **Síntese conclusiva:** mensagem central e contribuição da passagem.
15. **Registro de fontes:** bibliografia e mapa de afirmações/fontes.
16. **Pendências:** questões linguísticas, textuais, históricas, teológicas, bibliográficas e de direitos.

### 5.3. Critérios de qualidade
- Cada afirmação técnica deve ser rastreável a uma fonte consultada.
- Informar quando fonte primária ou edição não foi consultada diretamente.
- Distinguir consenso acadêmico, posição frequente, hipótese e leitura minoritária.
- Não preencher lacunas com especulação.
- A síntese teológica não pode ultrapassar a evidência exegética.
- O TE só fundamenta TD/FE depois de revisão e validação formal registradas.

## 6. TD — Terapêutico-Devocional

### 6.1. Função
Estudo oficial para leitura individual, reflexão, oração e aplicação espiritual. Acessível e acolhedor, sem reduzir o texto bíblico a ferramenta terapêutica.

### 6.2. Pré-requisito
Não iniciar TD antes de existir TE validado para a mesma passagem. O TD deve apontar a versão exata do TE que fundamenta suas explicações.

### 6.3. Estrutura obrigatória
1. Identificação, título e referência bíblica.
2. Texto HNK-MAV aprovado.
3. Mensagem central em linguagem acessível.
4. Explicação bíblica e das imagens, fiel ao TE.
5. Reflexão espiritual e devocional.
6. Relação possível com emoções, escolhas, vínculos, sofrimento, esperança e vida cotidiana, sem diagnóstico.
7. Contribuição terapêutica somente quando pertinente, com fonte confiável e limites.
8. Conexão com recuperação/NA apenas quando pertinente e conferida em literatura oficial.
9. Aplicação pessoal realista.
10. Perguntas para reflexão que não exijam exposição íntima.
11. Exercício ou atitude prática possível, sem prescrição clínica.
12. Oração, quando apropriada.
13. Mensagem para guardar.
14. Fontes essenciais e referência ao TE utilizado.

Não diagnosticar, prometer cura, culpabilizar sofrimento ou recaída, recomendar interrupção de tratamento ou substituir orientação profissional. Não presumir que o leitor esteja em recuperação ou participe de NA.

## 7. FE — Focado para Espiritualidade

### 7.1. Função
Manuscrito de apoio ao pregador, líder ou palestrante para mensagem de até **20 minutos**. Deve ser utilizável por outra pessoa sem depender de improviso ou domínio prévio de toda a pesquisa.

### 7.2. Pré-requisito da FE oficial
Não iniciar a FE oficial antes de existirem TE e TD validados e aprovados para a mesma passagem. A FE oficial deve apontar a versão exata da TD da qual deriva e manter referência explícita à versão aprovada da TE. A dependência imediata é TD; a TE permanece como fundamento teológico de linhagem.

### 7.3. Estrutura obrigatória
1. Título, passagem e tema.
2. Objetivo da mensagem.
3. Mensagem central em uma frase.
4. Tempo estimado e distribuição por bloco.
5. Introdução breve e natural.
6. Dois ou três pontos expositivos ligados ao fluxo da passagem.
7. Explicação bíblica suficiente para não transformar a palestra em opinião.
8. Ilustração apenas quando esclarece o texto; identificá-la como ilustração.
9. Aplicação prática, pastoral e segura.
10. Conclusão que retome a mensagem central.
11. Pergunta para reflexão ou convite responsável.
12. Oração, quando apropriada.
13. Orientações ao apresentador e fontes essenciais.

O tempo total da mensagem não pode ultrapassar 20 minutos. A pesquisa e o TE não têm esse limite.

### 7.4. FE-NA — modalidade contextual opcional

A FE-NA não substitui a FE oficial e não é obrigatória como quarto modelo-base. Quando o contexto de recuperação justificar sua produção, deverá possuir registro editorial independente e seguir estas regras:

1. Pré-requisito: TE aprovado para a passagem; a TD pode ser consultada como diálogo devocional complementar, sem transformar a FE-NA em derivação obrigatória da FE oficial.
2. Público prioritário: pessoas em clínicas de recuperação e ambientes relacionados, sem presumir diagnóstico, trajetória ou participação em NA.
3. Princípios e terminologia de NA/12 Passos somente quando pertinentes e conferidos em literatura oficial efetivamente consultada.
4. Preservar Deus ao citar e interpretar o texto bíblico. “Poder Superior” pode aparecer ao dialogar com a linguagem própria de NA, sem substituição mecânica nem equivalência teológica universal.
5. Distinguir afirmações bíblicas, princípios de NA, contribuições terapêuticas e aplicações do apresentador.
6. Não falar em nome de NA, não transformar a palestra em reunião oficial e não atribuir à irmandade posições não verificadas.
7. Duração máxima de 20 minutos; não diagnosticar, prescrever ou prometer cura, nem substituir tratamento ou acompanhamento profissional.
8. Manter content_id, versão, fontes, status, template e aprovação próprios.

## 8. Fontes e rastreabilidade

Para cada fonte utilizada, registrar: identificador; autor/entidade; título; edição/versão e ano; idioma; página/seção/versículo/localização; URL/DOI/identificador; data de consulta; afirmação sustentada; limitações e direitos/licença.

Categorias: texto bíblico primário, testemunho textual, tradução, léxico/gramática, comentário acadêmico, fonte histórica, fonte científica/clínica, literatura oficial de NA e material interno do projeto.

AMP, Peshitta siríaca, *Quem se Importa Comigo?* e materiais Vida do Pai devem ser registrados conforme consulta real, com título/autor ou entidade, edição/versão, ano, idioma, página/seção/localização, data de consulta, contribuição específica e situação de direitos/licença. Para línguas bíblicas, identificar a edição crítica ou edição-base efetivamente utilizada e a localização do texto. Não declarar leitura ou cotejo que não ocorreu. A obra *Quem se Importa Comigo?* e os materiais Vida do Pai podem contribuir para comunicação, formação e aplicação espiritual, mas não substituem análise textual bíblica nem fontes acadêmicas específicas. Fontes internas de aplicação não substituem fontes exegéticas.

## 9. Fluxo obrigatório de produção

1. Identificar passagem, texto canônico, status, decisões editoriais e pendências.
2. Definir perguntas exegéticas e plano de fontes.
3. Desenvolver TE e registrar lacunas e incertezas.
4. Revisar fontes, exegese, limites e fidelidade ao texto aprovado.
5. Submeter TE à aprovação explícita; registrar versão e evidência.
6. Somente após aprovação do TE, elaborar TD.
7. Somente após aprovação da TD, elaborar a FE oficial, apontando a versão exata da TD e mantendo a linhagem explícita da TE; testar duração de até 20 minutos.
8. Quando aplicável, elaborar FE-NA a partir da TE aprovada, com fontes oficiais de NA efetivamente consultadas; registrar eventual diálogo com TD e testar duração de até 20 minutos.
9. Fazer revisão cruzada entre texto, TE, TD, FE oficial e, quando existente, FE-NA.
10. Registrar aprovação individual de cada modelo e modalidade.
11. Publicar somente itens APROVADOS; PUBLICADO requer edição/plataforma identificada.

## 10. Estados e critérios de status

| Status | Uso |
|---|---|
| NÃO_INICIADO | Não há produção formal do modelo. |
| RASCUNHO | Estrutura ou conteúdo inicial em elaboração. |
| EM_REVISAO | Existe versão identificada submetida a revisão. |
| AGUARDANDO_APROVACAO | Revisão concluída e submetida ao responsável. |
| APROVADO | Aprovação explícita registrada para aquela versão. |
| PUBLICADO | Liberado em edição/plataforma identificada. |
| EM_ATUALIZACAO | Conteúdo aprovado em revisão controlada. |
| SUBSTITUIDO | Versão substituída, preservada para histórico. |
| ARQUIVADO | Retirado do fluxo ativo, com motivo registrado. |

Pesquisa preliminar, manuscrito antigo, auditoria ou template parcialmente preenchido não alteram NÃO_INICIADO para RASCUNHO de um modelo oficial sem declaração formal de início e identificação do registro.

## 11. Situação inicial confirmada das passagens-piloto

| Passagem | Texto bíblico | TE | TD | FE oficial | FE-NA | Material histórico |
|---|---|---|---|---|---|---|
| Salmo 23 | APROVADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO | Estudo-base histórico e levantamento exploratório preliminar não oficial. |
| Salmo 91 | APROVADO (vv. 1–16) | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO | NÃO_INICIADO | Estudo e manuscrito anteriores no formato antigo; fontes para pesquisa futura. |

## 12. Critério de início de um estudo oficial

Antes de declarar iniciado o TE de uma passagem, devem existir: texto canônico confirmado; registro editorial próprio com content_id; versão e status RASCUNHO ou EM_REVISAO; pergunta/objetivo de pesquisa; plano de fontes; template TE aplicado; proveniência do material histórico consultado; declaração de que o conteúdo não altera o texto bíblico aprovado.

Sem esses elementos, o GPT deve dizer que o estudo oficial ainda não começou.

## 13. Relação com documentos normativos

- DEC-2026-12-19-003: autoridade para obrigatoriedade dos três modelos por passagem.
- Guia Mestre GPT e Histórico HNK-MAV: orientação central de identidade, hierarquia e operação.
- PDD de 15/12/2026: fonte editorial histórica aprovada para adaptação bíblica; minutas posteriores não devem ser tratadas como aprovadas.
- Documento Mestre de Estudos v1.0: fonte histórica aprovada em seu escopo; não confundir suas três bases de integração com os três modelos TE/TD/FE.
- Esta especificação operacional detalha os modelos e foi aprovada formalmente em 2026-12-20, conforme DEC-2026-12-20-006.
- SRC-006 permanece restrito; não carregar o histórico integral nem o Banco Mestre integral que o incorpora nas Fontes GPT.

## 14. Histórico de correção

Esta especificação registra a correção de estado comunicada pelo responsável em 20/12/2026: nenhum TE oficial foi iniciado para qualquer passagem. Qualquer registro anterior que descreva o material preliminar do Salmo 23 como “minuta TE em revisão” fica retificado. O conteúdo exploratório é preservado, mas não ocupa o lugar do TE oficial.


---

## Aditivo normativo — DEC-2026-12-20-005 (20/12/2026)

A decisão aprovada DEC-2026-12-20-005 complementa a arquitetura descrita nesta especificação. Permanecem três modelos-base obrigatórios por passagem: TE, TD e FE. O FE possui duas modalidades de pregação, com registros e aprovações independentes:

- **FE oficial:** versão do TD voltada à pregação para o público geral, com teor devocional-profético-pastoral. Deriva diretamente do TD aprovado e mantém vínculo com o TE aprovado. “Profético” significa proclamação/exortação fundamentada nas Escrituras, não previsão ou revelação particular.
- **FE-NA:** modalidade contextual para pregação em clínicas e ambientes de recuperação. Deriva do TE aprovado e pode dialogar com o TD, mas tem desenvolvimento próprio. Integra terminologia e princípios de NA/12 Passos somente quando pertinentes e conferidos em literatura oficial.

O FE oficial e o FE-NA têm content_id, versão, status, fontes, template e aprovação próprios. Ambos têm duração máxima de 20 minutos. A passagem não estará completa no eixo de pregação enquanto as modalidades previstas e aplicáveis não tiverem status registrado; FE-NA é uma modalidade adicional por contexto, não substitui o FE oficial.

**Uso de “Deus” e “Poder Superior”:** preservar Deus ao citar e interpretar o texto bíblico. “Poder Superior” pode ser usado ao dialogar com a linguagem própria de NA, sem substituição mecânica no texto bíblico e sem afirmar equivalência universal entre os termos. Não atribuir a NA posições não verificadas em literatura oficial.

À época da inclusão deste aditivo, a especificação e os templates mantinham seus status documentais anteriores. Posteriormente, a especificação v0.1.2 foi aprovada pela DEC-2026-12-20-006. Os templates continuam identificados como artefatos-modelo (status TEMPLATE); isso não aprova estudos instanciados.

## 15. Histórico da revisão operacional 0.1.2 — minuta inicial EM_REVISAO

Em 20/12/2026, após revisão de consistência com a DEC-2026-12-20-005, foram propostas e incorporadas nesta minuta as seguintes correções: (a) cadeia TE → TD → FE oficial; (b) pré-requisito de TD aprovada para início da FE oficial; (c) FE-NA como modalidade contextual opcional, derivada da TE e com registro próprio; (d) atualização do fluxo de produção e da tabela de estado das passagens-piloto; (e) distinção entre aprovação dos modelos-base e aprovação da modalidade contextual. Naquele momento, a versão permanecia **EM_REVISAO** e aguardava validação editorial explícita do responsável. A aprovação posterior foi registrada na DEC-2026-12-20-006. A revisão não inicia estudos, não altera textos bíblicos aprovados e não declara templates/checklists independentes como atualizados sem identificação e revisão de seus arquivos próprios.


## 16. Aprovação normativa — DEC-2026-12-20-006

Em 2026-12-20, o responsável aprovou explicitamente o pacote operacional consolidado (resposta **AS**), incluindo a especificação v0.1.2 e as decisões de harmonização documental registradas na revisão consolidada REV-PACOTE-ESTUDOS-HNK-001.

Aprovações e limites:
- FE-NA permanece modalidade contextual opcional. Seu registro usa `study_model: FOCADO_ESPIRITUALIDADE`, `delivery_context: NA_RECOVERY` e `content_variant: FE-NA`.
- `status: TEMPLATE` descreve o artefato-modelo, não um estudo instanciado nem aprovação editorial. Cada instância recebe content_id, version e status editorial próprios.
- Identidade e versão dos textos canônicos legados serão reconciliadas por migração rastreável, com tabela de correspondência, preservação de identificadores legados e proveniência. Nenhum ID ou versão será inferido apenas do nome do arquivo ou passage_id.
- O protocolo v1.0.1 e os documentos operacionais alinhados passam a integrar o pacote aprovado, respeitando seus estados próprios.
- Esta aprovação não inicia TE, TD, FE ou FE-NA para Salmo 23, Salmo 91 ou qualquer outra passagem; não altera texto bíblico; não concede direitos externos.

A aprovação da especificação não substitui aprovações individuais futuras de conteúdo.


## 17. Aditivo normativo — DEC-2026-12-30-014: TE como matriz de consulta e integração editorial com FE

### 17.1. Princípio editorial

O **TD é a principal experiência de leitura do público**. Deve comunicar a profundidade bíblica com linguagem natural, fluida, pastoralmente responsável e acessível. Não deve reproduzir o formato técnico, a densidade documental ou a organização acadêmica do TE.

O **TE permanece a matriz de fundamento e consulta**. Sua profundidade é indispensável à fidelidade do TD, mas não precisa ser convertida em exposição extensa no texto destinado ao leitor. O conteúdo técnico será selecionado e traduzido editorialmente conforme sua contribuição real à compreensão da passagem.

O **FE é instrumento de síntese e comunicação pastoral**. Sua clareza, linguagem, exemplos e aplicações podem ser aproveitados no aperfeiçoamento do TD, desde que permaneçam subordinados à evidência bíblica e à matriz exegética do TE.

### 17.2. TE: profundidade sem prolixidade

A pesquisa do TE deve continuar rigorosa e rastreável, mas sua produção não deve buscar extensão por si mesma. Aplicam-se os seguintes critérios:
1. organizar a pesquisa em torno de perguntas exegéticas reais da passagem;
2. aprofundar termos, contexto, estrutura, testemunhos e questões teológicas quando alterarem ou qualificarem a compreensão;
3. registrar de forma concisa os resultados, fontes, limites, divergências e questões em aberto;
4. evitar repetir a mesma conclusão em várias seções;
5. não incluir excursus linguístico, histórico ou teológico que não contribua para interpretar a passagem ou proteger contra leitura indevida;
6. preservar documentação suficiente para auditoria e rastreabilidade, ainda que a síntese seja breve;
7. manter explícita a distinção entre dado textual, observação, interpretação e aplicação.

A estrutura do TE indicada na seção 5.2 funciona como roteiro de cobertura e verificação, não como obrigação de produzir capítulos longos sobre tópicos sem pertinência. Itens não aplicáveis devem ser marcados como “não pertinente” ou “não identificado”, com justificativa breve quando necessário.

### 17.3. TD: transposição editorial da profundidade

Na elaboração do TD:
1. consultar o TE aprovado e selecionar apenas os achados necessários para explicar com precisão a passagem;
2. converter a pesquisa técnica em explicação natural, sem apagar nuances importantes;
3. preservar imagens, movimento literário, promessas, advertências e tensões do texto bíblico;
4. integrar explicação, teologia, devoção e dimensão terapêutico-espiritual sem quatro blocos artificiais;
5. usar termos originais e dados históricos apenas quando iluminarem a leitura;
6. incluir notas temáticas quando acrescentarem compreensão, sem duplicar as notas principais;
7. preferir exemplos e aplicações concretos, prudentes e derivados da passagem;
8. manter o texto acolhedor sem banalizar sofrimento, culpabilizar o leitor ou prometer resultados não garantidos pelas Escrituras.

O TD não é resumo do TE nem transcrição simplificada de suas seções. É uma obra editorial própria, fundamentada no TE.

### 17.4. FE como referência de clareza e revisão do TD

A cadeia normativa permanece **TE → TD → FE oficial**. Não se inverte a dependência doutrinária: o FE não se torna fonte exegética nem autoridade sobre o TD.

Para aproveitar o potencial comunicativo do FE sem romper a cadeia:
1. após existir uma minuta de TD fundamentada no TE aprovado, poderá ser elaborado um **rascunho de trabalho do FE**, explicitamente provisório e ainda não oficial;
2. esse rascunho servirá para testar se a mensagem central do TD pode ser comunicada com clareza, unidade, força pastoral e aplicações compreensíveis;
3. linguagem, exemplos, ilustrações e aplicações do rascunho poderão sugerir melhorias ao TD, desde que sejam conferidos com o TE e com o texto bíblico;
4. qualquer proposta que acrescente interpretação, afirmação doutrinária ou aplicação sem sustentação no TE deverá ser descartada ou submetida a revisão pontual do TE;
5. depois da revisão final e aprovação do TD, o FE oficial será consolidado novamente a partir da versão aprovada do TD, com sua própria revisão e aprovação.

O rascunho de trabalho do FE não recebe status de FE oficial, não pode ser publicado ou usado como versão aprovada e não altera a aprovação do TD. Sua função é exclusivamente editorial e iterativa.

### 17.5. Regra de revisão cruzada

A revisão integrada deverá perguntar:
- O TD comunica fielmente o que a passagem diz?
- A profundidade do TE foi preservada sem sobrecarregar a leitura?
- A linguagem do TD é natural, compreensível e significativa em leitura individual e em voz alta?
- O rascunho do FE revela uma mensagem central clara ou expõe dispersão e repetição no TD?
- Exemplos e aplicações são concretos, seguros e realmente derivados do texto?
- Alguma frase do FE introduz promessa, interpretação ou conclusão que o TE não sustenta?
- O TD preserva o que o texto afirma e também os limites do que não afirma?

### 17.6. Limites e aprovações

Este aditivo não elimina o TE, não dispensa sua aprovação, não altera textos bíblicos canônicos e não aprova automaticamente TD ou FE. Cada modelo mantém content_id, versão, status e aprovação próprios. A elaboração de rascunho provisório do FE para revisão cruzada não equivale ao início ou à aprovação do FE oficial.

A decisão também não inicia automaticamente qualquer estudo de passagem específica. O início de cada TE/TD/FE continua sujeito ao fluxo e ao registro próprios.


---

## Aditivo normativo — DEC-2026-12-30-016 — Estrutura editorial comum do FE oficial e FE-NA

**Data:** 30/12/2026  
**Status:** APROVADO pelo responsável do projeto.  
**Escopo:** FE oficial e FE-NA.

### 1. Princípio
O FE oficial e o FE-NA adotam a mesma estrutura editorial de apresentação. A distinção entre as modalidades está no público, na contextualização e nas fontes específicas, não na arquitetura básica do material.

### 2. Estrutura obrigatória
1. Identificação, título, passagem, tema, objetivo e duração.
2. Texto-base e mensagem central.
3. Abertura breve.
4. Seções de participação, organizadas conforme a unidade bíblica e o tempo disponível.
5. Em cada seção:
   - referência bíblica e **texto integral do versículo na redação HNK-MAV aprovada**;
   - explicação do texto bíblico, respeitando contexto e TE;
   - pergunta sobre o texto;
   - explicação do tema da seção (ou, no FE-NA, do Passo/princípio contextual, quando pertinente);
   - pergunta de aplicação;
   - conclusão da seção, relacionando a explicação bíblica ao tema sem confundir suas fontes.
6. Conclusão geral que integre as seções.
7. Mensagem final ou síntese para guardar.
8. Distribuição de tempo por etapa, respeitando o limite máximo de 20 minutos.
9. Perguntas para discussão conjunta, quando o formato e o público comportarem.
10. Oração e orientações ao apresentador, quando apropriadas.

### 3. Texto bíblico
A leitura do versículo será sempre apresentada com o texto integral da versão HNK-MAV aprovada. Não basta indicar somente a referência nem orientar o apresentador a procurar o versículo. Não modificar o texto canônico para adequá-lo ao estudo. Quando a unidade abranger mais de um versículo, cada versículo utilizado deve ser reproduzido integralmente ou a seção deve ser subdividida para preservar a participação e a clareza.

### 4. Termos das línguas originais
Quando relevantes para a compreensão, apresentar a forma original, transliteração consistente e significado contextual, com explicação breve. A inclusão deve ser criteriosa; não transformar a palestra em aula de línguas bíblicas nem usar etimologia como prova doutrinária.

### 5. Aplicação por modalidade
- **FE oficial:** aplicação devocional-profético-pastoral para público geral, sem presumir recuperação, dependência ou participação em NA.
- **FE-NA:** mantém a mesma estrutura, podendo acrescentar explicação do Passo ou princípio de NA quando pertinente e conferido em literatura oficial. Distinguir texto bíblico, literatura de NA, conhecimento terapêutico e aplicação do apresentador. Não falar em nome de NA.

### 6. Limites
O limite é de 20 minutos. A distribuição de seções e participação deve caber no tempo real. Não culpabilizar sofrimento, não prometer cura ou resultados automáticos e não substituir acompanhamento profissional. Esta decisão aprova a estrutura comum, não aprova automaticamente nenhum FE específico.

### 7. Aplicação imediata
O FE oficial do Salmo 23 deverá ser revisado segundo esta estrutura. A versão anterior permanece no histórico como v0.1.0; a nova versão será identificada como v0.2.0 e submetida à aprovação editorial própria. O FE-NA continuará sendo uma modalidade contextual independente.


---

## Aditivo normativo — DEC-2026-12-30-017 — Apresentação dos idiomas originais no FE

**Data:** 30/12/2026  
**Status:** APROVADO pelo responsável do projeto.  
**Escopo:** FE oficial e FE-NA.

### 1. Regra editorial
O corpo do FE não apresentará palavras em hebraico, aramaico ou grego, nem suas transliterações. Quando um termo original for relevante para a compreensão da passagem, seu significado será comunicado oralmente em português natural.

### 2. Forma recomendada
Utilizar formulações acessíveis, por exemplo:
- “A palavra traduzida como ‘misericórdia’, no original, também comunica amor leal, bondade comprometida e fidelidade.”
- “A expressão traduzida como ‘sombra da morte’ também pode ser compreendida como ‘escuridão profunda’.”

As formulações devem ser ajustadas ao contexto específico e à conclusão fundamentada no TE aprovado.

### 3. Fundamentação e limites
- O TE permanece responsável pela análise da forma original, transliteração, léxico, gramática e questões textuais.
- O TD pode apresentar escrita original, transliteração e significado contextual de forma acessível.
- O FE comunica apenas o significado relevante à exposição oral, sem grafia original ou transliteração no corpo do material.
- Não ampliar o campo semântico além do que o TE sustenta; não transformar possibilidades lexicais em afirmações absolutas.
- Não usar etimologia isolada como prova doutrinária.
- A regra vale igualmente para FE oficial e FE-NA.

### 4. Aplicação ao Salmo 23
O FE Salmo 23 passa a v0.3.0, retirando grafias hebraicas e transliterações do corpo e substituindo-as por explicações naturais, como “a palavra traduzida como misericórdia, no original...”. O texto bíblico HNK-MAV permanece inalterado.

### 5. Status
Esta decisão estabelece regra editorial geral, mas não aprova automaticamente o FE Salmo 23 v0.3.0, que permanece sujeito à aprovação específica.
