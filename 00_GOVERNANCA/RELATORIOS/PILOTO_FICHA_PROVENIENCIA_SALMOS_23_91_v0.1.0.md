# RELATÓRIO DA APLICAÇÃO-PILOTO — FICHA DE PROVENIÊNCIA TEXTUAL EM SALMOS 23 E 91

**Projeto:** Bíblia de Estudos HNK-MAV  
**Versão:** 0.1.0  
**Data:** 31/12/2026  
**Status:** PILOTO DOCUMENTAL CONCLUÍDO — COM PENDÊNCIAS DE COTEJO  
**Modelo avaliado:** `00_GOVERNANCA/TEMPLATES/FICHA_PROVENIENCIA_TEXTUAL_LIVRO_PASSAGEM.md` v1.0.0

## 1. Objetivo

Testar o modelo de ficha de proveniência textual em duas passagens com textos HNK-MAV aprovados, verificando se o formulário permite registrar: status canônico, edição-base, testemunhos antigos, variantes, numeração, traduções comparadas, proveniência documental e relação com os estudos oficiais.

O piloto não teve como objetivo realizar uma edição crítica completa dos Salmos nem reabrir os textos canônicos.

## 2. Fichas preenchidas

- [Ficha de proveniência — Salmo 23](FICHA_PROVENIENCIA_SALMO_23_v0.1.0.md)
- [Ficha de proveniência — Salmo 91](FICHA_PROVENIENCIA_SALMO_91_v0.1.0.md)

## 3. Resultado por passagem

### Salmo 23

- Texto HNK-MAV aprovado, seis versículos.
- Decisões editoriais e expansões explicativas estão registradas no arquivo canônico e na nota de status.
- A ficha distinguiu a redação HNK-MAV de tradução literal e registrou pontos lexicais a cotejar.
- BHS, aparato, LXX, Peshitta e traduções modernas não foram consultados diretamente nesta aplicação.
- TE, TD e FE permanecem descritos como não iniciados na nota de status consultada; levantamento exploratório histórico não equivale a TE oficial.

### Salmo 91

- Texto HNK-MAV aprovado, vv. 1–16, com extensão explicativa separada para o v. 10.
- A ficha separou questões lexicais/sintáticas e expansões editoriais de variantes manuscritas.
- Foram destacados os vv. 9, 13, 14 e 16 como pontos de verificação, sem declarar solução crítica.
- BHS, aparato, LXX, Peshitta e traduções modernas não foram consultados diretamente nesta aplicação.
- **Divergência documental:** a nota de status histórica registra TE não iniciado, mas existe arquivo `TE_SALMO_91` com versão interna 0.1.15 e status EM_REVISAO. A ficha preserva a divergência e recomenda reconciliação formal; não decide unilateralmente qual status deve prevalecer.

## 4. Avaliação do modelo

### Campos que funcionaram

1. Identificação do texto canônico e seu status.
2. Distinção entre texto-base de trabalho e edição efetivamente acessada.
3. Registro de testemunhos consultados, não consultados e não aplicáveis.
4. Separação entre variantes manuscritas, questões lexicais/sintáticas e expansões interpretativas.
5. Registro de numeração e superscrições.
6. Proveniência de arquivos internos com caminhos e identificadores de conteúdo.
7. Salvaguarda contra alteração automática do texto canônico.

### Ajustes recomendados ao template

O modelo deve ganhar um campo específico para **“tipo de questão”**, com categorias:
- variante de manuscrito/edição;
- questão lexical;
- questão morfológica/sintática;
- questão de tradução;
- expansão explicativa/editorial;
- diferença de numeração/delimitação;
- questão de contexto/recepção.

Também deve incluir um campo de **“estado de acesso”** mais explícito:
- consulta direta da edição primária;
- consulta direta de reprodução digital identificada;
- citação secundária;
- não consultado;
- não aplicável.

Isso evita que um termo discutido em comentário ou minuta seja apresentado como leitura conferida em BHS/BHQ, LXX ou Peshitta.

Recomenda-se acrescentar um campo para **“registro de divergência documental entre arquivos do projeto”**, pois o caso do Salmo 91 mostra que status de texto e de estudo podem divergir entre nota histórica e arquivo atual.

## 5. Limitações do piloto

- Não houve acesso direto às edições BHS/BHQ e seus aparatos.
- Não houve cotejo direto com edições críticas da LXX ou Peshitta.
- Não foram comparadas AMP, ACF e KJV-PT nesta aplicação.
- Não foi feita análise exaustiva de variantes.
- O piloto é uma avaliação do fluxo documental, não uma certificação da tradução HNK-MAV.

## 6. Conclusão

O template é funcional e cobre os elementos essenciais, mas precisa dos três refinamentos descritos na seção 4 antes de ser considerado plenamente validado. As duas fichas podem permanecer como registros-piloto com limitações declaradas. Não devem receber status de proveniência textual completa nem ser usadas para afirmar que as passagens foram cotejadas com todas as edições-base e testemunhos previstos na política.

Nenhum texto canônico foi alterado. Nenhuma aprovação de TE, TD, FE ou FE-NA foi concedida pelo piloto.

## 7. Próximas ações propostas

1. Ajustar o template para versão 1.1.0 com as três melhorias identificadas.
2. Reconciliar o status documental do TE do Salmo 91.
3. Planejar o cotejo primário de Salmos 23 e 91, registrando edição e localização exatas.
4. Somente após isso, completar as fichas e submetê-las à revisão editorial.
