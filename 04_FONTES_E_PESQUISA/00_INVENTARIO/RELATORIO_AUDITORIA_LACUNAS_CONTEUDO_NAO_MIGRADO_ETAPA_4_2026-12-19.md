---
id: AUD-BM-LACUNAS-004
tipo: auditoria-de-lacunas-de-migracao-de-conteudo
fonte: BANCO_MESTRE_HISTORICO_SEM_SRC006_RASCUNHO_PARA_REVISAO.md
status: identificacao de destinos ausentes e conteudo apenas preservado como fonte; nao constitui aprovacao editorial
data: 2026-12-19
versao: 1.0.0
---

# Auditoria de lacunas de conteúdo não migrado — etapa 4

## 1. Objetivo

Identificar conteúdos que permanecem preservados apenas em fontes históricas ou que ainda não foram decompostos em unidades editoriais próprias no Banco Mestre, distinguindo:
- conteúdo preservado como fonte;
- conteúdo com auditoria ou classificação, mas sem destino editorial próprio;
- conteúdo já representado em documentos normativos atuais;
- conteúdo que depende de revisão, fundamentação ou aprovação;
- conteúdo que não deve ser migrado automaticamente.

Esta etapa não redige nem aprova estudos bíblicos. Não altera textos canônicos. Não transforma manuscritos históricos em modelos oficiais TE, TD ou FE.

## 2. Base examinada

- Cópia derivada local da fonte-mãe, sem o conteúdo integral SRC-006: 83.789 bytes, 1.603 linhas, SHA-256 `5a794da5cb2f762966d96dec3b4acda643bded8adc20d57076aeedebee4cb14b`.
- Relatório de cotejo de destinos individuais — etapa 3.
- Arquivos atuais da `main`: fontes SRC, registros de status dos Salmos 23 e 91, modelos TE/TD/FE, fluxo de produção, PDD 2.0, Documento Mestre 2.0 e Manual de Publicação 1.0.
- Linhas de referência da cópia derivada: SRC-001 (200–465), SRC-002 (466–512), SRC-003 (513–783), SRC-004 (784–850), SRC-005 (851–1161), SRC-007 (1173–1316), SRC-008 (1317–1426), SRC-009 (1427–1514) e SRC-010 (1515–1602).

O SRC-006 não foi examinado integralmente nesta etapa e continua restrito.

## 3. Achado principal — manuscritos do Salmo 91 preservados, mas não decompostos como FE

Foram identificadas duas fontes históricas distintas com material de exposição/pregação sobre o Salmo 91:

### 3.1 SRC-001 — estudo histórico original

A auditoria `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/AUDITORIA_E_RECUPERACAO_DO_ESTUDO_HISTORICO.md` descreve o DOCX original como contendo:
- texto bíblico histórico;
- breve meditação introdutória;
- manuscrito expositivo em quatro blocos;
- conclusão;
- oração final.

A transcrição da fonte está preservada em `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-001__BIBLIA_HNK_MAV_ESTUDO_SALMO_91.md`. O arquivo de auditoria classifica o material aproveitável e seus limites, mas não equivale à produção de um FE atual.

**Lacuna:** não foi localizado na árvore da `main` um registro individual de FE/roteiro de pregação do Salmo 91 que incorpore, após revisão, o conteúdo aproveitável do SRC-001.

### 3.2 SRC-005 — palestra expositiva e apoio ao palestrante

A fonte `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-005__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO_2.txt` preserva:
- orientação para o apresentador;
- duração máxima de 20 minutos e distribuição sugerida do tempo;
- manuscrito expositivo completo, com introdução, quatro movimentos (vv. 1–2; 3–8; 9–13; 14–16), conclusão e oração;
- quadro de apoio ao palestrante;
- três ideias que não podem ser perdidas na apresentação;
- perguntas para reflexão;
- ressalva de que ninguém deve ser pressionado a revelar experiências pessoais;
- avaliação editorial histórica e sugestão de manter material do ouvinte e material do palestrante em níveis distintos.

O conteúdo integral continua preservado na fonte SRC-005. O cotejo anterior identificou que o arquivo reconciliado em `02_FONTES_RECONCILIADAS/` não contém duas referências FileCite presentes no arquivo de origem. As referências não foram revalidadas e não se deve inventar seus destinos.

