# A GRAÇA SALVADORA
## Protocolo de base textual e índices linguísticos — preparação para conferência lexical e morfológica

**Projeto:** Bíblia HNK-MAV — Ministério Amor e Verdade  
**Status:** PESQUISA PRELIMINAR — PROTOCOLO DE CONFERÊNCIA  
**Versão:** 0.1.0  
**Data:** 20/12/2026  
**Escopo:** preparação da auditoria textual dos inventários da Fase 2, lotes 1 e 2.  
**Natureza:** documento metodológico; não é TE oficial, não valida ocorrências individuais e não aprova conclusões teológicas.

---

## 1. Finalidade

Este documento estabelece como serão identificados os textos-base e organizados os índices linguísticos necessários à conferência das referências dos inventários preliminares.

A pesquisa deverá manter separados:

1. texto hebraico;
2. texto aramaico bíblico;
3. texto grego do Novo Testamento;
4. texto grego da Septuaginta;
5. testemunho siríaco da Peshitta;
6. traduções e versões de comparação.

A separação é necessária porque uma referência bíblica pode ser examinada em mais de uma língua e tradição textual. Uma ocorrência grega na Septuaginta não deve ser registrada como se fosse uma ocorrência hebraica; a Peshitta siríaca não deve ser confundida com o aramaico bíblico de Daniel e Esdras.

## 2. Princípios de controle textual

### 2.1 Identificação obrigatória do corpus

Toda ocorrência deverá informar:

- livro, capítulo e versículo;
- língua do testemunho examinado;
- edição ou testemunho textual utilizado;
- forma efetivamente presente no texto;
- lema atribuído;
- análise morfológica;
- contexto imediato e perícope;
- variante textual relevante, quando houver;
- tradução adotada para análise;
- fonte lexicográfica ou gramatical consultada.

Não registrar apenas “a palavra aparece em...” sem identificar qual texto e qual forma foram consultados.

### 2.2 Separação entre texto e interpretação

A ficha deverá distinguir:

- **Dado textual:** forma, construção e variante observável.
- **Análise linguística:** lema, morfologia, sintaxe e campo semântico possível.
- **Observação contextual:** função da expressão no argumento ou gênero.
- **Interpretação:** sentido defendido para a ocorrência.
- **Aplicação teológica:** contribuição possível para a síntese canônica.

Nenhuma dessas categorias deve ser apresentada como equivalente às demais.

### 2.3 Ausência de equivalência automática

Não presumir equivalência fixa entre:

- נֶפֶשׁ (*nephesh*) e ψυχή (*psychē*);
- רוּחַ (*ruach*) e πνεῦμα (*pneuma*);
- לֵב / לֵבָב (*lev/levav*) e καρδία (*kardia*);
- בָּשָׂר (*basar*) e σάρξ (*sarx*);
- נְשָׁמָה (*neshamah*) e πνοή (*pnoē*) ou πνεῦμα (*pneuma*).

A Septuaginta pode traduzir um mesmo lema hebraico por diferentes palavras gregas, e uma palavra grega pode traduzir diferentes termos hebraicos. A relação deve ser demonstrada por passagem, não presumida a partir de tabelas de equivalência.

## 3. Textos-base e política de edição

As edições abaixo constituem uma política de consulta a ser confirmada e registrada na ficha de cada lote. Não se afirma que todas já estejam disponíveis no ambiente de pesquisa.

### 3.1 Bíblia Hebraica

**Base de colação:** edição crítica do Texto Massorético, preferencialmente Biblia Hebraica Quinta (BHQ) quando o fascículo do livro estiver disponível; Biblia Hebraica Stuttgartensia (BHS) como base de consulta nos demais casos.

Registrar:
- edição efetivamente utilizada;
- aparato consultado ou não consultado;
- *ketiv/qere*, quando pertinente;
- *maqqef*, acentos e divisão textual quando afetarem a análise;
- variantes relevantes, sem transformar toda variante em problema exegético.

Não declarar “BHQ consultada” para livros cujo fascículo não tenha sido efetivamente utilizado.

### 3.2 Novo Testamento grego

**Base de colação:** Nestle-Aland, 28ª edição (NA28), e/ou UBS5, conforme disponibilidade e finalidade da análise.

Registrar qual edição foi efetivamente consultada. Quando houver variante textual que afete a palavra ou a interpretação, descrever a variante e sua relevância; não escolher uma leitura apenas porque favorece a hipótese de pesquisa.

### 3.3 Septuaginta

**Base de consulta:** edição de Rahlfs-Hanhart como referência geral inicial; edição crítica de Göttingen para os livros em que o volume correspondente estiver disponível e for necessário aprofundar a análise.

