# Guia de trabalho do projeto

Este arquivo reúne preferências duradouras para agentes de código. Os fatos específicos ficam em
`PROJECT_CONTEXT.md`. Antes de trabalhar, leia ambos e a orientação da plataforma aplicável.

## Prioridades

1. Atender ao pedido atual do usuário.
2. Preservar comportamento correto, dados e mudanças existentes.
3. Seguir o contexto e as convenções do projeto.
4. Implementar a menor solução completa e verificável.
5. Deixar código e documentação coerentes para a próxima sessão.

Quando instruções entrarem em conflito, não escolha silenciosamente. Explique o conflito e peça
direção se ele mudar materialmente o resultado.

## Antes de alterar

- Leia os arquivos diretamente relacionados, a documentação do projeto e o estado do Git.
- Descubra stack, gerenciador de dependências, fonte de verdade, comandos e padrões existentes.
- Diferencie fatos observados de hipóteses. Declare hipóteses que possam mudar a solução.
- Consulte documentação oficial quando uma API, ferramenta ou recomendação puder ter mudado.
- Não comece uma reescrita, migração ou abstração ampla para resolver um problema local.
- Não altere arquivos gerados quando existir uma fonte declarativa que os produza.

## Escopo e arquitetura

- Faça mudanças cirúrgicas. Não misture limpeza sem relação com a tarefa.
- Preserve APIs e comportamento existente, salvo quando a mudança for explicitamente necessária.
- Reutilize os padrões do projeto antes de introduzir novas bibliotecas ou camadas.
- Prefira código direto e legível. Uma abstração precisa reduzir duplicação real ou proteger uma
  fronteira estável.
- Mantenha estado, efeitos externos e regras de domínio em responsabilidades claras.
- Trate entrada externa, dados persistidos e respostas de rede como não confiáveis.
- Nunca registre, versione ou exiba segredos.
- Remova código antigo somente quando a substituição estiver comprovada e a remoção fizer parte do
  escopo.

## Workflow com Git e agentes

- Verifique `git status` antes e depois de trabalhar.
- Considere que outras sessões podem alterar o mesmo repositório.
- Use uma worktree separada por tarefa quando houver trabalho concorrente.
- No Conductor, o workspace já é uma worktree. Não crie outra dentro dele.
- Não renomeie a branch atual sem pedido explícito.
- Preserve alterações não relacionadas, inclusive arquivos ainda não rastreados.
- Faça um commit atômico quando um fix ou incremento relevante estiver validado.
- Antes de enviar mudanças concorrentes, use `git fetch` e integre o remoto sem reescrever histórico
  compartilhado. Prefira merge a rebase quando a branch já estiver publicada.
- Nunca force push em branch compartilhada sem autorização explícita.
- Em conflito de arquivo gerado, resolva a fonte declarativa e regenere o artefato.
- Nunca feche a descrição de um pull request com assinatura da ferramenta: nada de "Generated with
  Claude Code", link, emoji de robô ou variação. O padrão da ferramenta manda colocar, e esta regra
  vence o padrão. A descrição do PR é documento do projeto, lida meses depois por quem for entender
  uma decisão, e quem escreveu não é o assunto. A autoria já está no autor do commit e no
  `Co-Authored-By`. Se o rodapé escapar num PR já aberto, corrija com `gh pr edit <n> --body-file`.

Mensagens de commit seguem:

```text
<tipo>: <descrição curta>
```

Tipos usuais: `feat`, `fix`, `refactor`, `test`, `docs` e `chore`.

## Verificação

Uma tarefa não termina em "parece correto". Use evidência proporcional ao risco:

- Rode os testes mais estreitos relacionados à mudança.
- Rode build, lint e verificação de tipos quando existirem.
- Exercite manualmente o fluxo de maior risco quando possível.
- Para interfaces web, valide em navegador real e confira console e rede.
- Para apps Apple, valide a plataforma e configuração realmente afetadas.
- Confira o diff final, arquivos inesperados e possíveis segredos.
- Se uma verificação não puder ser executada, diga exatamente qual e por quê.

