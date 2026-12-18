# Política de backup e continuidade

O repositório público facilita acesso, clonagem e continuidade, mas não substitui cópias independentes nem protege sozinho contra perda de conta, exclusão, alteração indevida ou indisponibilidade.

## Política mínima
1. Manter clones completos em pelo menos dois locais independentes, sob controle do responsável pelo projeto.
2. Criar backup periódico do repositório Git completo, incluindo histórico e branches; não depender apenas de ZIP da página do GitHub.
3. Criar snapshots ZIP de Releases importantes para facilitar consulta e recuperação.
4. Guardar backups em locais/contas diferentes do GitHub e testar periodicamente a restauração.
5. Manter inventário de backups, data, commit SHA e verificação de integridade.
6. Não armazenar segredos, tokens, senhas ou dados pessoais sensíveis no repositório.
7. Usar autenticação forte e manter métodos de recuperação de conta atualizados.

## Distinção
- Git clone/mirror: cópia do histórico e referências Git.
- ZIP de Release: snapshot de uma versão, útil para leitura e distribuição, mas não substitui o histórico Git.
