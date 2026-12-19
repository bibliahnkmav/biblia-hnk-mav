# Inventário técnico complementar das fontes HNK-MAV

**Data da conferência:** 19/12/2026  
**Escopo:** arquivos efetivamente disponíveis nesta sessão e conteúdo do backup `HNK-MAV-REPOSITORIO-INICIAL.zip`.  
**Finalidade:** registrar proveniência, hashes, correspondências e lacunas. Este inventário não aprova conteúdo editorial ou teológico.

## 1. Resultado da inspeção do backup

O ZIP foi aberto e seu conteúdo listado. Foram encontrados 27 arquivos, incluindo:
- 10 fontes originais SRC-001 a SRC-010;
- extrações textuais de SRC-001 a SRC-010;
- documentos de governança e manifesto;
- `01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`.

O Banco Mestre histórico contém 300.526 bytes, 6.725 linhas e 288.709 caracteres após decodificação UTF-8. SHA-256 confirmado:

`9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`

Esse hash coincide com o registrado no relatório de auditoria anterior. O arquivo ainda não foi migrado para a árvore `main`.

## 2. Correspondência entre uploads e originais do ZIP

As correspondências abaixo foram confirmadas por igualdade de SHA-256, não apenas por nome:

| SRC | Arquivo de origem | Bytes | SHA-256 | Resultado |
|---|---|---:|---|---|
| SRC-001 | BIBLIA HNK MAV - ESTUDO - Salmo 91.docx | 34.512 | `aa5a3b688bca129404742ebcad60e311fa9c2043367ee9ad0da0de38626b3d88` | Upload idêntico ao ZIP |
| SRC-002 | Branch · ESTUDOS BIBLICOS COM NOVA VERSÃO.txt | 1.912 | `d968d88be5b4bc28ed8c7b016650fb8b9080ec60134ac6915e124f247f4125b2` | Upload idêntico ao ZIP |
| SRC-003 | Documento_Mestre_Estudos_Biblicos_HNK.docx | 44.397 | `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c` | Upload idêntico ao ZIP |
| SRC-004 | ESTUDOS BIBLICOS COM NOVA VERSÃO.txt | 4.068 | `f2a2391ecf890ab720936af1a15c5ed226763ecabe9a541dc43b60b77538bb17` | Upload idêntico ao ZIP |
| SRC-007 | PDD_Projeto_Espiritualidade_Versao_Atualizada.docx | 40.248 | `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba` | Upload idêntico ao ZIP |
| SRC-008 | Reavaliar o esconderijo.txt | 4.528 | `698b60081da98dcdead648b85ad14edd809e0f5d582a5ff9101a209f91949b17` | Upload idêntico ao ZIP |
| SRC-006 | HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.docx | 474.333 | `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af` | Upload idêntico ao ZIP; conteúdo restrito para revisão |

## 3. Itens presentes no ZIP sem upload individual correspondente nesta sessão

| SRC | Arquivo no backup | Bytes | SHA-256 |
|---|---|---:|---|
| SRC-005 | ESTUDOS BIBLICOS COM NOVA VERSÃO_2.txt | 16.979 | `fe5ccdf17c3faff4b9f9e18dfcb4698705e30fe2ed209f9ccf8446dd6f27be0f` |
| SRC-009 | Reavaliar o esconderijo_2.txt | 4.048 | `31715a6c2bfb98d042ce316f1b7763926ae02d49bc9b485f224991131aab6a29` |
| SRC-010 | Reavaliar o esconderijo_3.txt | 3.760 | `00855fb749fa86c7908ad98894a6243a6aac456d8607f7287ad6466dc95c721c` |

Esses itens estão preservados dentro do ZIP disponível nesta sessão. A cópia do SRC-005 não deve ser confundida com o SRC-004: possuem nomes semelhantes, tamanhos e hashes diferentes.

## 4. Outros artefatos recebidos nesta sessão

| Arquivo | Bytes | SHA-256 | Classificação |
|---|---:|---|---|
| HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.md | 268.252 | `3150c469008d517ca98fdcdf4242410b558a9da80025ab28663bcf12995f7655` | Transcrição Markdown adicional; não é cópia binária do DOCX |
| HNK-MAV-REPOSITORIO-INICIAL.zip | 776.847 | `2877001357b28f04f0fd48584f5ea50556238a74f914b882c584a6e0e2b29061` | Backup de ingestão; não publicar integralmente sem revisão |
| SALMO 23 E 91 - VERSÃO HNK-MAV.docx | 14.250 | `c9cead78c25b7e57faef9510c38857e5df61d14ac639df1d0c10b614a365357d` | Derivado de impressão; não tratar como fonte canônica |
| Branch · ESTUDOS BIBLICOS COM NOVA VERSÃO.txt | 1.912 | `d968d88be5b4bc28ed8c7b016650fb8b9080ec60134ac6915e124f247f4125b2` | Já classificado como SRC-002 |
| ESTUDOS BIBLICOS COM NOVA VERSÃO.txt | 4.068 | `f2a2391ecf890ab720936af1a15c5ed226763ecabe9a541dc43b60b77538bb17` | Já classificado como SRC-004 |

