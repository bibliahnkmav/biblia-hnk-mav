# Auditoria dos documentos DOCX originais — Backup V1.0

**Data da auditoria:** 18/12/2026  
**Fonte de conferência:** `HNK-MAV-BACKUP-DATABASE-V1.0.zip`  
**Finalidade:** registrar proveniência, integridade identificada e estado de preservação dos documentos Word originais.

## 1. Inventário dos DOCX

| SRC | Documento | Tamanho no ZIP (bytes) | SHA-256 |
|---|---|---:|---|
| SRC-001 | BIBLIA HNK MAV - ESTUDO - Salmo 91.docx | 34.512 | `aa5a3b688bca129404742ebcad60e311fa9c2043367ee9ad0da0de38626b3d88` |
| SRC-003 | Documento_Mestre_Estudos_Biblicos_HNK.docx | 44.397 | `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c` |
| SRC-006 | HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.docx | 474.333 | `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af` |
| SRC-007 | PDD_Projeto_Espiritualidade_Versao_Atualizada.docx | 40.248 | `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba` |

Os hashes acima foram calculados diretamente sobre os bytes dos quatro arquivos extraídos do ZIP. O ZIP possui manifesto SHA-256 próprio, cuja auditoria anterior confirmou 45 de 45 entradas.

## 2. Estado de preservação no repositório

- **SRC-001:** transcrição textual extraída existe no backup; a presença do DOCX binário na `main` ainda não foi confirmada.
- **SRC-003:** transcrição e materiais derivados foram preservados em PR anterior; o DOCX binário original ainda não foi confirmado na `main`.
- **SRC-006:** transcrição textual extraída existe no backup; por seu tamanho e natureza de histórico de conversas, requer migração controlada e revisão de dados pessoais/sensíveis antes de publicação. O DOCX binário original ainda não foi confirmado na `main`.
- **SRC-007:** transcrição textual e documento PDD derivado foram preservados em PR anterior; o DOCX binário original ainda não foi confirmado na `main`.

**Importante:** esta auditoria não declara que os binários DOCX estejam armazenados no GitHub. Registra os hashes e a necessidade de preservar os originais. A transcrição em Markdown/TXT não substitui o documento Word original.

## 3. Próximos passos de preservação

1. Incorporar os quatro DOCX binários em armazenamento Git adequado, mantendo os bytes originais e conferindo o SHA-256 após a recuperação do GitHub.
2. Se o tamanho ou a política de armazenamento recomendar Git LFS ou armazenamento de objetos, documentar a solução e manter links/identificadores permanentes no repositório.
3. Preservar as transcrições como derivados, com relação explícita ao SRC de origem.
4. Revisar SRC-006 antes de publicação integral, identificando dados pessoais, informações sensíveis e conteúdo de terceiros. Não remover conteúdo do original; se necessário, publicar uma cópia de acesso com tratamento documentado e restringir a circulação do original.
5. Atualizar o manifesto de proveniência somente após confirmar a preservação binária e os hashes no destino.

## 4. Limites desta auditoria

- Integridade do ZIP em relação ao manifesto não prova, por si só, que os arquivos DOCX já foram publicados no repositório.
- Hashes identificam os bytes de origem, não aprovação editorial.
- Transcrições podem perder elementos de formatação, comentários, imagens, tabelas, metadados e estrutura do DOCX.
- Nenhum documento é considerado normativo ou editorialmente aprovado apenas por estar inventariado ou preservado.

## 5. Decisão de preservação recomendada

Manter os quatro DOCX como fontes originais imutáveis. Qualquer atualização editorial deve ocorrer em um novo arquivo derivado, com versão, data, responsável e vínculo ao SRC de origem.