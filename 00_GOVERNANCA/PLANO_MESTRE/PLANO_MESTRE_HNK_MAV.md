# Plano Mestre — Bíblia HNK-MAV

**Versão:** 0.1.0  
**Status:** BASE DE GOVERNANÇA EM CONSOLIDAÇÃO  
**Data de criação:** 18/12/2026  
**Repositório oficial:** `bibliahnkmav/biblia-hnk-mav`

## 1. Propósito
Construir e manter uma Bíblia de estudo fiel, profunda, compreensível e espiritualmente significativa, acompanhada de uma base de conhecimento editorial e de três modelos de estudo integrados.

## 2. Diretriz de arquitetura aprovada
O GitHub é a fonte oficial, pública e versionada do conteúdo e da documentação do projeto. O conteúdo deve existir integralmente em formatos abertos e legíveis, independentemente de aplicativo. Sistemas futuros serão camadas de apresentação e consumo do repositório, não repositórios primários da Bíblia.

## 3. Identidade e hierarquia
1. **Bíblia HNK-MAV:** fundamento espiritual e autoridade sobre o sentido do texto.
2. **Abordagem terapêutico-espiritual:** contribuição complementar para compreensão da experiência humana e aplicações responsáveis.
3. **Narcóticos Anônimos (NA):** contribuição específica e complementar quando pertinente, sem presumir que todo leitor esteja em recuperação ou participe de NA.

A obra destina-se ao público geral. A Bíblia não será reduzida a ferramenta terapêutica.

## 4. Princípios editoriais
- Fidelidade ao significado, mensagem, intenção e contexto bíblico.
- Não simplificar eliminando; simplificar explicando.
- Preservar imagens e expressões bíblicas relevantes.
- Atualizar construções antigas com responsabilidade e naturalidade.
- Explicar imagens e palavras quando necessário, sem excesso.
- A versão simplificada é extensão explicativa da versão fiel/profunda, nunca sua substituta.
- Estudos complementam o texto; não redefinem seu significado por conveniência devocional, psicológica ou terapêutica.
- Evitar duplicação: cada camada deve acrescentar conteúdo próprio.
- A versão aprovada deve ser coerente entre impressão e digital; a apresentação pode variar, não o conteúdo aprovado.

## 5. Três modelos obrigatórios de estudo
### 5.1 Teológico-Espiritual
Estudo matriz. Examina texto, contexto histórico-cultural-literário, estrutura, termos hebraicos/aramaicos/gregos quando pertinentes, variantes e testemunhos textuais relevantes, teologia, interpretação e fontes.

### 5.2 Terapêutico-Devocional
Estudo oficial para leitura individual, reflexão e aplicação espiritual. Deve derivar do fundamento Teológico-Espiritual e distinguir claramente observação bíblica, interpretação e aplicação.

### 5.3 Focado para Espiritualidade
Material conciso de apoio ao pregador, preparado para palestras de até 20 minutos. Não substitui nem reduz o estudo matriz.

## 6. Arquitetura de conteúdo
- Texto Bíblico (TB)
- Nota Explicativa (NE)
- Comentário Bíblico (CB)
- Aplicação Terapêutico-Espiritual (ATE)
- Estudo Ampliado (EA)
- Manuscrito/Palestra (MP)
- Guia de apoio a pregadores e professores (GUIA)
- Referências e fontes (REF)

## 7. Níveis de publicação
- **Nível 1:** texto bíblico, notas e comentários pontuais, aplicação breve quando pertinente.
- **Nível 2:** estudo aprofundado com contexto, interpretação, imagens, teologia, aplicações, perguntas e fontes.
- **Nível 3:** manuscrito expositivo oral com introdução, desenvolvimento, transições, exemplos, aplicações e conclusão.

O tempo de cada etapa de uma palestra é orientação; o limite de até 20 minutos para o material Focado para Espiritualidade deve ser observado.

## 8. Governança editorial
Nenhum rascunho, sugestão, minuta ou conteúdo experimental será promovido a aprovado sem evidência explícita. Alterações relevantes devem registrar versão anterior e nova, autor, data, motivo, resumo, aprovação e decisão autorizadora. Versões aprovadas não devem ser apagadas: devem ser preservadas e marcadas como substituídas quando necessário.

