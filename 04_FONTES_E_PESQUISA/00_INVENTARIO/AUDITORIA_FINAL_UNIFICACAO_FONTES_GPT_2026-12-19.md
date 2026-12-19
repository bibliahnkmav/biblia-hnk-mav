# Auditoria de unificação das fontes do Projeto HNK-MAV para GitHub e GPT

**Data:** 19/12/2026  
**Escopo:** arquivos efetivamente disponíveis nesta etapa, árvore da branch `main`, inventário SRC-001 a SRC-010, backup inicial e documentos de governança.  
**Status:** AUDITORIA DE COBERTURA — unificação ainda NÃO concluída.  
**Importante:** este documento não inicia nem aprova estudos bíblicos. O foco é exclusivamente a integridade, a proveniência e a organização das fontes do projeto.

## 1. Conclusão executiva

A consolidação documental existente é valiosa, mas não contém todos os arquivos-fonte originais nem todos os registros integrais de conversas e documentos.

O repositório já contém:
- Guia Mestre GPT e Histórico HNK-MAV, versão 1.0.1, aprovado como documento de orientação e continuidade;
- transcrições Markdown de documentos normativos históricos;
- fontes TXT SRC-002, SRC-004, SRC-005 e SRC-008 a SRC-010;
- materiais migrados do Salmo 23 e do Salmo 91;
- inventários, auditorias, matriz de cobertura, manifesto de proveniência e decisões;
- minutas PDD 2.0, Documento Mestre 2.0 e Manual de Publicação 1.0, todas em EM_REVISAO.

Entretanto, a presença de sínteses, transcrições e matrizes não equivale à incorporação integral de todos os originais. O próprio manifesto de proveniência registra que os DOCX originais e o Banco Mestre completo não foram adicionados ao GitHub. A matriz de cobertura declara expressamente que não certifica migração integral dos 300.526 bytes do Banco Mestre.

**Portanto, não se deve afirmar que o repositório já contém todos os registros integrais de todos os chats e documentos.**

## 2. Situação verificada no GitHub

Na primeira verificação da branch `main`, antes das PRs #65 e #66, foram encontrados 75 arquivos. Após as atualizações de inventário dessas duas PRs, a árvore passou a conter 77 arquivos. Os principais documentos de orientação são:

- `00_GOVERNANCA/GUIA_MESTRE_GPT_E_HISTORICO_HNK_MAV.md`
- `00_GOVERNANCA/PLANO_MESTRE/PLANO_MESTRE_HNK_MAV.md`
- `00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md`
- `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md`
- `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md`
- `00_GOVERNANCA/POLITICA_DE_BACKUP_E_CONTINUIDADE.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/FECHAMENTO_AUDITORIA_DOCUMENTAL_SRC_001_A_010.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/MANIFESTO_PROVENIENCIA_BACKUP_V1.md`
- `04_FONTES_E_PESQUISA/00_INVENTARIO/MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md`

A verificação dos Pull Requests 60 a 63 confirmou que todos estão mesclados em `main`. Isso é status técnico do GitHub; não significa que todas as minutas ou conteúdos tenham aprovação editorial. Em particular, o arquivo de TE do Salmo 23 introduzido pela PR #63 permanece marcado EM_REVISAO. Nenhum novo estudo deve ser iniciado durante a etapa de unificação de fontes.

## 3. Matriz de cobertura das fontes SRC

