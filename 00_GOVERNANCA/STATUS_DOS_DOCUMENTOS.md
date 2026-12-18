# Status dos documentos normativos

| Documento | Fonte conhecida | Status de origem | Status consolidado no projeto |
|---|---|---|---|
| PDD editorial | PDD atualizado, 15/12/2026 | Declara diretrizes aprovadas | Base normativa editorial preservada; integrar as decisões posteriores e publicar versão consolidada após revisão |
| Documento Mestre de Estudos | Versão 1.0, 17/12/2026 | Declara aprovação metodológica | Versão 1.0 preservada como histórico aprovado em seu escopo; requer atualização para público geral e arquitetura dos três modelos |
| Manual de Publicação | Conteúdo identificado no histórico do projeto | Aprovação formal não confirmada | PENDENTE DE EXTRAÇÃO E FORMALIZAÇÃO |
| Plano Mestre | Diretrizes consolidadas nesta conversa | Aprovado como direção de trabalho | Versão inicial em consolidação no repositório |
| Banco Mestre | Fonte histórica integral e estrutura operacional do repositório | Não declarar conteúdo integral aprovado | Em consolidação; identidade, versionamento editorial e modelos de estudo formalizados na PR #37; implementação técnica e migração integral continuam pendentes |
| Salmo 91 | Estudo e decisões históricas disponíveis | Há redações e propostas em diferentes estados | Revisão integral necessária; não declarar texto integral aprovado |
| Salmo 23 | Decisões e histórico com sinais contraditórios de status | Redação final não reconciliada | Pendente de recuperação e confirmação documental |

## Atualização após a decisão da Issue #36 e a PR #37

A PR #37 foi mesclada em 18/12/2026. A documentação do modelo de dados agora formaliza `content_id` permanente, `version` independente, `status` por versão, `legacy_id` para identificadores históricos e o campo `study_model` separado de `content_type`, com os três valores oficiais. Isso resolve a pendência conceitual de identidade e versionamento apontada nas auditorias anteriores. Não significa que um banco de dados técnico tenha sido implementado, que toda a fonte histórica de 300.526 bytes tenha sido migrada ou que conteúdos tenham sido aprovados.

## Regra
Este quadro não revoga aprovações históricas documentadas. Distingue a aprovação de uma versão em seu escopo original da sua vigência como norma atual. Qualquer consolidação deve preservar a versão anterior e explicar as mudanças.
