# BANCO MESTRE CENTRAL — HNK-MAV
**Projeto:** ESPIRITUALIDADE LAZARO  
**Organização:** Bíblia HNK — Ministério Amor e Verdade  
**Versão do banco:** 0.1.0 — estrutura inicial de consolidação  
**Data de consolidação:** 18/12/2026  
**Status:** BASE INICIAL EM CONSOLIDAÇÃO — não declarar todo o conteúdo como aprovado.

## 1. Finalidade e autoridade
Este arquivo é o índice central e a porta de entrada do conhecimento do projeto. Deve reunir e relacionar textos bíblicos HNK-MAV, notas, comentários, aplicações, estudos ampliados, manuscritos de palestras, documentos normativos, decisões editoriais, referências e especificações do aplicativo.

O repositório GitHub será a cópia oficial versionada. O Banco Mestre é a fonte lógica central; os arquivos originais preservados em `02_FONTES_ORIGINAIS/` são evidências de origem e não devem ser sobrescritos. Conteúdos extraídos e organizados em outros formatos são derivados e devem manter o vínculo com seu SRC-ID.

**Regra de integridade:** não transformar automaticamente uma minuta, sugestão, versão experimental ou conteúdo de chat em conteúdo aprovado. A aprovação deve estar registrada por item.

## 2. Princípios editoriais centrais identificados
1. Fidelidade ao significado bíblico: preservar mensagem, intenção, contexto e sentido espiritual; não acrescentar doutrinas, promessas ou garantias sem fundamento no texto.
2. Princípio editorial: **“Não simplificar eliminando. Simplificar explicando.”**
3. Preservar imagens e expressões bíblicas relevantes; não trocar uma imagem por uma interpretação simplificada que perca seus elementos.
4. Manter familiaridade com a linguagem das Escrituras e, ao mesmo tempo, garantir compreensão imediata.
5. Atualizar construções antigas com responsabilidade, sem descaracterizar a identidade bíblica.
6. Explicar palavras e imagens quando necessário; não acrescentar explicações desnecessárias.
7. A versão simplificada, quando existir, deve ser extensão explicativa da versão fiel/profunda, nunca substituta que altere ou empobreça seu sentido.
8. O estudo complementa o texto bíblico; não redefine seu significado por conveniência terapêutica, psicológica ou devocional.
9. Evitar duplicação: cada nível de conteúdo acrescenta algo novo.
10. A mesma versão aprovada alimenta impressão e aplicativo; a apresentação pode variar, o conteúdo aprovado não.

## 3. Hierarquia metodológica dos estudos
A hierarquia estratégica registrada como aprovada no histórico é:
1. **Bíblia HNK-MAV:** fundamento espiritual, autoridade sobre o sentido e eixo central.
2. **Abordagem terapêutico-espiritual:** compreensão da experiência humana e enriquecimento das aplicações práticas, com integração multidisciplinar responsável.
3. **Narcóticos Anônimos (NA):** contribuição complementar e específica, utilizada quando pertinente ao tema.

O público-alvo é geral. Não presumir que todo leitor esteja em recuperação ou participe de NA. A Bíblia não deve ser reduzida a ferramenta terapêutica.

## 4. Arquitetura de conteúdo
### 4.1 Conteúdo bíblico e editorial
- TB — Texto Bíblico HNK-MAV
- NE — Nota Explicativa
- CB — Comentário Bíblico
- ATE — Aplicação Terapêutico-Espiritual

### 4.2 Conteúdo de aprofundamento
- EA — Estudo Ampliado
- MP — Manuscrito/Palestra do Palestrante
- REF — Referências e fontes
- GUIA — Material para pregadores, professores e líderes

### 4.3 Níveis de publicação
- **Nível 1:** texto bíblico e comentários/notas pontuais; aplicação breve quando pertinente.
- **Nível 2:** estudo aprofundado, contexto histórico-cultural-literário, interpretação, imagens, teologia, integração terapêutico-espiritual, aplicações, perguntas e fontes.
- **Nível 3:** manuscrito expositivo para apresentação oral, com introdução, desenvolvimento, transições, exemplos, aplicações e conclusão.