| Fonte | Material identificado | Situação no repositório | Lacuna ou ressalva |
|---|---|---|---|
| SRC-001 | DOCX do estudo histórico do Salmo 91 no backup | Transcrição Markdown em `02_FONTES_ORIGINAIS/`; migração histórica no Banco Mestre | DOCX conferido byte a byte com ZIP; 130/130 parágrafos localizados no TXT extraído após normalização. DOCX não foi publicado individualmente na `main`. |
| SRC-002 | TXT de planejamento/reunião | TXT preservado em fontes originais | Verificar se o registro é integral em relação à conversa/plataforma de origem. |
| SRC-003 | DOCX Documento Mestre v1.0 no backup | Transcrição Markdown com quadros e tabelas | DOCX conferido byte a byte com ZIP; 8 tabelas identificadas. TXT omite cinco quadros de uma célula, representados na transcrição Markdown. DOCX não foi publicado individualmente na `main`. |
| SRC-004 | TXT de discussão sobre estudos e nova versão | TXT preservado em fontes originais | É registro específico, não arquivo integral de todos os chats. |
| SRC-005 | TXT de estudos/manuscrito | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #77 | Duas referências FileCite históricas foram preservadas, mas seus destinos `turn9file1` não foram revalidados; revisão editorial do manuscrito continua pendente. |
| SRC-006 | Histórico de conversas em DOCX; também há uma transcrição Markdown fornecida nesta sessão | Sínteses e referências no Guia Mestre e relatórios; arquivo integral não consta na árvore atual | Restrito para publicação integral até revisão contextual de privacidade, dados pessoais, conteúdo de terceiros e direitos. A transcrição Markdown integral também não consta na árvore atual. |
| SRC-007 | DOCX PDD atualizado de 15/12/2026 no backup | Transcrição Markdown em fontes originais | DOCX conferido byte a byte com ZIP; 69/69 parágrafos localizados no TXT extraído após normalização. DOCX não foi publicado individualmente na `main`. |
| SRC-008 | TXT “Reavaliar o esconderijo” | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #75 | Frase introdutória restaurada literalmente; discussão permanece fonte histórica, não decisão editorial aprovada por si só. |
| SRC-009 | TXT sobre compreensão/linguagem | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #77 | Proposta histórica; não é texto bíblico aprovado. |
| SRC-010 | TXT sobre familiaridade bíblica | Cópia na `main` idêntica byte a byte ao original do ZIP após PR #77 | Proposta histórica; não é regra vigente por si só. |

Os estados de preservação, transcrição, reconciliação e aprovação são diferentes. Nenhuma migração documental aprova automaticamente conteúdo editorial ou teológico.

## 4. Arquivos fornecidos nesta sessão que não foram localizados na árvore atual

Os seguintes itens foram encontrados entre os arquivos disponibilizados nesta sessão, mas não foram localizados como arquivos próprios na árvore atual do repositório:

1. `HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.docx` — 474.333 bytes; 2.391 parágrafos não vazios e 18 tabelas.
2. `HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.md` — transcrição Markdown com 6.266 linhas; não está na árvore atual.
3. `PDD_Projeto_Espiritualidade_Versao_Atualizada.docx` — original binário; existe transcrição Markdown, mas não o DOCX na árvore.
4. `Documento_Mestre_Estudos_Biblicos_HNK.docx` — original binário; existe transcrição Markdown e quadros complementares, mas não o DOCX na árvore.
5. `BIBLIA HNK MAV - ESTUDO - Salmo 91.docx` — original binário; existe material Markdown migrado, mas não o DOCX na árvore.
6. `SALMO 23 E 91 - VERSÃO HNK-MAV.docx` — compilação de impressão; não localizada na árvore. Deve ser classificada como derivado de impressão, não como fonte canônica.
7. `HNK-MAV-REPOSITORIO-INICIAL.zip` — arquivo de backup com fontes originais, transcrições extraídas, documentos de governança e o Banco Mestre histórico. O ZIP em si não consta na árvore atual.

A transcrição Markdown do histórico de conversas fornecida nesta sessão tem 258.885 caracteres e 6.266 linhas. O DOCX tem 474.333 bytes. Esses são dois artefatos de formatos distintos; não devem ser tratados como cópias byte a byte nem como prova de que todos os chats do projeto/conta foram exportados.

## 5. Banco Mestre histórico — lacuna crítica

O backup contém `BANCO_MESTRE_COMPLETO_INICIAL.md`, com 300.526 bytes e SHA-256:

`9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`

Esse arquivo integral não foi localizado na árvore atual do GitHub. A matriz consolidada de cobertura descreve onde seções e anexos estão representados, mas declara que não prova a migração de todos os 300.526 bytes.