**Lacuna:** não foi localizado um arquivo individual de FE do Salmo 91 que tenha sido produzido, revisado e aprovado a partir do manuscrito. A nota de status do Salmo 91 declara expressamente que o FE permanece pendente e que o manuscrito histórico deve ser revisto, sem ser tratado automaticamente como modelo final.

**Classificação:** conteúdo preservado como fonte; destino editorial FE ainda não produzido. O manuscrito histórico não deve ser copiado diretamente para a pasta de estudos como se estivesse aprovado.

## 4. Conteúdo do Salmo 91 que continua sem destino individual completo

| Conteúdo identificado | Fonte | Destino atual | Situação |
|---|---|---|---|
| Exposição histórica por quatro blocos | SRC-001 e SRC-005 | Transcrições-fonte e auditoria do estudo histórico | Preservado e classificado; não há FE final individual. |
| Manuscrito completo para apresentação de até 20 minutos | SRC-005 | Arquivo-fonte SRC-005 | Preservado como material histórico; FE atual pendente. |
| Orientação ao palestrante e distribuição do tempo | SRC-005 | Conteúdo da fonte histórica; regras gerais em `02_ESTUDOS/README.md` e Documento Mestre 2.0 minuta | Princípio de duração incorporado; orientações específicas não foram convertidas em FE aprovado. |
| Perguntas para reflexão | SRC-005 | Fonte SRC-005 | Não há TD individual concluído nem decisão sobre quais perguntas são adequadas ao público geral. |
| Oração final | SRC-001 e SRC-005 | Fontes históricas | Preservada; não há registro de oração atual aprovada como componente do FE ou TD. |
| Quadro de integração com NA, psicologia, neurociência e tratamento | SRC-005 | Fonte SRC-005 e auditoria do estudo histórico SRC-001 | Preservado; afirmações exigem fontes verificáveis e revisão de linguagem, escopo e público. |
| Comentários vinculados aos versículos | SRC-001, SRC-005 e decisões editoriais | Registros de status e auditoria | Pendentes; não foram localizados comentários individuais completos por versículo. |
| Estudo Teológico-Espiritual do Salmo 91 | Fontes históricas e decisões linguísticas/editoriais | Nenhum arquivo TE individual completo localizado | Pendente de produção; é a matriz que deve fundamentar TD e FE. |
| Estudo Terapêutico-Devocional do Salmo 91 | Fontes históricas | Nenhum arquivo TD individual completo localizado | Pendente de produção. |

A nota de status do Salmo 91 confirma que TE, TD e FE permanecem pendentes de produção e aprovação.

## 5. Salmo 23 — fonte histórica preservada, estudos ainda incompletos

O estudo-base histórico está em `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/ESTUDO_BASE_HISTORICO_SALMO_23.md`. Há também texto canônico aprovado e uma minuta de TE em revisão.

A nota de status atual confirma:
- texto bíblico APROVADO;
- TE em EM_REVISAO, sem aprovação;
- TD pendente;
- FE pendente;
- comentários vinculados pendentes.

**Lacuna:** não há TD ou FE concluído e aprovado. O estudo-base histórico não é substituto dos três modelos oficiais. Não se deve reaproveitar suas aplicações sem cotejo com o TE e com o público geral.

## 6. Outras fontes SRC — conteúdo representado, mas status e limites devem ser mantidos

### SRC-002 — duração e estrutura da reunião
O conteúdo sobre reunião de 50 minutos e mensagem de até 20 minutos está representado no `02_ESTUDOS/README.md` e na minuta do Documento Mestre 2.0. O princípio de FE com até 20 minutos integra a metodologia atual. A minuta 2.0 permanece EM_REVISAO; a regra não deve ser atribuída a esse documento como se ele já estivesse aprovado. Não foi identificada uma lacuna que justifique copiar o texto histórico como norma paralela.

### SRC-003 e SRC-007 — Documento Mestre 1.0 e PDD histórico
As transcrições e os quadros complementares estão preservados como fontes. As minutas 2.0 e os registros de governança atuais documentam a evolução. A existência das minutas não equivale à aprovação; não copiar o conteúdo histórico para substituir silenciosamente os documentos controlados.

### SRC-004 — três bases de integração
O conteúdo histórico que distingue Bíblia, abordagem terapêutico-espiritual e NA está representado no Plano Mestre e na minuta do Documento Mestre 2.0. A distinção entre essas três bases e os três modelos TE/TD/FE deve permanecer explícita. Não foi identificada necessidade de criar cópia normativa paralela da conversa SRC-004.

