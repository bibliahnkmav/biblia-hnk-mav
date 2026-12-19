# MANUAL DE PUBLICAÇÃO 1.0 — BÍBLIA DE ESTUDOS HNK-MAV

**Projeto:** Bíblia de Estudos HNK-MAV — Ministério Amor e Verdade  
**Versão:** 1.0 — minuta operacional para revisão  
**Data da revisão:** 19/12/2026  
**Status:** EM_REVISAO — não aprovado para publicação normativa.  
**Base documental:** arquitetura editorial HNK-MAV, PDD 2.0 em revisão, Documento Mestre 2.0 em revisão, política de status e versões, esquema conceitual do Banco Mestre e decisões editoriais aprovadas.

## 1. Finalidade e limites

Este Manual orienta a organização, apresentação, revisão final, exportação e publicação da Bíblia de Estudos HNK-MAV em formatos impressos e digitais.

O Manual governa a apresentação e o fluxo de publicação. Não substitui o PDD na adaptação do texto bíblico, o Documento Mestre na metodologia dos estudos nem as decisões editoriais específicas de cada passagem. Não aprova automaticamente textos ou estudos.

A fonte oficial do conteúdo é o repositório versionado do projeto. Impressão, aplicativo, site e exportações são formas de apresentação e consumo do mesmo conteúdo aprovado.

## 2. Arquitetura da Bíblia de Estudos HNK-MAV

A obra integra duas camadas:

### 2.1. Camada bíblica — texto HNK-MAV

- Texto principal por livro, capítulo e versículo.
- Numeração bíblica preservada.
- Redação HNK-MAV com status editorial explícito.
- Texto bíblico visual e semanticamente dominante.
- A adaptação deve ser identificada como redação editorial HNK-MAV, sem ser apresentada como tradução literal de uma edição publicada.

### 2.2. Camada complementar — Estudos HNK-MAV

Conteúdos relacionados à passagem e, sempre que possível, a versículos específicos:

- TE — Teológico-Espiritual.
- TD — Terapêutico-Devocional.
- FE — Focado para Espiritualidade.
- Notas explicativas e comentários de rodapé.
- Estudos ampliados, glossários, referências cruzadas e materiais de apoio.

Cada passagem deverá possuir os três modelos de estudo. O TE fundamenta TD e FE. São registros editoriais distintos, com versões e status próprios.

### 2.3. Produto integrado

**Bíblia de Estudos HNK-MAV = texto bíblico HNK-MAV aprovado + conteúdos complementares HNK-MAV aprovados.**

O conteúdo complementar aprofunda o texto, mas não o substitui nem altera seu sentido por conveniência terapêutica, devocional ou de diagramação.

## 3. Hierarquia de leitura e apresentação

1. Livro, capítulo e versículos.
2. Texto bíblico HNK-MAV.
3. Notas e comentários vinculados a versículos específicos.
4. Acesso ao TD e a estudos ampliados, conforme a organização editorial.
5. Acesso ao TE, fontes e documentação de aprofundamento.
6. Acesso ao FE e materiais de apoio para pregadores e líderes, em área apropriada.

O texto bíblico deve permanecer visualmente dominante. Comentários e estudos precisam ser claramente identificados como conteúdo editorial complementar, nunca confundidos com o texto bíblico.

## 4. Padrão do comentário impresso

Cada comentário deve apresentar, conforme necessidade:

- referência exata, incluindo capítulo e versículo(s);
- título curto e informativo;
- explicação bíblica/contextual;
- esclarecimento de palavra, imagem ou costume quando necessário;
- aplicação breve apenas quando decorrer naturalmente do texto;
- fonte ou referência quando a afirmação exigir suporte.

Regras:
- começar pela explicação bíblica;
- identificar com precisão os versículos abrangidos;
- não repetir o versículo integral sem necessidade;
- não transformar comentário em manuscrito de palestra;
- não inserir afirmações terapêuticas como se fossem significado lexical;
- evitar redundância com o próprio texto;
- encaminhar aprofundamentos extensos para o estudo ampliado ou ambiente digital;
- não eliminar conteúdo do Banco Mestre apenas porque não cabe no espaço impresso.

## 5. Padrão digital e aplicativo

O aplicativo poderá oferecer, conforme requisitos técnicos aprovados:

- navegação por livro, capítulo e versículo;
- texto bíblico HNK-MAV como camada principal;
- comentários vinculados a versículos;
- TD para leitura individual;
- acesso ao TE e às fontes, com apresentação adequada ao público;
- FE e materiais de apoio para pregadores e líderes;
- glossário de palavras bíblicas;
- explicação de imagens, símbolos, costumes e contexto;
- referências cruzadas;
- estudos temáticos e conteúdos de recuperação quando pertinentes;
- busca por palavras, temas e referências;
- histórico de versões e atualizações editoriais.

O aplicativo é camada de apresentação e consumo. Não será fonte primária nem terá autorização para modificar silenciosamente o conteúdo aprovado.

