---
solution: Target
product: target
title: Casos de uso e apresentações do servidor MCP do Adobe Target
description: Explore casos de uso comuns e apresentações de prompt passo a passo para o servidor MCP do Adobe Target.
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
source-wordcount: '925'
ht-degree: 1%
---
# Casos de uso e apresentações do servidor MCP [!DNL Adobe Target] {#target-mcp-use-cases}

>[!BEGINSHADEBOX]

**Nesta página:** saiba quais tarefas o servidor MCP [!DNL Adobe Target] executa a partir de prompts em linguagem natural, com prompts de exemplo e as ferramentas que o assistente de IA usa.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>O servidor MCP [!DNL Adobe Target] está disponível para todos os clientes em **Beta Público**. Atualmente, ele tem suporte no **Claude Web**, **Claude Desktop**, **Claude Code**, **Cursor** e **ChatGPT**.

O servidor MCP [!DNL Adobe Target] lida com tarefas expressas como prompts em linguagem natural, desde pesquisas rápidas até análises e relatórios em várias etapas.

>[!IMPORTANT]
>
>O protocolo de contexto de modelo (MCP) é um padrão de código aberto emergente e pode apresentar riscos de segurança ou confiabilidade. As integrações do servidor Adobe MCP e a documentação relacionada são fornecidas &quot;no estado em que se encontram&quot;, sem garantias de nenhum tipo.
>
>Conectar clientes ou servidores MCP a produtos Adobe é uma configuração escolhida pelo cliente, e os clientes são responsáveis por avaliar a segurança e a adequação de qualquer integração MCP. O Adobe não é responsável por problemas resultantes de configuração incorreta, uso incorreto do MCP, vulnerabilidades em implementações de terceiros ou ações não intencionais executadas por meio de fluxos de trabalho habilitados para MCP.
>
>Para reduzir os riscos, a Adobe incentiva o teste de integrações em um ambiente de sandbox antes do uso produtivo e a análise e validação cuidadosas de todas as ações e respostas iniciadas pelo MCP antes de confirmar ou confiar nelas.

## Casos de uso {#mcp-use-cases}

Os seguintes prompts de exemplo abrangem as tarefas principais do servidor MCP [!DNL Adobe Target]:

| Meta | Exemplo de prompt |
|---|---|
| **Auditoria de status de experimento** | &quot;Quais testes A/B estão ativos atualmente na página inicial? Mostre-me o status, a alocação de tráfego e por quanto tempo cada um está em execução.&quot; |
| **Análise de desempenho** | &quot;Mostre-me todos os testes ativos que atingiram significância estatística — quais experiências estão ganhando?&quot; |
| **Análise de receita** | &quot;Obtenha o relatório de pedidos e receita da atividade AT4821 e resuma qual experiência está gerando mais receita por visitante.&quot; |
| **Relatórios do A4T** | &quot;Obtenha o relatório do A4T para meu teste de otimização de check-out e resuma os dados de conversão do lado do Analytics.&quot; |
| **Insights de atividade** | &quot;Obtenha insights sobre meu teste &#39;Banner de vendas de verão&#39; — como o desempenho se parece e há anomalias?&quot; |
| **Gerenciamento de público-alvo** | &quot;Lista todos os públicos-alvo direcionados a usuários móveis e mostra a quais atividades eles estão associados.&quot; |
| **Controle de qualidade e visualização** | &quot;Gere URLs de visualização de controle de qualidade para a atividade 12345 para que eu possa revisar todas as variantes antes de ativar.&quot; |
| **Auditoria de implementação** | &quot;Qual versão da at.js está configurada e quais tokens de resposta estão ativos no momento?&quot; |
| **Alterar auditoria** | &quot;Mostre-me todas as alterações feitas na atividade 98765 nos últimos 30 dias e quem as fez.&quot; |
| **Criar um teste A/B** | &quot;Crie um teste A/B chamado &#39;Teste de imagem de herói da página inicial&#39; com duas experiências: &#39;Controle&#39; e &#39;Variante&#39; direcionando a mbox de imagem de herói da página inicial.&quot; |
| **Criar uma oferta** | &quot;Crie uma oferta do HTML chamada &#39;Banner de Vendas de Verão&#39; com um banner promocional &#39;20% de desconto em todos os itens de verão&#39;.&quot; |
| **Criar uma audiência** | &quot;Crie um público-alvo chamado &#39;Visitantes móveis da Califórnia&#39; direcionado a usuários móveis na CA.&quot; |
| **Criar uma atividade de XT** | &quot;Crie uma atividade de Direcionamento de Experiência chamada &#39;Geo Personalization&#39; que mostra banners herói diferentes para visitantes de diferentes regiões.&quot; |
| **Agendar uma atividade** | &quot;Atualize a programação da atividade 12345 para iniciar em 1º de junho e terminar em 30 de junho.&quot; |
| **Ativar ou pausar** | &quot;Ative a atividade 12345&quot; ou &quot;Pause the Homepage Hero Test&quot;. |
| **Atualizar divisão de tráfego** | &quot;Altere a divisão de tráfego para a atividade 12345 para 70% de Controle e 30% de Variante A.&quot; |
| **Adicionar uma variante** | &quot;Adicione uma nova variante chamada &#39;Tema de feriado&#39; à atividade A/B 12345 usando a oferta 67890.&quot; |

