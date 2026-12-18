---
id: AUD-BM-002
tipo: auditoria-comparativa
fonte: "BANCO_MESTRE_COMPLETO_INICIAL.md"
escopo: "Seções 1–5 e 11–16"
status: "relatório de auditoria; não altera documentos normativos nem aprova conteúdo"
data: 2026-12-18
---

# Auditoria comparativa — seções restantes do Banco Mestre

## 1. Objetivo e base examinada

Este relatório conclui a comparação das seções 1–5 e 11–16 do arquivo histórico `BANCO_MESTRE_COMPLETO_INICIAL.md` com a estrutura e os documentos já existentes na branch `main`.

Fonte no backup:
- Arquivo: `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`
- Tamanho: 300.526 bytes.
- SHA-256: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

O hash identifica a fonte no backup, não este relatório. A comparação foi feita sobre o conteúdo textual da fonte e os documentos atualmente presentes no repositório. Este documento registra cobertura, divergências e pendências; não é uma transcrição integral e não altera silenciosamente os documentos comparados.

## 2. Resultado por seção

### Seção 1 — Finalidade e autoridade

**Cobertura encontrada:** `01_BANCO_MESTRE/README.md`, Plano Mestre e princípios editoriais consolidados já estabelecem a função de organização do Banco Mestre, os vínculos de proveniência, a fonte oficial versionada e a regra de que existência/merge não significam aprovação.

**Conclusão:** cobertura conceitual suficiente. Não criar uma segunda declaração de autoridade que concorra com a governança atual.

### Seção 2 — Princípios editoriais centrais

**Cobertura encontrada:** `00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md` e `00_GOVERNANCA/PLANO_MESTRE/PLANO_MESTRE_HNK_MAV.md` registram fidelidade bíblica, preservação de imagens, simplificação explicativa, familiaridade bíblica, acessibilidade, distinção entre Bíblia e estudo e prevenção de duplicação.

**Conclusão:** cobertura conceitual encontrada. O PDD controlado continua sendo a autoridade editorial para decisões de adaptação do texto bíblico; o arquivo de princípios é referência derivada, não substituto do PDD.

### Seção 3 — Hierarquia metodológica dos estudos

**Cobertura encontrada:** o Plano Mestre registra a hierarquia Bíblia HNK-MAV, abordagem terapêutico-espiritual e NA complementar quando pertinente, além dos três modelos obrigatórios: Teológico-Espiritual, Terapêutico-Devocional e Focado para Espiritualidade.

**Divergência/atualização:** a fonte histórica descreve a hierarquia, mas não contém a especificação completa dos três modelos que foi consolidada posteriormente.

**Conclusão:** cobertura atual mais completa no Plano Mestre. Não duplicar o conteúdo antigo como norma paralela.

### Seção 4 — Arquitetura de conteúdo

**Cobertura encontrada:** princípios consolidados e Plano Mestre documentam tipos de conteúdo (TB, NE, CB, ATE, EA, MP, GUIA e REF) e níveis de publicação.

**Atualização posterior:** a distinção entre arquitetura editorial e esquema de armazenamento foi mantida. A decisão da Issue #36 foi implementada na PR #37, mesclada em 18/12/2026: identidade permanente (`content_id`), versão editorial independente (`version`), status por versão, preservação de `legacy_id` e separação entre `content_type` e `study_model`.

**Conclusão atualizada:** a pendência conceitual sobre identidade e versionamento foi resolvida documentalmente. A implementação de banco técnico e a validação dos requisitos de consumo permanecem fora do escopo dessa decisão.

### Seção 5 — Documentos normativos e status de controle

**Cobertura encontrada:** `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md`, política de status e inventário documental organizam a situação dos documentos.

**Pendência:** confirmar, com evidência documental, a vigência e aprovação formal do PDD consolidado, do Documento Mestre 2.0 e do Manual de Publicação. Aprovações estratégicas pontuais não equivalem à aprovação integral de cada documento.

**Conclusão:** cobertura estrutural encontrada; status de alguns documentos ainda precisa de confirmação formal.

### Seção 11 — Regras de fonte e evidência

**Cobertura encontrada:** `PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md` e Plano Mestre distinguem texto bíblico, interpretação, aplicação, hipótese, evidência científica e opinião editorial; exigem fontes verificáveis para afirmações clínicas/científicas, proveniência e tratamento explícito de conflitos.

**Complemento necessário:** cada item publicado deverá manter referências específicas que permitam verificar as afirmações efetivamente utilizadas. Uma lista geral de fontes do projeto não substitui a referência do estudo individual.

**Conclusão:** cobertura conceitual encontrada; aplicação por item continua sendo requisito operacional.

### Seção 12 — Projeto-piloto: Salmo 91

**Cobertura encontrada:** `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/NOTA_DE_STATUS_DA_CONSOLIDACAO.md` mantém o status em revisão e enumera as pendências de revisão verso a verso, separação entre texto e estudo, auditoria das afirmações de proteção e confirmação de fontes. A fonte histórica SRC-001 foi preservada em Markdown na PR #18, já mesclada.

**Pendência:** a migração de SRC-001 não conclui a revisão do texto bíblico nem dos estudos. As demais fontes SRC-002 a SRC-010 também mantêm seus status próprios e precisam de comparação com o material incorporado no Banco Mestre.

**Conclusão:** seção representada; trabalho editorial e auditoria das fontes permanecem abertos.

### Seção 13 — Salmo 23

**Cobertura encontrada:** texto HNK-MAV aprovado historicamente e nota de status estão em arquivos próprios. O estudo-base histórico foi preservado em Markdown na PR #16, já mesclada.

