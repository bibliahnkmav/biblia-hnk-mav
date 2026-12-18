# Política de status, aprovação e versões

## Estados editoriais

- `RASCUNHO`: conteúdo em elaboração.
- `EM_REVISAO`: submetido à revisão.
- `AGUARDANDO_APROVACAO`: revisado, aguardando decisão autorizada.
- `APROVADO`: aprovado editorialmente, com evidência registrada.
- `PUBLICADO`: liberado em uma edição/distribuição identificada.
- `EM_ATUALIZACAO`: versão aprovada em processo de revisão.
- `SUBSTITUIDO`: versão anterior preservada, substituída por outra.
- `ARQUIVADO`: mantido para histórico, sem uso editorial corrente.

Somente conteúdo em estado `APROVADO` pode alimentar a publicação oficial. `PUBLICADO` identifica a liberação efetiva e deve apontar para uma versão/release.

## Identidade e versionamento editorial

1. `content_id` identifica permanentemente uma unidade editorial e não muda a cada revisão.
2. `version` identifica a revisão editorial específica (por exemplo, `1.0`, `1.1`, `2.0`) e é armazenada separadamente do `content_id`.
3. `status` pertence à versão editorial. A situação de um conjunto de conteúdos pode ser resumida em um status agregado, sem substituir os status individuais.
4. `legacy_id` preserva códigos históricos que incorporavam a versão no próprio identificador.
5. Não renomear identificadores históricos em massa. Qualquer atribuição ou migração de IDs deve manter tabela de correspondência, proveniência e histórico.
6. Uma revisão do mesmo item gera nova versão, não novo `content_id`. Criar novo `content_id` quando houver uma unidade editorial realmente distinta.

## Regras de aprovação e controle

1. Não inferir aprovação pelo fato de um arquivo existir, estar no GitHub ou ter sido mesclado.
2. Registrar a evidência da aprovação: decisão, responsável autorizado, data e referência à Issue/PR ou ata.
3. Não apagar versões aprovadas; preservar histórico e marcar a anterior como `SUBSTITUIDO`.
4. Alterações de texto bíblico exigem justificativa e revisão reforçada.
5. Registrar autor, data, motivo, resumo, versão anterior, versão nova e impactos.
6. Distinguir texto bíblico, interpretação, aplicação, hipótese, evidência científica e opinião editorial.
7. O versionamento Git preserva mudanças técnicas; o versionamento editorial identifica a edição/revisão do conteúdo.
8. Migração, auditoria documental e merge técnico não equivalem a aprovação editorial, teológica ou clínica.

## Semântica de versão

Usar SemVer quando aplicável:
- MAJOR: mudança substancial de conteúdo/estrutura editorial que exige nova edição.
- MINOR: novo conteúdo aprovado ou ampliação compatível.
- PATCH: correção tipográfica ou ajuste não substantivo, com registro.

A política específica de cada coleção pode detalhar esses critérios.

## Proveniência

A separação entre identidade permanente, versão editorial e status foi formalizada pela decisão registrada na Issue #36.