## 5. Limites de equivalência e integridade

- Igualdade de hash confirma que os sete arquivos listados como correspondentes são cópias binárias idênticas às respectivas entradas SRC no ZIP.
- Isso não certifica que cada fonte seja uma exportação completa da plataforma de origem.
- A transcrição Markdown do histórico é um artefato separado do DOCX; não se deve presumir equivalência integral sem comparação estrutural e semântica.
- O ZIP contém uma extração textual de SRC-006, mas ela não substitui o DOCX original e também requer revisão de privacidade, dados pessoais, direitos de terceiros e contexto.
- O Banco Mestre foi identificado e seu hash confirmado, mas ainda precisa de revisão de conteúdo, classificação de status e plano de migração.
- A compilação Salmos 23 e 91 foi classificada como derivado para impressão. Não substitui os arquivos canônicos individuais e seus status.

## 6. SRC-006 — comparação preliminar das duas representações

Foram comparados o DOCX SRC-006, a extração TXT do ZIP e o arquivo Markdown adicional recebido nesta sessão.

- O DOCX e a extração TXT do ZIP apresentam forte correspondência textual: a comparação por janelas de dez palavras encontrou 98,7% de similaridade Jaccard entre os conjuntos de trechos, considerando também o conteúdo das 18 tabelas do DOCX. Isso indica que a extração preserva grande parte do texto, mas não certifica identidade estrutural.
- O DOCX contém 2.391 parágrafos não vazios e 18 tabelas; a extração TXT tem 208.676 caracteres e 30.319 palavras.
- O Markdown adicional tem 268.252 bytes, 6.265 linhas e 37.663 palavras. Sua sobreposição por janelas de dez palavras com o texto extraído do DOCX foi de 29,4% (similaridade Jaccard). Portanto, **não é seguro tratá-lo como simples conversão fiel do DOCX**. Pode ser outro recorte, versão, organização ou registro derivado; sua relação exata precisa ser esclarecida.
- Os arquivos DOCX e Markdown começam com o mesmo pedido de análise dos Salmos 23 e 91, mas isso, isoladamente, não demonstra que tenham o mesmo escopo ou cobertura.

**Decisão de integridade:** preservar DOCX, extração TXT e Markdown como três artefatos distintos, com identificadores próprios e vínculos de origem ainda a esclarecer. Não mesclar, substituir ou descartar nenhum deles antes de uma comparação por blocos e de uma revisão contextual.

## 7. Próximas ações documentais

1. Revisar o Banco Mestre integral por seções, preservando seu original e identificando conteúdo aprovado, minuta, proposta, duplicação e material superado.
2. Esclarecer a origem, o escopo e a relação entre DOCX, TXT extraído e Markdown de SRC-006; registrar divergências e decisões sem presumir equivalência.
3. Produzir versão saneada do histórico, com índice de decisões e trilha de proveniência; manter o original fora do repositório público até conclusão da revisão.
4. Planejar a migração dos DOCX originais e dos SRC-005, SRC-009 e SRC-010 somente após definir política de publicação e preservar os hashes.
5. Montar o pacote específico das Fontes do Projeto GPT com manifesto, índice, status e instruções de uso.

**Estado após esta conferência: inventário técnico ampliado; unificação ainda parcial.** Nenhum estudo bíblico foi iniciado ou alterado por este registro.


## 8. ADENDO DE CONFERÊNCIA — comparação dos SRC TXT com a árvore `main`

Após a primeira publicação deste inventário, foi feita uma conferência adicional da árvore recursiva do GitHub. Ela revelou uma distinção que precisava ficar explícita: os arquivos SRC-005, SRC-008, SRC-009 e SRC-010 **já existem no repositório**. SRC-005 foi restaurado na PR #77; SRC-008 na PR #75; SRC-009 e SRC-010 tiveram apenas a quebra de linha final excedente removida na PR #77. Os quatro passaram a corresponder byte a byte aos originais do ZIP. O fato de o nome SRC coincidir não prova identidade.

