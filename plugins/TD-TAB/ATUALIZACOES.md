# TD-TAB — recursos e evolução

**A identidade visual e as informações do seu personagem.**

Desenvolvido por **ScarterDM**, exclusivamente para a **Trindade Craft**.

**Acervo atual:** 1.0.0-DEV.24 · **Canal:** DEV · **Página atualizada:** 13/12/2026.

Este resumo reúne funções existentes e melhorias documentadas. A data da página não transforma DEV em lançamento oficial.

## DEV.24 — Guias e identificação sobre a cabeça

- Exclusão de Guias do holograma adicional de vida por identificação na API de pets, preservando a apresentação própria do Guia.
- Ajuste de identificação Bedrock quando o protocolo não é informado pelo tradutor de versões.
- Recuperação da equipe que oculta o nome nativo, evitando sobreposição com a interface personalizada, e cache de cores por identidade lógica da equipe.
- Os recursos de Galeria/Cinema existentes foram preservados nesta correção.

Validação desta entrega conjunta: 64 testes unitários e 35 verificações integradas no Paper. Sem teste visual em dispositivo Bedrock nem reinício acionado na hospedagem de produção.


## Identidade de jogadores

- Evolução dos scoreboards e da recuperação após morte, respawn ou devolução de uma tela vazia por outro sistema.
- Informações integradas de raça, família, clã e demais sistemas de identidade, conforme as configurações habilitadas.
- Cabeças com prioridade para a skin salva e atlas próprios para contextos Java e Bedrock.
- Alertas de atendimento para o Poder Moderador e exclusão de NPCs e Guias reconhecidos das barras de vida de mobs.

## Hologramas administrados no jogo

- Módulo de hologramas com edição de texto, formatação e placeholders.
- Páginas, intervalo de troca, indicador de progresso e linhas de itens ou blocos.
- Controle de distância, visão através de paredes e acesso por cargo ou grupo.
- Listagem, busca por mundo ou proximidade, clonagem, exclusão, teleporte e reposicionamento.
- API para outros plugins criarem e manterem suas próprias apresentações.

## Disponibilidade e continuidade

A disponibilidade no servidor depende da versão instalada, da configuração e das integrações. Menus e efeitos podem variar entre clientes Java e Bedrock; testes de protocolo não substituem a conferência visual no jogo. As evoluções ainda em DEV aguardam aprovação específica para serem chamadas de OFICIAL.

**Sem downloads públicos de plugins.** Os códigos, executáveis e dados do servidor não acompanham esta apresentação.

**Interessado em um projeto para o seu servidor?** Procure ScarterDM pelos canais oficiais da comunidade para conversar sobre um orçamento personalizado.

[Apresentação do plugin](README.md) · [Todos os plugins](../../ATUALIZACOES-TD.md)
