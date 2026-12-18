# Auditoria de equivalência integral — SRC-009 e SRC-010

**Status:** equivalência byte a byte do conteúdo original acrescido de uma única quebra de linha LF final, confirmada por Git blob SHA-1.

## Método

Para cada TXT original do backup V1.0:
1. Foram lidos os bytes originais diretamente do ZIP.
2. Foi calculado o Git blob SHA-1 esperado para os bytes originais acrescidos de exatamente um byte LF (`0A`).
3. O resultado foi comparado com o blob SHA retornado pelo GitHub para o arquivo em `main`.

A comparação por hash de blob Git é sensível a qualquer diferença de byte, inclusive espaços, acentos, pontuação, marcações e quebras de linha internas.

## SRC-009

- Caminho no repositório: `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-009__Reavaliar_o_esconderijo_2.txt`
- Tamanho original no ZIP: 4.048 bytes.
- SHA-256 original: `31715a6c2bfb98d042ce316f1b7763926ae02d49bc9b485f224991131aab6a29`.
- Git blob SHA-1 dos bytes originais sem alteração: `a1d84b7306ce0472bf24e2899533df1e6ce318bf`.
- Git blob SHA-1 dos bytes originais acrescidos de LF final: `274398b0b2b0692b6ef2ad9d70e76e9914150319`.
- GitHub blob SHA-1 em `main`: `274398b0b2b0692b6ef2ad9d70e76e9914150319`.

**Resultado:** igualdade byte a byte após acrescentar exclusivamente uma quebra de linha LF ao final. Nenhuma outra diferença.

## SRC-010

- Caminho no repositório: `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-010__Reavaliar_o_esconderijo_3.txt`
- Tamanho original no ZIP: 3.760 bytes.
- SHA-256 original: `00855fb749fa86c7908ad98894a6243a6aac456d8607f7287ad6466dc95c721c`.
- Git blob SHA-1 dos bytes originais sem alteração: `34cfcb465d62af55e39f5c586229e17be5a873cc`.
- Git blob SHA-1 dos bytes originais acrescidos de LF final: `f3928d0eab4e8a8e506d46c1feac38337c5ca96e`.
- GitHub blob SHA-1 em `main`: `f3928d0eab4e8a8e506d46c1feac38337c5ca96e`.

**Resultado:** igualdade byte a byte após acrescentar exclusivamente uma quebra de linha LF ao final. Nenhuma outra diferença.

## Conclusão

As duas transcrições SRC-009 e SRC-010 são integralmente equivalentes aos respectivos arquivos originais, exceto pela presença de uma quebra de linha LF final nas cópias versionadas no GitHub.

Essa diferença é uma normalização técnica convencional e não representa alteração ou perda de conteúdo. Não há necessidade de criar cópias reconciliadas nem modificar os arquivos atuais.

Esta auditoria certifica somente a integridade textual dessas duas transcrições em relação aos TXT do backup. Não confere aprovação editorial ou teológica às propostas contidas nas fontes.