Conteúdos em RASCUNHO, EM_REVISAO, AGUARDANDO_APROVACAO, EM_ATUALIZACAO ou ARQUIVADO não devem ser exibidos como aprovados. Conteúdo SUBSTITUIDO deve permanecer preservado para histórico, sem ser apresentado como versão corrente.

## 6. Identificadores, metadados e rastreabilidade

Cada conteúdo deve estar relacionado à passagem e possuir, conforme o modelo de dados:

- identificador permanente da unidade editorial (content_id);
- tipo editorial (content_type);
- modelo de estudo (study_model), quando aplicável;
- referência bíblica e passage_id;
- versão editorial;
- status da versão;
- título e conteúdo integral;
- autoria e responsáveis pela revisão;
- datas de criação e revisão;
- fontes e referências verificáveis;
- evidência de aprovação;
- histórico de alterações;
- relações com itens associados ou substituídos.

O título não deve ser usado como chave única. Não renomear identificadores históricos em massa. Migrações devem manter correspondência, proveniência e histórico.

## 7. Estados editoriais e condições de publicação

Utilizar os estados oficiais do projeto:

- RASCUNHO
- EM_REVISAO
- AGUARDANDO_APROVACAO
- APROVADO
- PUBLICADO
- EM_ATUALIZACAO
- SUBSTITUIDO
- ARQUIVADO

Somente versão em estado APROVADO pode alimentar uma publicação oficial. PUBLICADO identifica que a versão aprovada foi efetivamente liberada em edição ou plataforma identificada.

A publicação exige:
1. conteúdo aprovado e versão identificada;
2. revisão de texto e referências concluída;
3. verificação de direitos e permissões;
4. validação da diagramação ou interface;
5. registro da versão de origem e data de exportação;
6. backup e manifesto atualizados.

Merge de Pull Request, conversão de arquivo, migração ou existência no repositório não equivalem, isoladamente, à aprovação editorial ou teológica.

## 8. Acessibilidade e qualidade

Priorizar:
- legibilidade em papel e tela;
- contraste adequado;
- hierarquia visual clara;
- numeração bíblica preservada;
- tamanho de fonte confortável;
- espaçamento e largura de linha que favoreçam leitura contínua;
- navegação clara entre texto e comentário;
- distinção visual entre texto bíblico, nota, comentário e estudo;
- linguagem acessível sem infantilização.

Evitar notas excessivamente longas, letras pequenas, blocos densos e mistura visual entre Bíblia e comentário.

Validar provas impressas e telas reais antes da publicação. Sempre que possível, testar leitura com pessoas de diferentes níveis de escolaridade e familiaridade com a Bíblia, sem expor dados pessoais ou exigir relatos íntimos.

## 9. Sincronização, exportação e controle de versões

O repositório GitHub é a fonte oficial. Impressão, aplicativo, site e exportações devem consumir a mesma versão aprovada.

Toda publicação deve registrar:
- identificador e versão dos conteúdos;
- commit ou referência do repositório utilizado;
- data de exportação/publicação;
- formato e destino;
- responsável pela liberação;
- manifesto dos arquivos gerados;
- backup correspondente.

Correções devem ser feitas na fonte canônica e propagadas às plataformas. Não corrigir apenas um PDF ou uma tela deixando a fonte oficial desatualizada.

## 10. Direitos autorais, licenças e privacidade

Registrar fontes e permissões aplicáveis a traduções, imagens, literatura de NA, materiais técnicos e conteúdos de terceiros. Não presumir que uma fonte esteja em domínio público.

O texto HNK-MAV deve ser identificado como adaptação editorial própria, com fontes de comparação registradas internamente.

Não publicar transcrições integrais de conversas, arquivos ou materiais de terceiros sem revisão de direitos, privacidade e autorização aplicável. O histórico SRC-006 permanece em backup controlado até revisão específica; sua síntese não autoriza publicação integral.

## 11. Checklist de pré-publicação

- [ ] O texto bíblico está aprovado e numerado corretamente?
- [ ] Os estudos associados possuem status próprio e aprovação registrada?
- [ ] A passagem possui TE, TD e FE, conforme a regra do projeto?
- [ ] Os comentários estão vinculados aos versículos corretos?
- [ ] Há separação visual clara entre texto bíblico e conteúdos complementares?
- [ ] As fontes, direitos e créditos foram conferidos?
- [ ] A linguagem e a diagramação atendem à acessibilidade?
- [ ] Impressão e digital usam o mesmo conteúdo aprovado?
- [ ] A revisão ortográfica e a leitura em voz alta foram concluídas?
- [ ] A versão de origem, data, responsável e manifesto foram registrados?
- [ ] O backup foi atualizado e pode ser restaurado?

## 12. Governança e revisão do Manual

Este Manual é uma minuta operacional em EM_REVISAO. Sua aprovação exige revisão formal e registro de responsável, data e evidência.

Alterações futuras deverão gerar nova versão, com histórico preservado. O Manual não altera o PDD, o Documento Mestre, os textos bíblicos canônicos ou o status individual dos estudos.

**Princípio final:** uma única fonte editorial aprovada deve alimentar a Bíblia impressa e o aplicativo; a apresentação pode variar, o conteúdo aprovado não.