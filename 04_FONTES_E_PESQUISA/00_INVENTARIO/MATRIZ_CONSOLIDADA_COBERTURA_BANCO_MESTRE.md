---
id: AUD-BM-COBERTURA-001
tipo: matriz-consolidada-de-cobertura-documental
fonte: "BANCO_MESTRE_COMPLETO_INICIAL.md — backup HNK-MAV-BACKUP-DATABASE-V1.0"
status: "auditoria de cobertura; não certifica migração integral nem aprova conteúdo"
data: 2026-12-19
---

# Matriz consolidada de cobertura do Banco Mestre

## 1. Objetivo e escopo

Esta matriz reúne os resultados documentados das auditorias das seções 1–16 e dos anexos SRC-001 a SRC-010 do arquivo histórico `BANCO_MESTRE_COMPLETO_INICIAL.md`. Seu objetivo é indicar onde cada unidade está representada no repositório, qual é a natureza do material, o que foi efetivamente conferido e qual trabalho ainda é necessário.

**Fonte histórica identificada:** `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`, no backup `HNK-MAV-BACKUP-DATABASE-V1.0.zip`; 300.526 bytes; SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

O hash identifica o arquivo no backup. Os relatórios que fundamentam esta matriz registram comparação documental e localização de conteúdo, mas **não demonstram que todos os 300.526 bytes tenham sido comparados e transpostos integralmente**. Esta matriz, portanto, não é certificado de migração completa.

## 2. Critérios de leitura

- **Representado:** existe documento atual relacionado ao assunto ou fonte histórica preservada.
- **Conferido:** houve cotejo específico dentro do escopo indicado; não ampliar a conclusão além desse escopo.
- **Reconciliado:** diferenças pontuais foram corrigidas em cópia derivada, sem sobrescrever a fonte histórica.
- **Pendente:** falta verificação ou decisão delimitada.
- **Restrito:** publicação integral não autorizada nesta etapa.
- **Natureza:** identifica se o material é diretriz, proposta, registro histórico, estudo, manuscrito, especificação conceitual ou outra unidade.
- Nenhum desses estados equivale, por si só, a aprovação teológica, editorial, clínica ou científica.

## 3. Matriz das seções 1–16

