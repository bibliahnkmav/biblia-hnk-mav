---
id: AUD-SRC-002-010
tipo: auditoria-de-fontes
escopo: "Anexos SRC-002 a SRC-010 do Banco Mestre histórico"
status: "relatório de cobertura e proveniência; não certifica equivalência byte a byte"
data: 2026-12-18
---

# Auditoria dos anexos SRC-002 a SRC-010

## 1. Objetivo e limite

Este relatório verifica onde os anexos SRC-002 a SRC-010 aparecem no Banco Mestre histórico e como estão representados no repositório atual.

Fonte-mãe: `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`, no backup V1.0, 300.526 bytes, SHA-256 `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.

**Limite importante:** esta é uma auditoria de localização, cobertura documental e status. Não declara que as transcrições Markdown sejam cópias byte a byte dos anexos incorporados no Banco Mestre ou dos DOCX originais. Os arquivos-fonte e suas transcrições devem ser distinguidos. A conversão/transcrição para Markdown não constitui aprovação teológica ou editorial.

## 2. Matriz de cobertura

| Anexo | Conteúdo identificado na fonte-mãe | Representação atual no repositório | Resultado e pendência |
|---|---|---|---|
| SRC-002 | Planejamento de reunião de 50 minutos; mensagem de até 20 minutos; proposta de divisão do tempo e quatro blocos temáticos para o Salmo 91. | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-002__Branch_ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt` (PR #11). | Localizado e preservado como fonte histórica. O limite de 20 minutos é orientação de planejamento para o material Focado para Espiritualidade, não autorização para reduzir o estudo matriz. |
| SRC-003 | Documento Mestre de Estudos Bíblicos, versão 1.0, de 17/12/2026. | `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/Documento_Mestre_Estudos_Biblicos_HNK_v1.0_TRANSCRICAO.md` e `Documento_Mestre_v1.0_QUADROS_COMPLEMENTARES.md` (PR #5). | Representado por transcrição e complemento dos quadros. Preservar o status histórico declarado pela fonte e a pendência de atualização para público geral e três modelos oficiais. |
| SRC-004 | Proposta histórica de integração entre Bíblia HNK, Narcóticos Anônimos e abordagem terapêutica multidisciplinar. | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-004__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO.txt` (PR #11). | Localizado e preservado como proposta histórica. Não confundir com a hierarquia estratégica posterior: Bíblia HNK-MAV como fundamento; abordagem terapêutico-espiritual complementar; NA quando pertinente. |
| SRC-005 | Proposta de palestra expositiva para o Salmo 91, manuscrito para o palestrante, Bíblia nas mãos dos ouvintes e limite de até 20 minutos. | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-005__ESTUDOS_BIBLICOS_COM_NOVA_VERSAO_2.txt` (PR #12). | Localizado e preservado como fonte histórica. O manuscrito contém formulações e aplicações que ainda exigem revisão bíblica, terapêutica e editorial antes de uso como material oficial. |
| SRC-006 | Documento extenso de análise do trabalho dos Salmos 23 e 91, destinado a contribuir para o padrão do projeto. | Extração TXT consta no backup; não foi localizada como conteúdo integral público nas fontes originais do repositório. | **Não publicar integralmente nesta etapa.** Exige revisão de privacidade, dados pessoais, conteúdo sensível e direitos de terceiros. Preparar inventário de tópicos e versão de acesso somente depois de documentar os critérios de tratamento. |
| SRC-007 | PDD — Diretrizes Editoriais e de Adaptação Bíblica, versão atualizada de 15/12/2026. | `04_FONTES_E_PESQUISA/01_FONTES_ORIGINAIS/PDD_Projeto_Espiritualidade_Versao_Atualizada_TRANSCRICAO.md` (PR #5). | Representado por transcrição Markdown. A fonte declara diretrizes aprovadas; a vigência consolidada no repositório permanece sujeita à governança e às decisões posteriores. |
| SRC-008 | Discussão sobre a preservação da imagem do esconderijo e o risco de substituir imagem bíblica por explicação vaga. | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-008__Reavaliar_o_esconderijo.txt` (PR #10). | Localizado e preservado como discussão histórica. Sustenta a regra de preservar a imagem e explicar sem eliminá-la; não aprova isoladamente uma redação bíblica específica. |
| SRC-009 | Discussão sobre compreensão imediata, vocabulário acessível e explicação de palavras sem eliminar imagens bíblicas. | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-009__Reavaliar_o_esconderijo_2.txt` (PR #10). | Localizado e preservado como discussão histórica. A proposta de redação do versículo permanece proposta histórica, não texto aprovado. |
| SRC-010 | Discussão sobre familiaridade bíblica, acessibilidade e preservação de construções reconhecíveis das Escrituras. | `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-010__Reavaliar_o_esconderijo_3.txt` (PR #10). | Localizado e preservado como discussão histórica. A proposta de redação e a regra sugerida devem ser avaliadas à luz do PDD controlado e das decisões posteriores. |

## 3. Observações transversais

### 3.1 Fontes preservadas não são automaticamente vigentes

SRC-002, SRC-004, SRC-005 e SRC-008 a SRC-010 registram propostas e discussões de etapas anteriores. Sua presença no repositório preserva a história do projeto, mas não as converte em normas atuais ou decisões editoriais aprovadas.

### 3.2 SRC-003 e SRC-007 são transcrições de documentos normativos históricos

O Documento Mestre 1.0 e o PDD atualizado foram transcritos em Markdown na PR #5. As transcrições preservam o conteúdo textual e complementam os quadros do Documento Mestre, mas a governança atual deve determinar como essas fontes históricas se relacionam com documentos posteriores. Não apagar o histórico nem presumir que toda formulação antiga permanece vigente.

### 3.3 SRC-006 exige tratamento separado

A fonte é extensa e seu conteúdo não deve ser exposto integralmente sem revisão. O caminho recomendado é:
1. examinar o documento em ambiente de acesso controlado;
2. identificar dados pessoais, informações sensíveis e material de terceiros;
3. registrar quais trechos podem ser publicados, quais exigem anonimização e quais não podem ser redistribuídos;
4. preservar a fonte original sob controle adequado;
5. publicar, se apropriado, uma versão de acesso em Markdown, com alterações documentadas e sem alterar silenciosamente o conteúdo histórico.

Não se deve confundir a revisão de privacidade com edição teológica ou editorial.

### 3.4 Banco Mestre histórico continua sendo fonte-mãe heterogênea

Os anexos aparecem incorporados ao Banco Mestre completo e também foram preservados em arquivos próprios. Essa duplicidade tem função de proveniência histórica. Para uso corrente, apontar para os arquivos SRC individuais e para os documentos controlados, evitando manter cópias concorrentes sem necessidade.

### 3.5 Limite da verificação de integridade

Os registros de tamanho e SHA-256 do manifesto identificam os arquivos do backup original. Não comprovam, por si sós, que os arquivos Markdown/TXT no GitHub sejam byte a byte idênticos. Até que seja executada comparação automatizada dos bytes ou do texto normalizado com critérios explícitos, usar expressões como “transcrição preservada” ou “conteúdo representado”, e não “cópia idêntica”.

## 4. Próximas ações recomendadas

1. Concluir a revisão de privacidade da SRC-006 antes de qualquer publicação integral.
2. Fazer conferência de conteúdo e estrutura entre os anexos do Banco Mestre e os arquivos SRC individuais, registrando omissões e diferenças sem correção silenciosa.
3. Manter SRC-002, SRC-004, SRC-005 e SRC-008 a SRC-010 como fontes históricas, com links para decisões atuais quando houver relação.
4. Relacionar SRC-003 ao Documento Mestre 1.0 e SRC-007 ao PDD histórico, mantendo separados os documentos normativos atuais.
5. Só depois da auditoria documental, selecionar quais conteúdos históricos devem alimentar os três modelos oficiais de estudo.

## 5. Conclusão

A localização documental dos anexos SRC-002 a SRC-010 foi mapeada. SRC-002 a SRC-005 e SRC-007 a SRC-010 possuem representação no repositório; SRC-003 e SRC-007 estão incorporadas como transcrições de documentos de referência. SRC-006 permanece deliberadamente fora da publicação integral até revisão de privacidade.

Este relatório não certifica equivalência byte a byte, não aprova as propostas históricas e não conclui a revisão bíblica dos Salmos 23 e 91.
