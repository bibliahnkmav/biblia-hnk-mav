---
id: AUD-SRC-INTEGRIDADE-001
tipo: auditoria-de-integridade-e-transcricao
data: 2026-12-18
status: "achados documentais; diferenças pendentes de reconciliação"
---

# Auditoria de integridade e transcrição — fontes SRC-002 a SRC-010

## 1. Escopo

Esta auditoria avança além da localização documental: compara arquivos do backup V1.0 com os objetos atualmente versionados no GitHub e distingue igualdade byte a byte, transcrição em formato diferente e ausência deliberada de publicação.

O backup contém os originais em `02_FONTES_ORIGINAIS` e extrações textuais em `03_HISTORICO_E_DECISOES`. Para SRC-002, SRC-004, SRC-005 e SRC-008 a SRC-010, os arquivos originais TXT e suas extrações correspondem byte a byte dentro do ZIP. Isso foi verificado por igualdade dos bytes e SHA-256.

## 2. Verificação de igualdade byte a byte

Para os arquivos TXT, foi calculado o Git blob SHA-1 esperado a partir dos bytes extraídos do backup e comparado ao blob SHA informado pelo GitHub para o arquivo correspondente na `main`.

| Fonte | SHA-256 do original no backup | Blob SHA esperado do Git | Blob SHA no GitHub | Resultado |
|---|---|---|---|---|
| SRC-002 | `d968d88be5b4bc28ed8c7b016650fb8b9080ec60134ac6915e124f247f4125b2` | `2a1647f777798b427fadb016c728d4bdf747e141` | `2a1647f777798b427fadb016c728d4bdf747e141` | **Igualdade byte a byte confirmada.** |
| SRC-004 | `f2a2391ecf890ab720936af1a15c5ed226763ecabe9a541dc43b60b77538bb17` | `8b567b789fc86da9fe067604e55abcee9d1889ab` | `8b567b789fc86da9fe067604e55abcee9d1889ab` | **Igualdade byte a byte confirmada.** |
| SRC-005 | `fe5ccdf17c3faff4b9f9e18dfcb4698705e30fe2ed209f9ccf8446dd6f27be0f` | `9e2f6e266d91a7498f38f1b1fcd139818d0eb684` | `887ee98fa54cfc2fe6c83729e53df3e8059ff10f` | **Divergência de bytes.** Exige diff e reconciliação. |
| SRC-008 | `698b60081da98dcdead648b85ad14edd809e0f5d582a5ff9101a209f91949b17` | `93bb9b12f969f69772ea0230c347bcac474705b6` | `71197e6531fbb346f8b1318d0ad83f29146656f0` | **Divergência de bytes.** Exige diff e reconciliação. |
| SRC-009 | `31715a6c2bfb98d042ce316f1b7763926ae02d49bc9b485f224991131aab6a29` | `a1d84b7306ce0472bf24e2899533df1e6ce318bf` | `274398b0b2b0692b6ef2ad9d70e76e9914150319` | **Divergência de bytes.** Exige diff e reconciliação. |
| SRC-010 | `00855fb749fa86c7908ad98894a6243a6aac456d8607f7287ad6466dc95c721c` | `34cfcb465d62af55e39f5c586229e17be5a873cc` | `f3928d0eab4e8a8e506d46c1feac38337c5ca96e` | **Divergência de bytes.** Exige diff e reconciliação. |

A igualdade de SRC-002 e SRC-004 comprova que os objetos no GitHub correspondem exatamente aos bytes dos respectivos TXT no backup.

As divergências de SRC-005 e SRC-008 a SRC-010 **não provam, por si só, perda de conteúdo**: podem decorrer de normalização, alterações de formatação, omissões, acréscimos ou transcrição manual. Até que o diff seja examinado, não classificar como cópia fiel nem substituir os arquivos atuais.

## 3. Fontes DOCX convertidas em Markdown

### SRC-003 — Documento Mestre 1.0

- Original DOCX no backup: 44.397 bytes; SHA-256 `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c`.
- Extração TXT: 13.823 bytes; SHA-256 `c59b986d0f79c1fa82a45ea1d8ff7d4f691b12d22182038f694aa3cd1425a30b`.
- Representação atual: `Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md` e `Documento_Mestre_v1.0_QUADROS_COMPLEMENTARES.md`.

A representação em Markdown inclui transcrição textual e arquivo complementar dos quadros. Como o formato e a organização diferem do DOCX/TXT, a comparação por hash não é aplicável. Ainda é necessária uma conferência de conteúdo e estrutura entre a extração e os dois arquivos Markdown, especialmente tabelas, cabeçalhos, listas, notas e elementos que podem ter sido extraídos fora de ordem.

### SRC-007 — PDD atualizado

- Original DOCX no backup: 40.248 bytes; SHA-256 `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba`.
- Extração TXT: 8.215 bytes; SHA-256 `ac62146bdce358cb1a021c9d01f30ccbc0cb9f46b1c00ed97615597cca6164cb`.
- Representação atual: `PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md`.

A conversão para Markdown exige comparação textual estruturada com a extração, incluindo títulos, tabelas, notas e hierarquia. O hash do DOCX identifica a fonte original, não a transcrição.

## 4. SRC-006 — fonte extensa sob restrição de publicação

- DOCX original: 474.333 bytes; SHA-256 `ba5b66f830e330e08c2bcb81e08ad7b505eb114a445609ddd412f130411cc6af`.
- Extração TXT: 217.534 bytes; SHA-256 `3e3beaa45d61b03124fc96054888a51f4b5fb129b2c7dd696af12c4fe7fc19d7`.
- Não localizada como transcrição integral pública entre os arquivos de fontes originais da `main`.

A ausência é intencional nesta etapa, por exigência de revisão de privacidade, dados pessoais/sensíveis e direitos de terceiros. Não publicar o TXT integral antes dessa revisão. A fonte original deve permanecer preservada sob controle adequado; a futura versão de acesso, se aprovada, deverá ter critérios e alterações documentados.

## 5. Resumo dos achados

1. **Confirmado byte a byte:** SRC-002 e SRC-004.
2. **Divergência de bytes que exige reconciliação:** SRC-005, SRC-008, SRC-009 e SRC-010.
3. **Conversão de formato que exige conferência estrutural/textual:** SRC-003 e SRC-007.
4. **Retida por privacidade e direitos:** SRC-006.

## 6. Próximas ações

1. Produzir diff textual entre SRC-005, SRC-008, SRC-009, SRC-010 no backup e suas versões atuais no GitHub.
2. Classificar cada diferença como formatação/normalização, acréscimo, omissão ou alteração substantiva.
3. Se houver omissão ou alteração substantiva, preservar o arquivo atual como registro da transcrição já publicada e acrescentar uma versão corrigida/reconciliada, com proveniência clara; não sobrescrever silenciosamente.
4. Conferir SRC-003 e SRC-007 por estrutura e conteúdo, incluindo quadros e tabelas.
5. Fazer avaliação de privacidade e direitos da SRC-006 antes de qualquer publicação de conteúdo.
6. Atualizar o inventário de proveniência com o resultado de cada conferência.

## 7. Limite

Este relatório registra verificações técnicas e pendências. Não aprova o conteúdo teológico ou editorial das fontes, não altera decisões anteriores e não declara que uma transcrição divergente seja necessariamente incompleta. Merge de relatório técnico não equivale a aprovação editorial.