| Unidade da fonte | Natureza do conteúdo | Situação documental e destino localizado | Lacuna real / limite da conferência | Ação recomendada |
|---|---|---|---|---|
| 1. Finalidade e autoridade | Diretriz de finalidade, autoridade e integridade do Banco Mestre | Representação conceitual em `01_BANCO_MESTRE/README.md`, Plano Mestre e princípios editoriais. | Não há indicação de omissão material na comparação registrada; não houve transposição integral da seção como unidade autônoma. | Manter os documentos controlados existentes; não duplicar a declaração de autoridade. |
| 2. Princípios editoriais centrais | Diretrizes editoriais | Representados em `00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md` e `00_GOVERNANCA/PLANO_MESTRE/PLANO_MESTRE_HNK_MAV.md`. | Cobertura conceitual identificada; isso não substitui a confirmação de vigência do PDD controlado nem a revisão de cada aplicação editorial. | Preservar a hierarquia documental e relacionar princípios derivados ao documento normativo aplicável. |
| 3. Hierarquia metodológica | Diretriz metodológica dos estudos | Plano Mestre registra Bíblia HNK-MAV como fundamento, abordagem terapêutico-espiritual complementar, NA quando pertinente e os três modelos oficiais de estudo. | A formulação atual é posterior e mais desenvolvida que a fonte histórica; não se deve copiar a formulação antiga como norma paralela. | Manter a versão atual controlada e preservar a fonte antiga como histórico. |
| 4. Arquitetura de conteúdo | Taxonomia editorial e níveis de publicação | Tipos TB, NE, CB, ATE, EA, MP, GUIA e REF documentados no Plano Mestre e em documentos relacionados. A PR #37 formalizou a distinção entre `content_type` e `study_model`. | A taxonomia editorial não equivale à implementação de armazenamento nem resolve todos os requisitos do sistema consumidor. | Manter arquitetura editorial separada do esquema técnico; validar requisitos de consumo em etapa própria. |
| 5. Documentos normativos e status | Governança e inventário de documentos | `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md` e `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md`. | A vigência/aprovação formal do PDD consolidado e do Documento Mestre 2.0 requer evidência específica; Manual de Publicação permanece pendente de extração/formalização e confirmação. | Reconciliar cada documento com sua fonte e decisão autorizadora; não inferir aprovação por presença no repositório ou merge. |
| 6. Registro principal da passagem | Especificação conceitual de dados | Campos conceituais representados em `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md`. | Cobertura conceitual encontrada na auditoria comparativa; não há implementação técnica demonstrada. | Preservar o esquema conceitual e validar requisitos antes de escolher tecnologia. |
| 7. Registro individual de conteúdo | Especificação conceitual de dados | Campos de conteúdo representados no mesmo esquema conceitual; tipos editoriais descritos na documentação do modelo. | Cobertura conceitual encontrada; não comprova cadastro/migração de cada item nem preenchimento completo dos metadados. | Definir e testar registros-piloto após validação do modelo e dos requisitos. |
| 8. Identificadores | Proposta histórica de identificação e versionamento | Decisão da Issue #36 formalizada na PR #37: `content_id` permanente, `version` independente, `status` por versão, `legacy_id` e `study_model` separado de `content_type`. | A semântica conceitual foi resolvida; implementação técnica, migração de identificadores e validação operacional continuam pendentes. | Não manter a antiga decisão como pendência; preservar códigos históricos e aplicar o modelo somente em implementação controlada. |
| 9. Estados editoriais | Vocabulário de status e regras de aprovação/publicação | O esquema conceitual e a Política de Status e Versões registram os oito estados históricos e a distinção entre aprovação e publicação. | Cobertura conceitual identificada; status real de cada documento/conteúdo depende de evidência individual. | Aplicar a política por item e versão, sem inferir status global. |
| 10. Histórico e rastreabilidade | Regras de versionamento e trilha de decisão | Esquema conceitual e política atual representam histórico de versões, autoria, motivo, aprovação e decisão autorizadora. | Cobertura conceitual não comprova preenchimento operacional de todos os registros. | Exigir trilha de auditoria nos novos registros e migrações. |
| 11. Regras de fonte e evidência | Diretriz metodológica e de pesquisa | Princípios editoriais consolidados e Plano Mestre distinguem texto bíblico, interpretação, aplicação, hipótese, evidência e opinião; estabelecem exigências de fontes. | A referência geral do projeto não substitui citações específicas para afirmações de cada estudo. | Registrar fontes e evidências por item, com referência verificável e escopo da afirmação. |
| 12. Projeto-piloto: Salmo 91 | Texto bíblico, estudo histórico, manuscrito e decisões | Materiais e nota de status em `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/`; SRC-001 migrada na PR #18; outras fontes SRC relacionadas preservadas em seus caminhos. | Migração documental não conclui auditoria verso a verso, revisão textual, separação entre texto e estudo nem avaliação de afirmações de proteção. | Realizar auditoria bíblico-teológica e editorial separada, com cotejo das fontes e registro das decisões. |
| 13. Salmo 23 | Texto bíblico, histórico editorial e estudo-base | Texto histórico e nota de status em `01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/`; estudo-base histórico migrado na PR #16. | Auditoria comparativa verso a verso e confirmação da redação histórica aprovada permanecem pendentes; a transcrição do estudo-base não foi validada byte a byte contra a origem. | Reconciliar fontes e evidências de aprovação antes de produzir ou atualizar os três modelos oficiais. |
| 14. Estrutura recomendada do repositório | Proposta arquitetural histórica | A estrutura efetiva está documentada na árvore atual do GitHub e nos documentos de governança. | A árvore antiga não corresponde integralmente à estrutura adotada e está superada como instrução operacional. | Preservar a proposta como histórico; seguir a arquitetura atual, sem recriar diretórios antigos. |
| 15. Regras para GitHub | Proposta de governança e publicação | Plano Mestre e políticas atuais documentam repositório público, versionamento, Issues, PRs, Releases e backups. | A recomendação histórica de repositório privado foi superada pela decisão posterior de repositório público; direitos e privacidade continuam aplicáveis. | Manter a decisão atual e revisar licenças/privacidade antes de publicar fontes de terceiros ou materiais sensíveis. |
| 16. Pendências da primeira consolidação | Lista histórica de tarefas | Situação reavaliada nos relatórios de auditoria, no Plano Mestre e em `STATUS_DOS_DOCUMENTOS.md`. | A lista original é fotografia histórica. Identificadores/versionamento já foram decididos; PDD, Documento Mestre 2.0, Manual, Salmos 91/23 e implementação técnica conservam pendências específicas. | Não copiar a lista antiga como backlog atual; acompanhar cada pendência no documento ou Issue competente. |

