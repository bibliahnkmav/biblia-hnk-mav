# RELATÓRIO SUPLEMENTAR — COTEJO PARCIAL DE FONTES SRC-005 E SRC-008 A SRC-010

**Projeto:** Bíblia HNK-MAV — ESPIRITUALIDADE LAZARO  
**Data:** 19/12/2026  
**Status:** PARCIAL — não representa fechamento da auditoria nem conclusão da unificação.  
**Escopo:** comparação das versões atuais da `main` com os originais preservados no pacote ZIP inicial, além de conferência estrutural do Banco Mestre histórico e do SRC-006.

## 1. Resultado executivo

Na conferência inicial, SRC-008 apresentava uma frase omitida; SRC-005 apresentava duas referências FileCite omitidas; SRC-009 e SRC-010 tinham apenas uma quebra de linha final excedente. As cópias dos quatro arquivos foram depois restauradas ao conteúdo original do ZIP e verificadas byte a byte nas PRs #75 e #77. As referências FileCite do SRC-005 permanecem historicamente preservadas, mas seus destinos não foram revalidados como links funcionais.

O Banco Mestre histórico integral foi localizado no pacote ZIP. Sua existência e seu conteúdo anexado ampliam a cobertura documental, mas não provam que todo o conteúdo esteja migrado para a árvore atual do repositório.

## 2. Cotejo das fontes

### SRC-008 — diferença textual identificada

- Original no ZIP: 4.528 bytes; SHA-256: `698b60081da98dcdead648b85ad14edd809e0f5d582a5ff9101a209f91949b17`.
- Versão na `main`: 4.450 bytes; Git blob SHA: `71197e6531fbb346f8b1318d0ad83f29146656f0`.
- Diferença textual localizada: a versão atual omite, na seção 5, a frase:

> Quero propor uma distinção que deverá orientar nossas próximas revisões:

- O cotejo por linhas não apontou outra diferença textual no conteúdo comparado.

**Tratamento:** registrar a omissão como divergência documental. Não reinserir automaticamente a frase nem alterar o arquivo sem decisão editorial. A frase é parte do original e deve permanecer rastreável, mesmo que se decida que não precisa constar da cópia de trabalho.

### SRC-009 — conteúdo equivalente após normalização

- Original no ZIP: 4.048 bytes.
- Versão na `main`: 4.049 bytes; Git blob SHA: `274398b0b2b0692b6ef2ad9d70e76e9914150319`.
- Após normalização de espaços e quebras, o conteúdo textual é equivalente.
- Diferença observada: a versão da `main` termina com uma quebra de linha adicional.

**Tratamento:** divergência de formatação, sem alteração textual identificada no cotejo realizado.

### SRC-010 — conteúdo equivalente após normalização

- Original no ZIP: 3.760 bytes.
- Versão na `main`: 3.761 bytes; Git blob SHA: `f3928d0eab4e8a8e506d46c1feac38337c5ca96e`.
- Após normalização de espaços e quebras, o conteúdo textual é equivalente.
- Diferença observada: a versão da `main` termina com uma quebra de linha adicional.

**Tratamento:** divergência de formatação, sem alteração textual identificada no cotejo realizado.

### SRC-005 — restaurado e conferido

- Original no ZIP: 16.979 bytes; SHA-256: `fe5ccdf17c3faff4b9f9e18dfcb4698705e30fe2ed209f9ccf8446dd6f27be0f`.
- Cópia restaurada na `main` pela PR #77: Git blob SHA `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`, idêntico ao Git blob do original.
- Foram preservadas no parágrafo final as duas referências FileCite do original (`turn9file1`, linhas 103–118 e 245–269). Elas são parte do registro histórico, mas não foram revalidadas como destinos funcionais.

**Tratamento:** original e cópia na `main` agora são byte a byte idênticos. A revisão bíblica, terapêutica e editorial do manuscrito continua sendo uma atividade distinta e não foi realizada por esta auditoria.

## 3. Banco Mestre histórico

Foi confirmado no pacote ZIP o arquivo:

`BANCO_MESTRE_COMPLETO_INICIAL.md`

- Tamanho: 300.526 bytes.
- Extensão: 6.725 linhas.
- SHA-256: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.
- Contém 16 seções principais e anexos com extrações identificadas como SRC-001 a SRC-010.

O Banco Mestre contém uma seção de extração do SRC-006, além de conteúdo normativo, arquitetural e histórico. A existência dessa seção não substitui a preservação e a verificação dos arquivos originais.

**Conclusão:** o arquivo integral deve ser tratado como fonte histórica relevante e como objeto de migração controlada. Não deve ser confundido com o arquivo resumido/índice `BANCO_MESTRE_CENTRAL.md` que aparece na estrutura do repositório.

## 4. Reconciliação preliminar do SRC-006

Foram considerados três objetos distintos:

