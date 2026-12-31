# AUDITORIA EDITORIAL — SUMÁRIO E ÍNDICE TEMÁTICO DE SALMOS

**Projeto:** Bíblia de Estudos HNK-MAV — Ministério Amor e Verdade  
**Identificador:** HNK-MAV-AUD-SALMOS-001  
**Versão:** 1.2.0  
**Status:** CONCLUÍDA TECNICAMENTE — AGUARDANDO APROVAÇÃO EDITORIAL  
**Data:** 30/12/2026  
**Escopo:** auditoria geral do sumário detalhado e do índice temático dos 150 Salmos.  
**Documento auditado:** `docs/indices/SALMOS_SUMARIO_DETALHADO_INDICE_TEMATICO_v0.1.0.md`  
**Relatório de validação inicial relacionado:** `docs/indices/VALIDACAO_BIBLICO_EDITORIAL_SALMOS_v0.1.0.md`

---

## 1. Objetivo e limites

Verificar a consistência estrutural e editorial do sumário e do índice temático depois da conclusão da validação inicial dos 150 Salmos. O trabalho abrange:

1. cobertura e sequência dos 150 títulos;
2. presença dos campos descritivos previstos;
3. cobertura numérica das referências no índice;
4. duplicações estruturais e repetições de etiquetas temáticas;
5. coerência geral entre os eixos temáticos e a organização do Saltério;
6. atualidade das notas de status, continuidade e governança;
7. distinção entre validação inicial, exegese aprofundada e cotejo com textos canônicos HNK-MAV aprovados.

Esta auditoria não é uma nova exegese integral dos 150 Salmos, não certifica todos os intervalos de versículos contra uma edição bíblica-base e não aprova textos canônicos ou estudos. O trabalho não altera o texto bíblico.

## 2. Fontes internas e proveniência

Foram consultados na branch `main`:

- Sumário e índice, versão interna 2.4.0 no início da auditoria. SHA do conteúdo consultado: `9e75885f84a66a8fa183d29d28e46e788a969b47`.
- Relatório de validação bíblico-editorial, versão interna 1.6.0. SHA do conteúdo consultado: `6e6d3907e9bb5cd39280efe67d84ab19a5e98137`.
- `README.md`, `CONTRIBUTING.md` e `CHANGELOG.md`.
- `00_GOVERNANCA/POLITICA_DE_STATUS_E_VERSOES.md`.
- `00_GOVERNANCA/PRINCIPIOS_EDITORIAIS_CONSOLIDADOS.md`.
- `02_ESTUDOS/README.md` e `02_ESTUDOS/PROTOCOLO_PRODUCAO_ESTUDOS_HNK_MAV.md`.
- Diretório `01_BANCO_MESTRE/passagens/SALMOS/`, no qual foram localizados diretórios próprios para Salmos 23 e 91.

O repositório foi consultado antes da elaboração. As alterações desta entrega foram preparadas em branch própria, sem alteração direta da branch `main`.

## 3. Resultado estrutural do sumário

### 3.1. Cobertura e sequência

**Resultado: CONFORME.**

- Foram identificados 150 cabeçalhos de Salmo.
- A sequência é contínua, do Salmo 1 ao Salmo 150.
- Não foram encontrados cabeçalhos ausentes, duplicados ou fora da ordem numérica.
- O título editorial de cada Salmo está incorporado ao respectivo cabeçalho Markdown; por isso, não aparece como campo separado `Título:`.
- Todas as 150 entradas apresentam os sete campos descritivos: subtítulo, versículos-chave, tema central, tema teológico, tema terapêutico-humano, tema espiritual-devocional e palavras-chave.

A contagem dos sete campos não deve ser confundida com a quantidade total de elementos da entrada: o título também integra a estrutura, no cabeçalho.

### 3.2. Organização por seções

As seções do sumário abrangem os 150 Salmos em intervalos contínuos, incluindo a divisão específica do Salmo 41 e a organização em torno dos cinco livros do Saltério. A divisão editorial atual não apresenta lacunas na sequência dos títulos.

A nota sobre a diferença de numeração/unidade literária dos Salmos 9–10 é pertinente e deve ser preservada. A organização segue a numeração hebraica/masorética, sem ocultar que tradições gregas e latinas podem agrupar esses poemas de maneira diferente.

## 4. Resultado estrutural do índice temático

### 4.1. Cobertura

**Resultado: CONFORME EM NÍVEL ESTRUTURAL.**

- O índice contém 248 linhas de conteúdo, além do cabeçalho da tabela.
- As referências mencionam todos os Salmos, de 1 a 150.
- Não foram encontrados números de Salmo inferiores a 1 ou superiores a 150.
- Não há linha de conteúdo integralmente repetida na verificação estrutural realizada.
- O índice preserva referências cruzadas entre Salmos quando a relação temática é explicitada na observação de indexação.

