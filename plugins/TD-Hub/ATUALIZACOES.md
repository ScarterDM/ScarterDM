# TD-HUB — recursos e evolução

**A porta de entrada para viver a Trindade.**

Desenvolvido por **ScarterDM**, exclusivamente para a **Trindade Craft**.

**Acervo atual:** 2.0.0-DEV.13 · **Canal:** DEV · **Página atualizada:** 13/12/2026.

Este resumo reúne funções existentes e melhorias documentadas. A data da página não transforma DEV em lançamento oficial.

## DEV.13 — fiscalização, interface e reinício

- Fiscalização administrativa de placas, alterações em livros e nomes dados a itens na bigorna, sem avisos por simples prévia.
- Lista de plugins com apresentação em linha e detalhes interativos nos nomes TD.
- Editor de menu com adição de itens/comandos, edição, remoção e restauração, respeitando permissões do jogador.
- Retorno do raio visual nativo sem dano nos teleportes do TD-HUB, preservando as preferências de desativação.
- Reinício completo com aviso de um minuto, marcos de trinta e dez segundos, títulos, bossbar prioritária e cancelamento. O retorno do processo exige API do painel ou script de reinício configurado.

Validação desta entrega conjunta: 64 testes unitários e 35 verificações integradas no Paper. Sem teste visual em dispositivo Bedrock nem reinício acionado na hospedagem de produção.


## Menu do jogador e acolhimento

- Editor administrativo do menu global: reorganização de itens, nomes, ícones, descrições e submenus.
- Atalhos integrados para Raças e Magias, Guias e outros menus registrados pelos plugins.
- Fluxos de cadastro ligados ao login e alternativas de interface para diferentes clientes.
- API de extensões para acrescentar funções ao menu sem substituir o restante da interface.

## Utilidades e administração

- Lista de jogadores autenticados, histórico do dia, quantidade de acessos, tempo de jogo e tempo AFK.
- Avisos de entrada somente após a autenticação e título de carregamento em teleportes relevantes.
- Controle de horário e clima por comandos administrativos, com transição suave do horário.
- Liberação administrativa de comandos específicos com concessão das permissões correspondentes, sem dar OP.
- Remoção do RTP próprio do HUB e revisão dos efeitos de teleporte para tratar Java e Bedrock de forma distinta.

## Disponibilidade e continuidade

A disponibilidade no servidor depende da versão instalada, da configuração e das integrações. Menus e efeitos podem variar entre clientes Java e Bedrock; testes de protocolo não substituem a conferência visual no jogo. As evoluções ainda em DEV aguardam aprovação específica para serem chamadas de OFICIAL.

**Sem downloads públicos de plugins.** Os códigos, executáveis e dados do servidor não acompanham esta apresentação.

**Interessado em um projeto para o seu servidor?** Procure ScarterDM pelos canais oficiais da comunidade para conversar sobre um orçamento personalizado.

[Apresentação do plugin](README.md) · [Todos os plugins](../../ATUALIZACOES-TD.md)