A etapa de unificação deve, portanto, decidir como preservar e disponibilizar esse arquivo histórico. Se houver material de terceiros ou dados sensíveis, deve ser feita revisão antes da publicação no repositório público. Uma transcrição integral não deve ser substituída por uma síntese sem que a diferença seja declarada.

## 6. SRC-006 — histórico de conversas e uso no GPT

O histórico SRC-006 é a fonte de maior risco e maior importância para a continuidade. O Guia Mestre já resume decisões e regras extraídas dele, mas não é uma reprodução integral nem um índice completo de cada mensagem.

Antes de disponibilizar esse histórico em repositório público ou nas fontes do GPT:
1. revisar privacidade, dados pessoais, nomes, contatos, informações sensíveis e conteúdo de terceiros;
2. verificar direitos autorais e permissões de reprodução;
3. separar mensagens do usuário, respostas do GPT, propostas, decisões e aprovações;
4. identificar decisões ainda vigentes, decisões superadas e decisões sem aprovação;
5. gerar uma versão saneada e pesquisável, preservando o original em backup controlado;
6. manter referências à origem e registrar o que foi omitido ou anonimizado.

Não se deve declarar que o arquivo integral está disponível no GPT apenas porque o Guia Mestre resume parte de seu conteúdo.

## 7. Pull Requests verificadas

| PR | Tema | Situação verificada |
|---|---|---|
| #60 | Guia Mestre GPT e histórico | Mesclada em main |
| #61 | Governança, status e regra TE/TD/FE | Mesclada em main |
| #62 | Minutas PDD 2.0, Documento Mestre 2.0 e Manual de Publicação 1.0 | Mesclada em main; as três minutas permanecem EM_REVISAO |
| #63 | Primeira minuta TE do Salmo 23 | Mesclada em main; arquivo permanece EM_REVISAO |\n| #64 | Auditoria da cobertura real das fontes para GitHub e GPT | Mesclada em main; confirma unificação parcial |\n| #65 | Inventário técnico complementar e reconciliação de hashes | Mesclada em main; adiciona hashes e comparação preliminar SRC-006 |\n| #66 | Correção da matriz de hashes SRC-005, SRC-008, SRC-009 e SRC-010 | Mesclada em main; registra que os arquivos existem na main, mas quatro versões não são byte a byte idênticas aos originais do ZIP |

O merge de PR não converte minutas em documentos aprovados. Durante a unificação, não produzir nem ampliar estudos bíblicos.

## 8. Proposta de estrutura final das Fontes do Projeto GPT

Após concluir as verificações e as decisões de privacidade, preparar um pacote de fontes em arquivos Markdown separados, com um índice de leitura:

1. **00_LEIA_PRIMEIRO_HNK_MAV.md** — identidade, objetivo, hierarquia, regras de uso das fontes e instruções ao GPT.
2. **01_GUIA_MESTRE_E_DECISOES.md** — síntese governada, decisões aprovadas, decisões superadas e limites de interpretação.
3. **02_NORMAS_EDITORIAIS_E_METODOLOGIA.md** — PDD vigente e seu status, Documento Mestre e regra TE/TD/FE, sem apresentar minutas como aprovadas.
4. **03_TEXTOS_CANONICOS_E_STATUS.md** — referências aos arquivos canônicos e respectivos status; não duplicar versões sem controle.
5. **04_FONTES_E_HISTORICO_SANEADO.md** — índice SRC-001 a SRC-010 e decisões extraídas do histórico após revisão.
6. **05_STATUS_PENDENCIAS_E_CONTINUIDADE.md** — o que foi concluído, o que está pendente, o que não pode ser presumido.
7. **MANIFESTO_FONTES_GPT.md** — versão, data, hash, origem, status e finalidade de cada arquivo do pacote.

O pacote GPT deve priorizar fontes estáveis e aprovadas. Minutas em revisão podem ser incluídas somente com aviso explícito e sem autoridade normativa. O histórico bruto SRC-006 não deve ser incluído antes da revisão de privacidade e direitos.

## 9. Critérios para declarar a unificação concluída

A unificação só poderá ser declarada concluída quando:

