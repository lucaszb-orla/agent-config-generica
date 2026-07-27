# Configuração genérica para agentes

Base reutilizável das minhas preferências de trabalho com agentes de código. Serve para projetos novos
de web, iOS e macOS.

O repositório separa três tipos de contexto:

- `AGENTS.md`: entrada curta para Codex e outros agentes compatíveis.
- `CLAUDE.md`: regras compartilhadas, workflow, qualidade e memória do projeto.
- `PROJECT_CONTEXT.md`: fatos que mudam de projeto para projeto.
- `platforms/`: orientações condicionais para web e plataformas Apple.

## Começar um projeto

### Pelo GitHub

Use o botão **Use this template** e crie um repositório novo. Depois:

1. Preencha `PROJECT_CONTEXT.md`.
2. Apague a orientação de plataforma que não se aplica.
3. Substitua os comandos de exemplo pelos comandos reais.
4. Faça o primeiro commit antes de começar a implementação.

### Em um repositório existente

Copie para a raiz:

```sh
cp AGENTS.md CLAUDE.md PROJECT_CONTEXT.md /caminho/do/projeto/
mkdir -p /caminho/do/projeto/platforms
cp platforms/WEB.md /caminho/do/projeto/platforms/        # projeto web
cp platforms/APPLE.md /caminho/do/projeto/platforms/      # iOS ou macOS
```

Adapte o contexto e mantenha as regras genéricas. Se o projeto já tiver instruções, consolide os
arquivos em vez de manter regras duplicadas ou contraditórias.

## Manutenção

- Registre fatos do produto, arquitetura, comandos e limitações em `PROJECT_CONTEXT.md`.
- Registre preferências duradouras e aprendizados reutilizáveis em `CLAUDE.md`.
- Corrija orientações obsoletas. Não deixe documentação que já não descreve o projeto.
- Nunca coloque tokens, senhas, certificados, IDs privados ou conteúdo de `.env` nestes arquivos.

## Conductor

No Conductor, cada workspace já é uma worktree isolada. Não crie uma worktree aninhada dentro dele.
Configurações compartilhadas ficam em `.conductor/settings.toml`; preferências locais do repositório
ficam em `.conductor/settings.local.toml`.
