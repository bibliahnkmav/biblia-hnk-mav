# Varredura abrangente do corpus hebraico — נֶפֶשׁ, רוּחַ, לֵב e לֵבָב

**Projeto:** A Graça Salvadora — pesquisa preliminar  
**Corpus consultado:** OSHB/WLC, tag `v.2.2`, repositório `openscriptures/morphhb`, diretório `wlc/`.  
**Escopo:** 39 livros do corpus hebraico; busca automatizada dos identificadores Strong H5315, H7307, H3820 e H3824 nos atributos `lemma` dos elementos `w` dos arquivos OSIS.  
**Status:** VARREDURA AUTOMATIZADA CONCLUÍDA — RESULTADOS CANDIDATOS, PENDENTES DE AUDITORIA LINGUÍSTICA E CONTEXTUAL.

## 1. Resultado quantitativo

Os números abaixo são contagens de tokens marcados com o identificador consultado e de versículos OSIS que contêm ao menos um desses tokens. Não equivalem a contagens lexicais críticas nem a número de sentidos.

| Lema/identificador | Tokens encontrados | Livros com ocorrência |
| nephesh (H5315) | 754 | 31 |
| ruach (H7307) | 378 | 32 |
| lev (H3820) | 595 | 33 |
| levav (H3824) | 252 | 31 |

**Atenção:** tokens e versículos não são intercambiáveis. Um versículo pode conter mais de uma ocorrência; um token pode aparecer em forma prefixada ou com elementos morfológicos segmentados. As contagens foram obtidas pelo identificador numérico nos atributos `lemma`, não por busca textual simples da grafia.

## 2. Contagens por livro

| Livro | H5315 נֶפֶשׁ | H7307 רוּחַ | H3820 לֵב | H3824 לֵבָב |
|---|---:|---:|---:|---:|
| Gen | 43 | 11 | 13 | 3 |
| Exod | 17 | 11 | 46 | 1 |
| Lev | 60 | 0 | 0 | 3 |
| Num | 50 | 14 | 4 | 1 |
| Deut | 35 | 2 | 4 | 47 |
| Josh | 16 | 2 | 2 | 7 |
| Judg | 10 | 10 | 14 | 2 |
| Ruth | 1 | 0 | 2 | 0 |
| 1Sam | 34 | 16 | 16 | 14 |
| 2Sam | 17 | 3 | 18 | 2 |
| 1Kgs | 23 | 11 | 14 | 23 |
| 2Kgs | 15 | 5 | 6 | 8 |
| 1Chr | 5 | 5 | 8 | 12 |
| 2Chr | 4 | 10 | 16 | 28 |
| Ezra | 0 | 2 | 2 | 1 |
| Neh | 0 | 2 | 6 | 1 |
| Esth | 6 | 0 | 4 | 0 |
| Job | 35 | 31 | 20 | 9 |
| Ps | 144 | 39 | 100 | 35 |
| Prov | 56 | 21 | 93 | 2 |
| Eccl | 7 | 24 | 41 | 1 |
| Song | 7 | 0 | 3 | 0 |
| Isa | 34 | 51 | 31 | 18 |
| Jer | 62 | 18 | 58 | 8 |
| Lam | 12 | 1 | 9 | 1 |
| Ezek | 42 | 52 | 41 | 6 |
| Dan | 0 | 4 | 2 | 5 |
| Hos | 2 | 7 | 9 | 1 |
| Joel | 0 | 2 | 0 | 2 |
| Amos | 3 | 1 | 1 | 0 |
| Obad | 0 | 0 | 2 | 0 |
| Jonah | 5 | 2 | 0 | 1 |
| Mic | 3 | 3 | 0 | 0 |
| Nah | 0 | 0 | 1 | 1 |
| Hab | 3 | 2 | 0 | 0 |
| Zeph | 0 | 0 | 1 | 2 |
| Hag | 1 | 4 | 0 | 5 |
| Zech | 2 | 9 | 4 | 2 |
| Mal | 0 | 3 | 4 | 0 |
| **Total de tokens** | **754** | **378** | **595** | **252** |

## 3. Distribuição e observações preliminares

- **נֶפֶשׁ (*nephesh*, H5315):** aparece em narrativas, legislação, poesia, sabedoria e profecia. A distribuição confirma a necessidade de não restringir o termo a “alma” no sentido abstrato: o corpus contém usos relacionados a vida, pessoa, ser vivente, desejo, apetite e risco de morte, entre outros. A interpretação deve ser feita ocorrência por ocorrência.
- **רוּחַ (*ruach*, H7307):** ocorre em contextos de vento, sopro, disposição/ânimo, espírito humano e referências ao Espírito de Deus. A morfologia e o identificador lexical, isoladamente, não decidem a interpretação de passagens ambíguas.
- **לֵב (*lev*, H3820) e לֵבָב (*levav*, H3824):** os dados confirmam ampla distribuição em contextos de pensamento, intenção, decisão, desejo, coragem, lealdade e orientação interior. Não é adequado reduzi-los a emoção ou sentimento.
- A presença simultânea de dois ou mais lemas numa passagem não demonstra, por si só, uma antropologia dicotômica ou tripartida.
- Ocorrências em poesia, paralelismo, expressões idiomáticas e construções figuradas exigem leitura da perícope, não apenas classificação lexical.

## 4. Procedimento e limites técnicos

