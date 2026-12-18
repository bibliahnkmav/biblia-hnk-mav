# Manifesto de proveniência — Backup HNK-MAV V1.0

**Status:** registro técnico de proveniência; não é aprovação editorial ou teológica.  
**Fonte:** arquivo `HNK-MAV-BACKUP-DATABASE-V1.0.zip`, recebido no projeto e auditado localmente.  
**Raiz interna:** `HNK-MAV-REPOSITORIO-INICIAL/`.

## Resultado da verificação

- O arquivo ZIP contém 46 entradas, incluindo diretórios.
- O manifesto interno lista 45 arquivos; os 45 hashes SHA-256 foram conferidos com os bytes extraídos e coincidiram.
- Esta verificação demonstra integridade dos arquivos em relação ao manifesto do próprio backup. Não demonstra autoria, atualidade, aprovação ou correção doutrinária.
- O arquivo `01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md` tem 300.526 bytes e SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.
- O estudo histórico do Salmo 23 tem 24.407 bytes e SHA-256 `6cac1017ad9ebdd5f3bc0d85a41725dd827a72b38ba48c9e181e0ae704f393e8`.

## Fontes originais identificadas

| SRC | Arquivo | Bytes | SHA-256 |
|---|---|---:|---|
| SRC-001 | BIBLIA HNK MAV - ESTUDO - Salmo 91.docx | 34.512 | `aa5a3b688bca129404742ebcad60e311fa9c2043367ee9ad0da0de38626b3d88` |
| SRC-002 | Branch · ESTUDOS BIBLICOS COM NOVA VERSÃO.txt | 1.912 | `d968d88be5b4bc28ed8c7b016650fb8b9080ec60134ac6915e124f247f4125b2` |
| SRC-003 | Documento_Mestre_Estudos_Biblicos_HNK.docx | 44.397 | `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c` |
| SRC-004 | ESTUDOS BIBLICOS COM NOVA VERSÃO.txt | 4.068 | `f2a2391ecf890ab720936af1a15c5ed226763ecabe9a541dc43b60b77538bb17` |
| SRC-005 | ESTUDOS BIBLICOS COM NOVA VERSÃO_2.txt | 16.979 | `fe5ccdf17c3faff4b9f9e18dfcb4698705e30fe2ed209f9ccf8446dd6f27be0f` |
| SRC-006 | HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.docx | 474.333 | `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af` |
| SRC-007 | PDD_Projeto_Espiritualidade_Versao_Atualizada.docx | 40.248 | `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba` |
| SRC-008 | Reavaliar o esconderijo.txt | 4.528 | `698b60081da98dcdead648b85ad14edd809e0f5d582a5ff9101a209f91949b17` |
| SRC-009 | Reavaliar o esconderijo_2.txt | 4.048 | `31715a6c2bfb98d042ce316f1b7763926ae02d49bc9b485f224991131aab6a29` |
| SRC-010 | Reavaliar o esconderijo_3.txt | 3.760 | `00855fb749fa86c7908ad98894a6243a6aac456d8607f7287ad6466dc95c721c` |

Os nomes acima são os nomes originais no diretório `02_FONTES_ORIGINAIS/` do backup. Os identificadores SRC pertencem ao inventário do backup e devem ser preservados como identificadores de proveniência, sem presumir que representem ordem cronológica ou hierarquia de autoridade.

## Observações de integridade e duplicidade

O backup também contém transcrições extraídas em `03_HISTORICO_E_DECISOES/`. Algumas têm hash idêntico ao arquivo-fonte TXT correspondente; outras são extrações de DOCX e, portanto, têm bytes e hashes diferentes do documento binário original. Uma transcrição não substitui o original.

O arquivo `BANCO_MESTRE_COMPLETO_INICIAL.md` é heterogêneo: reúne diretrizes, especificações, anexos, propostas, manuscritos, textos bíblicos, discussões editoriais e materiais metodológicos. Deve ser preservado como fonte histórica integral e decomposto em entregas rastreáveis. Não deve ser promovido em bloco a documento normativo vigente.

## Próximas etapas de migração

1. Preservar os arquivos originais, inclusive DOCX, sem conversão destrutiva.
2. Publicar transcrições pesquisáveis como derivados, sempre vinculados ao SRC original e identificados como transcrição.
3. Decompor o Banco Mestre completo em unidades por natureza documental, registrando localização original, hash, status e relação com decisões posteriores.
4. Auditar comparativamente os textos bíblicos e estudos antes de qualquer declaração de aprovação.
5. Registrar decisões editoriais posteriores como decisões datadas; não apagar nem reescrever silenciosamente o histórico.

## Limitação desta entrega

Este arquivo registra a conferência de integridade e a identificação das fontes. Não contém os bytes integrais do Banco Mestre completo nem dos DOCX originais. A migração desses arquivos para o GitHub permanece pendente até que sejam efetivamente adicionados e seus hashes verificados no repositório.
