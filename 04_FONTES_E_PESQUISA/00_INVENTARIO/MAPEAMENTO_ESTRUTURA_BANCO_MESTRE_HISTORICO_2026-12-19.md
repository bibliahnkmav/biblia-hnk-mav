# INVENTÁRIO E MAPA DE COBERTURA DO BANCO MESTRE HISTÓRICO

**Projeto:** Bíblia HNK-MAV — ESPIRITUALIDADE LAZARO  
**Data da conferência:** 19/12/2026  
**Status:** inventário estrutural e mapeamento preliminar; não certifica migração integral nem aprovação editorial.  
**Fonte:** `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md` dentro do backup ZIP recebido.

## 1. Identificação e integridade

- Tamanho: **300.526 bytes**.
- SHA-256: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.
- Linhas: **6.725**.
- Caracteres após decodificação UTF-8: **288.709**.
- Estrutura: 16 seções principais e 10 anexos de fontes SRC-001 a SRC-010.
- O arquivo não está presente individualmente na árvore `main` conforme inventário desta auditoria. O arquivo menor `BANCO_MESTRE_CENTRAL.md` não o substitui: é índice/resumo.

O original permanece preservado no backup. Este relatório não reproduz o Banco Mestre integral e não autoriza sua publicação pública ou upload integral às Fontes GPT.

**Restrição adicional confirmada em 19/12/2026:** a seção SRC-006 (linhas 1.162–6.294) contém literalmente o TXT extraído integral do SRC-006, de 217.534 bytes. Portanto, a restrição de SRC-006 também bloqueia a publicação do Banco Mestre completo. Ver `RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md`.

## 2. Mapa estrutural das seções principais

As faixas abaixo são linhas do arquivo histórico de 6.725 linhas, numeradas a partir de 1.

| Seção | Linhas | Conteúdo | Relação com a base atual / tratamento |
|---|---:|---|---|
| 1. Finalidade e autoridade | 8–14 | Finalidade, autoridade do Banco Mestre, regra de integridade e proveniência. | Representação posterior na governança, Plano Mestre e decisões de fonte oficial. Preservar a formulação histórica como registro; não duplicar como norma paralela. |
| 2. Princípios editoriais centrais | 15–26 | Fidelidade, preservação de imagens, acessibilidade, explicação sem empobrecimento e controle de duplicação. | Representado em princípios editoriais e documentos de governança. A vigência normativa depende do PDD controlado e das decisões posteriores. |
| 3. Hierarquia metodológica | 27–34 | Bíblia como fundamento; integração terapêutica e NA como contribuições complementares. | Atualizado posteriormente para público geral e três modelos TE/TD/FE. A formulação histórica não deve substituir a regra atual. |
| 4. Arquitetura de conteúdo | 35–53 | Tipos TB, NE, CB, ATE, EA, MP, REF, GUIA e níveis de publicação. | Cobertura conceitual na arquitetura atual e no modelo de dados. Não confundir taxonomia editorial com implementação técnica. |
| 5. Documentos normativos e status | 54–63 | Situação histórica do PDD, Documento Mestre, Manual e Banco Mestre. | Status atual registrado em `00_GOVERNANCA/STATUS_DOS_DOCUMENTOS.md`; minutas 2.0/1.0 permanecem EM_REVISAO conforme esse registro. |
| 6. Registro principal da passagem | 64–77 | Campos conceituais de passagem e relações com conteúdos. | Representado conceitualmente em `05_BANCO_MESTRE/MODELO_DE_DADOS/ESQUEMA_CONCEITUAL_DO_BANCO_MESTRE.md`; implementação técnica não demonstrada. |
| 7. Registro individual de conteúdo | 78–95 | Identidade, tipo, versão, status, aprovação, fonte e histórico de cada conteúdo. | Modelo conceitual posterior formalizado; não prova cadastro ou migração de cada conteúdo histórico. |
| 8. Identificadores | 96–107 | Padrão inicial de códigos e versionamento. | Evoluído pela decisão formal da PR #37: content_id permanente, version independente, legacy_id e study_model separado de content_type. A implementação técnica segue pendente. |
| 9. Estados editoriais | 108–119 | Estados de rascunho, revisão, aprovação, publicação e arquivamento. | Representado na política de status e versões. Aplicar por item e versão, não globalmente. |
| 10. Histórico e rastreabilidade | 120–122 | Registro de versões, autores, datas, motivos e aprovações. | Cobertura normativa no modelo e política atuais; preenchimento operacional de todos os itens não comprovado. |
| 11. Regras de fonte e evidência | 123–129 | Separação entre texto, interpretação, aplicação, hipótese, evidência e opinião. | Representado na governança e metodologia; cada estudo ainda precisa de suas fontes específicas. |
| 12. Projeto-piloto: Salmo 91 | 130–139 | Estado inicial do texto e estudo do Salmo 91, com pendências de auditoria. | Materiais posteriores em `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/`; o texto bíblico tem aprovação individual registrada, mas estudos e comentários continuam pendentes conforme status atual. |
| 13. Salmo 23 | 140–142 | Registra decisões históricas e a ausência, naquela base inicial, da redação integral final. | A situação foi superada por decisões e registros posteriores: texto bíblico aprovado na base atual; TE em EM_REVISAO, TD/FE e comentários pendentes. Consultar STATUS_DOS_DOCUMENTOS.md. |
| 14. Estrutura recomendada do GitHub | 143–167 | Estrutura inicial de diretórios e arquivos. | Proposta histórica superada pela árvore efetiva do repositório e decisões posteriores. Não recriar a estrutura antiga. |
| 15. Regras para GitHub | 168–177 | Regras históricas de versionamento, publicação e governança. | Substituídas/atualizadas por decisões posteriores, inclusive GitHub como fonte oficial e Markdown canônico. Preservar como histórico. |
| 16. Pendências da primeira consolidação | 178–190 | Lista de tarefas original: PDD, Documento Mestre, Manual, decisões de chats, Salmos e implementação. | Fotografia histórica, não backlog atual. Usar STATUS_DOS_DOCUMENTOS.md, Issues e registros de continuidade para o estado vigente. |