**Pendência:** permanece necessária a auditoria comparativa verso a verso das fontes e a confirmação da redação histórica aprovada. A transcrição do estudo-base não foi validada byte a byte contra o arquivo de origem.

**Conclusão:** a descrição antiga de que não havia texto independente foi superada por migrações posteriores. O status histórico foi preservado, sem transformar a migração em nova aprovação.

### Seção 14 — Estrutura recomendada do repositório

**Divergência:** a árvore de diretórios apresentada na fonte é uma proposta histórica e não corresponde integralmente à estrutura efetivamente adotada no GitHub.

**Conclusão:** prevalece a estrutura atual do repositório e as decisões de governança posteriores. Não recriar diretórios antigos apenas para reproduzir a proposta histórica. A árvore antiga permanece útil como registro da evolução arquitetural, não como instrução vigente.

### Seção 15 — Regras para GitHub

**Conflito identificado:** a fonte histórica recomenda repositório privado inicialmente. Essa recomendação foi superada pela decisão posterior, explícita e mesclada, de manter o repositório público como fonte oficial.

**Cobertura atual:** Plano Mestre, política de backup e continuidade, política de status e práticas de PR/Issues documentam repositório público, versionamento, revisão, releases e backups independentes.

**Conclusão:** não migrar a recomendação de privacidade como regra vigente. A publicação de materiais de terceiros e conteúdo sensível continua sujeita a revisão de direitos e privacidade, mesmo em repositório público.

### Seção 16 — Pendências da primeira consolidação

A lista da fonte é uma fotografia de 18/12/2026 e não deve ser copiada como lista atual sem reavaliação.

| Pendência histórica | Situação identificada nesta auditoria |
|---|---|
| Consolidar PDD 2.0 | Transcrição/minuta preservada; confirmação formal de vigência e aprovação ainda necessária. |
| Consolidar Documento Mestre 2.0 | Minuta preservada; consolidar e confirmar status sem confundir com a versão 1.0. |
| Extrair Manual de Publicação | Minuta preservada; aprovação formal ainda necessária. |
| Transformar decisões de chats em registros | Parte das decisões já foi formalizada; inventário e rastreabilidade devem continuar. |
| Cadastrar Salmo 91 | Registros e fontes iniciais já existem; auditoria textual e editorial permanece pendente. |
| Recuperar redação integral do Salmo 23 | Texto histórico foi migrado; auditoria comparativa permanece pendente. |
| Definir esquema técnico | Esquema conceitual existe; identificadores e semântica de versão aguardam decisão específica. |

## 3. Síntese da auditoria das seções 1–16

- Seções 1, 2, 3 e 11: cobertura conceitual localizada em documentos atuais; evitar duplicação.
- Seção 4: arquitetura editorial descrita; separar essa arquitetura do esquema técnico de dados.
- Seção 5: estrutura de controle existe; confirmar formalmente o status dos documentos normativos.
- Seções 12 e 13: registros e materiais históricos dos dois Salmos foram ampliados por migrações posteriores; as auditorias bíblicas e comparativas ainda não estão concluídas.
- Seções 14 e 15: propostas históricas superadas pela estrutura real e pela decisão posterior de repositório público.
- Seção 16: lista de pendências precisa ser lida como registro histórico; várias tarefas já avançaram, outras continuam abertas.

## 4. Próximas ações recomendadas

1. Não reescrever os documentos atuais apenas para repetir o Banco Mestre histórico.
2. Manter este relatório como trilha de auditoria das seções restantes.
3. Prosseguir com a comparação dos anexos SRC-002 a SRC-010, priorizando a conferência de cobertura e a revisão de privacidade da SRC-006.
4. Tratar a decisão de identificadores e versionamento em documento próprio, sem antecipar uma solução como aprovada.
5. Manter separadas migração documental, decisão técnica e aprovação teológico-editorial.

## 5. Limite de aprovação

Esta auditoria não aprova o PDD, o Documento Mestre, o Manual de Publicação, o esquema técnico, os textos bíblicos ou os estudos. Ela apenas compara o registro histórico com o estado documental encontrado no repositório e aponta cobertura, divergências e pendências.


## 7. Atualização de estado após a PR #37

A pendência conceitual registrada nesta auditoria foi resolvida pela decisão da Issue #36 e sua implementação documental na PR #37, mesclada em 18/12/2026. Este adendo atualiza a leitura das seções 4 e 8 sem reescrever a fonte histórica nem alterar retroativamente o resultado observado na data da auditoria. Permanecem pendentes a implementação técnica, a migração controlada de identificadores quando aplicável e a validação dos requisitos de consumo.
## 8. Atualização de consistência após PRs #37 e #38

Este relatório cobre as seções 1–5 e 11–16. A referência do adendo anterior às “seções 4 e 8” era imprecisa: a seção 8 (identificadores) é tratada no relatório comparativo do modelo de dados, que cobre as seções 6–10. Neste relatório, a atualização relevante é a leitura da seção 4 e das pendências da seção 16.

A decisão conceitual de identidade e versionamento foi formalizada na PR #37. Portanto, a linha da seção 16 que registrava a definição do esquema/identificadores como pendente deve ser entendida como fotografia histórica, não como pendência atual de decisão. Permanecem pendentes a implementação técnica, a validação dos requisitos de consumo e a migração controlada de registros quando aplicável.

A PR #38 atualizou o Plano Mestre e o quadro de status dos documentos; não aprovou o PDD consolidado, o Documento Mestre 2.0, o Manual de Publicação ou os conteúdos dos Salmos.

A matriz `MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md` consolida a situação atual das seções 1–16 e das fontes SRC-001 a SRC-010. A auditoria continua sendo documental: não certifica comparação/transposição integral dos 300.526 bytes da fonte-mãe.