Registrar:
- edição e volume;
- forma grega efetivamente presente;
- relação com o texto hebraico massorético;
- divergência, expansão, omissão ou outra diferença relevante;
- se a referência grega confirma, modifica ou não corresponde diretamente à forma hebraica examinada.

Rahlfs-Hanhart não deve ser descrita como edição crítica completa equivalente aos volumes críticos de Göttingen.

### 3.4 Aramaico bíblico

**Corpus prioritário:** seções aramaicas de Daniel e Esdras, respeitando os limites linguísticos do texto.

**Base de consulta:** texto aramaico apresentado nas edições críticas da Bíblia Hebraica efetivamente utilizadas, com consulta a gramáticas, léxicos e recursos especializados de aramaico bíblico.

Registrar separadamente:
- forma aramaica;
- lema;
- morfologia;
- sintaxe;
- sentido contextual;
- relação — se houver — com termos hebraicos ou gregos.

Não criar formas aramaicas por analogia com o hebraico nem retroverter traduções.

### 3.5 Peshitta siríaca

A Peshitta será registrada como testemunho siríaco separado. A edição utilizada deverá ser identificada em cada análise. Ela poderá contribuir para comparação textual e história da interpretação, mas não substituirá automaticamente o texto hebraico, aramaico bíblico ou grego.

### 3.6 Traduções de comparação

As traduções portuguesas e inglesas, incluindo AMP, poderão auxiliar na comparação de escolhas tradutórias. Não serão tratadas como autoridade para determinar a forma original nem como substitutas da análise linguística.

## 4. Índices independentes

Serão mantidos três índices principais e dois índices auxiliares.

### 4.1 Índice hebraico

Arquivo previsto: `INDICE_LEXICAL_HEBRAICO_GRACA_SALVADORA.md`

Campos:
1. lema em escrita hebraica;
2. transliteração padronizada;
3. formas flexionadas localizadas;
4. categoria gramatical;
5. análise morfológica por ocorrência;
6. campo semântico contextual;
7. referências conferidas;
8. referências temáticas relacionadas, em coluna distinta;
9. correspondências na LXX;
10. fontes lexicais/gramaticais;
11. observações e pendências.

Núcleo inicial do lote 2: נֶפֶשׁ, רוּחַ, לֵב, לֵבָב, בָּשָׂר, נְשָׁמָה, יֵצֶר, כְּלָיוֹת.

### 4.2 Índice aramaico

Arquivo previsto: `INDICE_LEXICAL_ARAMAICO_BIBLICO_GRACA_SALVADORA.md`

Campos:
1. lema em escrita aramaica;
2. transliteração;
3. livro e seção aramaica;
4. forma localizada;
5. categoria gramatical;
6. morfologia;
7. sintaxe;
8. sentido contextual;
9. relações com hebraico, quando demonstráveis;
10. traduções antigas e testemunhos comparados;
11. fontes especializadas;
12. pendências.

O índice começará sem lista pré-fixada de equivalentes. Os lemas serão adicionados após localização real no corpus.

### 4.3 Índice grego

Arquivo previsto: `INDICE_LEXICAL_GREGO_GRACA_SALVADORA.md`

Campos:
1. lema em escrita grega;
2. transliteração padronizada;
3. corpus: NT ou LXX;
4. forma localizada;
5. análise morfológica;
6. sintaxe;
7. campo semântico contextual;
8. referência e perícope;
9. possível termo correspondente na língua-fonte, se demonstrado;
10. variantes textuais;
11. fontes lexicais/gramaticais;
12. pendências.

O índice deverá identificar expressamente quando a mesma forma lexical for localizada tanto no NT quanto na LXX. Não misturar os dois corpora em uma única contagem.

### 4.4 Índice de correspondências interlinguísticas

Arquivo previsto: `MATRIZ_CORRESPONDENCIAS_HEBRAICO_GREGO_ARAMAICO.md`

Este índice não será uma tabela de equivalências fixas. Cada linha representará uma relação textual demonstrada em uma passagem, com:
- forma na língua-fonte;
- forma na língua de tradução;
- testemunho e edição;
- contexto;
- correspondência total, parcial, contextual ou ausência de correspondência;
- observação sobre mudança de sentido ou estrutura.

### 4.5 Índice de temas e perícopes

Arquivo previsto: `INDICE_TEMATICO_PERICOPES_GRACA_SALVADORA.md`

Separará:
- ocorrência lexical direta;
- desenvolvimento conceitual sem o termo principal;
- relação intertextual;
- paralelo temático;
- contraponto ou tensão.