O merge de um Pull Request é um evento técnico e não constitui, isoladamente, aprovação teológica ou editorial.

## 9. Fontes
AMP, Peshitta e outras traduções são testemunhos e recursos comparativos, não autoridades automáticas ou substitutos da análise textual. A Peshitta deve ser tratada como testemunha relevante da tradição siríaca, sem presumir superioridade universal. AMP é tradução interpretativa. Textos nas línguas originais, fontes históricas e acadêmicas e outras traduções devem ser consultados conforme a questão. Materiais Vida do Pai e *Quem se Importa Comigo?* podem contribuir para comunicação e aplicação, sem substituir a análise bíblica.

Só registrar como consultada uma fonte efetivamente examinada. Afirmações científicas ou clínicas exigem fontes verificáveis e atuais. Respeitar licenças e direitos autorais.

## 10. Repositório e publicação
O repositório público é a fonte oficial. O conteúdo deve ser legível diretamente no GitHub e clonável. Usar Issues para demandas e decisões, branches para trabalho, Pull Requests para revisão e Releases para marcos publicados. Manter backups independentes do GitHub.

## 11. Pendências de consolidação
- Consolidar o PDD em nova versão controlada, integrando decisões posteriores e preservando o PDD de 15/12/2026; não tratar a minuta PDD 2.0 como norma vigente antes de aprovação formal.
- Atualizar o Documento Mestre de Estudos, preservando a v1.0 histórica e ampliando o escopo para público geral e para a arquitetura obrigatória TE/TD/FE.
- Extrair, revisar e formalizar o Manual de Publicação.
- Registrar decisões históricas com data, responsável e evidência.
- Revisar, validar e aprovar a primeira minuta do TE do Salmo 23, atualmente em EM_REVISAO; após aprovação do TE, produzir TD e FE derivados. Criar comentários de rodapé vinculados aos versículos.
- Desenvolver e validar o TE do Salmo 91, com atenção às questões registradas em STATUS_E_AUDITORIA.md; em seguida, produzir TD e FE derivados. Criar comentários de rodapé vinculados aos versículos.
- Prosseguir com a auditoria comparativa de proveniência do Salmo 23, sem rebaixar ou alterar silenciosamente o status de aprovação já registrado.
- Validar requisitos e eventual implementação técnica de armazenamento/consumo do Banco Mestre, mantendo distinto o esquema conceitual já formalizado.
- Completar a decomposição/migração do Banco Mestre histórico sem declarar migração integral antes da comparação.
- Auditar licenças e permissões antes de publicar fontes originais de terceiros.

## 12. Atualização de governança — decisão de identidade e versionamento

A decisão aprovada na Issue #36 foi implementada e mesclada na PR #37 em 18/12/2026. O modelo conceitual distingue `content_id` permanente, `version` editorial, `status` por versão e `legacy_id`; também separa `content_type` de `study_model` e formaliza os valores `TEOLOGICO_ESPIRITUAL`, `TERAPEUTICO_DEVOCIONAL` e `FOCADO_ESPIRITUALIDADE`. A decisão não declara implementado um banco técnico, não renomeia conteúdos históricos e não altera status editoriais existentes.

## 13. Status desta versão
Este documento registra diretrizes já aprovadas na condução do projeto e organiza a base inicial. Ele não declara que todos os documentos derivados, textos bíblicos ou estudos estejam aprovados. Cada item mantém seu próprio status e evidência.


## 14. Atualização de governança — aprovação do Guia Mestre e completude dos estudos

Em 19/12/2026, o responsável pelo projeto confirmou a aprovação do Guia Mestre GPT e Histórico HNK-MAV, cuja PR #60 já havia sido mesclada na branch principal. A aprovação editorial foi registrada na versão 1.0.1 do Guia.

Na mesma atualização, foi corrigida a regra de completude do Banco Mestre: cada passagem bíblica deverá possuir três modelos distintos — TE, TD e FE. O TE fundamenta TD e FE. A obrigatoriedade é por passagem, com registros individuais e status próprios; a falta de um modelo é pendência de produção.

Os textos dos Salmos 23 e 91 permanecem aprovados conforme seus arquivos canônicos e evidências específicas. Essa aprovação não significa que os estudos TE, TD e FE estejam concluídos. Nenhuma redação canônica foi alterada nesta atualização.