## 4. Matriz dos anexos SRC-001 a SRC-010

| Fonte | Natureza | Representação e estado documental | Lacuna real / limite | Ação recomendada |
|---|---|---|---|---|
| SRC-001 | Estudo histórico do Salmo 91 | DOCX original conferido byte a byte com o ZIP; transcrição Markdown em `02_FONTES_ORIGINAIS/SRC-001__BIBLIA_HNK_MAV_ESTUDO_SALMO_91.md`; migração histórica na PR #18. | Os 130 parágrafos não vazios do DOCX correspondem integralmente ao TXT extraído após normalização. DOCX sem tabelas. A transcrição permanece fonte histórica e não equivale à aprovação do estudo. | Preservar o DOCX no backup e a transcrição; revisar separadamente o manuscrito e cotejar a unidade migrada no Banco Mestre. |
| SRC-002 | Planejamento de reunião e mensagem de até 20 minutos | TXT preservado em `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-002__Branch_ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt`; equivalência byte a byte com original indicada como confirmada na PR #23. | É fonte histórica de planejamento, não norma que autorize reduzir o estudo matriz. | Manter como histórico e relacionar ao modelo Focado para Espiritualidade quando pertinente. |
| SRC-003 | Documento Mestre de Estudos Bíblicos v1.0 e quadros | DOCX original conferido byte a byte com o ZIP; transcrição Markdown em `01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md`. | DOCX contém 104 parágrafos (95 não vazios) e 8 tabelas. Os parágrafos foram localizados no TXT extraído; esse TXT omite cinco quadros de uma célula. A transcrição Markdown representa esses cinco quadros e as três tabelas de dados. O DOCX permanece fonte primária; layout não foi reproduzido. | Preservar DOCX no backup e transcrição como representação textual; manter versão 1.0 histórica e atualizar metodologia somente por processo editorial próprio. |
| SRC-004 | Proposta histórica de integração Bíblia, NA e abordagem terapêutica | TXT preservado em `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-004__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt`; equivalência byte a byte indicada como confirmada na PR #23. | Proposta histórica não substitui a hierarquia metodológica posterior do projeto. | Manter como fonte histórica, sem promovê-la a norma vigente. |
| SRC-005 | Proposta de palestra e manuscrito do Salmo 91 | TXT original e cópia reconciliada em `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/`; reconciliações pontuais nas PRs #12, #23, #26, #27, #29 e #30. | A cópia atual na main foi restaurada byte a byte ao TXT original do ZIP pela PR #77 (Git blob SHA `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`). As duas referências FileCite históricas do parágrafo final foram preservadas como parte do original; seus destinos `turn9file1` não foram revalidados como links funcionais. Formulações exigem revisão bíblica, terapêutica e editorial. | Preservar original e derivado; verificar referências e revisar o conteúdo antes de uso oficial. |
| SRC-006 | Histórico extenso de conversas e decisões em DOCX | Preservada no backup controlado; inspeção estrutural registrou 474.333 bytes, 2.391 parágrafos não vazios e 18 tabelas. | **Restrita.** Não houve revisão contextual suficiente de privacidade, dados pessoais, conteúdo de terceiros ou direitos. Os números estruturais não autorizam publicação. | Não reproduzir nem publicar integralmente. Fazer revisão controlada; extrair apenas decisões necessárias, com anonimização, proveniência e validação de status. |
| SRC-007 | PDD atualizado de 15/12/2026 | DOCX original conferido byte a byte com o ZIP; transcrição Markdown em `01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md`. | DOCX contém 69 parágrafos não vazios e nenhuma tabela. Todos os 69 parágrafos foram localizados no TXT extraído após normalização. A reorganização Markdown não reproduz layout. | Preservar DOCX no backup e transcrição; manter o status histórico e confirmar a vigência normativa pelas decisões de governança. |
| SRC-008 | Discussão histórica sobre a imagem do esconderijo | TXT restaurado na `main` pela PR #75; cópia conferida byte a byte com o original do ZIP (Git blob SHA `93bb9b12f969f69772ea0230c347bcac474705b6`). | A omissão da frase introdutória “Quero propor uma distinção que deverá orientar nossas próximas revisões:” foi corrigida por restauração literal do conteúdo original, sem alteração editorial. O histórico da divergência e sua correção estão registrados no `RELATORIO_SUPLEMENTAR_COTEJO_PARCIAL_SRC_005_008_010_2026-12-19.md`. | Preservar como evidência do princípio editorial; avaliar propostas à luz do texto-fonte e do PDD vigente. |
| SRC-009 | Discussão sobre compreensão e linguagem acessível | Cópia na `main` restaurada byte a byte ao original do ZIP na PR #77 (Git blob SHA `a1d84b7306ce0472bf24e2899533df1e6ce318bf`). | Proposta histórica não é texto bíblico aprovado. | Preservar como histórico e relacionar a decisões editoriais posteriores quando aplicável. |
| SRC-010 | Discussão sobre familiaridade bíblica e acessibilidade | Cópia na `main` restaurada byte a byte ao original do ZIP na PR #77 (Git blob SHA `34cfcb465d62af55e39f5c586229e17be5a873cc`). | Proposta histórica não é regra vigente por si só. | Preservar como histórico e avaliar qualquer regra derivada à luz dos documentos controlados. |

