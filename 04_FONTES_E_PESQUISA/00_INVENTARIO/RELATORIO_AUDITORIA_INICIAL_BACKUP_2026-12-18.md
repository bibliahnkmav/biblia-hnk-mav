# Relatório de auditoria inicial do backup HNK-MAV

**Arquivo examinado:** `HNK-MAV-BACKUP-DATABASE-V1.0.zip`  
**Data da auditoria:** 18/12/2026  
**Escopo desta etapa:** integridade estrutural do ZIP, conferência do manifesto SHA-256, identificação de duplicidades binárias e leitura de registros centrais.  
**Status:** auditoria inicial concluída; auditoria editorial e de direitos autorais ainda pendente.

## 1. Integridade do arquivo

- O ZIP contém 46 entradas.
- O teste estrutural do arquivo não identificou membro corrompido.
- O conteúdo total descompactado é de 1.305.861 bytes.
- O manifesto contém 45 registros de hash, sem incluir a si próprio.
- Os 45 hashes listados foram conferidos com os arquivos correspondentes: **45 correspondências e nenhuma divergência**.

Isso confirma a integridade dos arquivos em relação ao manifesto fornecido, mas não prova por si só que o conjunto seja completo ou que todas as decisões editoriais estejam atualizadas.

## 2. Duplicidades identificadas

O arquivo `00_GOVERNANCA/DUPLICIDADES_E_NOTAS.md` afirma que não foram detectadas duplicidades binárias exatas. A verificação independente encontrou, porém, seis pares de arquivos com SHA-256 idêntico, cada par composto por uma fonte original e sua cópia em histórico/extração:

- SRC-002 e `03_HISTORICO_E_DECISOES/SRC-002__conteudo_extraido.txt`;
- SRC-004 e `03_HISTORICO_E_DECISOES/SRC-004__conteudo_extraido.txt`;
- SRC-005 e `03_HISTORICO_E_DECISOES/SRC-005__conteudo_extraido.txt`;
- SRC-008 e `03_HISTORICO_E_DECISOES/SRC-008__conteudo_extraido.txt`;
- SRC-009 e `03_HISTORICO_E_DECISOES/SRC-009__conteudo_extraido.txt`;
- SRC-010 e `03_HISTORICO_E_DECISOES/SRC-010__conteudo_extraido.txt`.

As cópias não foram removidas. A distinção entre fonte recebida e derivado histórico pode ser útil para rastreabilidade, mas o relatório de duplicidades precisa ser corrigido para refletir os hashes encontrados.

## 3. Estados editoriais que o próprio backup registra

- **PDD:** em consolidação; confirmar aprovação formal e produzir versão controlada.
- **Documento Mestre:** DOCX 1.0 e minuta 2.0; consolidar e validar status final.
- **Manual de Publicação:** minuta; aprovação formal pendente.
- **Banco Mestre:** em consolidação.
- **Salmo 91:** material-base existente, em revisão; auditoria verso a verso pendente.
- **Salmo 23:** o backup contém uma redação identificada como aprovada no histórico, mas registra que a auditoria textual comparativa e a organização dos três modelos de estudo ainda precisam ser concluídas.

O arquivo de status do Salmo 91 determina revisão especial dos versículos 3, 7 e 10 e alerta contra promessas de imunidade ao sofrimento, doença, violência ou crise.

## 4. Decisões de preservação

- Manter todas as fontes originais sem sobrescrevê-las.
- Não converter minutas em documentos aprovados.
- Não publicar texto bíblico como definitivo sem evidência de aprovação por item/versículo.
- Manter separados texto bíblico, notas, comentários, estudos e aplicações.
- Tratar os três modelos de estudo como entregáveis distintos, fundamentados no estudo Teológico-Espiritual.

## 5. Próximas etapas

1. Corrigir o registro de duplicidades, preservando todos os arquivos e sua proveniência.
2. Comparar os DOCX originais do ZIP com os documentos recebidos separadamente.
3. Auditar o Banco Mestre completo, as minutas PDD 2.0/Documento Mestre 2.0 e o Manual de Publicação.
4. Verificar direitos autorais/licenças das fontes antes de publicar cópias integrais.
5. Auditar o Salmo 91 verso a verso e recuperar/evidenciar o histórico editorial do Salmo 23.
6. Só então propor consolidações normativas e migrações de conteúdo bíblico.

---
Este relatório documenta apenas verificações efetivamente realizadas nesta etapa. Não constitui aprovação teológica, editorial ou jurídica do conteúdo.