1. Foram consultados os arquivos OSIS individuais dos 39 livros, todos solicitados na referência `v.2.2`.
2. A extração percorreu elementos `<verse osisID="…">` e `<w lemma="…">`, identificando os quatro números Strong no atributo `lemma`. Formas com prefixos segmentados por barra foram consideradas quando o número estava presente como componente do atributo.
3. A unidade de contagem de tokens foi cada elemento `w` que continha o identificador-alvo. A unidade de versículo foi o identificador OSIS corrente no momento do token.
4. O procedimento não verificou manualmente cada forma hebraica, estado construto, sufixo pronominal, morfologia, sintaxe, variante textual, contexto literário ou tradução.
5. O identificador Strong é chave operacional de busca, não definição semântica nem prova suficiente de lema/segmentação.
6. A base é OSHB/WLC v2.2; não é colação direta de BHS/BHQ com aparato crítico. Não foram consultados aqui BDB, HALOT, DCH ou gramáticas para validar cada ocorrência.
7. O formato OSIS usa identificadores de versículo próprios. Em Salmos, a numeração pode divergir da numeração de traduções modernas por causa dos títulos/superscrições. O alinhamento deve ser feito antes de citar versões.
8. Os resultados não abrangem o aramaico bíblico, a LXX, o Novo Testamento nem a Peshitta siríaca. Esses corpora permanecem separados pelo protocolo.

## 5. Integridade e proveniência dos arquivos

Cada arquivo abaixo foi obtido de `openscriptures/morphhb`, caminho `wlc/<livro>.xml`, referência `v.2.2`. O SHA informado é o blob SHA retornado pelo GitHub para o arquivo consultado.

| Livro | Blob SHA |
|---|---|
| Gen | `dcc8be362134981d3054e9b64d3a465d08492a33` |
| Exod | `9f1174a401696a1625e88c0d87ed2359889fb79e` |
| Lev | `6025e0713ccfc79de0c90cb92ed0e8c0062d2614` |
| Num | `2e7252db3bd33d510d2361a8b5016ac680b27dbb` |
| Deut | `5317431fd1d1fb5848d7f9f1d22d0753152f9991` |
| Josh | `817453d2312e7cf359f6324e5456c5ba59c5bfa2` |
| Judg | `8732f355c2d6718aa2d0a8821c451ad0450eacb4` |
| Ruth | `e4aea25dfc593685e7e8f7ec995b96789f5c7060` |
| 1Sam | `b1bda5c6049d674ab487a49fec2f102d6c73bb79` |
| 2Sam | `85f7684c059f500e1211da0fc51ff34e45ef5524` |
| 1Kgs | `a924c26c88276018412a1868a49ae86d97bebd4e` |
| 2Kgs | `256b2f42fcf86ac08d421f19edd960442a0b5d55` |
| 1Chr | `716bdee832d90d480eee6ef0518f29e982af100e` |
| 2Chr | `de93ace96bce4d0bc0c4a8afaa3e859213ad527c` |
| Ezra | `03b112205f559c24d00e35109f950c42e3f9464b` |
| Neh | `348d7939d1a432e81e4cb79d09536a6bee84486f` |
| Esth | `69950cc320d3cad140477d5ea3c8767949984883` |
| Job | `942b8a028c3f7bac5f841c166a5a684d54bb164e` |
| Ps | `aeef9be43fd1161be93e14973c088c9034e04edb` |
| Prov | `48936473db9f656c1ebf010360d61353eb737b90` |
| Eccl | `1e4a3ec665921e032a2ed1613dd7d9767d8acc80` |
| Song | `4d799c5c7eeddc2d1a83fda1c5ae1fc22e7fe35d` |
| Isa | `6c225451d5a382177eb68d548a320a440a12b8b9` |
| Jer | `6c69d86485c2709048731280e606b63818f37c83` |
| Lam | `f40b01e621ebecb437793aa27fc7f487a58861df` |
| Ezek | `f9e639ba921b268ef473c2298fe3a76fa6784b2e` |
| Dan | `ec1aa395113e8be5b94713e331e99f11698dd47a` |
| Hos | `a4ea764f4122586b6be1f04270734c5064ac6aec` |
| Joel | `d1a160746190931dccd91014499558fae735586a` |
| Amos | `139a2253ba5ec75a37b73e0e791bea0ab6648710` |
| Obad | `17496d001587f142484239a7337380c68a30e77e` |
| Jonah | `158c18ecbf3026fa845105d34b8766d89bcd039e` |
| Mic | `91f1eb9525085bdf34d5554d93e38943ea350452` |
| Nah | `dc0341e8b053449e92daae8197cd28240fd57d00` |
| Hab | `f64d893d18e79842e85b6457ea643008a81a8f9c` |
| Zeph | `db77292abc38d6c4655c892f080246883b8180a3` |
| Hag | `19be7cb75bbe0ddf9f19d301dc4a54a280bae6e9` |
| Zech | `4da35f8d3bd0e4d2e3cdce440bc1054213549052` |
| Mal | `cbc6a0ee566e2911b2c8c4a229d8ee4af82b587b` |

## 6. Próxima fase de trabalho

1. Converter as ocorrências em fichas auditáveis por lema e referência.
2. Conferir forma, segmentação, morfologia e sintaxe em cada ocorrência, registrando os casos incertos.
3. Examinar as perícopes e classificar os usos por campo semântico, sem impor equivalências rígidas.
4. Alinhar versificação de Salmos e demais diferenças OSIS.
5. Atualizar os índices com referências conferidas e manter pendentes as não examinadas.
6. Só depois iniciar, em corpora separados, a investigação lexical do aramaico bíblico, da LXX e do grego do NT.

**Conclusão metodológica:** a varredura automática localiza ocorrências e oferece um mapa de trabalho abrangente. Ela não substitui a conferência textual, morfológica, sintática, contextual e crítica. O status permanece pesquisa preliminar; não constitui TE oficial, não decide dicotomia/tricotomia e não aprova uma tese final.