## 5. Lacunas consolidadas e próximos trabalhos

1. **Comparação efetiva da fonte-mãe:** obter acesso controlado ao arquivo integral de 300.526 bytes e comparar cada unidade lógica com os destinos atuais, registrando critérios, diferenças e resultados. Até lá, não declarar migração integral.
2. **SRC-001 e Salmo 91:** cotejar a cobertura da fonte e executar revisão bíblico-teológica/editorial verso a verso.
3. **Salmo 23:** reconciliar redação histórica, fontes e evidências de aprovação; auditar verso a verso antes de atualizar os estudos.
4. **Documentos normativos:** confirmar formalmente vigência e aprovação do PDD consolidado e do Documento Mestre 2.0; extrair, formalizar e confirmar o Manual de Publicação. Não inferir aprovação a partir de migração, registro histórico ou merge.
5. **SRC-006:** manter restrita até revisão contextual de privacidade, dados pessoais, conteúdo de terceiros e direitos. Esta matriz não reproduz seu conteúdo.
6. **Implementação técnica:** a semântica conceitual de identidade/versionamento foi resolvida pela Issue #36 e PR #37; implementação, tecnologia, validação de requisitos e migração de registros são trabalhos separados.
7. **Referências e rastreabilidade:** verificar destinos das referências históricas pendentes e manter fontes específicas vinculadas a cada conteúdo.

## 6. Decisões posteriores que afetam a leitura histórica

- **Issue #36 / PR #37:** formalizaram `content_id` permanente, `version` independente, `status` por versão, `legacy_id` e `study_model` separado de `content_type`. A decisão conceitual está resolvida; não significa banco técnico implementado.
- **PR #38:** atualizou o status documental e o Plano Mestre após a PR #37. Não aprovou PDD, Documento Mestre 2.0, Manual de Publicação ou conteúdos bíblicos.
- Decisões posteriores não reescrevem retroativamente as fontes históricas; atualizam a governança e a interpretação do estado atual.

## 7. Limites e salvaguardas

