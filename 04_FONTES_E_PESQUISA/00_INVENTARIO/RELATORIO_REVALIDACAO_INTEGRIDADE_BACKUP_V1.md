---
id: AUD-BACKUP-V1-REVALIDACAO
tipo: auditoria-de-integridade-de-backup
status: "verificação de integridade concluída; comparação integral origem-destino pendente"
data: 2026-12-18
---

# Relatório de revalidação da integridade do backup V1.0

## 1. Escopo

Foi realizada nova leitura do arquivo `HNK-MAV-BACKUP-DATABASE-V1.0.zip` disponibilizado no projeto, com conferência do manifesto SHA-256 interno contra os bytes efetivamente armazenados no ZIP.

Este procedimento valida a integridade dos arquivos em relação ao manifesto do próprio backup. Não compara automaticamente todos os arquivos com os destinos atuais do GitHub e não certifica migração integral.

## 2. Identificação do pacote e da fonte central

- Pacote: `HNK-MAV-BACKUP-DATABASE-V1.0.zip`
- Tamanho do ZIP: 810.666 bytes
- SHA-256 do ZIP: `12af4271e3285bc425707eb7e912d9ef491fd10a9e4d3d6a32e22a5307583125`
- Arquivo central: `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`
- Tamanho do arquivo central: 300.526 bytes
- SHA-256 do arquivo central: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`

O hash do arquivo central coincide com o identificado nos relatórios anteriores.

## 3. Resultado da conferência do manifesto

| Verificação | Resultado |
|---|---:|
| Arquivos listados no manifesto interno | 45 |
| Arquivos encontrados no ZIP e calculados | 45 |
| Hashes correspondentes | 45 |
| Divergências de hash | 0 |

**Resultado:** 45/45 arquivos conferidos correspondem aos hashes declarados no manifesto interno. Não foi identificada divergência de integridade entre os objetos do ZIP e o manifesto.

## 4. Estrutura e conteúdo do pacote

O pacote contém, além do Banco Mestre central:
- documentos de governança e inventários;
- especificação 2.0 do Banco Mestre;
- fontes originais SRC-001 a SRC-010;
- extrações textuais históricas das fontes SRC;
- minutas do Documento Mestre 2.0, PDD 2.0 e Manual de Publicação;
- modelos Teológico-Espiritual, Terapêutico-Devocional e Focado para Espiritualidade, além do fluxo de produção;
- materiais históricos dos Salmos 23 e 91;
- registros de governança editorial e de publicação;
- inventário e manifestos de backup.

A presença de um arquivo no pacote prova sua preservação no backup, não sua aprovação ou vigência.

## 5. Achados relevantes para a próxima comparação

1. O ZIP contém o arquivo separado `06_CONTEUDO_HNK_MAV/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO.md`, além do estudo-base histórico do Salmo 23. A redação está identificada no próprio pacote como aprovada historicamente; isso não substitui a auditoria comparativa verso a verso nem a confirmação da evidência editorial.
2. O ZIP contém `06_CONTEUDO_HNK_MAV/SALMOS/SALMO_23/ESTUDO_BASE_HISTORICO_SALMO_23.md`, com 24.407 bytes e SHA-256 `6cac1017ad9ebdd5f3bc0d85a41725dd827a72b38ba48c9e181e0ae704f393e8`.
3. O pacote contém as minutas PDD 2.0, Documento Mestre 2.0 e Manual de Publicação, que devem continuar identificadas como minutas até evidência de aprovação formal.
4. O pacote contém DOCX original SRC-006 e sua extração histórica. A existência no backup não autoriza publicação; permanece necessária revisão contextual de privacidade, dados pessoais e direitos de terceiros.
5. O Banco Mestre central tem 16 seções principais e reúne material heterogêneo, incluindo anexos e conteúdos históricos. Uma contagem de seções não equivale à conferência de cada parágrafo ou anexo com seus destinos.

## 6. Limites

- Esta revalidação não prova que os arquivos do GitHub sejam cópias byte a byte dos arquivos do ZIP.
- Não foi realizada nesta etapa comparação textual integral, unidade por unidade, entre todos os 45 arquivos do backup e os 66 arquivos atuais do repositório.
- Não foi declarada migração integral dos 300.526 bytes do Banco Mestre central.
- Não houve revisão teológica, editorial, clínica ou de direitos autorais.
- SRC-006 permanece restrita e nenhum trecho é reproduzido neste relatório.

## 7. Próxima etapa recomendada

Executar comparação origem-destino por grupos lógicos, começando pelos documentos normativos e pelos conteúdos dos Salmos 23 e 91. Para cada par, registrar: caminho de origem, destino no GitHub, hashes quando a comparação binária for aplicável, método de comparação textual quando houver conversão de formato, diferenças, omissões, duplicações e status editorial. Não corrigir diferenças durante a auditoria; abrir decisões separadas quando necessário.
