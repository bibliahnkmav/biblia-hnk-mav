# Auditoria documental — textos aprovados de 2 Coríntios e Efésios

**Data:** 30/12/2026  
**Repositório:** bibliahnkmav/biblia-hnk-mav  
**Base examinada:** árvore recursiva completa da branch `main`, SHA `3042952b447454872565e40bbf05834af93be87b`.  
**Status:** REGISTRO DE AUDITORIA EM REVISÃO; não equivale a aprovação editorial dos documentos recém-criados.

## 1. Escopo

Verificar a presença no repositório dos textos aprovados em conversa para 2 Coríntios 1:8–10 e Efésios 2:1–6, evitando duplicação e distinguindo texto aprovado de estudo preliminar e roteiro FE-R.

## 2. Resultado da inspeção da árvore

A árvore recursiva de `main` retornou 192 arquivos e não estava truncada. Em `01_BANCO_MESTRE/passagens/`, foram localizados arquivos canônicos apenas para Salmo 23 e Salmo 91. Não foram encontrados caminhos de texto canônico de 2 Coríntios ou Efésios nessa pasta.

Foi localizado `docs/pesquisa/A_GRACA_SALVADORA/TRIAGEM_CONTEXTUAL_EFESIOS_1_E_2.md`, material de pesquisa preliminar contextual. Ele não substitui texto bíblico canônico nem representa TE oficial.

Também foram localizados os arquivos FE-R v0.4 e histórico do Encontro 1. O roteiro contém referências a 2 Coríntios 1:8–10 e Efésios 2:1–10, mas identifica a minuta como não aprovada para uso final e exige conferência dos textos canônicos.

## 3. PR #140 — atualização de status

A consulta atual ao PR #140 confirmou:
- estado: fechado;
- merged: true;
- merge em 24/12/2026;
- merge commit: `6bcd2731e7dead2cc88dc0c1101bf74159347729`;
- três arquivos integrados, incluindo metodologia FE-R v0.4, roteiro Encontro 1 v0.4 e histórico v0.4.

**Distinção:** a integração técnica do PR não remove o status editorial de minuta registrado nos próprios documentos. A versão v0.4 continua identificada como minuta em avaliação e lista pendências de tradução, conferência de texto canônico e teste cronometrado. Não declarar o Encontro 1 aprovado para uso final com base apenas no merge.

## 4. Textos aprovados em conversa e lacuna documental

O histórico de trabalho disponível registra aprovação editorial explícita de:
- 2 Coríntios 1:8–10;
- Efésios 2:1–3;
- Efésios 2:4–6.

Não há confirmação de que esses textos tenham sido registrados anteriormente na `main`. Por isso, foram preparados arquivos próprios em branch de regularização, com status explícito de aprovação editorial em conversa e revisão documental pendente.

Efésios 2:7–9 permanece proposta não aprovada e não foi incorporado ao banco canônico.

## 5. Limitações de proveniência

O histórico integral de comparação e todas as fontes efetivamente consultadas não foram recuperados nesta etapa. Não reconstruir transcrições, citações ou decisões ausentes. Os arquivos de texto registram a aprovação e o conteúdo exato disponível, enquanto a auditoria declara a limitação da documentação comparativa.

A decisão DEC-2026-12-22-007 exige registrar fontes efetivamente consultadas, proveniência, status e pendências, e proíbe transformar resumos em transcrições literais. Assim, esta auditoria não afirma que a análise comparativa esteja documentalmente completa.

## 6. Próximas ações

1. Revisar os arquivos de texto e este relatório.
2. Recuperar, se disponíveis, os registros comparativos e históricos completos sem reconstruir conteúdo ausente.
3. Confirmar a classificação editorial e a estrutura final dos diretórios.
4. Submeter o PR de regularização à aprovação do responsável.
5. Não mesclar na `main` antes da autorização explícita.
6. Após eventual merge, atualizar o inventário e os status sem declarar TE/TD/FE iniciados.

## 7. Referência normativa

A DEC-2026-12-22-007 determina o registro de pesquisas, análises, decisões e materiais preliminares com proveniência e status; distingue registro documental de aprovação editorial e proíbe cópias de SRC-006 e do arquivo restrito `BANCO_MESTRE_COMPLETO_INICIAL.md`. Esta auditoria não acessou nem reproduziu esses materiais restritos.