## 3. Mapa dos anexos SRC-001 a SRC-010

As faixas são linhas do Banco Mestre histórico, incluindo o cabeçalho de cada seção e delimitadores de organização. As extrações também existem como arquivos separados dentro do ZIP.

| Fonte | Linhas no Banco Mestre | Tamanho/escopo da seção | Relação documental e tratamento |
|---|---:|---|---|
| SRC-001 | 200–465 | Estudo histórico do Salmo 91. | Há transcrição/migração posterior em Markdown e DOCX original no backup. Migração não equivale a aprovação do estudo. |
| SRC-002 | 466–512 | Planejamento de reunião, mensagem e estrutura de até 20 minutos. | TXT original também preservado e cópia na main indicada como idêntica por hash. Material histórico de planejamento. |
| SRC-003 | 513–783 | Documento Mestre de Estudos Bíblicos v1.0 e material relacionado. | DOCX original preservado no backup; transcrição Markdown no repo. Minuta 2.0 é artefato posterior e permanece EM_REVISAO. |
| SRC-004 | 784–850 | Discussão sobre integração bíblica, NA e abordagem terapêutica. | TXT original preservado e cópia na main indicada como idêntica por hash. Proposta histórica, não norma autônoma vigente. |
| SRC-005 | 851–1161 | Manuscrito de palestra expositiva sobre Salmo 91, apoio ao palestrante e perguntas. | TXT original restaurado na main pela PR #77 e conferido byte a byte com o original do ZIP (Git blob SHA `9e2f6e266d91a7498f38f1b1fcd139818d0eb684`). As referências FileCite históricas foram preservadas, mas seus destinos não foram revalidados. |
| SRC-006 | 1162–6294 | Histórico extenso de conversas e decisões; 5.133 linhas na seção do Banco Mestre. | Relacionado a DOCX original, Markdown adicional e TXT extraído, que são variantes distintas. Restrito: revisão humana de privacidade, direitos, autoria e status antes de qualquer publicação ou ingestão integral no GPT. |
| SRC-007 | 6295–6438 | Transcrição do PDD atualizado. | DOCX original no backup e transcrição Markdown no repo. A transcrição preserva conteúdo, mas status vigente deve seguir a governança atual. |
| SRC-008 | 6439–6548 | Discussão sobre a imagem do esconderijo e extensão explicativa. | TXT original restaurado na main pela PR #75 e conferido byte a byte com o original do ZIP (Git blob SHA `93bb9b12f969f69772ea0230c347bcac474705b6`). Propostas históricas não são decisões aprovadas por si mesmas. |
| SRC-009 | 6549–6636 | Discussão sobre compreensão imediata e linguagem acessível. | TXT original restaurado na main byte a byte na PR #77 (Git blob SHA `a1d84b7306ce0472bf24e2899533df1e6ce318bf`). Proposta histórica. |
| SRC-010 | 6637–6725 | Discussão sobre familiaridade bíblica e acessibilidade. | TXT original restaurado na main byte a byte na PR #77 (Git blob SHA `34cfcb465d62af55e39f5c586229e17be5a873cc`). Proposta histórica. |

