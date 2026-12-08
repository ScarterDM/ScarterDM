# TD-Magia — recursos e evolução

**Povos, poderes e uma extensão da sua alma.**

Desenvolvido por **ScarterDM**, exclusivamente para a **Trindade Craft**.

**Acervo atual:** 1.0.0-DEV.20 · **Canal:** DEV · **Página atualizada:** 07/12/2026.

Este resumo reúne funções existentes e melhorias documentadas. A data da página não transforma DEV em lançamento oficial.

## Correção DEV.20 — magias ofensivas

- Corrigida a leitura de regiões do WorldGuard: uma flag de combate não definida deixa de bloquear indevidamente Espinho Ancestral, Domínio das Raízes, Impacto e Destruição.
- Proibições explícitas continuam respeitadas. Recusas por proteção ocorrem antes da reserva de cargas e recarga.
- Orientações específicas para o Colosso e as Raízes substituem a mensagem genérica de alvo. Falhas na integração de proteção são diagnosticadas no console.
- Validação DEV.20: 94 testes unitários e 14 verificações no Paper com WorldGuard. O salto do Impacto teve trajetória controlada pelo teste; não houve avaliação gráfica Java/Bedrock.

## Raças e magia

- Fadas, Elfos e Colossos com atributos, magias e passivas configuráveis.
- Revisão das varinhas, descrições, livros raciais e organização dos menus.
- Asas texturizadas de fada para os pacotes Java e Bedrock, com ajustes de posição, proporção e animação.
- Revisões da levitação e do voo de fuga, da imobilização por raízes e das interações de carregar e arremessar.
- Anúncio global após uma mudança real de raça, sem repetir o aviso em login ou simples atualização dos dados.

## Guias e Ânimas

- Cada Guia é apresentado como uma Ânima: uma extensão da alma concedida pelos deuses para guiar e proteger o jogador.
- Coleção e administração de Guias, espécies e alimentação em português, com preservação dos nomes personalizados.
- Guardião com menu próprio, cerimônia de concessão, limite de aproximação e integração com raças, artefatos e passes VIP.
- Nome Guia/Guias configurável diretamente no baú administrativo; guardiões com flutuação, partículas e renomeação.
- Inventário persistente e equipamentos integrados ao sistema nativo: equipar e recuperar itens pelo menu, abaixo dos ícones ilustrativos.
- Bloqueio da transferência de equipamentos por clique direto, mantendo a alimentação compatível.
- Funções de combate, montaria e coleta, com montagem nativa e explicações das condições de uso.
- Conexão psíquica com o Guia, partículas e som para observadores próximos.
- Relíquias com sorteio, emissão em quantidade, validade e apresentação de destinos possíveis.
- Conferência do resgate racial pelo animal realmente registrado; correção de vínculos inconsistentes e prazo de 24 horas após libertação.
- Rompimento confirmado com efeito sonoro e mensagens diferentes para o proprietário e os demais jogadores.

## Qualidade e continuidade

- Verificações de persistência de itens, conservação de equipamentos, concessões e comportamento após reinício.
- Na entrega DEV.19 foram registrados 91 testes unitários e 59 verificações de integração no Paper; isso não equivale a uma homologação gráfica de todos os clientes.

## Disponibilidade e continuidade

A disponibilidade no servidor depende da versão instalada, da configuração e das integrações. Menus e efeitos podem variar entre clientes Java e Bedrock; testes de protocolo não substituem a conferência visual no jogo. As evoluções ainda em DEV aguardam aprovação específica para serem chamadas de OFICIAL.

**Sem downloads públicos de plugins.** Os códigos, executáveis e dados do servidor não acompanham esta apresentação.

**Interessado em um projeto para o seu servidor?** Procure ScarterDM pelos canais oficiais da comunidade para conversar sobre um orçamento personalizado.

[Apresentação do plugin](README.md) · [Todos os plugins](../../ATUALIZACOES-TD.md)