1. DOCX histórico enviado: 474.333 bytes; SHA-256 `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af`.
2. Markdown histórico enviado: 268.252 bytes; SHA-256 `3150c469008d517ca98fdcdf4242410b558a9da80025ab28663bcf12995f7655`.
3. Extração SRC-006 incorporada ao Banco Mestre histórico.

A extração SRC-006 dentro do Banco Mestre apresenta alta sobreposição com o texto extraído do DOCX (aproximadamente 96% de Jaccard em conjuntos de sequências de 10 palavras). A variante Markdown apresenta sobreposição menor e conteúdo/organização distintos. Essas medidas são indicadores de semelhança, não prova de identidade ou completude.

O DOCX contém 2.602 parágrafos, dos quais 2.391 não vazios, e 18 tabelas. A estrutura não fornece marcadores consistentes de papéis de fala. Portanto, não se deve atribuir automaticamente frases ao usuário ou ao assistente, nem inferir aprovação editorial apenas pela presença de expressões como “aprovado”.

**Tratamento:** manter DOCX, Markdown e extração do Banco Mestre como variantes documentais relacionadas, não como equivalentes. A publicação integral do histórico continua condicionada à revisão humana de privacidade, dados pessoais, direitos de terceiros, atribuição de falas e classificação de decisões vigentes, superadas, propostas ou pendentes.

## 5. Limites e pendências

Este relatório não conclui a unificação. Permanecem pendentes:

1. Cotejo textual integral de SRC-005.
2. Mapeamento de cobertura do Banco Mestre integral para os documentos atuais, preservando histórico e status.
3. Reconciliação editorial do SRC-006, com índice temático e classificação de decisões candidatas sem presumir autoria ou aprovação.
4. Revisão humana de privacidade e direitos antes de qualquer publicação integral de históricos ou fontes extensas.
5. Conferência final de SRC-001 a SRC-010 e atualização do manifesto de proveniência.
6. Preparação e teste do pacote específico para as Fontes do Projeto GPT.

## 6. Regra de interpretação

Este relatório registra resultados técnicos de comparação. Não aprova propostas editoriais presentes nas fontes, não altera textos bíblicos e não transforma sugestões de chats em decisões oficiais. Toda decisão editorial continua subordinada ao registro formal de aprovação correspondente.


## 7. Inconsistência com a matriz de cobertura anterior

A matriz `MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md` afirma que, para SRC-008, a frase introdutória foi restaurada. Entretanto, o cotejo direto realizado neste relatório, entre o TXT original do ZIP e o arquivo atualmente presente na `main`, encontrou a ausência da frase “Quero propor uma distinção que deverá orientar nossas próximas revisões:”.

Há, portanto, uma divergência entre o registro da matriz e o estado atual do arquivo. Não é possível concluir, apenas com os dados examinados nesta etapa, se a frase foi restaurada em uma versão intermediária e posteriormente removida, se a matriz se referia a outra cópia, ou se o arquivo atual foi atualizado sem que a matriz acompanhasse a mudança.

**Ação executada nesta proposta:** a matriz foi corrigida para deixar de afirmar que a frase foi restaurada e para registrar a divergência da cópia atual. A alteração aguarda revisão e merge da PR #71. Até lá, prevalece a descrição limitada do cotejo direto deste relatório: a versão atualmente consultada na `main` não contém a frase presente no original do ZIP.


## 8. Cotejo das extrações SRC-005 e SRC-008 a SRC-010 dentro do Banco Mestre histórico

Além da comparação direta com os TXT originais do ZIP, foram comparadas as seções correspondentes incorporadas aos anexos do Banco Mestre histórico:

- **SRC-005:** a extração do Banco Mestre preserva o texto do original; a diferença localizada é a inclusão de linhas em branco e do delimitador `---` ao final da seção.
- **SRC-008:** a extração do Banco Mestre preserva a frase introdutória que está ausente do arquivo atual na `main`; a diferença final é apenas a inclusão de linhas em branco e do delimitador `---`.
- **SRC-009:** a extração do Banco Mestre preserva o texto do original; a diferença final é apenas a inclusão de linhas em branco e do delimitador `---`.
- **SRC-010:** o conteúdo extraído do Banco Mestre coincide com o original após a retirada do enquadramento de seção e dos espaços externos.

Esse resultado reforça que o Banco Mestre histórico contém cópias de referência úteis para a reconciliação das fontes. Não substitui o cotejo do arquivo atual SRC-005 na `main`, nem demonstra que a cópia do Banco Mestre tenha sido migrada para o repositório atual. A fonte histórica integral permanece preservada no backup e deve continuar vinculada ao seu hash e à sua proveniência.


## 9. Histórico Git do arquivo SRC-008

A consulta ao histórico GitHub do caminho SRC-008 retornou um único commit de inclusão do arquivo na `main` (commit `0fe5095cfe8d4bafb8f3fd3b6a90d3d52040ce53`, mensagem “sources: preserve original editorial discussion SRC-008__Reavaliar_o_esconderijo.txt”). Não foi identificado, nesse caminho, um commit posterior que tenha restaurado a frase ausente.

