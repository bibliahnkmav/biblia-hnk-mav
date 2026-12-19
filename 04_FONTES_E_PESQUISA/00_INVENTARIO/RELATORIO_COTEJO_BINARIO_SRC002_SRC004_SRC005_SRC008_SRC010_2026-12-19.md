---
id: AUD-SRC-TXT-DEST-004
tipo: relatorio-de-cotejo-binario-fontes-textuais
status: "cotejo binário concluído para SRC-002, SRC-004, SRC-005 e SRC-008 a SRC-010"
data: 2026-12-19
versao: "1.0"
---

# Relatório de cotejo binário — fontes TXT SRC e destinos na main

## 1. Objetivo e escopo

Revalidar a identidade binária entre seis arquivos TXT originais preservados no ZIP HNK-MAV-REPOSITORIO-INICIAL.zip e suas cópias individuais na branch main do repositório.

Foram examinados SRC-002, SRC-004, SRC-005, SRC-008, SRC-009 e SRC-010. O cotejo não abrange DOCX, transcrições Markdown, SRC-006 ou textos canônicos dos Salmos.

## 2. Método

1. Foram calculados SHA-256 e tamanho dos arquivos TXT originais dentro do ZIP recebido.
2. Foram recuperados os arquivos correspondentes da branch main do GitHub.
3. O conteúdo recuperado foi medido em bytes UTF-8 e submetido ao mesmo cálculo SHA-256.
4. A igualdade de tamanho e SHA-256 foi usada como critério de identidade binária.

## 3. Resultados

| Fonte | Caminho no repositório (main) | Bytes | SHA-256 | Resultado |
|---|---|---:|---|---|
| SRC-002 | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-002__Branch_ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt | 1.912 | d968d88be5b4bc28ed8c7b016650fb8b9080ec60134ac6915e124f247f4125b2 | **Idêntico** |
| SRC-004 | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-004__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt | 4.068 | f2a2391ecf890ab720936af1a15c5ed226763ecabe9a541dc43b60b77538bb17 | **Idêntico** |
| SRC-005 | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-005__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO_2.txt | 16.979 | fe5ccdf17c3faff4b9f9e18dfcb4698705e30fe2ed209f9ccf8446dd6f27be0f | **Idêntico** |
| SRC-008 | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-008__Reavaliar_o_esconderijo.txt | 4.528 | 698b60081da98dcdead648b85ad14edd809e0f5d582a5ff9101a209f91949b17 | **Idêntico** |
| SRC-009 | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-009__Reavaliar_o_esconderijo_2.txt | 4.048 | 31715a6c2bfb98d042ce316f1b7763926ae02d49bc9b485f224991131aab6a29 | **Idêntico** |
| SRC-010 | 04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-010__Reavaliar_o_esconderijo_3.txt | 3.760 | 00855fb749fa86c7908ad98894a6243a6aac456d8607f7287ad6466dc95c721c | **Idêntico** |

**Resultado consolidado:** 6 de 6 arquivos TXT conferidos apresentam o mesmo tamanho e SHA-256 entre a origem no ZIP e a cópia na main. Não foi encontrada divergência binária.

## 4. Interpretação correta do resultado

A identidade binária confirma que as cópias individuais na main preservam exatamente os bytes dos seis TXT de origem examinados. Isso confirma preservação documental, não aprovação editorial.

Em particular:
- SRC-002 continua sendo proposta histórica de planejamento; não limita a duração do TE ou TD.
- SRC-004 continua sendo proposta histórica de integração; não substitui a metodologia vigente.
- SRC-005 continua sendo manuscrito histórico; suas referências FileCite antigas não foram revalidadas e seu conteúdo não é automaticamente TE, TD ou FE aprovado.
- SRC-008, SRC-009 e SRC-010 continuam sendo discussões e propostas históricas; identidade binária não converte suas formulações em decisões vigentes.

## 5. Limites e próximos cotejos

Este relatório não:
1. compara DOCX com transcrições Markdown;
2. certifica equivalência de layout, tabelas, estilos ou paginação;
3. revalida as referências históricas do SRC-005;
4. libera SRC-006;
5. compara cada unidade dos Salmos 23 e 91 com os textos canônicos atuais;
6. declara migração integral do Banco Mestre.

Os cotejos documentais dos DOCX SRC-001, SRC-003 e SRC-007 estão registrados em relatório separado. A próxima etapa deve confrontar os conteúdos dos Salmos 23 e 91 e os documentos normativos com seus destinos atuais, mantendo a distinção entre texto aprovado, fonte histórica e minuta em revisão.
