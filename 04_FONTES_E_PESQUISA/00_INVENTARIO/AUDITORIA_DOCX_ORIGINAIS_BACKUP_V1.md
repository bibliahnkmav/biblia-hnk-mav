# Auditoria das fontes DOCX originais — Backup V1.0

**Data da revisão:** 18/12/2026  
**Fonte de conferência:** `HNK-MAV-BACKUP-DATABASE-V1.0.zip`  
**Finalidade:** registrar proveniência, conteúdo textual recuperável e situação de migração das fontes DOCX, em conformidade com a decisão de Markdown como formato canônico.

## 1. Inventário de proveniência

| SRC | Documento de origem | Tamanho no ZIP (bytes) | SHA-256 do arquivo de origem |
|---|---|---:|---|
| SRC-001 | BIBLIA HNK MAV - ESTUDO - Salmo 91.docx | 34.512 | `aa5a3b688bca129404742ebcad60e311fa9c2043367ee9ad9ad0de38626b3d88` |
| SRC-003 | Documento_Mestre_Estudos_Biblicos_HNK.docx | 44.397 | `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c` |
| SRC-006 | HISTORICO CHAT - BIBLIA DE ESTUDO HNK-MAV.docx | 474.333 | `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af` |
| SRC-007 | PDD_Projeto_Espiritualidade_Versao_Atualizada.docx | 40.248 | `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba` |

Os tamanhos e hashes identificam os arquivos originais dentro do backup. A integridade do ZIP em relação ao seu manifesto foi verificada anteriormente (45 de 45 entradas). Esses dados não representam hash das transcrições Markdown.

## 2. Regra de armazenamento vigente

A decisão registrada em `DEC-2026-12-18-002-MARKDOWN-COMO-FORMATO-CANONICO.md` estabelece Markdown como formato canônico de armazenamento, revisão, versionamento e publicação do conteúdo textual.

Consequentemente:
- Não é requisito manter os arquivos DOCX binários no repositório.
- O conteúdo relevante deve ser transferido para Markdown, preservando estrutura, conteúdo, proveniência e status.
- A conversão pura não autoriza resumir, corrigir, atualizar, harmonizar ou reescrever o conteúdo.
- A transcrição Markdown não deve ser descrita como cópia byte a byte do DOCX.
- A preservação do arquivo original no backup e seu hash de origem devem continuar documentados.

## 3. Situação das fontes

| SRC | Conteúdo recuperável | Situação de migração textual | Cuidados e próxima ação |
|---|---|---|---|
| SRC-001 | Estudo do Salmo 91; há extração TXT no backup | Extração examinada nesta auditoria; migração Markdown dedicada ainda não confirmada | Pode avançar para transcrição fiel, preservando como fonte histórica e sem declarar aprovação atual |
| SRC-003 | Documento Mestre de Estudos Bíblicos; transcrição e materiais derivados foram preservados em PR anterior | Conteúdo textual já representado no repositório em Markdown | Manter a versão histórica e distinguir sua aprovação original da vigência de uma futura versão consolidada |
| SRC-006 | Histórico extenso de conversas e decisões; há extração TXT no backup | Migração integral não autorizada nem confirmada | Revisão de privacidade, conteúdo de terceiros, dados pessoais/sensíveis e classificação editorial antes de qualquer publicação integral |
| SRC-007 | PDD atualizado; transcrição e materiais derivados foram preservados em PR anterior | Conteúdo textual já representado no repositório em Markdown | Preservar a versão histórica e controlar alterações por nova versão, sem apagar decisões anteriores |

## 4. Observações específicas da inspeção textual

### SRC-001 — Estudo do Salmo 91

A extração TXT contém o texto HNK do Salmo 91 e um estudo expositivo com introdução, desenvolvimento por blocos de versículos e oração final. O material dialoga com o contexto de recuperação e apresenta uma ressalva importante: confiar em Deus não significa afirmar que a pessoa nunca enfrentará dificuldades, medo ou sofrimento.

A inspeção automatizada inicial não identificou padrões de e-mail, telefone ou CPF na extração TXT. Isso é apenas uma triagem técnica, não uma garantia absoluta de ausência de dados pessoais ou de conteúdo de terceiros. A fonte permanece histórica e requer comparação com as decisões editoriais posteriores antes de qualquer uso como texto vigente.

### SRC-006 — Histórico de conversas

A extração TXT é extensa e reúne conteúdos de naturezas diferentes, incluindo:
- diretrizes editoriais e propostas de padrão;
- discussões sobre os Salmos 23 e 91;
- versões e minutas de documentos;
- decisões metodológicas e instruções de trabalho;
- mensagens de conversa e registros de contexto.

A triagem automatizada não identificou padrões de e-mail, telefone ou CPF, mas não substitui leitura contextual. Antes de publicar qualquer transcrição integral, é necessário revisar nomes, histórias pessoais, referências identificáveis, dados sensíveis, conteúdo de terceiros, direitos autorais e trechos que possam ter sido fornecidos em contexto privado.

A extração integral deve permanecer como fonte de trabalho não publicada até a conclusão dessa revisão. Podem ser produzidos documentos derivados com decisões e diretrizes pertinentes, desde que cada item seja rastreável à fonte e tenha seu status validado. Não converter automaticamente todo o histórico de conversa em norma vigente.

## 5. Limites da auditoria

- Os hashes desta página identificam os DOCX de origem no ZIP, não as transcrições no GitHub.
- A inspeção de padrões não comprova ausência total de dados pessoais ou sensíveis.
- A transcrição textual pode não reproduzir elementos não textuais do DOCX, como imagens, comentários, notas, tabelas complexas ou metadados.
- A preservação ou migração de uma fonte não equivale a aprovação teológica, editorial ou normativa.
- A publicação de materiais de terceiros depende de verificação de direitos e licenças.

## 6. Próximas ações controladas

1. Migrar SRC-001 para Markdown em arquivo próprio, preservando seu conteúdo e classificando-o como fonte histórica.
2. Concluir a revisão de privacidade e classificação de SRC-006 antes de decidir quais trechos podem ser publicados.
3. Quando houver extração derivada de SRC-006, registrar a relação entre cada documento derivado e a fonte, sem expor material privado desnecessário.
4. Atualizar o inventário documental após cada migração confirmada.
5. Não usar a existência de uma transcrição como evidência de aprovação ou de equivalência byte a byte com o DOCX original.