| SRC | Situação na `main` | Bytes no GitHub | Git blob SHA no GitHub | Git blob SHA do original ZIP | Resultado |
|---|---|---:|---|---|---|
| SRC-002 | `02_FONTES_ORIGINAIS/SRC-002__Branch_ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt` | 1.912 | `2a1647f777798b427fadb016c728d4bdf747e141` | `2a1647f777798b427fadb016c728d4bdf747e141` | Idêntico |
| SRC-004 | `02_FONTES_ORIGINAIS/SRC-004__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt` | 4.068 | `8b567b789fc86da9fe067604e55abcee9d1889ab` | `8b567b789fc86da9fe067604e55abcee9d1889ab` | Idêntico |
| SRC-005 | `02_FONTES_ORIGINAIS/SRC-005__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO_2.txt` | 16.979 | `9e2f6e266d91a7498f38f1b1fcd139818d0eb684` | `9e2f6e266d91a7498f38f1b1fcd139818d0eb684` | Idêntico após restauração na PR #77 |
| SRC-008 | `02_FONTES_ORIGINAIS/SRC-008__Reavaliar_o_esconderijo.txt` | 4.528 | `93bb9b12f969f69772ea0230c347bcac474705b6` | `93bb9b12f969f69772ea0230c347bcac474705b6` | Idêntico após restauração na PR #75 |
| SRC-009 | `02_FONTES_ORIGINAIS/SRC-009__Reavaliar_o_esconderijo_2.txt` | 4.048 | `a1d84b7306ce0472bf24e2899533df1e6ce318bf` | `a1d84b7306ce0472bf24e2899533df1e6ce318bf` | Idêntico após remoção do LF final excedente na PR #77 |
| SRC-010 | `02_FONTES_ORIGINAIS/SRC-010__Reavaliar_o_esconderijo_3.txt` | 3.760 | `34cfcb465d62af55e39f5c586229e17be5a873cc` | `34cfcb465d62af55e39f5c586229e17be5a873cc` | Idêntico após remoção do LF final excedente na PR #77 |

**Observações:**
- Os hashes Git blob foram calculados sobre os bytes originais do ZIP e comparados com os SHA dos blobs presentes na árvore `main`. Igualdade confirma identidade binária; diferença confirma que o conteúdo não é idêntico.
- SRC-005, SRC-008, SRC-009 e SRC-010 agora correspondem byte a byte aos respectivos originais do ZIP, após restauração literal do SRC-005 e SRC-008 e remoção do LF final excedente de SRC-009 e SRC-010 na PR #77. As referências FileCite do SRC-005 permanecem referências históricas não revalidadas como links funcionais.
- O SRC-005 e SRC-008 também possuem versões reconciliadas em `02_FONTES_RECONCILIADAS`. Essas versões são artefatos adicionais, não substitutos dos originais.
- SRC-002 e SRC-004 estão confirmados como cópias byte a byte dos respectivos arquivos do ZIP.
- A seção 3 deste inventário indica que SRC-005, SRC-009 e SRC-010 não foram enviados individualmente fora do ZIP nesta sessão; isso não significa que estejam ausentes do GitHub. As cópias atuais dos três arquivos foram restauradas byte a byte aos originais do ZIP na PR #77.

**Correção de status após a PR #77:** SRC-005, SRC-008, SRC-009 e SRC-010 estão presentes na árvore `main` e suas identidades binárias com os respectivos originais do ZIP foram confirmadas pelos Git blob SHA. A unificação documental geral permanece parcial por outras lacunas, incluindo SRC-006, a migração controlada do Banco Mestre e a reconciliação de DOCX/transcrições. O cotejo adicional dos DOCX SRC-001, SRC-003 e SRC-007 está documentado em `RELATORIO_COTEJO_DOCX_SRC001_SRC003_SRC007_2026-12-19.md`.


## 9. SRC-006 — triagem técnica preliminar de privacidade

Foi executada uma triagem automatizada básica sobre o texto extraído do DOCX SRC-006, o Markdown adicional e o Banco Mestre histórico. Não foram encontrados padrões típicos de:
- endereços de e-mail;
- números de CPF;
- números de telefone brasileiros;
- endereços postais iniciados por Rua, Avenida, Travessa ou Alameda.

**Limite importante:** a ausência desses padrões não é uma certificação de ausência de dados pessoais ou sensíveis. A busca automatizada não identifica com segurança nomes de pessoas, relatos identificáveis, dados de saúde, informações contextuais que permitam reidentificação, conteúdo de terceiros ou trechos protegidos por direitos autorais.

