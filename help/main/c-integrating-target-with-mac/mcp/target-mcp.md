---
solution: Target
product: target
title: Visão geral do servidor Adobe Target MCP
description: Saiba o que é o servidor MCP do Adobe Target, o que ele pode fazer e como ele se conecta ao Target a um assistente de IA.
feature: Integrations
topic: Experimentation, Personalization, Artificial Intelligence
role: User, Developer
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: f7c7de77-382f-4f48-8b36-61a170f06d3d
    internal-label: Integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: c5ad6ba3da0333592c2fe703780c543ba01aaf84
workflow-type: tm+mt
source-wordcount: '1057'
ht-degree: 0%
---
# [!DNL Adobe Target] servidor MCP {#target-mcp}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba o que é o servidor MCP [!DNL Adobe Target], o que ele pode fazer e como ele se conecta [!DNL Target] a um assistente de IA.

>[!ENDSHADEBOX]

A integração do MCP [!DNL Adobe Target] fornece ao assistente de IA acesso direto a testes A/B e atividades de personalização para inspecioná-los, analisá-los e gerenciá-los. Os dados de experimentação e personalização do [!DNL Target] ficam disponíveis por meio de fluxos de trabalho em linguagem simples: auditar o portfólio de experimentos, revisar relatórios de desempenho, explorar públicos e ofertas, criar atividades e fazer atualizações, sem navegar pela interface do usuário ou gravar chamadas de API.

>[!AVAILABILITY]
>
>O servidor MCP [!DNL Adobe Target] é atualmente suportado no **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**. O suporte para outros aplicativos compatíveis com MCP será adicionado em versões futuras.

## O que é o protocolo de contexto de modelo? {#mcp-overview}

As equipes de marketing e otimização dependem cada vez mais de aplicativos de bate-papo e ferramentas de desenvolvedor, como Anthropic Claude, OpenAI ChatGPT, Cursor e Microsoft Copilot Studio, para seu trabalho diário. Esses aplicativos oferecem suporte ao **Protocolo de Contexto de Modelo (MCP)**, um padrão aberto que permite que os aplicativos exponham ferramentas de back-end a grandes modelos de idioma (LLMs) de maneira uniforme.

O [!DNL Adobe Target] fornece um servidor MCP que disponibiliza operações de experimentação e personalização em qualquer aplicativo compatível com MCP. [!DNL Adobe Target] atua como a camada de decisão e execução, e o assistente de IA lida com o raciocínio e a explicação. As equipes então atingem insights de otimização sem navegar por várias telas de produtos ou gravar consultas na API REST [!DNL Adobe Target].

>[!IMPORTANT]
>
>O protocolo de contexto de modelo (MCP) é um padrão de código aberto emergente e pode apresentar riscos de segurança ou confiabilidade. As integrações do servidor Adobe MCP e a documentação relacionada são fornecidas &quot;no estado em que se encontram&quot;, sem garantias de nenhum tipo.
>
>Conectar clientes ou servidores MCP a produtos Adobe é uma configuração escolhida pelo cliente, e os clientes são responsáveis por avaliar a segurança e a adequação de qualquer integração MCP. O Adobe não é responsável por problemas resultantes de configuração incorreta, uso incorreto do MCP, vulnerabilidades em implementações de terceiros ou ações não intencionais executadas por meio de fluxos de trabalho habilitados para MCP.
>
>Para reduzir os riscos, a Adobe incentiva o teste de integrações em um ambiente de sandbox antes do uso produtivo e a análise e validação cuidadosas de todas as ações e respostas iniciadas pelo MCP antes de confirmar ou confiar nelas.

## Principais recursos {#mcp-capabilities}

O servidor MCP [!DNL Adobe Target] fornece acesso de leitura e gravação a atividades, públicos, ofertas e à configuração de implementação. A integração oferece suporte às seguintes tarefas:

* **Inspecionar e auditar experimentos**: obtenha os links de status, desempenho, histórico de alterações e visualização de QA de qualquer atividade sem navegar pela interface do usuário.
* **Analisar resultados**: recuperar relatórios de desempenho, receita e A4T para atividades A/B, XT, AP e de Direcionamento automático.
* **Explorar atividades**: listar, inspecionar e analisar atividades A/B e XT.
* **Criar e atualizar atividades**: criar atividades A/B e de Direcionamento de experiência, atualizar configurações, gerenciar divisões de tráfego, adicionar ou remover variantes e controlar o estado da atividade (ativar, pausar, desativar).
* **Explorar e gerenciar públicos-alvo e ofertas**: listar, inspecionar, criar e atualizar públicos-alvo, ofertas do HTML e ofertas JSON.
* **Gerenciar Recomendações**: listar, inspecionar, criar e atualizar critérios, coleções, designs, promoções e exclusões, além de pesquisar o catálogo de produtos. Isso requer um direito [!DNL Target Premium].
* **Auditoria da implementação**: revise as configurações da at.js, os tokens de resposta e o histórico de revisão de cada entidade.