- [ ] Todos os arquivos-fonte fornecidos e disponíveis tiverem identificador, hash, origem e status.
- [ ] Os DOCX originais relevantes estiverem preservados no local adequado, ou sua ausência estiver justificada e registrada.
- [ ] O Banco Mestre histórico integral estiver preservado e sua relação com as transcrições e seções migradas estiver documentada.
- [ ] SRC-006 tiver revisão de privacidade/direitos e decisão explícita entre arquivo integral restrito e versão saneada.
- [ ] SRC-001 a SRC-010 tiverem cobertura conferida, sem confundir reconciliação pontual com equivalência integral.
- [ ] Decisões de chat estiverem separadas em aprovadas, propostas, superadas e pendentes.
- [ ] Houver índice único e manifesto do pacote de fontes do GPT.
- [ ] O pacote tiver sido testado para leitura, limites de tamanho e ausência de contradições de status.
- [ ] Os arquivos finais estiverem na branch principal, com caminhos permanentes e instruções de download.
- [ ] O usuário tiver recebido a lista exata dos arquivos a carregar nas Fontes do Projeto GPT.

## 10. Conclusão

**Estado atual: unificação parcial, não finalizada.**

O Guia Mestre é a principal síntese de continuidade já aprovada, mas não contém todos os registros integrais dos chats e documentos. O repositório possui cobertura documental significativa, porém ainda há originais binários, a fonte integral do Banco Mestre e o histórico SRC-006 fora da árvore atual. A etapa final deverá preservar proveniência, resolver privacidade e direitos, e produzir um pacote específico para as Fontes do Projeto GPT.

Nenhum estudo bíblico foi iniciado ou ampliado por esta auditoria.


## 11. Atualização após PRs #65 e #66 — inventário técnico

Em 19/12/2026, as PRs #65 e #66 foram mescladas na branch `main`. Elas acrescentaram o inventário técnico complementar e a correção de comparação dos hashes SRC.

Principais resultados adicionais:
- sete uploads individuais foram confirmados como cópias byte a byte das respectivas entradas no ZIP;
- SRC-002 e SRC-004 no repositório coincidem byte a byte com os originais do ZIP;
- Na fotografia registrada pela PR #66, SRC-005, SRC-008, SRC-009 e SRC-010 tinham hashes diferentes dos originais do ZIP. As PRs #75 e #77 posteriormente restauraram os quatro arquivos byte a byte aos respectivos originais;
- o Banco Mestre histórico de 300.526 bytes foi localizado no ZIP e seu SHA-256 foi confirmado, mas o arquivo integral continua fora da árvore `main`;
- DOCX SRC-006, extração TXT do ZIP e Markdown adicional foram preservados como artefatos distintos; não há base para tratá-los como conversões equivalentes.

O inventário atualizado está em:
`04_FONTES_E_PESQUISA/00_INVENTARIO/INVENTARIO_TECNICO_COMPLEMENTAR_FONTES_2026-12-19.md`.

A árvore atual da branch `main`, verificada após a PR #66, contém 77 arquivos e 20 diretórios. Essa contagem descreve a árvore técnica atual, não a cobertura integral de todos os documentos e chats.

**Status geral permanece: unificação parcial, não finalizada.**


## 12. Atualização após PRs #68 e #69 — limites do SRC-006

As PRs #68 e #69 foram mescladas em 19/12/2026 e atualizaram o inventário técnico com dois achados adicionais:

- A triagem automatizada básica do DOCX SRC-006, do Markdown adicional e do Banco Mestre não encontrou padrões comuns de e-mail, CPF, telefone brasileiro ou endereço postal. Isso não certifica ausência de dados pessoais, relatos identificáveis ou material protegido por direitos autorais.
- A inspeção estrutural do SRC-006 não encontrou marcadores consistentes de interlocutor nem segmentação de mensagens suficiente para atribuir automaticamente parágrafos ao usuário ou ao assistente.

Consequentemente, não se deve extrair aprovações do SRC-006 apenas pela presença de palavras como “aprovado”, “proposta” ou “recomendação”. A extração de decisões deve produzir candidatos com localização e contexto, sujeitos a validação. O histórico bruto permanece fora do repositório público e fora do pacote final do GPT até revisão humana de privacidade, direitos e autoria.

