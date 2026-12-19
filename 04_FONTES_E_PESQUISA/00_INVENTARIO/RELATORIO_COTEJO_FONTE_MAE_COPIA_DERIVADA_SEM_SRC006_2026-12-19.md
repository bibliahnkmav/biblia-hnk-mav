---
id: AUD-BM-COTEJO-DERIVADO-003
tipo: relatorio-de-cotejo-binario-e-estrutural
fonte: "HNK-MAV-REPOSITORIO-INICIAL.zip / BANCO_MESTRE_COMPLETO_INICIAL.md"
status: "cotejo da cópia derivada concluído; cotejo com todos os destinos GitHub ainda pendente"
data: 2026-12-19
versao: "1.0"
---

# Relatório de cotejo da fonte-mãe com a cópia derivada sem SRC-006

## 1. Objetivo

Verificar se a cópia derivada sem SRC-006 preserva literalmente as partes da fonte-mãe que deveriam permanecer, e se a seção SRC-006 foi substituída pelo marcador de restrição previsto.

Este cotejo é feito entre:
1. o Banco Mestre central dentro do ZIP recebido nesta conversa; e
2. o arquivo de trabalho derivado sem SRC-006, cujo hash já está registrado na preparação da cópia.

O escopo não é comparar cada destino individual do GitHub com a fonte-mãe. Essa etapa permanece pendente.

## 2. Arquivos e integridade

### 2.1 Arquivo de origem

- ZIP recebido: HNK-MAV-REPOSITORIO-INICIAL.zip
- Tamanho do ZIP: 776.847 bytes.
- SHA-256 do ZIP: 2877001357b28f04f0fd48584f5ea50556238a74f914b882c584a6e0e2b29061
- Caminho interno: HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md
- Tamanho do Banco Mestre: 300.526 bytes.
- SHA-256 do Banco Mestre: 9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f
- Linhas: 6.725.

O hash do Banco Mestre coincide com o hash da fonte-mãe identificado nos relatórios anteriores. O ZIP desta verificação tem nome e tamanho próprios; não deve ser confundido com o pacote HNK-MAV-BACKUP-DATABASE-V1.0.zip, cujo tamanho registrado em outro relatório é diferente.

### 2.2 Cópia derivada

- Arquivo: BANCO_MESTRE_HISTORICO_SEM_SRC006_RASCUNHO_PARA_REVISAO.md
- Tamanho: 83.789 bytes.
- SHA-256: 5a794da5cb2f762966d96dec3b4acda643bded8adc20d57076aeedebee4cb14b
- Linhas: 1.603.

## 3. Método

1. Foram extraídos os bytes do arquivo central diretamente do ZIP.
2. Foram comparados os bytes e as linhas da fonte-mãe e da cópia derivada.
3. O prefixo anterior à seção SRC-006 foi comparado integralmente.
4. O sufixo iniciado no cabeçalho SRC-007 foi comparado integralmente, considerando o deslocamento de linhas causado pela retirada da seção SRC-006.
5. Os nove anexos preservados — SRC-001 a SRC-005 e SRC-007 a SRC-010 — foram comparados individualmente por seus intervalos de linhas.
6. A seção SRC-006 foi tratada apenas como segmento a excluir; seu conteúdo não é reproduzido neste relatório.

## 4. Resultados do cotejo

### 4.1 Prefixo preservado

- Fonte-mãe: linhas 1–1.161.
- Cópia derivada: linhas 1–1.161.
- Tamanho comparado: 62.219 bytes.
- Resultado: **igualdade byte a byte confirmada**.

Isso abrange a introdução, as seções centrais 1–16 e os anexos SRC-001 a SRC-005.

### 4.2 SRC-006 substituído por marcador

- Fonte-mãe: linhas 1.162–6.294.
- Quantidade removida: 5.133 linhas.
- Tamanho do segmento removido: 217.580 bytes.
- SHA-256 do segmento removido: c8e1ad78e190aad30a9d895b830295ceaf0e38e281dd62318d8d1d3e5a752bdf
- Cópia derivada: linhas 1.162–1.172.
- Quantidade de linhas do marcador: 11.
- Tamanho do marcador: 843 bytes.
- Resultado: o conteúdo integral SRC-006 foi substituído pelo aviso de restrição; o segmento removido não foi mantido na cópia derivada.

A diferença de tamanho entre a fonte-mãe e a cópia derivada é de 216.737 bytes, correspondente à retirada do segmento de 217.580 bytes e à inclusão do marcador de 843 bytes.

**Salvaguarda:** este relatório não reproduz o segmento removido nem declara o SRC-006 liberado. A restrição de publicação e ingestão permanece vigente.

### 4.3 Sufixo preservado

- Fonte-mãe: linhas 6.295–6.725.
- Cópia derivada: linhas 1.173–1.603.
- Tamanho comparado: 20.727 bytes.
- Resultado: **igualdade byte a byte confirmada**.

O sufixo preserva os anexos SRC-007 a SRC-010 sem alteração de bytes.

## 5. Cotejo individual dos anexos preservados

| Fonte | Linhas na origem | Linhas na cópia derivada | Bytes comparados | Resultado |
|---|---:|---:|---:|---|
| SRC-001 | 200–465 | 200–465 | 13.568 | Igualdade byte a byte |
| SRC-002 | 466–512 | 466–512 | 1.958 | Igualdade byte a byte |
| SRC-003 | 513–783 | 513–783 | 13.869 | Igualdade byte a byte |
| SRC-004 | 784–850 | 784–850 | 4.114 | Igualdade byte a byte |
| SRC-005 | 851–1.161 | 851–1.161 | 17.025 | Igualdade byte a byte |
| SRC-007 | 6.295–6.438 | 1.173–1.316 | 8.261 | Igualdade byte a byte |
| SRC-008 | 6.439–6.548 | 1.317–1.426 | 4.574 | Igualdade byte a byte |
| SRC-009 | 6.549–6.636 | 1.427–1.514 | 4.094 | Igualdade byte a byte |
| SRC-010 | 6.637–6.725 | 1.515–1.603 | 3.798 | Igualdade byte a byte |

**Resultado consolidado:** os nove anexos preservados são idênticos, byte a byte, aos seus segmentos correspondentes na fonte-mãe examinada.

## 6. Conclusão

O cotejo confirma que a cópia derivada examinada:
- preserva byte a byte o prefixo das linhas 1–1.161;
- substitui as 5.133 linhas da seção SRC-006 por um marcador de restrição de 11 linhas;
- preserva byte a byte o sufixo correspondente às linhas 6.295–6.725;
- mantém sem alteração os anexos SRC-001 a SRC-005 e SRC-007 a SRC-010.

Portanto, a transformação da fonte-mãe em cópia derivada sem SRC-006 está tecnicamente confirmada para o arquivo e os hashes identificados neste relatório.

## 7. Limites que permanecem

Este resultado **não** significa que:
1. os anexos individuais SRC-001 a SRC-010 já foram todos comparados integralmente com seus destinos no GitHub;
2. todos os 300.526 bytes da fonte-mãe foram migrados para documentos atuais;
3. os conteúdos históricos foram aprovados editorial, teológica, clínica ou cientificamente;
4. SRC-006 está liberado para publicação ou para as Fontes GPT;
5. os documentos atuais do GitHub sejam todos equivalentes à fonte-mãe.

A próxima etapa é o cotejo de cada unidade preservada com seu arquivo individual de destino, começando pelos documentos normativos e pelos conteúdos dos Salmos 23 e 91, registrando diferenças sem harmonização silenciosa.