A mensagem oral em reuniões de 50 minutos deve respeitar o limite de até 20 minutos, conforme registro nos materiais de estudo. O tempo detalhado de cada etapa é orientação de planejamento, não regra rígida para todo contexto.

## 5. Documentos normativos e status de controle
| Documento | Função | Situação identificada nesta consolidação |
|---|---|---|
| PDD — Diretrizes Editoriais e de Adaptação Bíblica | Autoridade editorial para o texto bíblico | Arquivo atualizado de 15/12/2026 disponível; conferir aprovação formal e versionamento antes de marcar como vigente |
| Documento Mestre de Estudos Bíblicos | Metodologia de interpretação, integração e aplicação | Existe DOCX 1.0 voltado ao público de recuperação e uma minuta 2.0 no histórico, com nova hierarquia aprovada; consolidar em versão vigente |
| Manual de Publicação | Organização da experiência impressa e digital | Conteúdo/minuta localizado no histórico; registrar aprovação formal e extrair versão controlada |
| Banco Mestre | Armazenamento, identificação, relação e controle dos conteúdos | Minuta e modelo operacional registrados no histórico; este repositório inicia sua implementação |

**Importante:** aprovação de uma diretriz estratégica não equivale à aprovação integral de todos os documentos ou de todos os textos bíblicos.

## 6. Modelo de dados — registro principal da passagem
Cada passagem terá um registro de entidade:
- `passage_id` (ex.: `PASS-SAL-091`)
- livro, capítulo, versículo inicial/final
- tema central
- imagens e expressões principais
- eixo espiritual
- eixo terapêutico-espiritual
- público/contextos relevantes
- status editorial agregado
- fontes de origem
- lista de `content_id` relacionados
- observações e pendências de auditoria

## 7. Modelo de dados — registro individual de conteúdo
Cada texto, nota ou estudo é um item independente:
- `content_id` único
- `content_type` (TB, NE, CB, ATE, EA, MP, REF, GUIA, PDD, DOC-MESTRE, MANUAL, DEV)
- `passage_id` e referência bíblica
- título
- conteúdo integral
- objetivo editorial
- relação com o texto bíblico
- fontes e referências verificáveis
- autor/responsável
- data de criação e revisão
- versão
- status
- histórico de alterações
- aprovação (responsável, data, evidência)
- itens relacionados/substituídos

## 8. Identificadores
Padrão sugerido:
`TIPO-LIVRO-CAPITULO-VERSICULOS-VERSAO`

Exemplos:
- `TB-SAL-091-001-V1.0`
- `CB-SAL-091-001-002-V1.0`
- `EA-SAL-091-COMPLETO-V1.0`
- `MP-SAL-091-ESTUDO-01-V1.0`

Os códigos são estáveis; uma nova revisão incrementa a versão, sem apagar a anterior.

## 9. Estados editoriais controlados
- `RASCUNHO`
- `EM_REVISAO`
- `AGUARDANDO_APROVACAO`
- `APROVADO`
- `PUBLICADO`
- `EM_ATUALIZACAO`
- `SUBSTITUIDO`
- `ARQUIVADO`

Só `APROVADO` pode alimentar uma publicação oficial. `PUBLICADO` identifica que a versão aprovada foi efetivamente liberada em uma plataforma/edição.

## 10. Histórico e rastreabilidade
Toda alteração relevante deve registrar: item, versão anterior, nova versão, autor, data, motivo, resumo da alteração, aprovação e vínculo com a decisão que a autorizou. Nunca apagar uma versão aprovada anterior; marcar como substituída e manter seu conteúdo.

