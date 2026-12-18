# Relatório de cotejo documental — Salmos 23 e 91 (Backup V1.0)

**Escopo:** comparação de proveniência, presença e integridade documental entre o backup histórico V1.0 e os materiais atualmente preservados no repositório.  
**Natureza:** auditoria documental; não constitui revisão exegética, aprovação teológica ou aprovação editorial.

## 1. Salmo 23

### 1.1 Texto HNK-MAV historicamente aprovado
- Fonte no backup: `06_CONTEUDO_HNK_MAV/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO.md`.
- Destino no repositório: `01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/TEXTO_HNK_MAV_APROVADO_HISTORICO.md`.
- O arquivo de destino está presente e mantém o mesmo tamanho registrado na origem (2.668 bytes).
- SHA-256 do conteúdo bruto da origem no backup: `8b8558582043b4cb982a8a5d2e9e6779e786100e882c730986885f3b2cfc2611`.
- SHA-256 do conteúdo bruto do destino no GitHub: `8b8558582043b4cb982a8a5d2e9e6779e786100e882c730986885f3b2cfc2611`.
- **Resultado:** igualdade binária confirmada, com 2.668 bytes em ambos os arquivos. O SHA-1 do blob Git (`feb9e6e287ad0dd9280b8d3ac54de7fa82742c23`) é um identificador distinto e não foi usado como substituto do SHA-256.
- O nome e a nota de status preservam a qualificação histórica de aprovado; esta auditoria não amplia essa aprovação a novas versões ou estudos.

### 1.2 Estudo-base histórico
- Fonte no backup: `06_CONTEUDO_HNK_MAV/SALMOS/SALMO_23/ESTUDO_BASE_HISTORICO_SALMO_23.md`.
- SHA-256 da origem: `6cac1017ad9ebdd5f3bc0d85a41725dd827a72b38ba48c9e181e0ae704f393e8`.
- Tamanho da origem: 24.407 bytes.
- Destino: `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/ESTUDO_BASE_HISTORICO_SALMO_23.md`.
- Tamanho informado pelo GitHub para o destino: 24.408 bytes.
- A diferença de um byte é compatível com a inclusão de uma quebra de linha final no Markdown versionado. O conteúdo exibido no destino termina com quebra de linha; a origem não. Isso é uma diferença de representação final, não evidência de alteração substantiva.
- O documento continua classificado como material-base histórico, a revisar e reorganizar segundo os três modelos oficiais. Não deve ser tratado como estudo final aprovado.

### 1.3 Status
A nota `01_BANCO_MESTRE/passagens/SALMOS/SALMO_23/NOTA_DE_STATUS_DA_CONSOLIDACAO.md` registra a distinção entre texto histórico e estudo-base. Permanecem necessárias a revisão e a organização dos estudos nos modelos oficiais. A auditoria documental não executou essa revisão.

## 2. Salmo 91

### 2.1 Fonte DOCX e extração textual
- DOCX original no backup: `02_FONTES_ORIGINAIS/SRC-001__BIBLIA HNK MAV - ESTUDO - Salmo 91.docx`.
- Tamanho: 34.512 bytes.
- SHA-256: `aa5a3b688bca129404742ebcad60e311fa9c2043367ee9ad0de38626b3d88`.
- Extração TXT no backup: `03_HISTORICO_E_DECISOES/SRC-001__conteudo_extraido.txt`.
- Tamanho: 13.522 bytes.
- SHA-256: `af7bf5ea7544b5c1144048e245ce09052b94f53b20ce83486860225d206bf0cd`.
- A comparação do texto dos parágrafos do DOCX com o TXT, após normalização de espaços e quebras de linha, resultou em igualdade textual. Isso valida a correspondência textual normalizada entre o DOCX e a extração, mas não equivalência binária entre formatos.

### 2.2 Transcrição preservada no GitHub
- Destino: `04_FONTES_E_PESQUISA/02_FONTES_ORIGINAIS/SRC-001__BIBLIA_HNK_MAV_ESTUDO_SALMO_91.md`.
- A transcrição identifica corretamente o DOCX e o TXT de origem, registra seus tamanhos e hashes e declara que a transcrição não foi validada byte a byte contra o DOCX.
- A transcrição também preserva a ressalva de que o material é histórico e não constitui aprovação teológica ou editorial.
- A conversão para Markdown acrescenta metadados e notas de proveniência. Por isso, não se deve comparar o arquivo Markdown inteiro com o DOCX como se fossem arquivos de mesmo formato.

### 2.3 Status editorial e pendências
Os arquivos:
- `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/NOTA_DE_STATUS_DA_CONSOLIDACAO.md`;
- `01_BANCO_MESTRE/passagens/SALMOS/SALMO_91/STATUS_E_AUDITORIA.md`;

mantêm o Salmo 91 em revisão. Registram que o texto bíblico precisa de auditoria verso a verso, especialmente nos versículos 3, 7 e 10; que as promessas de proteção não devem ser convertidas em garantia de imunidade a sofrimento, doença, violência ou crise; e que comentário, estudo ampliado e manuscrito precisam ser distinguidos.

O material histórico tem enquadramento voltado à recuperação. Suas conexões com dependência química, Narcóticos Anônimos e abordagens terapêuticas não devem ser confundidas com o sentido exegético do salmo. Afirmações científicas e terapêuticas exigem verificação própria antes de reutilização.

## 3. Conclusões consolidadas

1. O backup V1.0 contém as fontes históricas identificadas para os dois salmos.
2. O texto histórico do Salmo 23 está presente no repositório e sua igualdade binária com a origem foi confirmada por SHA-256 do conteúdo bruto (2.668 bytes em cada arquivo). O estudo-base permanece presente, com diferença de um byte compatível com quebra de linha final.
3. O estudo-base do Salmo 23 apresenta diferença de um byte compatível com quebra de linha final; não foi identificada, nesta verificação, evidência de alteração substantiva.
4. Para o Salmo 91, DOCX e TXT de origem têm correspondência textual após normalização de espaços e quebras de linha. A transcrição Markdown preserva a proveniência e explicita corretamente os limites da extração.
5. Nenhum dos resultados desta auditoria aprova automaticamente texto, comentário ou estudo. O Salmo 91 permanece em revisão verso a verso; os estudos dos dois salmos ainda exigem organização e revisão conforme os três modelos oficiais.
6. Nenhum original foi alterado nesta auditoria.

## 4. Próximas etapas recomendadas

- Verificação criptográfica do texto histórico do Salmo 23: concluída; origem e destino são idênticos byte a byte.
- Realizar auditoria bíblico-teológica verso a verso do Salmo 91, preservando o texto histórico e registrando propostas separadamente.
- Auditar e reorganizar os estudos dos Salmos 23 e 91 segundo a sequência: Teológico-Espiritual como fundamento; Terapêutico-Devocional; Focado para Espiritualidade.
- Manter separados status documental, status editorial e aprovação teológica.

---
**Registro de cautela:** uma transcrição preservada, uma comparação textual normalizada ou um arquivo com rótulo histórico de aprovado não equivalem, por si sós, à aprovação de uma nova versão editorial.
