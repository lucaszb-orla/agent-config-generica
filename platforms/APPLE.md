# Orientação para iOS e macOS

Use este arquivo somente quando o projeto tiver app para uma plataforma Apple.

## Projeto e build

- Prefira Swift, SwiftUI e APIs nativas quando atenderem ao requisito.
- Registre deployment target, versões de Xcode e Swift e destinos em `PROJECT_CONTEXT.md`.
- Se o projeto for gerado por XcodeGen, Tuist ou outra ferramenta, altere a definição e regenere o
  `.xcodeproj`. Não trate o arquivo gerado como fonte de verdade.
- Descubra `BUILT_PRODUCTS_DIR` por `xcodebuild -showBuildSettings`. Não escolha um DerivedData antigo
  por glob ou ordem alfabética.
- Mantenha assinatura estável em fluxos que usam permissões do sistema. Mudanças de identidade podem
  reiniciar autorizações TCC.
- Não fixe IDs de time, bundle IDs ou entitlements na configuração genérica. Eles pertencem ao
  contexto do projeto.

## Interface Apple

- Siga os padrões da plataforma alvo. iOS e macOS não têm exatamente a mesma navegação ou densidade.
- Use controles, materiais, atalhos, menus e comportamentos nativos antes de criar equivalentes
  customizados.
- Suporte Dynamic Type quando aplicável, VoiceOver, teclado, foco e Reduzir Movimento.
- Em views redimensionáveis, limite o conteúdo interno, não o fundo da janela.
- Layers customizadas precisam atualizar o frame durante layout.
- O onboarding não recebe borda decorativa. Se houver arte principal, ela é o único destaque
  material.

## Localização

- Prefira String Catalogs para projetos modernos.
- Textos que passam por uma variável `String` podem exigir `String(localized:)` no ponto do literal.
- Não fixe `Locale` na árvore da interface, pois isso pode impedir que o idioma do sistema escolha as
  traduções.
- Diferencie texto visível, texto persistido e prompts internos. Documente quais devem ser
  localizados.
- Em projetos gerados, confirme que a emissão de dados de localização está habilitada.
- A extração por linha de comando pode exigir sincronização explícita com `xcstringstool`.

## Concorrência e processos

- Cancelamento de `Task` é cooperativo. Não assuma que cancelar interrompe imediatamente uma API
  bloqueada.
- Um task group aguarda seus filhos ao sair do escopo. Não use esse padrão como timeout quando o
  trabalho perdedor puder nunca retornar.
- Ao executar `Process`, drene ou redirecione stdout e stderr para evitar bloqueio por buffer cheio.
- Apps GUI não herdam necessariamente o `PATH` do shell. Resolva ferramentas externas de forma
  explícita e mostre ao usuário quando uma automação externa estiver rodando.

## Permissões e dados

- Solicite permissões no contexto de uma ação compreensível do usuário.
- Separe permissões essenciais de integrações opcionais.
- Reavalie autorizações nos momentos documentados pela API e ofereça caminho para Ajustes quando
  necessário.
- Documente onde os dados ficam, se saem do dispositivo e por quanto tempo são mantidos.

## Verificação

- Rode `xcodebuild` na plataforma e configuração afetadas.
- Rode os testes relacionados.
- Confira assinatura, entitlements e mensagens de uso quando permissões mudarem.
- Valide localização, redimensionamento, modo escuro, acessibilidade e Reduzir Movimento quando a
  interface for alterada.
