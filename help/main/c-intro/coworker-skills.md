---
keywords: Adobe Target;Colaborador;IA;habilidades;experimentação;Recommendations
title: Habilidades de colega de trabalho para o Adobe Target
description: Saiba mais sobre as habilidades de colaborador disponíveis para o Adobe Target, incluindo descoberta de atividades, criação de testes, análise, composição de público-alvo e solução de problemas do Recommendations.
feature: Overview
role: User
level: Beginner, Intermediate
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
source-git-commit: becb999cbae913fa02a5dc3b72e7fc3a8306f049
workflow-type: tm+mt
source-wordcount: '848'
ht-degree: 2%
---

# Habilidades de colega de trabalho para o Adobe Target {#coworker-skills}

>[!BEGINSHADEBOX]

**Nesta página:** descubra as habilidades de Colaborador disponíveis para o Adobe Target, incluindo habilidades para explorar atividades e públicos, criar e configurar testes, analisar desempenho, compor públicos e gerenciar Recomendações.

>[!ENDSHADEBOX]

As habilidades de colegas de trabalho ajudam os profissionais da Adobe Target a usar linguagem natural para explorar seus programas de teste e personalização, criar e configurar atividades, analisar resultados e resolver problemas de entrega. No Chat do colaborador, descreva a tarefa e revise as recomendações, a configuração ou a análise retornadas antes de tomar uma ação.

As ferramentas de MCP e o Colaborador do [!DNL Adobe Target] são documentadas separadamente e fornecem diferentes recursos:

* [MCP de Destino](/help/main/c-integrating-target-with-mac/mcp/target-mcp-tools-reference.md) documenta as ferramentas individuais expostas pelo servidor MCP direto, incluindo seus tipos de atividades, parâmetros, permissões e escopo de leitura ou gravação com suporte.
* O [Colaborador](https://experienceleague.adobe.com/pt-br/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/use-cases/overview#target-activities-and-audiences) fornece uma camada de orquestração separada em linguagem natural que pode combinar recursos e aplicar fluxos de trabalho adicionais.

A tabela a seguir é uma comparação de alto nível de recursos relacionados.

| Recurso | MCP de destino | Coworker |
|---|---|---|
| Listar experimentos em execução, públicos-alvo, ofertas ou itens alterados recentemente | Sim | Sim |
| Criar uma atividade de Automated Personalization | Não | Não |
| Criar um público do Target | Sim | Sim |
| Crie uma atividade do VEC do Target, uma atividade de Direcionamento de experiência ou um teste A/B | Sim | Sim |
| Criar uma atividade do Target Recommendations | Sim | Sim |
| Criar uma oferta HTML ou JSON no Target | Sim | Sim |
| Encontre um elemento de página descrito em linguagem simples e visualize uma alteração antes de salvar | Não | Sim |
| Usar um fragmento de conteúdo do AEM em uma atividade do Target | Não | Sim |
| Recomende o que está funcionando e o que testar a seguir | Nenhum aviso ou aviso genérico | Sim |

## Plug-in do Target {#target-plugin}

As seguintes habilidades estão disponíveis no plug-in **Target**.

| Habilidade | O que faz | Exemplo de prompts |
|---|---|---|
| **Procurar Entidades de Destino** | Fornece descoberta, inspeção e contagem somente leitura de entidades do Target, incluindo atividades, públicos, ofertas e configurações relacionadas. | &quot;Listar minhas atividades ativas.&quot;<br>&quot;Quantas atividades estão em execução no momento?&quot;<br>&quot;Mostrar os públicos-alvo e as ofertas usadas por esta atividade.&quot; |
| **Veredito da Atividade de Destino** | Determina se uma atividade está pronta para ser enviada, deve aguardar mais dados, deve parar ou precisa de uma correção, usando cálculos de significância e verificações de configuração. | &quot;Devo enviar este teste?&quot;<br>&quot;Esta atividade está pronta para ser interrompida?&quot;<br>&quot;A configuração da atividade atual tem algum problema?&quot; |
| **Gerenciar Entidades de Destino** | Cria e configura atividades e ofertas, gera URLs de controle de qualidade e cria ou otimiza conteúdo de oferta. | &quot;Crie um teste A/B para a página inicial.&quot;<br>&quot;Crie uma oferta para a experiência de visitante recorrente.&quot;<br>&quot;Gere uma URL de controle de qualidade para esta atividade.&quot; |
| **Target Visual Experience Composer** | Cria e edita atividades do Visual Experience Composer e seus públicos-alvo de entrega de página, com visualizações antes e depois. | &quot;Crie um teste A/B do VEC para a página inicial.&quot;<br>&quot;Edite o título principal na minha atividade do VEC.&quot;<br>&quot;Crie um público-alvo de entrega de página para esta atividade do VEC.&quot; |
| **Página de destino** | Lê uma página da Web, localiza os elementos descritos e planeja alterações com uma visualização antes e depois e com sua aprovação antes de salvar. | &quot;O que há em `<URL>`?&quot;<br>&quot;Localizar a CTA da página inicial principal.&quot;<br>&quot;Alterar o texto herói do CTA para Comprar Verão.&quot; |
| **Configurar Atividade De Destino** | Os guias concluem a criação de atividades do A/B, de Direcionamento de experiência ou do Visual Experience Composer, incluindo pré-requisitos, agendamento, controle de qualidade e ativação. | &quot;Ajude-me a criar meu primeiro teste.&quot;<br>&quot;O que preciso antes de criar uma atividade de Direcionamento de Experiência?&quot;<br>&quot;Oriente-me no agendamento, no controle de qualidade e na ativação desta atividade.&quot; |
| **Inteligência do Destino** | Auditorias Programas do Target para riscos, colisões, erros de configuração, problemas de higiene e vitórias rápidas. | &quot;Auditoria de minhas atividades do Target.&quot;<br>&quot;Encontrar colisões ou riscos de configuração em minhas atividades.&quot;<br>&quot;Quais ganhos rápidos podem melhorar a higiene do meu programa do Target?&quot; |
| **Estratégia de destino** | Analisa dados históricos do Target para obter padrões vencedores e recomenda testes futuros. | &quot;O que devo testar a seguir com base em resultados anteriores?&quot;<br>&quot;Quais padrões aparecem em meus testes de maior desempenho?&quot;<br>&quot;Recomende um teste de acompanhamento com base nos resultados desta atividade.&quot; |
| **Calcular Tamanho do Teste de Destino** | Planeja o tamanho da amostra A/B/n, a duração e o aumento detectável para métricas de conversão e receita, com a correção de Bonferroni para várias comparações. | &quot;Que tamanho de amostra preciso?&quot;<br>&quot;Por quanto tempo devo executar este teste A/B para detectar um aumento de 5%?&quot;<br>&quot;Qual aumento detectável posso medir com esse tráfego?&quot; |
| **Relatório do Target Portfolio** | Fornece rollups de desempenho somente leitura em todo o programa e análise de tendência e momento da atividade. | &quot;Quais são meus testes principais e piores?&quot;<br>&quot;Mostrar as tendências de desempenho em minhas atividades.&quot;<br>&quot;Quais atividades ganharam ou perderam ímpeto recentemente?&quot; |
| **Compor Público-Alvo** | Cria ou edita públicos-alvo nativos de descrições de linguagem natural ou regras explícitas. | &quot;Crie um público-alvo para visitantes móveis recorrentes.&quot;<br>&quot;Edite esse público-alvo para incluir visitantes de pesquisa orgânica.&quot;<br>&quot;Crie um público-alvo para visitantes que visualizaram a página de preços.&quot; |
| **Gerenciar Recomendações do Target** | Gerencia e trabalha com atividades e configurações do Target Recommendations. | &quot;Criar uma atividade do Recommendations.&quot;<br>&quot;Mostrar minhas atividades e configurações do Recommendations.&quot;<br>&quot;Atualizar as configurações desta atividade do Recommendations.&quot; |
| **Diagnosticar Recomendações do Target** | Diagnostica problemas de entrega, configuração, catálogo e feed do Recommendations. | &quot;Por que minhas recomendações não estão aparecendo?&quot;<br>&quot;Diagnostique a configuração do feed e do catálogo para esta atividade do Recommendations.&quot;<br>&quot;Os problemas de entrega ou configuração estão afetando minhas recomendações?&quot; |

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-coworker-skills.md}}