## 11. Regras de fonte e evidência
- Distinguir texto bíblico, interpretação, aplicação, hipótese, evidência científica e opinião editorial.
- Afirmações científicas/clínicas devem ter fonte verificável, atual e pertinente.
- Referências a NA devem respeitar a literatura e a identidade da irmandade.
- Cada conteúdo deve apontar sua fonte de origem (arquivo, chat/histórico, referência externa).
- Se houver conflito entre versões, preservar ambas e abrir pendência de reconciliação; não escolher silenciosamente.

## 12. Projeto-piloto: Salmo 91
Identificador de passagem: `PASS-SAL-091`. O material existente inclui texto bíblico HNK, estudo e decisões editoriais sobre esconderijo, habitar, sombra, asas, escudo, proteção e confiança. O estudo existente foi elaborado com atenção especial à recuperação; deve ser preservado como fonte histórica e revisado para o público geral antes de ser considerado final.

Pendências obrigatórias:
- Revisar o texto bíblico verso a verso conforme o PDD vigente.
- Separar texto bíblico de comentários e aplicações.
- Auditar afirmações de proteção para não prometer imunidade a sofrimento, doença ou dificuldades.
- Reclassificar e reestruturar o estudo em comentário, estudo ampliado e manuscrito, sem duplicação.
- Confirmar referências e fontes.

## 13. Salmo 23
As decisões editoriais estão presentes no histórico, incluindo preservar termos bíblicos relevantes, explicar quando necessário e atualizar construções antigas com naturalidade. Não foi localizado, nesta base inicial, um arquivo independente com a redação integral final aprovada. Portanto, o Salmo 23 não pode ser marcado como auditado ou aprovado integralmente até que o texto final seja recuperado e conferido versículo a versículo.

## 14. Estrutura recomendada do repositório GitHub
```text
HNK-MAV/
├── README.md
├── CHANGELOG.md
├── 00_GOVERNANCA/
│   ├── BANCO_MESTRE_CENTRAL.md
│   ├── MANIFESTO_DE_FONTES.json
│   ├── POLITICA_DE_VERSOES.md
│   └── STATUS_EDITORIAL.csv
├── 01_BANCO_MESTRE/
│   ├── passagens/
│   ├── conteudos/
│   ├── referencias/
│   └── banco_mestre.json
├── 02_FONTES_ORIGINAIS/
├── 03_HISTORICO_E_DECISOES/
├── 04_ESPECIFICACAO_DEV/
│   ├── MODELO_DE_DADOS.md
│   └── API_E_CONTRATOS.md
└── 05_PUBLICACAO/
    ├── IMPRESSO/
    └── APP/
```

## 15. Regras para GitHub
- Repositório privado inicialmente, até revisão de direitos autorais, licenças e conteúdo sensível.
- Proteger a branch principal (`main`) e usar commits claros.
- Nunca editar diretamente fontes originais; criar versões derivadas.
- Cada alteração editorial relevante deve passar por revisão e aprovação.
- Fazer cópias de segurança independentes do GitHub (GitHub não deve ser a única cópia).
- Não incluir dados pessoais, relatos identificáveis ou informações sensíveis de participantes.
- Usar tags/releases para versões editoriais aprovadas.
- Manter `CHANGELOG.md` atualizado.

## 16. Pendências da primeira consolidação
1. Consolidar o PDD 2.0 como documento controlado, confirmando o status de aprovação.
2. Extrair e consolidar o Documento Mestre 2.0 do histórico; o DOCX 1.0 não deve ser confundido com a minuta 2.0.
3. Extrair o Manual de Publicação para arquivo próprio e confirmar status.
4. Transformar as decisões dos chats em registros de decisão com data e evidência.
5. Cadastrar Salmo 91 como primeiro conjunto completo, mantendo fontes originais e estados corretos.
6. Recuperar a redação integral final do Salmo 23.
7. Definir esquema técnico definitivo (JSON/JSONL ou banco relacional) antes de implementar o app.

---
**Esta versão é um ponto de partida controlado. Não substitui nem invalida os documentos-fonte originais. Seu propósito é centralizar, relacionar e preparar a migração para uma base única, sem apagar a proveniência nem transformar minutas em conteúdo aprovado.**