### SRC-008, SRC-009 e SRC-010 — princípios editoriais
Os temas de preservação das imagens bíblicas, acessibilidade, familiaridade com a linguagem das Escrituras e simplificação explicativa estão representados nos Princípios Editoriais Consolidados e na minuta PDD 2.0. A minuta continua EM_REVISAO e não deve ser descrita como PDD aprovado.

**Nota de reconciliação SRC-008:** relatórios históricos registram uma omissão textual na cópia anterior. Após a restauração do arquivo de origem, o cotejo atual entre `02_FONTES_ORIGINAIS/SRC-008__Reavaliar_o_esconderijo.txt` e sua cópia em `02_FONTES_RECONCILIADAS/` identificou apenas diferença de quebra de linha final. Portanto, não tratar a omissão antiga como perda ainda presente no arquivo de origem restaurado; manter o histórico do achado e a proveniência das duas cópias.

## 7. Afirmações e elementos que não podem ser promovidos sem revisão

O material histórico SRC-005 inclui afirmações sobre neurociência, psicologia, gatilhos, memória, recompensa, fissura, prevenção de recaídas e tratamento. A auditoria SRC-001 já observou que o estudo original não fornece bibliografia técnica suficiente para validar tais afirmações.

Antes de qualquer reaproveitamento:
1. localizar fontes científicas ou clínicas confiáveis, atuais e pertinentes;
2. conferir se a afirmação é fiel à fonte;
3. distinguir contribuição científica de interpretação bíblica;
4. evitar linguagem diagnóstica ou generalizações sobre todas as pessoas em recuperação;
5. não atribuir princípios a NA sem verificar literatura oficial e edição;
6. não pressupor que todo leitor tenha dependência química ou participe de NA;
7. não pressionar o leitor a compartilhar experiências pessoais;
8. não sugerir que oração substitua tratamento ou apoio profissional.

A avaliação editorial contida no SRC-005 é parte de uma fonte histórica e não constitui, por si só, decisão editorial formal aprovada.

## 8. Conteúdo com rastreabilidade incompleta

O arquivo de origem SRC-005 contém duas referências FileCite históricas (`turn9file1`, linhas 103–118 e 245–269). Os destinos referenciados não foram revalidados nesta etapa. Não reconstruir, substituir ou inventar referências. Manter o registro da ausência na cópia reconciliada e procurar a fonte original somente se ela estiver disponível no acervo.

## 9. Providências recomendadas — sem iniciar estudos nesta etapa

1. Manter SRC-001 e SRC-005 como fontes históricas imutáveis.
2. Criar futuramente um registro individual de conteúdo para o FE do Salmo 91, somente depois da conclusão e validação do TE.
3. Classificar o manuscrito SRC-005 como material-base histórico para FE, não como FE aprovado.
4. Decidir no processo de produção, com base no TE, quais elementos de SRC-001 e SRC-005 podem ser aproveitados, revisados, descartados ou mantidos como histórico.
5. Tratar as perguntas de reflexão como candidatas a TD, sem transferi-las automaticamente.
6. Manter oração e apoio ao palestrante como componentes possíveis do FE, sujeitos a revisão.
7. Para o Salmo 23, manter a sequência TE → TD e FE, sem iniciar os desdobramentos antes da validação do TE.
8. Fazer pesquisa e validação de referências científicas e de NA antes de reutilizar afirmações interdisciplinares.
9. Não promover PDD 2.0, Documento Mestre 2.0 ou Manual 1.0 de EM_REVISAO para APROVADO sem evidência explícita.

## 10. Conclusão

A lacuna mais concreta desta etapa não é ausência de fonte: SRC-001 e SRC-005 estão preservadas. É a ausência de **decomposição e migração do conteúdo histórico para registros editoriais próprios**, sobretudo o FE do Salmo 91, além da ausência dos estudos TE e TD completos.

O Salmo 23 também não possui o conjunto completo dos três modelos. As demais fontes SRC examinadas têm seus princípios centrais representados em documentos atuais ou minutas, mas seus status históricos e limites precisam ser preservados.

A unificação documental não está concluída. Esta auditoria não inicia os estudos bíblicos, não altera texto canônico e não aprova manuscritos, aplicações, orações ou afirmações científicas.