O inventário técnico atualizado permanece em:
`04_FONTES_E_PESQUISA/00_INVENTARIO/INVENTARIO_TECNICO_COMPLEMENTAR_FONTES_2026-12-19.md`.


## 13. Atualização após PRs #71 a #77 — cotejo, SRC-006 e restauração dos originais

Após a versão inicial desta auditoria, as seguintes PRs foram mescladas em `main`:

| PR | Resultado registrado |
|---|---|
| #71 | Cotejo parcial de SRC-008/009/010 e reconciliação preliminar do Banco Mestre/SRC-006; manteve SRC-005 pendente naquele momento. |
| #72 | Cotejo adicional do SRC-005 e mapa estrutural das 16 seções e 10 anexos do Banco Mestre histórico. |
| #73 | Índice temático preliminar do SRC-006, sem atribuição de falas ou aprovação de decisões. |
| #74 | Reconciliação preliminar dos temas SRC-006 com documentos atuais e seus status. |
| #75 | Restauração literal do SRC-008; Git blob SHA passou a coincidir com o original do ZIP. |
| #76 | Atualização dos inventários e do mapa do Banco Mestre após a restauração do SRC-008. |
| #77 | Restauração byte a byte dos SRC-005, SRC-009 e SRC-010 e atualização dos relatórios de proveniência. |

**Estado atualizado das cópias TXT:** SRC-002, SRC-004, SRC-005, SRC-008, SRC-009 e SRC-010 estão byte a byte idênticos aos respectivos originais do ZIP, conforme Git blob SHA. Essa identidade preserva a fonte; não aprova o conteúdo editorial das propostas ou manuscritos.

**Pendências que impedem o fechamento da unificação:**
- SRC-006 e suas variantes continuam restritos, sem revisão humana contextual de privacidade/direitos e sem atribuição segura de autoria das falas.
- O Banco Mestre integral de 300.526 bytes continua no backup controlado e não foi migrado integralmente para a `main`.
- Os DOCX originais SRC-001, SRC-003 e SRC-007 continuam preservados no backup, enquanto as representações no repositório são transcrições/derivados; a relação integral e as diferenças estruturais precisam permanecer documentadas.
- O pacote final das Fontes do Projeto GPT ainda não foi montado nem testado.

**Conclusão:** unificação documental permanece parcial e não deve ser declarada concluída.


## 14. Cotejo estrutural dos DOCX SRC-001, SRC-003 e SRC-007

A verificação detalhada está em `RELATORIO_COTEJO_DOCX_SRC001_SRC003_SRC007_2026-12-19.md`. Os três DOCX recebidos foram confirmados byte a byte idênticos aos originais no ZIP. SRC-001 e SRC-007 apresentam correspondência textual integral com seus TXT extraídos após normalização de espaços. SRC-003 tem 8 tabelas; a extração TXT omite cinco quadros de uma célula, mas a transcrição Markdown os representa e mantém as três tabelas de dados. Os DOCX originais permanecem no backup e não foram adicionados individualmente à `main`.

Esta etapa fecha a conferência documental desses três DOCX no escopo textual e estrutural descrito, mas não encerra a unificação geral: SRC-006 continua restrito, o Banco Mestre integral ainda não foi migrado e o pacote Fontes GPT não foi produzido.


## 15. Restrição do Banco Mestre integral por SRC-006 incorporado

A auditoria de 19/12/2026 confirmou que a seção SRC-006 do Banco Mestre histórico contém literalmente o TXT extraído integral dessa fonte (217.534 bytes). Assim, o Banco Mestre de 300.526 bytes não pode ser publicado integralmente nem carregado nas Fontes GPT enquanto mantiver a seção restrita. O original permanece no backup controlado; a alternativa é uma cópia derivada sem SRC-006, sujeita a revisão humana das demais seções e anexos. Ver `RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md`.

**Status atualizado:** a migração do Banco Mestre integral está bloqueada por risco de exposição do SRC-006. A cópia derivada ainda não foi produzida/publicada; a unificação permanece parcial.