Uma passagem pode pertencer ao índice temático sem conter qualquer dos lemas dos índices lexicais.

## 5. Ficha de conferência por ocorrência

Modelo obrigatório:

| Campo | Registro |
|---|---|
| ID | Identificador único da ocorrência |
| Referência | Livro, capítulo e versículo |
| Perícope | Unidade literária examinada |
| Corpus | Hebraico / Aramaico bíblico / Grego NT / Grego LXX / Siríaco Peshitta |
| Edição | Edição e volume efetivamente consultados |
| Forma textual | Forma exata no texto |
| Lema | Lema proposto |
| Morfologia | Categoria e traços morfológicos |
| Sintaxe | Função e relação na oração |
| Contexto | Contexto imediato e argumento |
| Campo semântico | Possibilidades sustentadas pelo contexto |
| Traduções | Traduções de comparação |
| Variante | Variante textual relevante ou “não examinada” |
| Fonte | Léxico, gramática ou comentário consultado |
| Classificação | Lexical / Conceitual / Relacionada / Intertextual / Contraponto |
| Resultado | Confirmada / Parcial / Não confirmada / Pendente |
| Limites | O que a ocorrência não permite concluir |

**Regra:** “não examinada” não equivale a “sem variante”; “pendente” não equivale a “confirmada”.

## 6. Critérios de status

- **LOCALIZADA:** referência candidata identificada no inventário.
- **TEXTO CONFERIDO:** texto e forma consultados na edição declarada.
- **MORFOLOGIA CONFERIDA:** lema e análise morfológica examinados.
- **CONTEXTO EXAMINADO:** perícope e função contextual analisadas.
- **COMPARAÇÃO REALIZADA:** comparação com outro testemunho efetivamente executada.
- **AUDITADA:** etapas necessárias concluídas e registradas, com fontes identificáveis.
- **PENDENTE:** informação insuficiente ou etapa não realizada.
- **NÃO CONFIRMADA:** a forma ou relação proposta não foi confirmada no corpus indicado.

O status deve ser atribuído por ocorrência, não automaticamente a uma lista inteira de referências.

## 7. Fontes lexicais e gramaticais prioritárias

A seleção final dependerá do corpus, da língua e da disponibilidade da obra. A pesquisa deverá priorizar:

### Hebraico e aramaico
- Brown–Driver–Briggs (BDB), como recurso histórico de consulta, observando suas limitações;
- HALOT;
- Dictionary of Classical Hebrew (DCH), quando pertinente;
- gramáticas de hebraico bíblico e aramaico bíblico;
- léxicos e estudos específicos do aramaico bíblico.

### Grego do NT e da LXX
- BDAG;
- LSJ, especialmente para história e amplitude do grego;
- léxicos especializados da Septuaginta;
- gramáticas de grego do Novo Testamento e da Septuaginta;
- estudos de tradução da LXX e intertextualidade.

Ferramentas digitais e interlineares poderão auxiliar a localização, mas não substituirão as obras de referência nem a leitura contextual.

## 8. Sequência de execução

1. Fixar e registrar a edição-base disponível para cada livro e corpus.
2. Extrair do inventário as referências candidatas, preservando sua origem.
3. Separar as referências por língua e testemunho.
4. Conferir o texto e localizar a forma efetiva.
5. Identificar lema e morfologia.
6. Examinar sintaxe, perícope e contexto.
7. Consultar léxicos e gramáticas.
8. Comparar TM e LXX quando pertinente.
9. Fazer o levantamento aramaico independente.
10. Registrar Peshitta em coluna própria quando comparada.
11. Classificar cada ocorrência e registrar limites inferenciais.
12. Atualizar inventários e auditorias por commits documentais, preservando histórico.

## 9. Limites teológicos

Este protocolo não decide:
- dicotomia ou tricotomia;
- se “alma” designa sempre uma parte imaterial;
- se espírito e alma são entidades separáveis em todos os textos;
- uma antropologia filosófica completa;
- uma sequência sistemática universal de regeneração, santificação e glorificação;
- a interpretação final de passagens controversas.

A exegese deverá preceder qualquer síntese teológica. Um resultado lexical isolado não determina sozinho uma doutrina.

## 10. Próxima etapa documental

Após este protocolo, a execução deverá começar pela extração das referências candidatas já registradas nos lotes 1 e 2 e pela criação dos três índices linguísticos independentes. Os índices devem iniciar com status de trabalho e conter apenas dados realmente conferidos; referências ainda não examinadas permanecerão identificadas como candidatas ou pendentes.

**Status final deste documento:** protocolo metodológico preliminar; apto a orientar a próxima etapa de conferência, sem validar antecipadamente seus resultados.
