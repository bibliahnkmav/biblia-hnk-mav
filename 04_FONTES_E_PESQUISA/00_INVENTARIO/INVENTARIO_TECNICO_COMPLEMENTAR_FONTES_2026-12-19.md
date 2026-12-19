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
- O DOCX contém 2.410 parágrafos não vazios e 18 tabelas; a extração TXT tem 208.676 caracteres e 30.319 palavras.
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
