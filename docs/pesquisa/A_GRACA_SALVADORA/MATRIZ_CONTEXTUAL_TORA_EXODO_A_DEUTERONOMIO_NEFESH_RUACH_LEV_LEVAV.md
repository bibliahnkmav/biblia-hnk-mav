# MATRIZ CONTEXTUAL — TORÁ: ÊXODO A DEUTERONÔMIO

**Projeto:** A Graça Salvadora — pesquisa preliminar lexical e temática  
**Status:** MATRIZ CONTEXTUAL PRELIMINAR — NÃO É TE OFICIAL  
**Corpus:** Open Scriptures Hebrew Bible / Westminster Leningrad Codex (OSHB/WLC), tag `v.2.2`, arquivos OSIS XML.  
**Escopo:** ocorrências dos identificadores H5315, H7307, H3820 e H3824 em Êxodo, Levítico, Números e Deuteronômio.

## 1. Método

Foram examinados os arquivos XML por livro, identificando elementos `<verse>` e tokens `<w>`. Os valores do atributo `lemma` foram separados por barras e espaços; assim, formas prefixadas como `c/5315` e qualificadores como `3820 a` foram incluídos. A contagem de tokens considera cada elemento `<w>` cujo atributo contém o identificador; a contagem de versículos considera cada `osisID` com pelo menos uma ocorrência. As referências abaixo seguem os identificadores OSIS da fonte e são apresentadas em numeração de capítulo e versículo.

**Limites:** extração automatizada de identificadores, não colação crítica de BHS/BHQ, não auditoria morfológica palavra por palavra e não validação lexicográfica contextual. A classificação semântica exige leitura da perícope e consulta a léxicos/gramáticas. A presença de um lema não determina por si só uma tradução nem uma tese antropológica.

## 2. Totais do lote

| Lema | Tokens | Versículos |
|---|---:|---:|
| נֶפֶשׁ (*nephesh*, H5315) | 162 | 138 |
| רוּחַ (*ruach*, H7307) | 27 | 24 |
| לֵב (*lev*, H3820) | 54 | 49 |
| לֵבָב (*levav*, H3824) | 52 | 48 |

Os totais são somas deste lote (quatro livros), não totais do corpus inteiro. Um versículo pode conter mais de um token do mesmo lema.

## 3. Referências por livro

### Êxodo

Fonte: `wlc/Exod.xml`; blob SHA `9f1174a401696a1625e88c0d87ed2359889fb79e`.

- 5315: 17 tokens; 15 versículos — 1.5, 4.19, 12.4, 12.15, 12.16, 12.19, 15.9, 16.16, 21.23, 21.30, 23.9, 30.12, 30.15, 30.16, 31.14.
- 7307: 11 tokens; 10 versículos — 6.9, 10.13, 10.19, 14.21, 15.8, 15.10, 28.3, 31.3, 35.21, 35.31.
- 3820: 46 tokens; 41 versículos — 4.14, 4.21, 7.3, 7.13, 7.14, 7.22, 7.23, 8.11, 8.15, 8.28, 9.7, 9.12, 9.14, 9.21, 9.34, 9.35, 10.1, 10.20, 10.27, 11.10, 14.4, 14.8, 14.17, 15.8, 25.2, 28.3, 28.29, 28.30, 31.6, 35.5, 35.10, 35.21, 35.22, 35.25, 35.26, 35.29, 35.34, 35.35, 36.1, 36.2, 36.8.
- 3824: 1 tokens; 1 versículos — 14.5.

### Levítico

Fonte: `wlc/Lev.xml`; blob SHA `6025e0713ccfc79de0c90cb92ed0e8c0062d2614`.

- 5315: 60 tokens; 48 versículos — 2.1, 4.2, 4.27, 5.1, 5.2, 5.4, 5.15, 5.17, 5.21, 7.18, 7.20, 7.21, 7.25, 7.27, 11.10, 11.43, 11.44, 11.46, 16.29, 16.31, 17.10, 17.11, 17.12, 17.14, 17.15, 18.29, 19.8, 19.28, 20.6, 20.25, 21.1, 21.11, 22.3, 22.4, 22.6, 22.11, 23.27, 23.29, 23.30, 23.32, 24.17, 24.18, 26.11, 26.15, 26.16, 26.30, 26.43, 27.2.
- 3824: 3 tokens; 3 versículos — 19.17, 26.36, 26.41.

### Números

Fonte: `wlc/Num.xml`; blob SHA `2e7252db3bd33d510d2361a8b5016ac680b27dbb`.

- 5315: 50 tokens; 44 versículos — 5.2, 5.6, 6.6, 6.11, 9.6, 9.7, 9.10, 9.13, 11.6, 15.27, 15.28, 15.30, 15.31, 17.3, 19.11, 19.13, 19.18, 19.20, 19.22, 21.4, 21.5, 23.10, 29.7, 30.3, 30.5, 30.6, 30.7, 30.8, 30.9, 30.10, 30.11, 30.12, 30.13, 30.14, 31.19, 31.28, 31.35, 31.40, 31.46, 31.50, 35.11, 35.15, 35.30, 35.31.
- 7307: 14 tokens; 12 versículos — 5.14, 5.30, 11.17, 11.25, 11.26, 11.29, 11.31, 14.24, 16.22, 24.2, 27.16, 27.18.
- 3820: 4 tokens; 4 versículos — 16.28, 24.13, 32.7, 32.9.
- 3824: 1 tokens; 1 versículos — 15.39.