<!-- | **Recommendations review** | "List all Recommendations criteria configured in this account and summarize the algorithm types in use." | -->

## Apresentação do caso de uso {#mcp-use-case-walkthroughs}

Cada apresentação fornece um prompt para uma tarefa comum e a ferramenta que o assistente de IA usa para concluí-la.

+++Criar um teste A/B

**Aviso:**
&quot;Crie um teste A/B chamado de &#39;Teste de imagem de herói de página inicial&#39; com duas experiências: &#39;Controle&#39; mostrando o herói atual e &#39;Variante&#39; mostrando uma nova imagem de herói com tema de verão. Direcione a mbox da página inicial.&quot;

O assistente de IA usa a ferramenta `create_ab_activity` para criar a atividade com a configuração descrita. A ferramenta retorna a ID da nova atividade e uma confirmação das experiências criadas.

+++

+++Verificar o desempenho de uma atividade

**Aviso:**
&quot;Mostrar as métricas de desempenho da minha atividade &#39;Otimização do Fluxo de Check-out&#39; dos últimos 30 dias.&quot;

O assistente de IA usa `get_ab_performance_report` ou `get_xt_performance_report`, dependendo do tipo de atividade, para recuperar as taxas de conversão, as contagens de visitantes e outras métricas para a janela de tempo especificada.

+++

+++Gerenciar ofertas

**Aviso:**
&quot;Crie uma oferta do HTML chamada &#39;Banner de Vendas de Verão&#39; com um banner promocional que diz &#39;20% de desconto em todos os itens de verão&#39;.&quot;

O assistente de IA usa a ferramenta `create_target_offer` para criar a oferta com o conteúdo HTML especificado e retorna uma confirmação com a ID da nova oferta.

+++

+++Criar um público

**Aviso:**
&quot;Crie um público-alvo chamado &#39;Visitantes móveis da Califórnia&#39; que segmente os usuários em dispositivos móveis localizados na Califórnia.&quot;

O assistente de IA usa a ferramenta `create_target_audience` com regras de direcionamento derivadas da descrição.

+++

+++Gerar links de visualização de QA

**Aviso:**
&quot;Gere URLs de visualização para a atividade 12345 para que eu possa testar cada experiência.&quot;

O assistente de IA usa a ferramenta `preview_activity` para gerar URLs clicáveis que ignoram o direcionamento do público-alvo para que cada experiência possa ser visualizada diretamente no navegador.

+++

+++Criar uma atividade de direcionamento de experiência

**Aviso:**
&quot;Crie uma atividade de Direcionamento de Experiência chamada &#39;Geo Personalization&#39; que mostra banners herói diferentes para visitantes de diferentes regiões.&quot;

O assistente de IA usa o `create_xt_activity` para criar a atividade, com um mapeamento de experiência baseado em público-alvo que segue as regiões descritas.

+++

+++Agendar uma atividade

**Aviso:**
&quot;Atualize a programação da atividade 12345 para iniciar em 1º de maio e terminar em 31 de maio.&quot;

O assistente de IA usa a ferramenta `update_activity_schedule` para aplicar as novas datas de início e término à atividade.

+++

## Recursos relacionados {#mcp-use-cases-related}

* [Visão geral](target-mcp.md)
* [Introdução](target-mcp-get-started.md)
* [Referência de ferramentas do servidor MCP](target-mcp-tools-reference.md)
* [Documentação do protocolo de contexto do modelo](https://modelcontextprotocol.io/introduction){target="_blank"}
* [Referência da API de administração [!DNL Adobe Target]](https://developers.adobe.com/target/administer/admin-api/){target="_blank"}

{{$include /help/_includes/do-not-localize/c-integrating-target-with-mac/ai-augmented-mcp-target-mcp-use-cases.md}}
