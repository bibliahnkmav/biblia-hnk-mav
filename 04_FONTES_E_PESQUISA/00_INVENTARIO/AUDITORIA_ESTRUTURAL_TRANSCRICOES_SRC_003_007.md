---
id: AUD-DOCX-003-007-ESTRUTURA
tipo: auditoria-estrutural-de-transcricao
data: 2026-12-18
status: "conferência estrutural preliminar; equivalência integral pendente"
---

# Auditoria estrutural — SRC-003 e SRC-007

## 1. Escopo e método

Foram examinados os DOCX originais do backup V1.0, sua estrutura interna (parágrafos e tabelas) e as transcrições Markdown atualmente versionadas na `main`.

Esta etapa confere estrutura, hierarquia de títulos e presença de tabelas/quadros. Não certifica equivalência palavra por palavra nem valida conteúdo teológico/editorial.

## 2. SRC-003 — Documento Mestre 1.0

**Fonte original**
- DOCX: 44.397 bytes.
- SHA-256: `c2459612c8860bc69df56bb8e86ef295a140b7fe0c0df2699b9254c03464982c`.
- Estrutura extraída do DOCX: 95 parágrafos não vazios e 8 tabelas.

**Representação no repositório**
- `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md`
- `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/Documento_Mestre_v1.0_QUADROS_COMPLEMENTARES.md`

A transcrição principal apresenta as seções 1 a 14, com os seguintes títulos:
1. Finalidade e alcance
2. Relação com o PDD editorial
3. As três bases oficiais dos estudos HNK
4. Áreas terapêuticas e suas contribuições
5. Método de integração: como construir o estudo
6. Exemplo de integração — Salmo 91:1
7. Estrutura padrão de cada estudo
8. Cuidados científicos, clínicos e espirituais
9. Narcóticos Anônimos: uso responsável
10. Fontes e fundamentação
11. Padrão de linguagem e apresentação
12. Checklist obrigatório de revisão
13. Modelo para novos estudos
14. Governança e atualização

A transcrição principal contém quadros em formato Markdown e uma seção final intitulada “Tabelas e quadros preservados da fonte”. O arquivo complementar registra os quadros “Imagem bíblica” e “Exemplo de integração de Salmo 91:1”.

**Achado:** a organização das seções 1–14 está representada. O DOCX possui oito tabelas; portanto, a presença de tabelas Markdown na transcrição principal e de dois quadros no complemento precisa ser conciliada com um inventário individual das oito tabelas originais. A contagem de linhas Markdown não é diretamente comparável à contagem de tabelas DOCX, pois uma tabela pode ser desdobrada em mais de uma representação.

**Pendência:** produzir uma matriz Tabela DOCX 1–8 → seção/quadros Markdown correspondentes, registrando conteúdo, cabeçalhos, linhas, notas e eventuais elementos não textuais. Até essa conferência, classificar SRC-003 como transcrição estruturalmente representada, com reconciliação de tabelas pendente.

## 3. SRC-007 — PDD atualizado

**Fonte original**
- DOCX: 40.248 bytes.
- SHA-256: `eec68d5429f07abb8c4616a653100cd9a2ab3bd12ed38cc8beb5b240a3f820ba`.
- Estrutura extraída: 69 parágrafos não vazios e nenhuma tabela DOCX.

**Representação no repositório**
- `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md`

A transcrição apresenta as seções 1 a 12:
1. Finalidade do PDD
2. Princípio central
3. Os quatro pilares editoriais
4. Regra da simplificação por extensão de sentido
5. Regra da familiaridade bíblica
6. Regra da compreensão imediata
7. O que não fazer
8. Método de trabalho para cada passagem
9. Testes obrigatórios de aprovação
10. Formato recomendado de apresentação
11. Exemplo de aplicação — Salmo 91:1
12. Status e aplicação

**Achado:** a hierarquia principal de títulos está representada e não foram identificadas tabelas no DOCX original. A transcrição Markdown não contém tabelas. A conferência de títulos, por si só, não garante que todos os parágrafos, listas, exemplos e notas estejam presentes.

**Pendência:** fazer comparação textual sequencial DOCX/TXT extraído/Markdown, marcando cada parágrafo como correspondente, reformatado, ausente ou acrescido. Preservar a redação da fonte; não corrigir o PDD durante essa comparação.

## 4. Limites e decisões

- O número de parágrafos extraídos pode variar conforme quebras de linha e estilos; não é critério isolado de fidelidade.
- O número de linhas Markdown não equivale ao número de parágrafos do Word.
- Tabelas, caixas de texto, cabeçalhos, rodapés, notas e elementos gráficos podem exigir extração separada.
- As transcrições são registros históricos. O status de aprovação declarado no DOCX não é substituído nem ampliado por esta auditoria.
- Nenhuma alteração foi feita nos arquivos originais ou nas transcrições.

## 5. Próximas ações

1. Para SRC-003, mapear individualmente as oito tabelas do DOCX para a transcrição principal e o arquivo complementar.
2. Para SRC-007, concluir comparação textual sequencial de todos os parágrafos e listas.
3. Registrar omissões, acréscimos e diferenças de transcrição sem reescrita silenciosa.
4. Se necessário, criar complemento Markdown versionado, preservando a transcrição histórica já publicada.
5. Só depois da reconciliação documental considerar a migração concluída.

**Conclusão:** SRC-003 e SRC-007 têm estrutura principal representada em Markdown. A fidelidade integral do conteúdo ainda não está certificada. Esta auditoria é estrutural e não constitui aprovação teológica, editorial ou normativa.
