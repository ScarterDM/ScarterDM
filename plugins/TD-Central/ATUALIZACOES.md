# TD-Central — recursos e evolução

**O núcleo que conecta a experiência Trindade.**

Desenvolvido por **ScarterDM**, exclusivamente para a **Trindade Craft**.

**Acervo atual:** 1.0.0-DEV.15 · **Canal:** DEV · **Página atualizada:** 14/12/2026.

A DEV.15 atualiza a identificação dos pacotes de recursos para Java 26.4 e preserva a seleção de pacotes para clientes antigos. A validação visual continua pendente.

Este resumo reúne funções existentes e melhorias documentadas. A data da página não transforma DEV em lançamento oficial.

## Pacotes de recursos com recuperação assistida

- Recuperação do serviço de pacote Java no início do servidor e no reload próprio, com trabalho em segundo plano.
- Validação separada de porta, TLS, ZIP e acesso público, com diagnóstico de DNS e orientação no console e no menu.
- Reutilização do serviço quando nada mudou e tentativa de preservar o último serviço funcional quando uma alteração falha.
- Atualização do endereço usado nos envios e reenvios sem forçar a reaplicação de um pacote já aceito.
- Tentativas limitadas às portas configuradas ou autorizadas; a publicação de rede continua dependendo da hospedagem.

## Integrações e portal

- Centralização dos recursos visuais e dos serviços compartilhados da família TD.
- Evolução do portal com ativação por PIN, sessões, avisos de acesso e mecanismos de privacidade.
- Comunicação entre sistemas de cargos, gabinete, perfis e serviços externos, com autorização e registros das operações.

## Disponibilidade e continuidade

A disponibilidade no servidor depende da versão instalada, da configuração e das integrações. Menus e efeitos podem variar entre clientes Java e Bedrock; testes de protocolo não substituem a conferência visual no jogo. As evoluções ainda em DEV aguardam aprovação específica para serem chamadas de OFICIAL.

**Sem downloads públicos de plugins.** Os códigos, executáveis e dados do servidor não acompanham esta apresentação.

**Interessado em um projeto para o seu servidor?** Procure ScarterDM pelos canais oficiais da comunidade para conversar sobre um orçamento personalizado.

[Apresentação do plugin](README.md) · [Todos os plugins](../../ATUALIZACOES-TD.md)
