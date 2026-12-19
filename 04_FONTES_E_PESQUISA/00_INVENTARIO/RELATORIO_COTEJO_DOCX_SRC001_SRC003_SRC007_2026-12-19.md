# Relatório de cotejo documental — DOCX SRC-001, SRC-003 e SRC-007

**Data:** 19/12/2026  
**Escopo:** verificar a integridade dos três DOCX recebidos nesta sessão contra os arquivos binários do backup ZIP e comparar sua estrutura textual com as extrações e transcrições existentes no repositório.  
**Natureza:** auditoria de preservação e transcrição. Não é aprovação teológica, editorial, clínica ou normativa.

## 1. Método e limites

1. Calculou-se SHA-256 dos DOCX recebidos e comparou-se o arquivo binário com a entrada correspondente dentro do ZIP.
2. Extraíram-se parágrafos e tabelas dos DOCX com leitura estrutural do formato Word.
3. Comparou-se o conteúdo textual normalizado com os TXT de extração existentes no ZIP, desconsiderando diferenças de espaços e quebras de linha.
4. Conferiram-se os caminhos e a estrutura das transcrições Markdown existentes na `main`.

A comparação textual normalizada não certifica identidade de layout, estilos, paginação, cabeçalhos/rodapés, caixas de texto ou outros elementos gráficos do Word. Os hashes binários, por sua vez, certificam a identidade dos DOCX recebidos com as entradas do ZIP.

## 2. Resultado por fonte

### SRC-001 — estudo histórico do Salmo 91

- DOCX: 34.512 bytes.
- SHA-256: `aa5a3b688bca129404742ebcad60e311fa9c2043367ee9ad9ad0de38626b3d88`.
- Resultado binário: DOCX recebido idêntico à entrada correspondente do ZIP.
- Estrutura: 131 parágrafos, 130 não vazios, nenhuma tabela.
- TXT extraído no ZIP: 13.522 bytes, 259 linhas.
- Resultado textual: correspondência integral após normalização de espaços; todos os 130 parágrafos não vazios do DOCX foram localizados no TXT extraído.
- Transcrição no repositório: `02_FONTES_ORIGINAIS/SRC-001__BIBLIA_HNK_MAV_ESTUDO_SALMO_91.md`.
- Tratamento: fonte histórica preservada. O cotejo confirma a correspondência textual do DOCX com a extração, mas não aprova o manuscrito nem substitui a revisão bíblico-teológica/editorial do Salmo 91.

### SRC-003 — Documento Mestre de Estudos Bíblicos v1.0

- DOCX: 44.397 bytes.
- SHA-256: `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c`.
- Resultado binário: DOCX recebido idêntico à entrada correspondente do ZIP.
- Estrutura: 104 parágrafos, 95 não vazios, 8 tabelas.
- As 8 tabelas incluem cinco quadros de uma célula e três tabelas de dados (4×2, 5×2 e 11×2).
- TXT extraído no ZIP: 13.823 bytes, 264 linhas.
- Resultado textual: os 95 parágrafos não vazios foram localizados no TXT. Das 45 células não vazias das tabelas, 40 aparecem no TXT extraído; as cinco ausentes são exatamente os cinco quadros de uma célula. A extração TXT não preservou esses cinco quadros.
- Transcrição no repositório: `01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md`.
- Tratamento: a transcrição Markdown representa os cinco quadros de uma célula como blocos identificados (“Status e vínculo editorial”, “Princípio orientador”, “Regra inegociável”, “Imagem bíblica” e “Diretriz final”) e preserva as três tabelas de dados em formato Markdown. A transcrição também registra que a formatação foi reorganizada.
- Limite: a extração TXT isolada é incompleta para os cinco quadros de uma célula; por isso, não deve ser tratada como substituta integral do DOCX. O Markdown preserva esses quadros, mas o DOCX continua sendo a fonte primária.
- Tratamento editorial: versão histórica 1.0; não promove automaticamente o conteúdo à arquitetura atual dos três modelos TE/TD/FE, nem altera seu status histórico.

### SRC-007 — PDD atualizado de 15/12/2026

- DOCX: 40.248 bytes.
- SHA-256: `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba`.
- Resultado binário: DOCX recebido idêntico à entrada correspondente do ZIP.
- Estrutura: 69 parágrafos não vazios, nenhuma tabela.
- TXT extraído no ZIP: 8.215 bytes, 137 linhas.
- Resultado textual: correspondência integral após normalização de espaços; todos os 69 parágrafos não vazios do DOCX foram localizados no TXT extraído.
- Transcrição no repositório: `01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md`.
- Tratamento: conteúdo textual conferido no escopo descrito. A reorganização em Markdown não certifica identidade visual/layout. A transcrição preserva o status declarado na fonte, mas a vigência normativa consolidada continua subordinada às decisões posteriores de governança.

## 3. Situação de preservação

| Fonte | DOCX recebido = DOCX do ZIP | Extração TXT | Estrutura original | Transcrição Markdown |
|---|---|---|---|---|
| SRC-001 | Sim, SHA-256 idêntico | Texto integral após normalização | 131 parágrafos; sem tabelas | Preservada; fonte histórica |
| SRC-003 | Sim, SHA-256 idêntico | Omite cinco quadros de uma célula | 104 parágrafos; 8 tabelas | Quadros e tabelas representados; DOCX é fonte primária |
| SRC-007 | Sim, SHA-256 idêntico | Texto integral após normalização | 69 parágrafos; sem tabelas | Preservada; vigência normativa depende da governança |

Os três DOCX originais continuam no backup controlado e não foram adicionados individualmente à árvore pública `main` nesta etapa. As transcrições Markdown permanecem como representações de trabalho e não substituem os arquivos-fonte binários.

## 4. Conclusão e ações

- A identidade binária dos três DOCX com os originais do ZIP foi confirmada.
- SRC-001 e SRC-007 apresentam correspondência textual integral entre DOCX e TXT extraído após normalização.
- SRC-003 exige atenção especial: o TXT extraído omite cinco quadros de uma célula; a transcrição Markdown os representa, além das três tabelas de dados. O DOCX permanece a referência primária.
- Não foi identificada, nesta conferência estrutural, omissão de parágrafo do corpo dos três DOCX em suas extrações.
- Não houve aprovação de conteúdo bíblico, estudo, norma editorial ou metodologia.
- A unificação documental geral continua parcial por SRC-006, pelo Banco Mestre integral e por outras pendências registradas na auditoria geral.

**Próxima etapa recomendada:** concluir a decisão controlada sobre a migração do Banco Mestre integral de 300.526 bytes, mantendo SRC-006 restrito até revisão contextual de privacidade e direitos.
