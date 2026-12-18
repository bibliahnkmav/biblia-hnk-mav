# Banco Mestre HNK-MAV — modelo inicial

O Banco Mestre é a camada lógica de organização e relacionamento do conhecimento. Não é apenas uma pasta de arquivos nem depende de um aplicativo específico.

## Entidades
- **Passagem:** livro, capítulo, intervalo de versículos, tema, imagens, eixos, público/contextos, status, fontes e conteúdos relacionados.
- **Conteúdo:** identificador, tipo, passagem, referência, título, conteúdo integral, objetivo, relação com o texto, fontes, autoria, datas, versão, status, aprovação, histórico e relações.
- **Fonte:** identificador, nome original, autor/entidade, edição, ano, URL/identificador, páginas consultadas, licença, localização no repositório, hash e observações.
- **Decisão:** identificador, data, assunto, decisão, status, evidências, itens substituídos e notas.

## Identificadores
Exemplos:
- `PASS-SAL-091`
- `TB-SAL-091`
- `TE-SAL-091`
- `TD-SAL-091`
- `FE-SAL-091`
- `CB-SAL-091`
- `REF-SAL-091`

Identificadores estáveis não mudam a cada revisão. A versão editorial muda separadamente.

## Formatos
Markdown é o formato humano primário para conteúdo. YAML ou JSON podem registrar metadados estruturados. A escolha final do esquema será validada antes de automatizar o consumo por sistemas.

## Regra
Nenhum dado de metadado deve transformar automaticamente um rascunho em aprovado. O estado e a evidência de aprovação são explícitos.
