---
id: AUD-DIFF-SRC-005-008-010-INVENTARIO
tipo: inventario-preliminar-de-diferencas
data: 2026-12-18
status: "preliminar; diff textual e reconciliação semântica pendentes"
---

# Inventário preliminar de diferenças — SRC-005 e SRC-008 a SRC-010

## 1. Objetivo

Registrar as diferenças observáveis entre os arquivos TXT originais do backup V1.0 e os arquivos versionados na `main`, antes de qualquer tentativa de correção. Este documento não declara equivalência textual, não classifica diferenças como meramente cosméticas e não autoriza sobrescrita.

## 2. Comparação de dimensões

As contagens abaixo foram obtidas dos arquivos originais do ZIP e dos arquivos atuais recuperados da `main`. “Caracteres” corresponde ao comprimento da string após decodificação UTF-8; “linhas” corresponde à divisão textual por quebras de linha. Essas métricas localizam diferenças, mas não identificam por si só omissões ou alterações de sentido.

| Fonte | Original: caracteres | Original: linhas | GitHub: caracteres | GitHub: linhas |
|---|---:|---:|---:|---:|
| SRC-005 | 16.459 | 304 | 16.314 | 305 |
| SRC-008 | 4.409 | 103 | 4.336 | 102 |
| SRC-009 | 3.948 | 81 | 3.949 | 82 |
| SRC-010 | 3.668 | 87 | 3.669 | 88 |

## 3. Elementos estruturais presentes nos originais

A inspeção dos arquivos originais identificou marcação estrutural que deve ser considerada no diff:

- **SRC-005:** caixas e elementos de título/linha/selo; bloco `WritingBlock` identificado como manuscrito; duas referências `FileCite` no final.
- **SRC-008:** caixas, divisores, selos e textos auxiliares.
- **SRC-009:** selo, caixa e título.
- **SRC-010:** caixas, linhas, divisores e ícones.

Esses elementos podem carregar hierarquia, distinção entre texto principal e material auxiliar, ou referência documental. Sua eventual normalização precisa ser deliberada e documentada.

## 4. O que ainda não foi concluído

Não foi produzida nesta etapa uma comparação linha a linha ou por parágrafo entre cada original e sua versão atual. Portanto, ainda não é possível afirmar:
- quais diferenças são apenas de formatação;
- se algum parágrafo, tabela, exemplo ou referência foi omitido;
- se houve alteração de redação;
- se o conteúdo e a ordem dos blocos foram integralmente preservados.

A divergência de tamanho e de contagem de linhas é um sinal para investigação, não uma prova de perda de conteúdo.

## 5. Procedimento de reconciliação exigido

Para cada fonte, a próxima auditoria deverá:

1. Comparar o texto em sequência, preservando parágrafos, títulos, listas, tabelas e citações.
2. Comparar separadamente a estrutura de marcação, incluindo caixas, selos, divisores, ícones, blocos de escrita e referências.
3. Classificar cada diferença como: formatação/normalização, quebra de linha, acréscimo, omissão, alteração textual ou elemento não textual.
4. Identificar a localização exata de cada diferença e seu efeito sobre o sentido ou a organização.
5. Se houver conteúdo ausente, preservar o arquivo atualmente versionado e propor complemento ou versão reconciliada, sem substituição silenciosa.
6. Atualizar o inventário de proveniência somente depois de revisão dos achados.

## 6. SRC-006

SRC-006 permanece fora desta comparação e continua sujeito à revisão de privacidade e direitos de terceiros antes de qualquer publicação integral.

## 7. Conclusão

As quatro fontes continuam com divergência de bytes em relação aos objetos atualmente versionados. Este inventário documenta diferenças de dimensão e a presença de elementos estruturais relevantes nos originais. **A integridade textual e estrutural ainda não está certificada.** Nenhuma fonte foi alterada e nenhuma proposta histórica foi convertida em decisão editorial vigente.