- Esta matriz consolida relatórios anteriores; não substitui os arquivos-fonte nem os documentos controlados.
- O hash e o tamanho identificam a fonte no backup, mas não provam que os arquivos derivados no GitHub sejam idênticos.
- Não se declara que todos os 300.526 bytes foram comparados ou transpostos.
- SRC-006 permanece restrita e não é reproduzida nesta matriz.
- Nenhuma migração, auditoria documental, PR ou merge equivale a aprovação teológica, editorial, clínica ou científica.
- Diferenças entre fonte histórica e decisões posteriores devem permanecer rastreáveis; não fazer harmonização silenciosa.

## 8. Relatórios de referência

- `AUDITORIA_COMPARATIVA_SECOES_RESTANTES_BANCO_MESTRE.md` — seções 1–5 e 11–16.
- `AUDITORIA_COMPARATIVA_MODELO_DADOS_BANCO_MESTRE.md` — seções 6–10.
- `AUDITORIA_COBERTURA_ANEXOS_SRC_002_A_010.md` — localização e status SRC-002 a SRC-010.
- `FECHAMENTO_AUDITORIA_DOCUMENTAL_SRC_001_A_010.md` — estado documental SRC-001 a SRC-010.
- `AUDITORIA_BANCO_MESTRE_COMPLETO_BACKUP_V1.md` — identificação e natureza heterogênea da fonte.
- `PLANO_DE_DECOMPOSICAO_BANCO_MESTRE_COMPLETO.md` — plano operacional de migração.
## 9. Revalidação do backup V1.0

O arquivo `HNK-MAV-BACKUP-DATABASE-V1.0.zip` foi revalidado em 18/12/2026. O manifesto SHA-256 interno lista 45 arquivos; os 45 foram encontrados no ZIP e seus hashes conferem, sem divergências. O ZIP tem 810.666 bytes e SHA-256 `12af4271e3285bc425707eb7e912d9ef491fd10a9e4d3d6a32e22a5307583125`.