**Decisão de publicação:** SRC-006 continua restrito e não deve ser publicado integralmente nem carregado como fonte bruta do GPT até a revisão humana contextual e a verificação de direitos. A triagem é apenas um primeiro filtro técnico, não uma autorização de publicação.


## 10. SRC-006 — estrutura documental e atribuição de autoria

A inspeção estrutural também identificou limites para extrair decisões com segurança:

- O DOCX contém 2.602 parágrafos no total, dos quais 2.391 não vazios, e 18 tabelas.
- Os parágrafos do DOCX estão todos com estilo `Normal`; não há hierarquia de estilos de título que permita reconstruir automaticamente blocos de conversa.
- Na amostra estrutural integral examinada, não foram localizados marcadores explícitos de fala como “Você disse”, “ChatGPT disse”, “Usuário:” ou “Assistente:”.
- O Markdown adicional tem 6.265 linhas e não utiliza linhas de título Markdown iniciadas por `#` para delimitar as mensagens. Também não apresenta uma estrutura consistente de papéis de interlocutores.

**Consequência metodológica:** não é seguro atribuir automaticamente cada parágrafo ao usuário ou ao assistente, nem considerar expressões como “aprovado”, “minha recomendação” ou “vamos adotar” como prova isolada de aprovação do usuário. Uma extração de decisões deverá ser apresentada como lista de candidatos, com citação do trecho e localização no arquivo, e submetida à validação contextual antes de entrar na governança.

Até que essa validação seja feita, o Guia Mestre e as decisões formais registradas no GitHub continuam sendo as referências de continuidade; SRC-006 funciona como fonte histórica de consulta, não como autoridade automática de aprovação.


## 11. Cotejo estrutural dos DOCX SRC-001, SRC-003 e SRC-007

Os três DOCX recebidos foram comparados byte a byte com as respectivas entradas do ZIP. Os hashes SHA-256 e tamanhos constam na seção 2 deste inventário. Todos os três uploads são idênticos aos originais binários do backup.

| SRC | Estrutura DOCX | Resultado do cotejo textual | Observação de transcrição |
|---|---|---|---|
| SRC-001 | 131 parágrafos; 130 não vazios; 0 tabelas | 130/130 parágrafos localizados no TXT extraído; correspondência integral após normalização de espaços | Transcrição Markdown é histórica; não certifica layout nem aprovação do manuscrito. |
| SRC-003 | 104 parágrafos; 95 não vazios; 8 tabelas | 95/95 parágrafos localizados no TXT extraído; 40/45 células não vazias localizadas. As cinco células ausentes são os cinco quadros de uma célula. | A transcrição Markdown representa os cinco quadros como blocos identificados e as três tabelas de dados como tabelas Markdown. DOCX permanece fonte primária. |
| SRC-007 | 69 parágrafos não vazios; 0 tabelas | 69/69 parágrafos localizados no TXT extraído; correspondência integral após normalização de espaços | Transcrição Markdown reorganiza a formatação; não certifica layout nem vigência normativa atual. |

O cotejo textual normalizado não é identidade binária entre DOCX e TXT, nem certificação de paginação, estilos, cabeçalhos/rodapés ou caixas de texto. A identidade binária confirmada refere-se ao DOCX recebido e ao DOCX correspondente no ZIP.


## 12. Banco Mestre histórico — SRC-006 incorporado e bloqueio de publicação integral

A verificação de 19/12/2026 confirmou que a seção SRC-006 do `BANCO_MESTRE_COMPLETO_INICIAL.md` contém literalmente o TXT extraído integral do SRC-006 (217.534 bytes; SHA-256 `3e3beaa45d61b03124fc96054888a51f4b5fb129b2c7dd696af12c4fe7fc19d7`). A seção está nas linhas 1.162–6.294 do Banco Mestre (5.133 linhas).

Consequência: a restrição de publicação do SRC-006 estende-se ao Banco Mestre integral. O arquivo de 300.526 bytes, SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`, não deve ser publicado na `main` nem carregado nas Fontes GPT enquanto mantiver o anexo incorporado.

Foi feita uma triagem automatizada superficial do conteúdo restante, sem ocorrência dos padrões comuns de e-mail, CPF, telefone brasileiro ou CEP. Isso não substitui revisão humana de privacidade, nomes próprios, narrativas identificáveis, direitos de terceiros e citações. A alternativa recomendada é uma cópia derivada sem SRC-006, ainda sujeita a revisão e não publicada nesta etapa. Ver `RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md`.
