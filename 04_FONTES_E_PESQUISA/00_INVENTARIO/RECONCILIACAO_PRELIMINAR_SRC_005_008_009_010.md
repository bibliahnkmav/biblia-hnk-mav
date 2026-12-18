# Reconciliação textual preliminar — SRC-005 e SRC-008 a SRC-010

**Status:** relatório de achados pontuais; reconciliação integral ainda pendente.  
**Base de comparação:** TXT original extraído do backup HNK-MAV-BACKUP-DATABASE-V1.0 e conteúdo atualmente versionado em `main`.  
**Regra:** nenhuma fonte histórica foi alterada nesta auditoria.

## 1. SRC-005 — estudo bíblico com nova versão

- Original: 16.459 caracteres, 304 linhas.
- GitHub: 16.314 caracteres, 305 linhas.
- Diferença observada: o original contém, ao final da seção “Minha avaliação editorial”, duas referências `<FileCite>` ao Documento Mestre:
  - `<FileCite ref="turn9file1" line_range_start={103} line_range_end={118}/>`
  - `<FileCite ref="turn9file1" line_range_start={245} line_range_end={269}/>`
- As duas referências não aparecem no conteúdo atualmente versionado.
- A estrutura do manuscrito `<WritingBlock id="73184" variant="document">` está presente no conteúdo do GitHub consultado.
- Classificação: **omissão confirmada de elementos de citação/rastreabilidade**. Não há evidência de que o corpo do manuscrito tenha sido alterado nesta verificação pontual.
- A ausência das referências não autoriza reconstruir seus destinos ou afirmar que o documento citado permanece idêntico à versão histórica.

## 2. SRC-008 — reavaliação do esconderijo

- Original: 4.409 caracteres, 103 linhas.
- GitHub: 4.336 caracteres, 102 linhas.
- O original contém, na seção “5. Um princípio que considero fundamental”, a frase:
  `Quero propor uma distinção que deverá orientar nossas próximas revisões:`
- Essa frase não aparece na versão atualmente versionada. O conteúdo passa diretamente do título da seção para o bloco explicativo.
- Classificação: **omissão textual confirmada**. É uma frase de enquadramento editorial que introduz a distinção subsequente; não é possível presumir que sua retirada tenha sido intencional.
- A diferença de tamanho é compatível com a frase e sua quebra de linha; isso não substitui uma comparação integral de todos os caracteres.

## 3. SRC-009 — reavaliação do esconderijo 2

- Original: 3.948 caracteres, 81 linhas.
- GitHub: 3.949 caracteres, 82 linhas.
- O arquivo original termina sem quebra de linha final; o conteúdo versionado apresenta uma quebra de linha final.
- Classificação: **diferença de terminação de arquivo identificada**. Não foi identificada, na inspeção realizada, uma omissão textual substantiva.
- A equivalência integral do corpo ainda não está certificada por comparação automatizada completa.

## 4. SRC-010 — reavaliação do esconderijo 3

- Original: 3.668 caracteres, 87 linhas.
- GitHub: 3.669 caracteres, 88 linhas.
- O arquivo original termina sem quebra de linha final; o conteúdo versionado apresenta uma quebra de linha final.
- Classificação: **diferença de terminação de arquivo identificada**. Não foi identificada, na inspeção realizada, uma omissão textual substantiva.
- A equivalência integral do corpo ainda não está certificada por comparação automatizada completa.

## 5. Conclusão e encaminhamento

Achados confirmados nesta etapa:
1. SRC-005: duas referências `FileCite` ausentes na versão do GitHub.
2. SRC-008: uma frase introdutória ausente na versão do GitHub.
3. SRC-009 e SRC-010: diferença explicada pela quebra de linha final; equivalência integral do corpo ainda não certificada.

**Não executar substituição silenciosa dos arquivos existentes.** Recomenda-se preservar os arquivos atuais como registro do que foi inicialmente versionado e, após revisão, acrescentar correções em commits rastreáveis ou criar versões reconciliadas com proveniência explícita.

Esta verificação é pontual, baseada nos trechos e limites identificados; não deve ser descrita como certificação byte a byte nem como diff integral de todos os parágrafos. A próxima etapa é uma comparação automatizada integral e a decisão documentada sobre como preservar as referências de citação e a frase omitida.