Assim, a afirmação anterior da matriz de que a frase foi restaurada não é sustentada pelo conteúdo atual nem pelo histórico consultado desse arquivo. A proposta de correção da matriz integra esta mesma PR; o TXT SRC-008 não foi alterado.


## 10. SRC-005 — divergência pontual identificada no cotejo do parágrafo final

A comparação do TXT original preservado no ZIP com a cópia atual na `main` identificou a seguinte diferença no parágrafo final da seção “5. Minha avaliação editorial”:

- **Original no ZIP:** o parágrafo que começa “O Documento Mestre estabelece justamente essa separação...” termina com duas referências FileCite: `<FileCite ref="turn9file1" line_range_start={103} line_range_end={118}/>` e `<FileCite ref="turn9file1" line_range_start={245} line_range_end={269}/>`.
- **Cópia atual na main:** preserva o parágrafo, mas não contém essas duas referências.
- **Tamanho:** original 16.979 bytes; cópia atual 16.834 bytes. A diferença de 145 bytes é compatível com a remoção das duas referências (146 caracteres UTF-8/ASCII) e a inclusão de uma quebra de linha final na cópia atual.
- **Localização:** seção 5, parágrafo final, aproximadamente linha 295 do original.

O restante do manuscrito permanece com o mesmo conteúdo substantivo na leitura comparativa realizada; esta constatação não equivale a certificação de equivalência binária. As referências remetem a um identificador histórico de arquivo (`turn9file1`) e não foram revalidadas como destinos funcionais. Portanto, não devem ser tratadas como citações operacionais até que sua origem seja recuperada e confirmada.

**Tratamento:** registrar a omissão e preservar o original. Não reinserir automaticamente referências potencialmente não resolvíveis. A cópia atual continua sendo derivada e não deve ser chamada de original integral. Nenhuma alteração foi feita no conteúdo do SRC-005 nesta etapa.


## 11. SRC-008 — restauração literal e verificação de identidade

Após o registro da divergência, foi restaurada na cópia de trabalho a frase introdutória presente no TXT original do ZIP:

> Quero propor uma distinção que deverá orientar nossas próximas revisões:

A alteração foi estritamente documental: reposição literal de conteúdo omitido, sem reformular a frase, sem alterar qualquer proposta editorial e sem modificar texto bíblico.

- Original no ZIP: 4.528 bytes; SHA-256 `698b60081da98dcdead648b85ad14edd809e0f5d582a5ff9101a209f91949b17`.
- Git blob SHA do original: `93bb9b12f969f69772ea0230c347bcac474705b6`.
- Git blob SHA da cópia restaurada: `93bb9b12f969f69772ea0230c347bcac474705b6`.
- Resultado: identidade byte a byte confirmada pelo Git blob SHA.
- A restauração foi proposta na PR #75; após o merge, a cópia na `main` passa a corresponder ao original preservado no ZIP.

A correção resolve a divergência de cópia do SRC-008. Não transforma as propostas contidas na discussão em decisões editoriais aprovadas.


## 12. SRC-005 — restauração literal das referências históricas

A cópia do SRC-005 na `main` foi restaurada ao conteúdo do TXT original do ZIP. A operação repôs as duas referências FileCite que haviam sido omitidas no parágrafo final da seção “5. Minha avaliação editorial” e removeu a quebra de linha final excedente, preservando exatamente os bytes do original.

- Original no ZIP: 16.979 bytes; SHA-256 `fe5ccdf17c3faff4b9f9e18dfcb4698705e30fe2ed209f9ccf8446dd6f27be0f`.
- Git blob SHA do original: `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`.
- Git blob SHA da cópia restaurada: `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`.
- Resultado: identidade byte a byte confirmada.

As referências foram preservadas por integridade histórica. Como apontam para `turn9file1`, não devem ser tratadas como links operacionais até que a origem seja recuperada e validada. A restauração não aprova o manuscrito nem valida suas afirmações bíblicas, terapêuticas ou científicas.

## 13. SRC-009 e SRC-010 — remoção de LF final excedente

O cotejo anterior havia identificado que o conteúdo textual de SRC-009 e SRC-010 era equivalente ao original, mas as cópias na `main` continham uma quebra de linha final adicional. Essa diferença foi corrigida sem alterar o texto.

- **SRC-009:** 4.048 bytes; Git blob SHA da cópia restaurada e do original `a1d84b7306ce0472bf24e2899533df1e6ce318bf`.
- **SRC-010:** 3.760 bytes; Git blob SHA da cópia restaurada e do original `34cfcb465d62af55e39f5c586229e17be5a873cc`.
- Resultado para ambos: identidade byte a byte confirmada após remoção exclusiva do LF final excedente.

As cópias na `main` agora correspondem aos respectivos originais do ZIP. As propostas contidas nesses arquivos continuam sendo propostas históricas, não decisões editoriais aprovadas por si mesmas.