O Banco Mestre central permanece com 300.526 bytes e SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`. Esta verificação comprova a integridade do backup em relação ao seu manifesto, mas não compara integralmente os 45 arquivos com os destinos atuais do GitHub e não certifica migração integral. Ver `RELATORIO_REVALIDACAO_INTEGRIDADE_BACKUP_V1.md`.


## 10. Restrição transversal do arquivo-fonte

A auditoria específica confirmou que o anexo SRC-006 está incorporado literalmente no Banco Mestre histórico (linhas 1.162–6.294; 5.133 linhas). O TXT extraído integral do SRC-006, de 217.534 bytes, foi localizado como sequência literal dentro dessa seção. Portanto, a restrição de SRC-006 também se aplica ao arquivo Banco Mestre completo: não publicar nem carregar o original integral nas Fontes GPT.

A migração deverá ocorrer por cópia derivada, com substituição integral da seção SRC-006 por aviso de restrição, preservação do original no backup e revisão humana das demais seções/anexos antes de qualquer publicação. Ver `RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md`.


## 11. Complementos de decomposição e cotejo da cópia derivada

Os relatórios abaixo foram adicionados após a matriz original e detalham o cotejo da cópia derivada sem SRC-006:

- MATRIZ_DECOMPOSICAO_UNIDADE_A_UNIDADE_BANCO_MESTRE_DERIVADO_ETAPA_2_2026-12-19.md — intervalos de linhas, destinos localizados e ações para as seções 1–16 e anexos SRC preservados.
- RELATORIO_COTEJO_FONTE_MAE_COPIA_DERIVADA_SEM_SRC006_2026-12-19.md — confirma igualdade byte a byte do prefixo e sufixo preservados e dos nove anexos SRC-001 a SRC-005 e SRC-007 a SRC-010 dentro da cópia derivada; confirma a substituição do segmento SRC-006 pelo marcador de restrição.
- RELATORIO_COTEJO_BINARIO_SRC002_SRC004_SRC005_SRC008_SRC010_2026-12-19.md — confirma igualdade binária entre o ZIP recebido e os destinos na main para SRC-002, SRC-004, SRC-005, SRC-008, SRC-009 e SRC-010.

Esses resultados não demonstram que todos os destinos individuais dos 300.526 bytes da fonte-mãe tenham sido cotejados, não aprovam conteúdo e não liberam SRC-006. A matriz permanece instrumento de cobertura, não certificado de migração integral.


## 10. Cotejo de destinos individuais — etapa 3 (19/12/2026)

O relatório `RELATORIO_COTEJO_DESTINOS_INDIVIDUAIS_BANCO_MESTRE_ETAPA_3_2026-12-19.md` registra a conferência de caminhos e status na árvore atual da `main`, com destinos próprios para as unidades centrais e anexos SRC-001 a SRC-005 e SRC-007 a SRC-010. SRC-006 permanece restrito.

Achados relevantes:
- As seções 1–11 estão representadas em governança e no esquema conceitual, mas isso não prova transposição literal de cada unidade nem implementação do Banco Mestre.
- Salmos 23 e 91 possuem arquivos canônicos próprios e registros de status; os modelos TE/TD/FE não estão completos para essas passagens.
- PDD 2.0, Documento Mestre 2.0 e Manual 1.0 permanecem minutas EM_REVISAO.
- SRC-005 tem arquivo de origem restaurado byte a byte e cópia reconciliada não idêntica; esta última omite duas referências FileCite históricas.
- SRC-008 tem cópia reconciliada cuja diferença observada é apenas uma quebra de linha final.
- A presença de templates TE/TD/FE não equivale à produção dos estudos por passagem.

A etapa confirma existência e função dos destinos, mas não coteja integralmente cada linha da fonte-mãe com todos os destinos e não encerra a unificação documental.


## 11. Auditoria de lacunas de conteúdo não migrado — etapa 4 (19/12/2026)

O relatório `RELATORIO_AUDITORIA_LACUNAS_CONTEUDO_NAO_MIGRADO_ETAPA_4_2026-12-19.md` identifica a lacuna principal entre preservação de fontes e migração para registros editoriais próprios.

Achados:
- SRC-001 e SRC-005 preservam materiais históricos de exposição/pregação do Salmo 91, mas não foi localizado FE atual individual produzido, revisado e aprovado.
- O material SRC-005 inclui orientação ao palestrante, distribuição de tempo, manuscrito completo, apoio ao palestrante, perguntas e oração. É fonte histórica, não FE aprovado.
- Salmo 91: TE, TD e FE continuam pendentes; comentários por versículo também não foram localizados como conjunto concluído.
- Salmo 23: TE está EM_REVISAO; TD, FE e comentários vinculados permanecem pendentes.
- SRC-002, SRC-004 e SRC-008 a SRC-010 têm princípios representados em documentos atuais ou minutas, sem necessidade de duplicar conversas como normas paralelas.
- Afirmações científicas/terapêuticas e atribuições a NA exigem fundamentação antes de qualquer reutilização.
- SRC-006 permanece fora do escopo e restrito.

Esta etapa não inicia estudos, não altera textos canônicos e não promove minutas a documentos aprovados.


## 12. Decomposição das unidades históricas do Salmo 91 — etapa 5 (19/12/2026)

O relatório `MATRIZ_DECOMPOSICAO_UNIDADES_HISTORICAS_SALMO_91_SRC001_SRC005_ETAPA_5_2026-12-19.md` decompõe SRC-001 e SRC-005 em unidades: texto bíblico histórico, meditação, introdução, exposições por blocos, conclusão, oração, orientação ao palestrante, apoio, perguntas e avaliação editorial.

A decomposição distingue a arquitetura histórica de dois materiais (Bíblia do ouvinte e estudo do palestrante) dos três modelos atuais TE/TD/FE. SRC-001 e SRC-005 permanecem fontes históricas, não equivalentes entre si nem estudos aprovados. O TE deverá fundamentar a futura seleção e revisão de conteúdo para TD e FE. Nenhum estudo foi iniciado ou aprovado nesta etapa.


## 11. Decomposição do estudo-base histórico do Salmo 23 — etapa 6 (19/12/2026)

O relatório `MATRIZ_DECOMPOSICAO_ESTUDO_BASE_HISTORICO_SALMO_23_ETAPA_6_2026-12-19.md` coteja o manuscrito histórico com o texto canônico, a minuta TE e os destinos futuros de TD/FE.

Achados: o manuscrito é principalmente uma exposição oral e aplicação à recuperação; há correspondência temática com o TE nos vv. 1–5, mas não migração integral. Não foi identificada seção expositiva independente do v. 6 no manuscrito histórico, embora a minuta TE atual o trate. As conexões terapêuticas e com NA são aplicações contextuais, não exegese, e exigem validação antes de reaproveitamento. Perguntas e oração são candidatas a TD; orientações ao palestrante e estrutura oral podem informar o FE. Texto bíblico e status editorial não foram alterados.


## 12. Auditoria das decisões editoriais históricas do Salmo 23 — etapa 7 (20/12/2026)

O relatório `AUDITORIA_DECISOES_EDITORIAIS_HISTORICAS_SALMO_23_ETAPA_7_2026-12-20.md` coteja o texto historicamente aprovado, o texto canônico atual, a Nota de Status, a minuta TE e as diretrizes editoriais do PDD.

Resultado: as decisões examinadas permanecem preservadas na redação canônica dos seis versículos. A minuta TE reconhece as decisões e documenta ressalvas linguísticas nos vv. 2, 3, 4 e 6. O PDD sustenta a preservação das imagens e a simplificação por explicação, mas os testes finais de primeira leitura e leitura em voz alta ainda não estão certificados. Texto canônico permanece APROVADO; TE permanece EM_REVISAO; TD e FE pendentes. Nenhum texto bíblico foi alterado.


## 13. Inventário de comentários, notas e observações históricas do Salmo 23 — etapa 8 (20/12/2026)

O relatório `AUDITORIA_COMENTARIOS_NOTAS_OBSERVACOES_SALMO_23_ETAPA_8_2026-12-20.md` inventaria os destinos públicos específicos consultados e distingue texto bíblico com extensões explicativas, minuta TE, manuscrito expositivo e comentários de rodapé.

Achados:
- O texto HNK-MAV aprovado já contém extensões explicativas nos vv. 1–6; elas fazem parte do texto canônico e não devem ser duplicadas automaticamente em comentários.
- A minuta TE contém observações linguísticas e teológicas por versículo, mas permanece EM_REVISAO e não é comentário de rodapé.
- O estudo-base histórico é manuscrito expositivo, com aplicações e recursos para apresentação; não equivale a comentários breves.
- A Nota de Status confirma que comentários vinculados ao Salmo 23 permanecem pendentes.
- Nos destinos públicos específicos consultados, não foi localizado arquivo autônomo de comentários por versículo com aprovação registrada.
- O SRC-006 continua restrito. A etapa não publica seu conteúdo nem declara encerrada a busca de material histórico que dependa de revisão contextual.
- Nenhum texto bíblico ou status editorial foi alterado; nenhum comentário foi aprovado.

## 14. Retificação metodológica do status dos estudos — 20/12/2026

Retificação solicitada pelo responsável: **nenhum TE oficial foi iniciado para qualquer passagem**. As classificações anteriores do material exploratório do Salmo 23 como “minuta TE em EM_REVISAO” foram superadas.

- Salmo 23: texto bíblico APROVADO; TE, TD e FE oficiais NÃO_INICIADOS. O arquivo exploratório foi reclassificado como fonte histórica não oficial.
- Salmo 91: texto bíblico APROVADO (vv. 1–16); TE, TD e FE oficiais NÃO_INICIADOS. O estudo existente pertence ao formato antigo e permanece fonte histórica.
- Pesquisas, manuscritos, auditorias, templates ou arquivos com títulos de estudo não constituem início de modelo oficial.
- A DEC-2026-12-19-003 mantém a obrigatoriedade dos três modelos por passagem. A especificação operacional detalhada, templates e checklist permanecem EM_REVISAO até aprovação formal.
- Nenhum texto bíblico foi alterado.