## 4. Observações sobre conteúdo incorporado

1. O Banco Mestre histórico é simultaneamente um documento de governança/modelo e um contêiner de transcrições SRC-001 a SRC-010. Migrar apenas suas seções 1–16 não migra automaticamente os anexos.
2. Os anexos são extrações textuais para consulta; o próprio arquivo orienta consultar os originais em caso de divergência de conteúdo, tabelas ou formatação.
3. A seção SRC-006 ocupa a maior parte do arquivo e contém literalmente o TXT extraído integral dessa fonte (217.534 bytes). A restrição do histórico aplica-se ao anexo incorporado e bloqueia a publicação do Banco Mestre completo.
4. O Banco Mestre inicial contém formulações que foram alteradas ou superadas por decisões posteriores. A migração deve preservar seu caráter histórico e não converter seu texto integral em norma vigente.
5. O Banco Mestre não deve ser copiado integralmente para o repositório público ou para as Fontes GPT antes de revisão humana de privacidade, direitos e classificação de status.

## 5. Plano de migração controlada

- Preservar o ZIP original e seu hash em local de backup controlado.
- Manter este mapa como índice de proveniência e de cobertura.
- Reutilizar documentos normativos atuais como fonte operacional, sem duplicar trechos históricos como regras concorrentes.
- Migrar somente unidades históricas que tenham valor documental, com SRC-ID, hash, origem, status e relação com versões atuais.
- Tratar SRC-006 e suas variantes como restritas até revisão humana contextual.
- Registrar como superadas as propostas antigas de arquitetura/identificadores apenas quando houver decisão posterior comprovada.
- Não marcar a migração como completa enquanto não houver cotejo por unidade e validação da cobertura dos anexos.

## 6. Conclusão

O Banco Mestre histórico foi identificado, validado por hash e mapeado estruturalmente. Sua estrutura está suficientemente inventariada para orientar a migração, mas **a migração integral não foi executada nem certificada**. O arquivo original permanece preservado no backup; não foi publicado integralmente na `main` nem liberado para as Fontes GPT. A unificação documental continua em andamento.


## 7. Restrição de publicação confirmada por incorporação do SRC-006

A auditoria específica de 19/12/2026 confirmou que o texto integral do SRC-006 extraído (217.534 bytes; SHA-256 `3e3beaa45d61b03124fc96054888a51f4b5fb129b2c7dd696af12c4fe7fc19d7`) está literalmente incorporado na seção SRC-006 do Banco Mestre. Assim, o arquivo integral não pode ser publicado nem carregado nas Fontes GPT enquanto mantiver esse conteúdo.

A alternativa é preparar uma cópia derivada que substitua toda a seção SRC-006 por nota de restrição, preservando o original no backup. Essa cópia ainda exigirá revisão humana do conteúdo restante e não foi publicada nesta etapa. Ver `RELATORIO_RESTRICAO_BANCO_MESTRE_SRC006_2026-12-19.md`.
