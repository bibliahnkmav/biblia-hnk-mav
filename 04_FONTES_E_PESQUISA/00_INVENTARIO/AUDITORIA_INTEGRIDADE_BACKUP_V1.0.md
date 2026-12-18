# AUDITORIA DE INTEGRIDADE DO BACKUP HNK-MAV V1.0

**Data da verificação:** 18/12/2026  
**Arquivo auditado:** `HNK-MAV-BACKUP-DATABASE-V1.0.zip`  
**Tamanho:** 810.666 bytes  
**Entradas no ZIP:** 46 (incluindo o próprio manifesto SHA-256)  
**Resultado do manifesto:** 45 de 45 arquivos listados conferidos com sucesso; nenhuma divergência encontrada.

## 1. Resultado de integridade
O manifesto `09_BACKUP_E_MANIFESTO/MANIFESTO_SHA256.txt` foi lido e cada hash listado foi recalculado a partir do conteúdo interno do ZIP. Todos os 45 hashes corresponderam. Isso comprova a integridade dos arquivos em relação ao manifesto incluído no próprio pacote; não constitui, por si só, prova de autenticidade externa do pacote ou de que o manifesto foi assinado por uma autoridade independente.

## 2. Materiais centrais identificados

| Material | Tamanho no ZIP | Situação no repositório |
|---|---:|---|
| Banco Mestre completo inicial (Markdown) | 300.526 bytes | Ainda não incorporado integralmente; existe registro/índice histórico separado |
| Especificação Banco Mestre 2.0 | 2.168 bytes | Pendente de migração integral |
| Estudo histórico do Salmo 23 | 24.407 bytes | Pendente de migração integral |
| Texto HNK-MAV do Salmo 23 | 2.668 bytes | Transcrição já incorporada no PR #6; deve ser comparada byte a byte com a fonte antes de fechar a auditoria |
| DOCX — estudo do Salmo 91 | 34.512 bytes | Binário original pendente |
| DOCX — Documento Mestre 1.0 | 44.397 bytes | Binário original pendente |
| DOCX — histórico de chat HNK-MAV | 474.333 bytes | Binário original pendente |
| DOCX — PDD atualizado | 40.248 bytes | Binário original pendente |
| Manual de Publicação 1.0 (minuta) | 3.574 bytes | Minuta Markdown já transposta; conferir igualdade com fonte do ZIP |
| PDD 2.0 e Documento Mestre 2.0 (minutas) | 7.267 e 7.452 bytes | Minutas já transpostas; conferir igualdade integral com fonte do ZIP |

## 3. Estrutura do pacote
O ZIP contém 46 entradas distribuídas entre governança, Banco Mestre, fontes originais, histórico e decisões, especificação de desenvolvimento, padrões e modelos, conteúdo HNK-MAV, governança editorial, publicação e manifesto de backup.

Há arquivos duplicados deliberadamente entre `02_FONTES_ORIGINAIS/` e `03_HISTORICO_E_DECISOES/`, incluindo transcrições extraídas. Não remover duplicidades sem comparar conteúdo e registrar a relação entre original e derivado.

## 4. Próxima migração prioritária
1. Incorporar integralmente `BANCO_MESTRE_COMPLETO_INICIAL.md` (300.526 bytes), sem reclassificar todos os seus itens como aprovados.
2. Incorporar o estudo histórico do Salmo 23 como fonte histórica, preservando sua estrutura e alertas de escopo.
3. Incorporar `BANCO_MESTRE_ESPECIFICACAO_2.0.md`, estados editoriais, manifestos e inventário.
4. Preservar os quatro DOCX originais como binários e registrar seus hashes.
5. Comparar os arquivos Markdown já migrados com as versões do ZIP; corrigir qualquer diferença sem sobrescrever histórico silenciosamente.
6. Auditar conteúdo, fontes e direitos antes de publicar materiais de terceiros.

## 5. Limites
- A conferência 45/45 verifica consistência com o manifesto interno do ZIP.
- O pacote não prova que cada documento está aprovado ou vigente.
- Arquivos extraídos de conversas são evidência histórica, não aprovação automática.
- O Salmo 91 continua sujeito a revisão teológico-editorial versículo por versículo.
- O Salmo 23 preserva redação aprovada no histórico, mas a revisão de fontes e a organização dos três modelos continuam pendentes.

**Conclusão:** o backup está íntegro em relação ao manifesto SHA-256 que o acompanha. A prioridade técnica agora é migrar o Banco Mestre completo e o estudo histórico do Salmo 23, preservando os status editoriais e a proveniência.
