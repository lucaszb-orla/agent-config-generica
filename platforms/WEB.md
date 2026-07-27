# Orientação para projetos web

Use este arquivo somente quando o projeto tiver uma interface ou serviço web.

## Projeto e execução

- Detecte framework, runtime e gerenciador pelo manifesto e lockfile. Não troque ferramentas sem
  necessidade explícita.
- Mantenha o servidor configurável por variável ou argumento. No Conductor, prefira
  `CONDUCTOR_PORT`.
- Não compartilhe porta, banco local, cache ou stack Docker entre workspaces concorrentes sem
  isolamento.
- Separe variáveis públicas das variáveis de servidor. Nunca envie segredos ao bundle do cliente.

## Interface

- Comece pelo fluxo e pela hierarquia, depois refine tipografia, cor e movimento.
- Implemente responsividade para conteúdo real, não apenas para larguras de referência.
- Use HTML semântico e controles nativos antes de simular comportamento com `div`.
- Garanta navegação por teclado, foco visível, nomes acessíveis e contraste adequado.
- Estados assíncronos não podem deslocar a interface de forma desnecessária.
- Evite páginas genéricas compostas apenas de cartões iguais. Use composição que reflita a prioridade
  do conteúdo.
- O onboarding não recebe borda decorativa. Se houver arte principal, ela é o único destaque
  material.

## Dados e rede

- Modele carregamento, vazio, erro, retry e dados parciais.
- Cancele ou ignore respostas obsoletas quando a interação puder disparar requisições concorrentes.
- Valide entrada no servidor, mesmo quando o cliente já valida.
- Defina timeouts e mensagens úteis para falhas externas.

## Verificação

- Rode testes unitários e de integração relacionados.
- Abra o fluxo em navegador real.
- Confira console, requisições, erros de hidratação e layout em viewport pequeno e grande.
- Quando relevante, meça Core Web Vitals e tamanho do bundle antes e depois.