A verificação confirma a cobertura dos números dos Salmos. Não certifica automaticamente a exatidão de cada capítulo e intervalo de versículos.

### 4.2. Etiquetas temáticas repetidas

Foram identificadas duas etiquetas usadas em mais de uma linha:

- **“Justiça contra a opressão”** — uma linha abrange Salmos 7, 9, 10, 12 e 14; outra se refere ao Salmo 94.
- **“Realeza e esperança messiânica”** — uma linha se refere ao Salmo 72; outra, ao Salmo 110.

Essas ocorrências não são duplicações de referências nem repetição de uma mesma linha. Os conjuntos de passagens são diferentes e as observações distinguem os respectivos enfoques. Portanto, não constituem erro estrutural.

**Proposta não aplicada:** avaliar, em revisão editorial futura, etiquetas mais específicas, por exemplo, “Justiça contra a opressão — denúncia e defesa dos vulneráveis” / “Justiça contra a opressão — clamor ao Juiz da terra”; e “Realeza e esperança messiânica — ideal do rei justo” / “Realeza e esperança messiânica — rei e sacerdote”. A proposta visa facilitar a navegação, mas exige decisão editorial e não foi incorporada nesta versão.

## 5. Coerência temática e editorial

A leitura global das categorias e das observações do índice demonstra coerência geral com os grandes movimentos do Saltério:

- instrução, sabedoria e contraste entre caminhos;
- lamento individual e comunitário, súplica e confiança;
- realeza, aliança davídica e esperança;
- memória histórica, criação, êxodo e fidelidade divina;
- justiça, opressão e cuidado com vulneráveis;
- arrependimento, perdão e restauração;
- peregrinação, Sião, culto e comunhão;
- louvor, doxologia e conclusão do Saltério.

A categoria **Tema terapêutico-humano** é tratada como possibilidade de diálogo com experiências humanas, e não como diagnóstico, definição lexical ou substituição do sentido bíblico. Em diferentes entradas há ressalvas contra culpabilização, promessas de imunidade ao sofrimento, garantias de resultado e uso de textos de justiça como autorização para violência. Essa orientação é coerente com os princípios editoriais do projeto.

A auditoria não reexaminou exaustivamente cada interpretação lexical, variante textual, contexto histórico ou proposta cristológica. Para isso, será necessária investigação própria, com plano de fontes e exegese por passagem.

## 6. Referências bíblicas: verificação e pendências

### 6.1. Verificação realizada

Foi verificado que as referências do índice apontam para números de Salmos existentes na sequência 1–150 e que a cobertura global inclui todos os Salmos. Também foi conferida a organização formal das referências cruzadas e a presença de observações explicativas nas linhas do índice.

### 6.2. Verificação ainda necessária

A auditoria não certifica que cada número de versículo ou limite de intervalo seja válido em todas as tradições textuais e sistemas de numeração. Algumas diferenças podem ocorrer por superscrições, divisões de Salmos e variantes entre o Texto Massorético, a Septuaginta e outras tradições.

Para uma certificação integral, será necessário:

1. definir uma edição-base de referência para a numeração dos versículos;
2. identificar explicitamente os casos em que a numeração diverge entre tradições;
3. cotejar cada intervalo com a edição-base e registrar exceções;
4. manter as referências secundárias como referências cruzadas, sem misturá-las à delimitação do texto principal;
5. documentar eventuais correções como propostas, sem alterar textos canônicos por meio desta auditoria.

### 6.3. Disponibilidade dos textos canônicos HNK-MAV

Na estrutura consultada de `01_BANCO_MESTRE/passagens/SALMOS/`, foram localizados diretórios individuais para os Salmos 23 e 91. Não foram localizados diretórios individuais equivalentes para os outros 148 Salmos naquele caminho.

Assim, não se declara que as 150 entradas foram cotejadas com textos HNK-MAV canônicos aprovados. A validação inicial dos 150 Salmos foi feita em nível de sumário e indexação, conforme as bases e limites explicitados no relatório próprio. A disponibilidade documental de textos aprovados deve ser verificada passagem por passagem antes de qualquer afirmação de cotejo canônico.

## 7. Atualidade documental e governança

Foram identificadas notas intermediárias de continuidade que permaneceram no sumário após a conclusão dos blocos posteriores. Em especial, a antiga previsão de que a próxima etapa seria 111–120 já não representava o estado atual. O quantitativo de 233 linhas temáticas citado na auditoria estrutural anterior corresponde à versão daquele momento, não ao índice atual.

A atualização documental:

- substitui a previsão operacional ultrapassada por um resumo da situação atual;
- preserva os marcos intermediários como histórico, identificando-os como registros de sua época;
- mantém o quantitativo histórico de 233 linhas, distinguindo-o do total atual de 248;
- registra que a validação inicial dos 150 Salmos está concluída, sem confundi-la com exegese exaustiva ou cotejo canônico integral;
- mantém o nome histórico do arquivo do sumário, embora a versão editorial interna tenha avançado, evitando renomeação sem necessidade e preservando sua identidade documental.

