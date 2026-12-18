---
id: MIG-BM-001
tipo: plano-de-migracao
fonte: "BANCO_MESTRE_COMPLETO_INICIAL.md"
status: plano operacional de migração; não é aprovação editorial do conteúdo-fonte
data: 2026-12-18
---

# Plano de decomposição do Banco Mestre completo

## 1. Finalidade

Este documento organiza a migração do conteúdo histórico de **BANCO_MESTRE_COMPLETO_INICIAL.md** para a estrutura Markdown do repositório. A migração será feita por unidades temáticas, mantendo proveniência, conteúdo, status e relações entre documentos.

Este plano não substitui a fonte integral nem declara seu conteúdo aprovado. Cada unidade deverá ser conferida com o trecho de origem antes de ser considerada migrada.

## 2. Identificação e integridade da fonte

- Backup: `HNK-MAV-BACKUP-DATABASE-V1.0.zip`
- Caminho interno: `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`
- Tamanho: 300.526 bytes
- SHA-256: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`
- Conteúdo UTF-8: 288.709 caracteres
- Versão indicada: 0.1.0 — estrutura inicial de consolidação
- Data indicada: 18/12/2026
- Status declarado: base inicial em consolidação; não declarar todo o conteúdo como aprovado.

O hash identifica a fonte no backup, não os arquivos derivados da decomposição.

## 3. Regras de migração

1. Preservar o conteúdo e a organização lógica de cada unidade.
2. Não corrigir, resumir, harmonizar, atualizar ou reescrever durante a transposição.
3. Distinguir conteúdo normativo, proposta, registro histórico, estudo, manuscrito e transcrição de fonte.
4. Manter SRC-IDs e vínculos de proveniência.
5. Quando uma seção já estiver representada em arquivo do repositório, registrar o vínculo e evitar duplicação desnecessária; não substituir documento controlado por transcrição histórica.
6. Divergências entre a fonte histórica e decisões posteriores devem ser registradas, sem resolução silenciosa.
7. Cada PR deve informar quais seções foram transpostas e quais ficaram de fora.
8. Migração técnica não equivale a aprovação teológica, editorial, científica ou clínica.

## 4. Mapa das seções centrais

| Seção da fonte | Assunto | Destino planejado | Tratamento |
|---|---|---|---|
| 1. Finalidade e autoridade | Papel do Banco Mestre e integridade | `01_BANCO_MESTRE/README.md` e governança | Comparar com documentos existentes; migrar apenas complementos. |
| 2. Princípios editoriais centrais | Fidelidade, imagens bíblicas, simplificação explicativa | `00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md` | Já consolidada inicialmente; comparar sem sobrescrever decisões posteriores. |
| 3. Hierarquia metodológica | Bíblia, abordagem terapêutico-espiritual e NA | Documento Mestre e metodologia de estudos | Verificar status e proveniência das minutas e decisões. |
| 4. Arquitetura de conteúdo | Tipos de conteúdo e níveis de publicação | `05_BANCO_MESTRE/MODELO_DE_DADOS/` | Comparar com esquema conceitual já existente e registrar lacunas. |
| 5. Documentos normativos e status | PDD, Documento Mestre, Manual e Banco Mestre | `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md` | Atualizar apenas após confronto com fontes e decisões atuais. |
| 6. Registro principal da passagem | Campos do registro de passagem | `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md` | Comparar campo a campo. |
| 7. Registro individual de conteúdo | Campos dos itens de conteúdo | Mesmo esquema conceitual | Comparar campo a campo e preservar lacunas como pendências. |
| 8. Identificadores | Padrão de IDs e exemplos | `05_BANCO_MESTRE/MODELO_DE_DADOS/` | Tratar como proposta histórica até aprovação formal. |
| 9. Estados editoriais | Rascunho, revisão, aprovação e publicação | `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md` | Confrontar com a política já mesclada; prevalece a regra vigente do repositório. |
| 10. Histórico e rastreabilidade | Registro de alterações e versões | Governança e modelo de dados | Verificar cobertura nos documentos existentes. |
| 11. Regras de fonte e evidência | Bíblia, interpretação, aplicação, ciência e NA | Princípios editoriais e política de fontes | Migrar complementos sem apagar regras posteriores. |
| 12. Projeto-piloto: Salmo 91 | Materiais e decisões do Salmo 91 | `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/` | Comparar com status atual e SRC-001 já migrada; separar texto, estudo, decisão e histórico. |
| 13. Salmo 23 | Histórico editorial e texto do Salmo 23 | `01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/` | Comparar com texto aprovado histórico e estudo-base já migrado. |
| 14. Estrutura recomendada do repositório | Árvore de pastas | README e arquitetura atual | Estrutura aprovada do GitHub prevalece; diferenças úteis ficam como histórico. |
| 15. Regras para GitHub | Regras operacionais, incluindo sugestão de repositório privado | Governança | A recomendação antiga de repositório privado conflita com a decisão posterior de repositório público; não reproduzir como regra vigente. |
| 16. Pendências da primeira consolidação | Tarefas do momento da fonte | Histórico de migração / issues | Fotografia histórica; reavaliar cada pendência contra o estado atual. |

## 5. Mapa dos anexos SRC

A fonte incorpora transcrições de SRC-001 a SRC-010. Cada anexo deve permanecer como unidade própria, com SRC-ID, proveniência, status e cuidados específicos.

| Anexo | Situação conhecida | Ação |
|---|---|---|
| SRC-001 | Transcrição Markdown mesclada na PR #18 | Comparar cobertura com o anexo da fonte-mãe; evitar duplicação. |
| SRC-002 | Transcrição Markdown preservada em PR anterior | Comparar para detectar omissões; não declarar equivalência byte a byte sem validação. |
| SRC-003 | Conteúdo histórico transcrito na PR #5 | Conferir correspondência e manter status histórico. |
| SRC-004 | Transcrição Markdown preservada em PR anterior | Manter como proposta histórica, não norma automática. |
| SRC-005 | Transcrição Markdown preservada na PR #12 | Conferir correspondência e manter status histórico. |
| SRC-006 | Extração disponível, exige revisão de privacidade | Não publicar integralmente antes de avaliar dados pessoais, conteúdo sensível e direitos de terceiros. |
| SRC-007 | Conteúdo histórico transcrito na PR #5 | Comparar com o anexo e com a versão atual do PDD; não presumir vigência. |
| SRC-008 | Transcrição Markdown preservada na PR #10 | Conferir estrutura e conteúdo; discussão histórica. |
| SRC-009 | Transcrição Markdown preservada na PR #10 | Conferir estrutura e conteúdo; discussão histórica. |
| SRC-010 | Transcrição Markdown preservada na PR #10 | Conferir estrutura e conteúdo; discussão histórica. |

## 6. Sequência de execução

1. Comparar as seções 1–16 com os arquivos existentes e registrar lacunas.
2. Registrar como resolvida a decisão conceitual de identidade/versionamento (Issue #36 e PR #37); verificar se há conteúdo histórico complementar ainda não representado, sem duplicar documentos mesclados.
3. Auditar a seção 5 contra o inventário e os status controlados atuais.
4. Auditar separadamente as seções 12 e 13 contra os diretórios de Salmo 91 e Salmo 23.
5. Atualizar a matriz de status documental após confronto com evidências de aprovação e decisões posteriores; a PR #37 resolve a semântica conceitual do modelo de dados, não sua implementação técnica.
6. Comparar anexos SRC-001 a SRC-010 com os arquivos individuais preservados.
7. Tratar SRC-006 em fluxo separado, condicionado à revisão de privacidade.
8. Encerrar com relatório de cobertura: migrado, já representado, pendente, divergente e bloqueado.

## 7. Limites

Este arquivo é um mapa de trabalho derivado da estrutura da fonte. Não contém a transcrição integral dos 300.526 bytes do Banco Mestre e não substitui essa fonte. Não altera o status de aprovação de qualquer texto bíblico, estudo, decisão ou documento normativo.


## 8. Atualização após PR #37

A decisão da Issue #36 foi implementada e mesclada na PR #37 em 18/12/2026. Portanto, a formalização conceitual de `content_id`, `version`, `status`, `legacy_id` e `study_model` não deve mais constar como pendência de decisão. A implementação técnica do banco, a migração integral da fonte e a validação dos registros individuais continuam pendentes e devem ser avaliadas separadamente.
## 9. Referência à matriz consolidada de cobertura

A matriz `MATRIZ_CONSOLIDADA_COBERTURA_BANCO_MESTRE.md` reúne a situação das seções 1–16 e dos anexos SRC-001 a SRC-010, com distinção entre representação, conferência, reconciliação, pendência e restrição.

A decisão conceitual sobre identidade/versionamento foi resolvida pela Issue #36 e PR #37; não deve ser tratada como pendência de decisão. A implementação técnica e a comparação/transposição integral da fonte permanecem pendentes. A matriz não substitui este plano nem a fonte histórica.
## 10. Etapa executada — revalidação do backup

O backup V1.0 está disponível para inspeção. O manifesto interno foi conferido contra os objetos do ZIP: 45/45 hashes correspondentes, sem divergências. O pacote tem 810.666 bytes e SHA-256 `12af4271e3285bc425707eb7e912d9ef491fd10a9e4d3d6a32e22a5307583125`; o Banco Mestre central tem 300.526 bytes e SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

Relatório: `RELATORIO_REVALIDACAO_INTEGRIDADE_BACKUP_V1.md`.

A etapa seguinte deixa de ser localizar a fonte: será comparar origem e destino por grupos lógicos, registrando diferenças sem corrigi-las silenciosamente. Priorizar Salmos 23 e 91 e documentos normativos. SRC-006 continua em fluxo restrito.
