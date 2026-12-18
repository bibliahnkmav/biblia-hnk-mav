# Auditoria de conteúdo do Banco Mestre completo — backup V1.0

**Origem:** `HNK-MAV-BACKUP-DATABASE-V1.0.zip`  
**Arquivo:** `01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`  
**Tamanho:** 300.526 bytes  
**SHA-256:** `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`  
**Status:** fonte auditada e identificada; migração integral do arquivo ainda pendente.

## Conteúdo identificado
O arquivo não é apenas um índice. Ele contém:
- Banco Mestre central, princípios editoriais, hierarquia metodológica, arquitetura, modelos de dados e governança;
- anexos com transcrições de fontes SRC-001 a SRC-010;
- texto-base do Salmo 91;
- material de estudo e manuscrito de palestra do Salmo 91;
- registros da discussão editorial sobre “esconderijo”, “habitar” e a simplificação por extensão explicativa;
- material sobre as três bases de estudo e a estrutura de mensagens de até 20 minutos.

## Observação crítica
O arquivo reúne documentos de naturezas e estados diferentes: diretrizes, propostas, textos bíblicos, estudos, manuscritos e trechos de conversas. Portanto, não deve ser publicado como se fosse um único documento normativo aprovado. A migração deve preservar o arquivo integral como fonte histórica e, em paralelo, decompor seus conteúdos em arquivos independentes, cada qual com SRC-ID, tipo, versão, proveniência e status.

## Conferência de integridade
O manifesto SHA-256 interno do ZIP foi conferido: 45 de 45 arquivos listados tiveram correspondência correta. O SHA-256 acima identifica especificamente o Banco Mestre completo.

## Plano de decomposição
1. Preservar o arquivo integral, sem edição, em área de fontes originais.
2. Separar cada fonte SRC em arquivo próprio, sem alterar seu conteúdo.
3. Classificar cada item como texto bíblico, estudo teológico, devocional, palestra, decisão, proposta ou conversa.
4. Registrar status editorial e evidência de aprovação individualmente.
5. Confrontar duplicidades com arquivos DOCX e demais fontes, mantendo divergências documentadas.
6. Só depois consolidar os documentos vigentes e preparar o Banco Mestre estruturado.

## Salmo 23
O estudo histórico separado também foi identificado no ZIP:
- Caminho: `06_CONTEUDO_HNK_MAV/SALMOS/SALMO_23/ESTUDO_BASE_HISTORICO_SALMO_23.md`
- Tamanho: 24.407 bytes
- SHA-256: `6cac1017ad9ebdd5f3bc0d85a41725dd827a72b38ba48c9e181e0ae704f393e8`

Ele deve ser preservado integralmente antes de produzir os três modelos oficiais de estudo. Nesta etapa não foi alterado nem resumido.
## Revalidação de integridade do backup

Em 18/12/2026, o manifesto SHA-256 interno do ZIP foi revalidado contra os bytes dos arquivos armazenados: 45 de 45 arquivos conferidos, sem divergências. O pacote tem 810.666 bytes e SHA-256 `12af4271e3285bc425707eb7e912d9ef491fd10a9e4d3d6a32e22a5307583125`. O Banco Mestre central tem 300.526 bytes e SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

A conferência valida a integridade interna do backup, não a equivalência dos arquivos no GitHub. A comparação origem-destino permanece pendente. O procedimento e os limites estão registrados em `RELATORIO_REVALIDACAO_INTEGRIDADE_BACKUP_V1.md`.