O servidor MCP [!DNL Adobe Target] expõe 62 ferramentas em 11 categorias, desde a criação e a geração de relatórios de atividades até o gerenciamento de público-alvo, visualizações de controle de qualidade e configuração do Recommendations. Para obter a referência completa do parâmetro, consulte [Referência de ferramentas do servidor MCP](target-mcp-tools-reference.md).

Para obter exemplos de tarefas com o servidor MCP [!DNL Adobe Target], incluindo apresentações passo a passo de prompt, consulte [Casos de uso e apresentações](target-mcp-use-cases.md).

Para a conexão do servidor MCP [!DNL Adobe Target] a um assistente de IA, incluindo pré-requisitos, configuração específica do cliente e solução de problemas, consulte [Introdução](target-mcp-get-started.md).

## Perguntas frequentes {#mcp-faq}

+++Quais clientes MCP são compatíveis?

O servidor MCP [!DNL Adobe Target] está disponível atualmente para **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**. O suporte para aplicativos adicionais compatíveis com MCP poderá ser adicionado em versões futuras.
+++

+++Quais objetos [!DNL Adobe Target] estão disponíveis por meio do MCP?

O servidor MCP dá acesso a atividades (A/B, XT, AP), públicos-alvo, ofertas, propriedades, mboxes, tokens de resposta, à configuração do at.js, aos relatórios do A4T, ao histórico de revisão das entidades e à configuração do Recommendations (critérios, coleções, designs, promoções, exclusões e pesquisa no catálogo). Suas 62 ferramentas abrangem operações de leitura e gravação. As ferramentas do Recommendations exigem um direito [!DNL Target Premium] e não estão disponíveis em outras contas.
+++

+++O servidor MCP pode criar ou modificar atividades?

Sim. O servidor MCP é compatível com operações de gravação, incluindo a criação de atividades A/B e de Direcionamento de experiência, atualização de configurações de atividade, gerenciamento de divisões de tráfego, adição ou remoção de variantes e ativação, pausa e desativação de atividades. As operações de gravação exigem a função Editor ou superior, e a ativação e desativação exigem a função Aprovador.
+++

+++O acesso de desenvolvedor é necessário para usar o servidor MCP?

Não. O servidor MCP foi projetado para personas técnicas e de marketing. Os profissionais de marketing interagem com ele por meio de prompts de linguagem natural em qualquer cliente MCP suportado, e os desenvolvedores podem usá-lo em ferramentas como o Claude Code ou o Cursor.
+++

+++Os dados [!DNL Adobe Target] são enviados ao provedor do cliente MCP?

Quando um prompt é enviado, o cliente MCP pode enviar o contexto relevante, incluindo os dados [!DNL Adobe Target] retornados pelo servidor MCP, ao seu modelo para processamento. Analise as políticas de privacidade e manuseio de dados do provedor de cliente MCP antes de se conectar aos dados de produção. A manipulação de dados do Adobe é regida pela [Política de Privacidade da Adobe](https://www.adobe.com/br/privacy.html) e pelos [Termos de Proteção de Dados](https://www.adobe.com/go/dpt-ww).
+++

+++As operações de gravação podem causar alterações não intencionais em atividades ativas?

As ferramentas de gravação incluem anotações de segurança e portas de confirmação, de modo que nenhuma ação de alteração de estado é executada sem uma confirmação explícita do usuário. A Adobe recomenda testar as integrações em um ambiente de sandbox antes de usar ferramentas de gravação em produção e revisar cuidadosamente todas as ações iniciadas pelo MCP antes de confirmá-las.
+++

+++Quais permissões são necessárias em [!DNL Adobe Target]?

A função de **Observador** ou superior concede acesso a todas as ferramentas somente leitura. A função de **Editor** ou superior é necessária para as ferramentas de gravação (criar, atualizar). A função de **Aprovador** é necessária para as ferramentas de alteração de estado (ativar, desativar). Em caso de dúvida sobre o nível de acesso atual, contate o administrador [!DNL Adobe Target].
+++

+++O servidor MCP pode funcionar em várias organizações ou propriedades do Target?

O servidor MCP limita as operações para a organização associada às credenciais autenticadas do Adobe IMS. Com acesso a várias propriedades dentro dessa organização, a ferramenta `list_target_properties` as lista, e as solicitações a seguir podem ser filtradas por propriedade.
+++

## Recursos relacionados {#mcp-related}

* [Introdução](target-mcp-get-started.md)
* [Casos de uso e apresentações](target-mcp-use-cases.md)
* [Referência de ferramentas do servidor MCP](target-mcp-tools-reference.md)
* [Documentação do protocolo de contexto do modelo](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Referência da API de administração [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}
* [Documentação do cursor](https://docs.cursor.com/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp.md}}