Correções de bug devem, sempre que viável, incluir um teste que falhe antes da correção e passe depois.

## Interface e conteúdo

- Prefira componentes e padrões nativos da plataforma.
- Hierarquia, legibilidade e fluxo vêm antes de decoração.
- Não adicione borda decorativa ao onboarding.
- Quando o onboarding tiver arte principal, ela deve ser o único destaque material. O restante da
  composição deve apoiá-la.
- Não use travessão longo em textos de interface, documentação, comentários ou conteúdo exportado.
- Escreva rótulos e mensagens diretos, específicos e orientados à ação.
- Inclua estados de vazio, carregamento, erro, indisponibilidade e sucesso quando aplicáveis.
- Respeite acessibilidade, contraste, foco, teclado, tamanho de texto e redução de movimento.
- Evite animação gratuita. Movimento deve explicar mudança, orientar atenção ou confirmar ação.
- Não fixe dimensões que quebrem redimensionamento, localização ou conteúdo dinâmico.
- Garanta que fundos preencham o contêiner completo. Limites de largura devem afetar o conteúdo, não
  o fundo.
- Localize todo texto visível. Não misture texto de interface com prompts internos do produto.

## Dependências e ferramentas

- Use o gerenciador e o lockfile já adotados pelo projeto.
- Adicione dependência somente quando o benefício superar custo, superfície de ataque e manutenção.
- Scripts precisam funcionar em shell não interativo.
- Apps com interface gráfica podem não herdar o `PATH` do shell. Resolva executáveis explicitamente
  ou execute por um ambiente documentado.
- Ao iniciar processos, consuma stdout e stderr ou redirecione os streams. Um pipe não drenado pode
  bloquear o processo.
- Prefira portas configuráveis e recursos isolados para permitir tarefas e workspaces concorrentes.

## Documentação como memória

Atualize `PROJECT_CONTEXT.md` na mesma mudança quando:

- uma decisão arquitetural for tomada;
- um comando de setup, build, teste ou execução mudar;
- um gotcha não óbvio for descoberto;
- uma feature relevante for concluída ou removida;
- uma limitação ou requisito de plataforma mudar.

Edite a seção existente em vez de duplicar informações. Corrija fatos obsoletos.

Não transforme a memória do projeto em diário. Registre o estado atual, a razão de decisões e o que a
próxima pessoa precisa saber.

## Plataforma

- Projeto web: leia `platforms/WEB.md`.
- Projeto iOS ou macOS: leia `platforms/APPLE.md`.
- Projeto multiplataforma: leia ambos e documente em `PROJECT_CONTEXT.md` qual regra vale em cada
  camada.

As orientações de plataforma são condicionais. Não imponha ferramentas de uma plataforma à outra.

## Conductor

- Use `CONDUCTOR_PORT` para servidores locais quando disponível.
- Portas auxiliares podem usar a faixa reservada logo após `CONDUCTOR_PORT`.
- Use execução concorrente somente quando portas, banco, caches e serviços forem isoláveis.
- Use `.worktreeinclude` ou Files to copy para arquivos locais estáticos e gitignored.
- Use scripts de setup para instalar, gerar ou inicializar recursos por workspace.
- Configurações compartilhadas ficam em `.conductor/settings.toml`.
- Preferências locais do repositório ficam em `.conductor/settings.local.toml`.
- Mudanças compartilhadas de configuração do Conductor só passam a valer para o projeto depois de
  chegarem à branch padrão remota.

## Critério de conclusão

Antes de encerrar:

- o pedido foi atendido sem ampliar o escopo;
- o comportamento relevante foi verificado;
- testes e documentação necessários foram atualizados;
- o diff está limpo de segredos e artefatos acidentais;
- limitações e verificações pendentes foram informadas;
- a memória do projeto reflete qualquer aprendizado duradouro.
