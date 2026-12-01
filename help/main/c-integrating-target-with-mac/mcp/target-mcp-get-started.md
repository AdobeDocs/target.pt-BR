---
solution: Target
product: target
title: Introdução ao servidor MCP do Adobe Target
description: Saiba como conectar o servidor MCP do Adobe Target a um assistente de IA, incluindo pré-requisitos, configuração de cliente e solução de problemas.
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
source-wordcount: '771'
ht-degree: 0%
---
# Introdução ao servidor MCP [!DNL Adobe Target] {#target-mcp-get-started}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como conectar o servidor MCP [!DNL Adobe Target] a um assistente de IA, verificar a conexão e resolver problemas comuns de conexão.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>O servidor MCP [!DNL Adobe Target] está disponível para todos os clientes em **Beta Público**. Atualmente, ele tem suporte no **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**.

A conexão do servidor MCP [!DNL Adobe Target] a um assistente de IA disponibiliza as ferramentas [!DNL Target] nesse assistente, para que atividades, públicos e ofertas possam ser inspecionados e gerenciados por meio de prompts.

>[!IMPORTANT]
>
>O protocolo de contexto de modelo (MCP) é um padrão de código aberto emergente e pode apresentar riscos de segurança ou confiabilidade. As integrações do servidor Adobe MCP e a documentação relacionada são fornecidas &quot;no estado em que se encontram&quot;, sem garantias de nenhum tipo.
>
>Conectar clientes ou servidores MCP a produtos Adobe é uma configuração escolhida pelo cliente, e os clientes são responsáveis por avaliar a segurança e a adequação de qualquer integração MCP. O Adobe não é responsável por problemas resultantes de configuração incorreta, uso incorreto do MCP, vulnerabilidades em implementações de terceiros ou ações não intencionais executadas por meio de fluxos de trabalho habilitados para MCP.
>
>Para reduzir os riscos, a Adobe incentiva o teste de integrações em um ambiente de sandbox antes do uso produtivo e a análise e validação cuidadosas de todas as ações e respostas iniciadas pelo MCP antes de confirmar ou confiar nelas.

## Pré-requisitos {#mcp-prerequisites}

As seguintes condições devem ser atendidas antes que o servidor MCP [!DNL Adobe Target] seja conectado a um cliente MCP:

* Uma licença [!DNL Adobe Target] ativa (assinatura da Adobe Experience Cloud) com uma organização da Adobe Experience Platform.
* Um aplicativo compatível com MCP (atualmente Claude Web, Claude Desktop, Claude Code, Cursor ou ChatGPT).
* [!DNL Adobe Target] permissões configuradas no Adobe Admin Console. A função necessária depende das operações a serem executadas:
  * Função de **Observador** ou superior: acesso a todas as ferramentas somente leitura (inspecionar, relatório, auditoria)
  * Função do **Editor** ou superior: acesso às ferramentas de leitura e de gravação (criar, atualizar)
  * Função do **Aprovador**: acesso a todas as ferramentas, incluindo ativação e desativação

## Conectar o servidor MCP [!DNL Adobe Target] {#mcp-connect}

Cada cliente MCP registra o servidor com o mesmo URL e o primeiro uso de uma ferramenta conclui a autenticação.

>[!NOTE]
>
>O servidor MCP [!DNL Adobe Target] usa OAuth 2.0 para autenticação. Na primeira utilização de uma ferramenta MCP [!DNL Target], o navegador redireciona para a Adobe Experience Cloud para fazer logon, selecionar a organização e conceder as permissões solicitadas. Nenhuma credencial estática é necessária.

**Para se conectar a partir do Claude Desktop ou do Claude Web:**

1. Abra as definições do cliente MCP e adicione um servidor MCP.
1. Digite a URL do servidor: `https://targetmcp.adobe.io/mcp`
1. Quando solicitado, conclua o logon do Adobe IMS OAuth com as credenciais da Adobe Experience Cloud.
1. Após a autenticação, todas as ferramentas estarão disponíveis. Para verificar a conexão, tente o prompt &quot;Listar todas as atividades ativas do Target&quot;.

**Para se conectar a partir do Código Claude:**

Adicione o seguinte à configuração MCP do código Claude:

```json
{
  "mcpServers": {
    "adobe-target": {
      "url": "https://targetmcp.adobe.io/mcp"
    }
  }
}
```

Na primeira utilização, complete o fluxo do navegador OAuth quando solicitado.

**Para se conectar a partir do Cursor:**

1. Abra **Cursor** e navegue até **Configurações** > **MCP** > **Adicionar novo servidor MCP global**.
1. Adicione a seguinte configuração:

   ```json
   {
     "mcpServers": {
       "target": {
         "type": "streamable-http",
         "url": "https://targetmcp.adobe.io/mcp"
       }
     }
   }
   ```

1. Salve a configuração. O servidor MCP [!DNL Target] aparece entre os servidores MCP disponíveis.

## Solução de problemas {#mcp-troubleshooting}

+++O fluxo do OAuth falha ou redireciona incorretamente

1. Faça logout da Adobe Experience Cloud completamente.
1. Limpe os cookies do navegador para os domínios adobe.com.
1. Tente novamente o fluxo de autenticação.
1. Selecione a organização correta quando solicitado.
+++

+++Atividades ou dados da organização errada aparecem

1. Faça logout da Adobe Experience Cloud completamente.
1. Desconecte e reconecte o servidor MCP nas configurações do cliente.
1. Selecione a organização correta cuidadosamente durante a reautenticação.
+++

+++Uma ferramenta retorna uma mensagem de erro

1. Verifique se o usuário tem a função [!DNL Adobe Target] necessária para a operação (consulte [Pré-requisitos](#mcp-prerequisites)). As ferramentas somente leitura exigem o Observador ou superior, as ferramentas de gravação exigem o Editor ou superior e a ativação e desativação exigem o Aprovador.
1. Verifique se os recursos referenciados (atividades, ofertas, públicos) existem na organização.
1. Confirme se as IDs de atividade e outros identificadores estão corretos.
+++

+++Não é possível conectar-se ao servidor MCP

1. Verifique a conexão com a Internet.
1. Verifique se o URL do servidor MCP foi inserido corretamente na configuração do cliente.
1. Remova o servidor e adicione-o novamente nas configurações do cliente MCP.
+++

## Segurança e permissões {#mcp-security}

O servidor MCP [!DNL Adobe Target] só pode acessar os dados que a conta de usuário do Adobe tem permissão para exibir ou modificar. Todas as operações respeitam as atribuições de função e as permissões de espaço de trabalho de [!DNL Target] desse usuário.

O servidor solicita os seguintes escopos OAuth:

* `AdobeID`: identidade básica do Adobe
* `openid`: Autenticação OpenID Connect
* `additional_info.projectedProductContext`: descoberta de locatário
* `read_organizations`: operações no nível da organização
* `additional_info.roles`: controle de acesso baseado em função

Os tokens OAuth são validados em relação ao Adobe IMS em cada solicitação e não são armazenados persistentemente pelo servidor MCP. Todas as comunicações usam HTTPS.

## Recursos relacionados {#mcp-get-started-related}

* [Visão geral](target-mcp.md)
* [Casos de uso e apresentações](target-mcp-use-cases.md)
* [Referência de ferramentas do servidor MCP](target-mcp-tools-reference.md)
* [Documentação do protocolo de contexto do modelo](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Referência da API de administração [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-get-started.md}}