### Deuteronômio

Fonte: `wlc/Deut.xml`; blob SHA `5317431fd1d1fb5848d7f9f1d22d0753152f9991`.

- 5315: 35 tokens; 31 versículos — 4.9, 4.15, 4.29, 6.5, 10.12, 10.22, 11.13, 11.18, 12.15, 12.20, 12.21, 12.23, 13.4, 13.7, 14.26, 18.6, 19.6, 19.11, 19.21, 21.14, 22.26, 23.25, 24.6, 24.7, 24.15, 26.16, 27.25, 28.65, 30.2, 30.6, 30.10.
- 7307: 2 tokens; 2 versículos — 2.30, 34.9.
- 3820: 4 tokens; 4 versículos — 4.11, 28.65, 29.3, 29.18.
- 3824: 47 tokens; 43 versículos — 1.28, 2.30, 4.9, 4.29, 4.39, 5.29, 6.5, 6.6, 7.17, 8.2, 8.5, 8.14, 8.17, 9.4, 9.5, 10.12, 10.16, 11.13, 11.16, 11.18, 13.4, 15.7, 15.9, 15.10, 17.17, 17.20, 18.21, 19.6, 20.3, 20.8, 26.16, 28.28, 28.47, 28.67, 29.17, 29.18, 30.1, 30.2, 30.6, 30.10, 30.14, 30.17, 32.46.

## 4. Observações contextuais preliminares para triagem

### נֶפֶשׁ (*nephesh*)

As ocorrências devem ser examinadas em pelo menos estes contextos: vida/pessoa e contagem de pessoas; risco, morte e preservação da vida; responsabilidade jurídica; desejo, apetite ou satisfação; expressões idiomáticas sobre a própria pessoa. Em Deuteronômio, as construções “com todo o coração e com toda a *nephesh*” (p.ex., Dt 6:5; 10:12; 30:2,6,10) devem ser lidas como linguagem de dedicação integral no contexto da aliança, sem transformar a coordenação em prova automática de partes ontologicamente separadas.

### רוּחַ (*ruach*)

As ocorrências incluem fenômenos de vento (p.ex., Ex 10:13,19; 14:21), disposição/ânimo (Ex 6:9), e linguagem de capacitação/sabedoria associada ao Espírito de Deus (Ex 28:3; 31:3; 35:31; Nm 11:17,25–29; 27:18; Dt 34:9). Cada caso exige avaliação sintática e narrativa; não se deve impor uma única acepção a todas as ocorrências.

### לֵב (*lev*) e לֵבָב (*levav*)

Os contextos incluem intenção, decisão, entendimento, disposição, coragem/medo, obstinação e resposta à palavra divina. Êxodo contém a sequência narrativa do endurecimento do coração de Faraó, com formulações e agentes distintos que precisam ser observados em cada passagem. As expressões de “coração sábio” em Êxodo também aparecem em contextos de habilidade artesanal e capacitação para o serviço do santuário; não devem ser reduzidas a emoção.

## 5. Questões de conferência prioritária

1. Distinguir ocorrências de vento, disposição humana e ação/capacitação divina em *ruach*.
2. Examinar as fórmulas de endurecimento do coração de Faraó em seu desenvolvimento narrativo, sem harmonizar antecipadamente os verbos e sujeitos.
3. Conferir o campo de *nephesh* nas leis sobre vida, sangue, responsabilidade e pessoas.
4. Examinar as fórmulas de amor/serviço “com todo o coração e toda a *nephesh*” no contexto da aliança deuteronômica.
5. Consultar léxicos e gramáticas reconhecidos, e conferir formas/morfologia diretamente nas edições textuais adequadas antes de marcar qualquer ocorrência como auditada.

## 6. Proveniência e arquivos-fonte

| Livro | Arquivo | Tag | Blob SHA |
|---|---|---|---|
| Êxodo | `wlc/Exod.xml` | `v.2.2` | `9f1174a401696a1625e88c0d87ed2359889fb79e` |
| Levítico | `wlc/Lev.xml` | `v.2.2` | `6025e0713ccfc79de0c90cb92ed0e8c0062d2614` |
| Números | `wlc/Num.xml` | `v.2.2` | `2e7252db3bd33d510d2361a8b5016ac680b27dbb` |
| Deuteronômio | `wlc/Deut.xml` | `v.2.2` | `5317431fd1d1fb5848d7f9f1d22d0753152f9991` |

Fonte do corpus: https://github.com/openscriptures/morphhb/tree/v.2.2/wlc

## 7. Status e próximos passos

- Extração de referências e contagens: concluída para os quatro livros deste lote.
- Classificação contextual: preliminar, baseada em triagem de contextos representativos; não é revisão exaustiva de cada ocorrência.
- Conferência textual crítica, morfológica e lexicográfica: pendente.
- Relações com LXX, aramaico bíblico, Peshitta e NT grego: fora do escopo desta etapa.
- Esta matriz não inicia TE oficial, não aprova tese antropológica e não decide dicotomia/tricotomia.

**Continuidade:** prosseguir com o próximo lote do corpus hebraico, preservando o mesmo procedimento e registrando separadamente tokens, versículos e proveniência.