Esses ajustes são de governança documental e não modificam o texto bíblico.

## 8. Recomendações

| Prioridade | Recomendação | Situação |
|---|---|---|
| Alta | Manter explícita a diferença entre validação inicial, exegese aprofundada e cotejo canônico HNK-MAV. | Incorporada |
| Alta | Realizar conferência de todos os intervalos de versículos contra uma edição-base definida. | Pendente |
| Média | Avaliar a especificidade das duas etiquetas temáticas repetidas. | Proposta não aplicada |
| Média | Verificar a disponibilidade e o status canônico individual dos demais Salmos antes de declarar cotejo HNK-MAV. | Pendente |
| Contínua | Preservar histórico, proveniência, versões e status próprios dos documentos. | Regra permanente |

## 9. Conclusão

**A estrutura do sumário e do índice está CONFORME para a finalidade de navegação editorial, com ressalvas documentadas.** A cobertura dos 150 Salmos, a sequência dos cabeçalhos, os campos descritivos e a presença de referências temáticas aos 150 Salmos foram confirmadas. As duas etiquetas temáticas repetidas não constituem duplicação estrutural, mas podem ser refinadas em decisão futura.

A auditoria não atesta a exatidão de cada intervalo de versículos, não substitui a exegese individual e não declara validação dos 150 textos canônicos HNK-MAV. O relatório de validação inicial permanece documento distinto e conserva seus próprios status e versão.

**Nenhum texto canônico foi alterado. Nenhum TE, TD, FE ou FE-NA foi iniciado ou aprovado por esta auditoria.**

## 10. Registro técnico

- Branch de trabalho: `audit/salmos-indice-editorial-v1`.
- Documento principal atualizado: `docs/indices/SALMOS_SUMARIO_DETALHADO_INDICE_TEMATICO_v0.1.0.md`, versão interna 2.5.0.
- Este relatório: versão 1.0.0.
- Changelog atualizado: versão 1.7.2.
- Aguardando revisão e aprovação editorial antes de eventual merge em `main`.



---

## 11. Conferência dos limites de versículos

**Escopo:** conferência dos intervalos de referência do índice temático contra a tabela de contagem de versículos da Berean Standard Bible (BSB), consultada na página Cento “The Book of Psalms: Chapters, Verses and Outline”.

### 11.1. Método

- Foram examinadas as 248 linhas de conteúdo do índice.
- Foram extraídas e verificadas 363 segmentos de referência a Salmos, abrangendo os 150 Salmos.
- Referências a outros livros bíblicos, citadas em notas de recepção neotestamentária, foram identificadas como referências externas e não contadas como referências do Saltério.
- Para cada referência de Salmo, foram conferidos o número do capítulo, o primeiro versículo, o último versículo e a ordem do intervalo.
- O limite máximo de cada capítulo foi comparado à contagem publicada para a BSB.

### 11.2. Resultado

**CONFORME EM RELAÇÃO À TABELA BSB CONSULTADA.** Não foram encontrados intervalos de referências do Saltério que ultrapassem o último versículo indicado para o respectivo Salmo na tabela BSB. As referências abrangem todos os 150 Salmos.

A contagem da BSB funciona aqui como instrumento de controle de versificação de uma tradução moderna identificada. Não é adotada como texto canônico ou edição-base da HNK-MAV.

### 11.3. Ressalvas

A numeração pode divergir entre o Texto Massorético, a Septuaginta, a Vulgata e traduções modernas, tanto na divisão/união de Salmos quanto na numeração de superscrições e versículos. O estudo “Numbering of Psalms and Psalm Verses” documenta essas diferenças. Assim, a conferência não certifica automaticamente equivalência de numeração com o hebraico massorético, a Peshitta ou a redação canônica HNK-MAV.

Permanece necessária a definição formal de uma edição-base para a numeração editorial HNK-MAV e o cotejo individual dos textos canônicos aprovados. Os textos de Salmos 23 e 91 já localizados no repositório devem ser considerados em sua própria proveniência e status; não se presume aprovação de outras passagens.

### 11.4. Fontes

- Cento, “The Book of Psalms: Chapters, Verses and Outline”, tabela de versículos por Salmo baseada na BSB, revisada em 21/11/2026: https://cento.tundra.industries/books/psalms/
- “Numbering of Psalms and Psalm Verses”, comparação entre numeração hebraica e grega/latina: https://npm.org/wp-content/uploads/2017/07/Numbering-of-Psalms-and-Psalm-Verses.pdf

**Conclusão:** limites de referência conferidos em relação à BSB, sem ocorrências fora dos limites. Cotejo canônico HNK-MAV permanece pendente. Nenhum texto bíblico foi alterado e nenhum estudo oficial foi iniciado.
