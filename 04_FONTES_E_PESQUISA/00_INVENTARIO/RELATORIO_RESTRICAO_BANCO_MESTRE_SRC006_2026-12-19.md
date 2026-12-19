# Auditoria de restrição do Banco Mestre histórico — SRC-006 incorporado

**Data:** 19/12/2026  
**Fonte:** `HNK-MAV-REPOSITORIO-INICIAL/01_BANCO_MESTRE/BANCO_MESTRE_COMPLETO_INICIAL.md`, dentro do backup `HNK-MAV-REPOSITORIO-INICIAL.zip`.  
**Natureza:** avaliação de risco de publicação e ingestão; não é autorização de publicação nem decisão de aprovação editorial.

## 1. Identificação do Banco Mestre

- Arquivo: `BANCO_MESTRE_COMPLETO_INICIAL.md`.
- Tamanho: 300.526 bytes.
- SHA-256: `9e66615e2b88d2488ae5bdda7d7f9660674245e528a24e4d8d2bdab52c4c423f`.
- Extensão: 6.725 linhas, 288.709 caracteres após decodificação UTF-8.
- Organização: 16 seções principais e anexos SRC-001 a SRC-010.
- Situação: arquivo original preservado no backup; não existe como arquivo integral individual na `main`.

## 2. Constatação crítica: SRC-006 está incorporado integralmente

A seção do Banco Mestre identificada como `## FONTE SRC-006__conteudo_extraido` ocupa as linhas 1.162–6.294, totalizando 5.133 linhas na estrutura do arquivo.

A comparação direta confirmou que o conteúdo integral do TXT extraído SRC-006 (217.534 bytes; SHA-256 `3e3beaa45d61b03124fc96054888a51f4b5fb129b2c7dd696af12c4fe7fc19d7`) aparece como sequência literal dentro dessa seção do Banco Mestre. A seção contém, além do texto incorporado, o cabeçalho e delimitadores do próprio Banco Mestre.

Isso significa que o Banco Mestre integral não é apenas um documento de governança e modelo: também é um contêiner do histórico SRC-006. A restrição aplicada ao SRC-006 estende-se automaticamente ao Banco Mestre completo e a qualquer cópia que preserve essa seção.

## 3. Consequência de publicação

**Não publicar nem carregar integralmente o Banco Mestre histórico** no repositório público, nas Fontes do Projeto GPT, em ferramentas conectadas ou em qualquer destino de circulação ampla enquanto a seção SRC-006 estiver incorporada.

A publicação do arquivo completo contornaria a restrição já registrada para o SRC-006, mesmo que o arquivo fosse apresentado como “Banco Mestre”, “backup”, “transcrição” ou “anexo histórico”.

## 4. Triagem técnica limitada do conteúdo restante

Foi feita uma triagem automatizada básica sobre uma representação em memória que substitui toda a seção SRC-006 por um aviso de restrição. Nessa triagem, não foram encontrados padrões usuais de e-mail, CPF, telefone brasileiro ou CEP no conteúdo restante.

**Limite:** ausência desses padrões não é revisão de privacidade. Não detecta todos os nomes próprios, narrativas identificáveis, dados pessoais indiretos, conteúdo de terceiros ou restrições de direitos autorais. O conteúdo restante ainda precisa de revisão humana antes de qualquer publicação.

## 5. Tratamento documental recomendado

1. Preservar o ZIP e o Banco Mestre original sem alteração no backup controlado.
2. Não adicionar o arquivo original integral à `main` nem às Fontes GPT.
3. Preparar, em etapa própria, uma cópia derivada que preserve as seções 1–16 e os anexos SRC-001 a SRC-005 e SRC-007 a SRC-010, substituindo integralmente a seção SRC-006 por uma nota de restrição e proveniência.
4. Identificar essa cópia como derivada, parcial e sujeita a revisão; nunca chamá-la de cópia integral ou original.
5. Antes de publicar a cópia derivada, revisar conteúdo restante quanto a privacidade, direitos de terceiros, citações, status de decisões, duplicações e propostas superadas.
6. Manter SRC-006 e suas variantes em área restrita até decisão humana contextual.
7. Só após revisão e validação registrar a cópia derivada no GitHub e decidir se ela é apropriada para as Fontes GPT.

## 6. Estado desta etapa

- Banco Mestre original: identificado e preservado no backup; não migrado.
- SRC-006 incorporado: confirmado por correspondência literal.
- Publicação integral: bloqueada nesta etapa.
- Cópia derivada sem SRC-006: procedimento recomendado, ainda não publicada nem aprovada.
- Conteúdo bíblico, textos canônicos e status editoriais: não alterados.
- Unificação geral: permanece parcial.

**Conclusão:** a migração do Banco Mestre deve ser feita por decomposição controlada, não por cópia integral. A presença literal do SRC-006 torna inadequada qualquer publicação integral do arquivo histórico.
