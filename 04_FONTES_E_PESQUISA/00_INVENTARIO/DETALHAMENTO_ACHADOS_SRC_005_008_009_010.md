# Detalhamento dos achados — SRC-005 e SRC-008 a SRC-010

**Complementa:** `INVENTARIO_PRELIMINAR_DIFERENCAS_SRC_005_008_010.md` e `RECONCILIACAO_PRELIMINAR_SRC_005_008_009_010.md`.  
**Base:** confronto dos TXT originais contidos no backup V1.0 com os quatro arquivos recuperados de `main`.  
**Status:** achados pontuais confirmados; não é certificação integral caractere a caractere.

## SRC-005 — duas referências de rastreabilidade ausentes

No original, o parágrafo que menciona o Documento Mestre termina com estas referências:

```text
<FileCite ref="turn9file1" line_range_start={103} line_range_end={118}/> <FileCite ref="turn9file1" line_range_start={245} line_range_end={269}/>
```

As duas referências não aparecem no arquivo versionado em `main`. O bloco `<WritingBlock id="73184" variant="document">` e o manuscrito nele contido estão presentes na versão consultada.

**Classificação:** perda confirmada de metadados/citações de rastreabilidade. Não reconstruir o conteúdo ou destino dos arquivos citados sem localizar e validar a fonte referenciada.

## SRC-008 — frase introdutória ausente

No original, a seção 5 contém, imediatamente após o título:

```text
Quero propor uma distinção que deverá orientar nossas próximas revisões:
```

A frase não aparece no arquivo versionado em `main`; o bloco explicativo começa diretamente em seguida.

**Classificação:** omissão textual confirmada. A frase introduz a distinção entre expressão bíblica e linguagem cotidiana que o bloco seguinte desenvolve.

## SRC-009 — terminação do arquivo

Na comparação dos finais dos arquivos, o texto termina com a mesma frase:

```text
E considero que encontramos uma direção muito valiosa: queremos uma Bíblia cuja linguagem acolha tanto quem já conhece profundamente as Escrituras quanto quem está tendo seu primeiro contato com elas.
```

O original não possui quebra de linha após o último caractere; a versão em `main` possui uma quebra de linha final.

**Classificação:** diferença de terminação de arquivo, sem perda textual identificada no trecho final conferido.

## SRC-010 — terminação do arquivo

Na comparação dos finais dos arquivos, o texto termina com a mesma frase:

```text
Estamos construindo uma linguagem que não afasta o leitor experiente nem deixa para trás aquele que está abrindo a Bíblia pela primeira vez.
```

O original não possui quebra de linha após o último caractere; a versão em `main` possui uma quebra de linha final.

**Classificação:** diferença de terminação de arquivo, sem perda textual identificada no trecho final conferido.

## Limites e providências

1. Os achados acima são específicos e verificáveis, mas não substituem um diff automatizado integral de cada arquivo.
2. Nenhum arquivo histórico foi alterado nesta auditoria.
3. As referências `FileCite` não devem ser removidas do registro de proveniência; sua resolução depende de localizar a fonte referenciada.
4. A frase de SRC-008 pode ser restaurada em uma cópia reconciliada ou em commit corretivo, com histórico explícito.
5. SRC-009 e SRC-010 não exigem correção editorial por causa da quebra de linha final.
6. Não declarar equivalência integral de SRC-009 ou SRC-010 até completar a comparação do corpo inteiro.

A auditoria não aprova propostas editoriais históricas nem altera o status teológico/editorial das fontes.
