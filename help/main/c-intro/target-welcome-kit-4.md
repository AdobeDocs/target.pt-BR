---
keywords: kit de boas-vindas;kit de boas-vindas do target;introdução;introdução do
description: Leia dicas do nosso painel de especialistas sobre como usar o Adobe [!DNL Target] como parte de seus esforços de teste e personalização.
title: 'Capítulo 4: dicas para usar o Target'
feature: Overview
role: User, Admin
level: Beginner, Intermediate
exl-id: 86437ad1-83ea-4670-b503-6c3c1fff0c16
TQID: 'https://experienceleague.adobe.com/c7wWYsy-0l8BCAlmPxtqthYjD1R6CiCsHEBrTYCjOR0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2881'
ht-degree: 11%
---

# Capítulo 4: dicas para usar o Target {#welcome-kit-4}

>[!BEGINSHADEBOX]

**Nesta página:** saiba mais sobre as 22 dicas para obter mais valor do [!DNL Target], desde o uso de dados e públicos-alvo de visitantes até a criação de testes e a otimização para dispositivos móveis.

>[!ENDSHADEBOX]

Com base no trabalho com muitos usuários [!DNL Target], este capítulo resume maneiras de obter mais valor de [!DNL Target]. Nem todas essas ideias se aplicam imediatamente, portanto, mantenha essa lista à mão: à medida que a experiência cresce e o programa amadurece, essas dicas ajudam a fazer mais com o [!DNL Target].

## Dados e públicos-alvo

As dicas a seguir explicam como aprofundar a personalização enriquecendo os dados do visitante e criando públicos-alvo melhores.

+++ Aprofunde a personalização aumentando o perfil do visitante com dados adicionais

O Personalization com dados do [!DNL Target] funciona imediatamente. É possível personalizar mais profundamente adicionando outros dados. O perfil pode ser aumentado com dados históricos do [!DNL Adobe Analytics] e dados em tempo real do [!DNL Adobe Audience Manager]. Atributos do Cliente, um recurso do serviço principal Pessoas no [!DNL Adobe Experience Cloud], também traz dados do CRM, dados de parceiros secundários e dados adquiridos de terceiros para [!DNL Target].

Por exemplo, os dados de compra de um sistema de ponto de venda podem ser associados a um perfil do visitante. Para fazer isso, crie um arquivo CSV com até 200 variáveis offline e carregue-o diretamente no [!DNL Adobe Experience Cloud] por meio de um upload de arquivo ou use o FTP para hospedar o arquivo e agendar atualizações regulares. Depois que os atributos do cliente estiverem no [!DNL Adobe Experience Cloud], eles poderão ser mapeados para soluções do [!DNL Experience Cloud] como [!DNL Adobe Analytics] e [!DNL Target], onde estarão disponíveis para análise, teste e personalização.

Para obter instruções passo a passo, consulte [Atributos personalizados](https://experienceleague.adobe.com/docs/target/using/audiences/visitor-profiles/working-with-customer-attributes.html?lang=pt-BR).

**Informações importantes:** [!DNL Target] é uma plataforma aberta e agnóstica que funciona bem com diferentes tecnologias; portanto, é possível adicionar CRM ou dados adquiridos de várias maneiras diferentes. Isso permite escolher o método que funciona melhor para a organização.

Para obter mais informações, consulte [Métodos para obter dados no Target](https://experienceleague.adobe.com/docs/target-dev/developer/implementation/methods/methods-to-get-data-into-target.html?lang=pt-BR){target=_blank}.

+++

+++ Personalize mais profundamente combinando públicos do Target com outros públicos da Adobe Experience Cloud

A combinação de públicos-alvo que vivem em diferentes soluções do [!DNL Adobe Experience Cloud] fornece uma compreensão mais ampla dos clientes e a capacidade de personalizar mais profundamente. Por exemplo, embora [!DNL Target] forneça dados de público-alvo em tempo real, o [!DNL Adobe Analytics] fornece dados históricos de público-alvo. A combinação dos dois pode ajudar a identificar quando o comportamento de um cliente é consistente e quando pode haver uma oportunidade de agir diante de um novo comportamento. Para fazer isso, clique no menu suspenso ao lado de **[!UICONTROL Todos os visitantes]** ao criar uma atividade, marque as caixas de seleção de até vinte públicos, clique em **[!UICONTROL Combinar vários públicos]** e clique em **[!UICONTROL Salvar]**.

Para obter instruções passo a passo, consulte [Combinar vários públicos](/help/main/c-target/combining-multiple-audiences.md).

**Informações importantes:** [!DNL Adobe Audience Manager] públicos-alvo estão disponíveis no [!DNL Target] automaticamente. O compartilhamento de público do [!DNL Adobe Analytics] exige configuração manual: marque a caixa de seleção **[!UICONTROL Transformar em público-alvo da Experience Cloud]** durante o processo de criação de público no [!DNL Analytics]. Em seguida, em [!DNL Target], clique em **[!UICONTROL Importar públicos-alvo da Experience Cloud]**.

+++

+++ Exportar dados do Target para uso com ferramentas de terceiros

Com os tokens de resposta, os administradores podem enviar dados do [!DNL Target] para ferramentas de terceiros. Isso pode ser útil para adicionar dados do [!DNL Target] aos dados coletados em uma ferramenta de pesquisa. Por exemplo, se uma pesquisa mostrar que uma amostra de uma população pontuou uma experiência como &quot;9&quot; e outra pontuou uma experiência como &quot;4&quot;, os dados do [!DNL Target] mostrarão quem viu a experiência A e quem viu a experiência B. Os tokens de resposta também podem exportar os dados do [!DNL Target] para um data warehouse interno. Para fazer isso, clique em **[!UICONTROL Administração]** e alterne o comutador ao lado do token de resposta desejado para a posição ligada. Em seguida, crie uma atividade. Os dados estão prontos para serem transferidos para o fornecedor terceirizado. As ferramentas de depuração verificam se [!DNL Target] está exportando os dados.

Para obter instruções passo a passo, consulte [Tokens de resposta](/help/main/administrating-target/response-tokens.md).

**Dica útil:** antes de um administrador poder ativar um token de resposta associado a terceiros, um desenvolvedor precisa configurar uma parceria com essa empresa de terceiros.

**Faça isso primeiro:** verifique se a at.js versão 1.1 ou posterior está sendo usada. Com uma versão anterior, os tokens de resposta ficam visíveis, mas a at.js não pode usá-los.

+++

+++ Crie públicos-alvo a partir dessas variáveis-chave para aumentar o valor de uma atividade

Ao criar públicos-alvo para direcionar ou testar promoções e ofertas, considere primeiro essas variáveis:

* **Comportamento:** padrões de visita e de compra do site
* **Referenciador:** sites e campanhas de referência
* **Temporal:** horas do dia, dias da semana e fatores sazonais
* **Offline:** padrões de visita e compra em lojas físicas
* **Ambiente:** país de origem, sistema operacional e tipo de navegador

+++

## Configuração de administração e atividade

As dicas a seguir abordam o acesso do usuário, as opções de configuração de atividade e o controle de qualidade.

+++ Conceda aos usuários o nível de acesso necessário para realizar seu trabalho

O [!DNL Target Premium] permite que os administradores controlem o nível de acesso dado a diferentes equipes internas e externas, o que torna possível trabalhar com os dados da organização, mantendo-os seguros.

Para obter mais informações, consulte [Permissões de usuário do Enterprise](/help/main/administrating-target/c-user-management/property-channel/property-channel.md).

**Dica útil:** ao adicionar usuários, se o nome de um membro da equipe não tiver sido adicionado anteriormente à organização, como pode ser o caso de um funcionário de agência de terceiros, inserir seu endereço de email e senha acionará um convite por email para ingressar no espaço de trabalho de uma equipe.

Em [!DNL Target Standard], [três níveis de acesso](/help/main/administrating-target/c-user-management/c-user-management/user-management.md) ainda podem ser atribuídos, com funções somente leitura, editor e aprovador.

+++

+++ Descubra como uma oferta é exibida em uma jornada do cliente testando-a em cada página da jornada

O teste de uma oferta, como frete gratuito, em cada página de uma jornada do cliente mostra o desempenho da oferta durante uma jornada que ocorre em várias páginas de um site.

Para obter instruções passo a passo, consulte [Atividade multipáginas](/help/main/c-experiences/c-visual-experience-composer/multipage-activity.md).

**Dica útil:** a alteração da URL após um intervalo de páginas ser especificado redefine a experiência, para que as variações especificadas não apareçam mais. Quando o URL precisar ser alterado, redefina a experiência.

+++

+++ Teste uma oferta com públicos-alvo diferentes para descobrir se os públicos-alvo têm preferências diferentes

Com as versões da experiência, um teste pode ser executado com variações para quantos públicos forem necessários. Por exemplo, um anúncio de banner que oferece frete grátis pode usar variações de imagem e moeda para clientes nos EUA, Reino Unido e EUA sem executar testes para três públicos diferentes.

Para obter instruções passo a passo, consulte [Vários públicos-alvo de experiência em um Teste A/B](/help/main/c-activities/t-test-ab/t-test-create-ab/target-experience-to-multiple-audiences.md).

+++

+++ Economize tempo replicando as experiências da atividade em páginas semelhantes

Uma variação criada em uma página da Web, como uma nova cor de botão, pode ser aplicada automaticamente a todas as páginas que compartilham o mesmo modelo. As páginas podem ser especificadas ou as variações podem ser aplicadas a todas as páginas semelhantes no site.

Para obter instruções passo a passo, consulte [Incluir a mesma experiência em páginas semelhantes](/help/main/c-experiences/c-visual-experience-composer/temtest.md).

+++

+++ Reduza a desordem na Biblioteca de público-alvo criando públicos-alvo únicos

Ao direcionar um segmento que se sabe que não será direcionado novamente, por exemplo, clientes afetados por um evento climático inesperado, um público-alvo de uso único ajuda a realizar o trabalho sem desorganizar a Biblioteca de público-alvo. Isso facilita encontrar públicos-alvo que são usados repetidamente.

Para obter instruções passo a passo, consulte [Criar um público somente atividade](/help/main/c-target/creating-activity-only-audience.md).

**Recurso altamente solicitado:** os clientes solicitaram a capacidade de impedir que públicos-alvo de uso único sejam salvos automaticamente na Biblioteca de público-alvo. Eles não precisam mais excluir públicos manualmente para manter as bibliotecas organizadas.

+++

+++ Execute testes simples mais rapidamente, sem colocá-los no processo padrão de controle de qualidade

Semanas de espera por uma atividade que esteja pronta para concluir o processo padrão de controle de qualidade atrasa os testes. A maioria das atividades pode ser testada pelo controle de qualidade transmitindo alguns links de controle de qualidade aos colegas para experimentá-los em vários navegadores. Esforços que mudam drasticamente a função do site provavelmente precisam de mais testes de controle de qualidade, mas deve haver menos atividades e atividades muito mais básicas. Adicionar controles de direitos melhores para que menos pessoas possam ativar itens completamente também adiciona limites significativos e torna possível realizar o que é necessário sem sacrificar a velocidade e a eficiência. Outra opção é designar um recurso de TI para fornecer a supervisão oportuna do processo de controle de qualidade.

Para obter instruções passo a passo, consulte [Garantia de qualidade da atividade](/help/main/c-activities/c-activity-qa/activity-qa.md).

+++

## Testar design e tráfego

As dicas a seguir abordam onde testar, a complexidade do teste e onde deve ser feito o teste no funnel.

+++ Execute testes em páginas de alto tráfego para atingirem significância estatística mais rapidamente

Muitos profissionais de marketing lançam programas de otimização para segmentação e direcionamento de público sem verificar se os níveis de tráfego e os públicos-alvo representados fornecem resultados significativos no período de teste para suas metas de otimização e conversão. Para evitar esse erro comum, determine com antecedência o seguinte:

* O número de visitantes únicos diários da página
* O índice de conversão da página
* Por quanto tempo se espera que o teste seja executado antes que possa ser chamado com confiança de concluído

**Dica útil:** use a [!DNL Adobe Target] [Calculadora de Tamanho da Amostra](/help/main/c-activities/t-test-ab/sample-size-determination.md#section_6B8725BD704C4AFE939EF2A6B6E834E6) para determinar o tamanho da amostra necessário para um teste bem-sucedido.

+++

+++ Projete testes mais simples para garantir que eles possam ser criados e implementados

Depois que todos os aspectos do projeto de teste são considerados, um plano pode se tornar muito complexo. Com base no andamento dos testes da empresa e na capacidade do grupo de projetar, codificar, executar e analisar os resultados, determine se o teste parece muito ambicioso. Em caso afirmativo, reduza o escopo e a complexidade. É melhor começar pequeno do que não executar o teste, pois um aumento impactante não pode ser entregue se o teste nunca for iniciado. É importante equilibrar as aspirações da equipe com as realidades dos recursos e capacidades.

+++

+++ Divida testes complexos em atividades de teste menores para torná-las viáveis

Em vez de desenvolver um grande teste com múltiplas variáveis e desenvolvimento complexo, desenvolva uma série de testes menores e menos complexos com variáveis mínimas. Isso permite uma compreensão mais profunda do desempenho do teste com base em variáveis específicas. Também reduz as questões técnicas que surgem com o desenvolvimento de projetos maiores.

![Ilustração de testes complexos de quebra](/help/main/c-intro/assets/break-complex-tasks.png)

+++

+++ Maximize o impacto do teste, testando mais perto do final do funnel de conversão

Testar o mais próximo possível da página em que os visitantes clicam em Concluir compra, Enviar solicitação ou, de outra forma, concluir uma conversão tende a fornecer os resultados mais impactantes. Os visitantes que atingem o final do funnel são mais qualificados, investiram mais tempo e estão prontos para comprar, portanto, testar insights sobre suas preferências e ações pode ajudar a fazer alterações lucrativas. As páginas no caminho de compra são essenciais para as taxas de conversão, portanto, os testes realizados nessas páginas devem ser socializados para os principais participantes antes de serem lançados.

![Ilustração de funil de conversão](/help/main/c-intro/assets/conversion-funnel.png)

+++

## Resultados, iteração e comunicação

As dicas a seguir abordam como agir em relação aos resultados de teste e como compartilhá-los.

+++ Atualização constante de testes para fazer melhorias iterativas

Se a hipótese não for verdadeira, pense em maneiras de melhorar o teste. Mesmo que nenhuma das experiências testadas tenha tido melhor desempenho, o experimento não foi uma perda de tempo. Um teste bem-sucedido nem sempre significa um aumento na receita ou conversões. Se o teste suportou a hipótese, o trabalho está a caminho de desenvolver uma teoria geral. Mesmo quando há um resultado vencedor claro, não pare por aí. Com muita frequência, os profissionais de marketing testam uma vez e depois se baseiam nesses resultados sem compreender o que resultou no sucesso. Em vez disso, planeje iterar nesses resultados para descobrir por que o primeiro estava à frente. Isso leva a insights mais profundos para campanhas futuras.

+++

+++ Compare testes e atividades de personalização de ideias para melhorar o direcionamento

Comparar o desempenho de conversão de diferentes públicos-alvo em diferentes testes em locais diferentes pode ajudar a focalizar e refinar a estratégia de otimização de uma empresa. As comparações de teste identificam quais públicos-alvo são mais valiosos para testar, quais devem receber experiências direcionadas e quais tipos de experiências têm maior probabilidade de obter uma resposta.

Por exemplo, um cliente de serviços financeiros realizou uma campanha promocional para um cartão de crédito que envolveu incentivos para eventos esportivos profissionais. Por meio de multivariate testing fatorial parcial de suas páginas de destino, o cliente foi capaz de equilibrar de maneira ideal as mensagens sobre benefícios de cartões de crédito com incentivos esportivos para direcionar públicos-alvos distintos de sua base de clientes. Essa abordagem permitia que a empresa aproveitasse e maximizasse a conversão durante uma janela com detecção de hora relacionada a um evento esportivo importante.

+++

+++ Tornar os testes úteis iniciando-os somente se os dados puderem ser ativados

Um teste não tem sentido sem clareza sobre como agir com os dados. Isso inclui conhecer a principal métrica de sucesso, o que precisa acontecer para impulsionar um vencedor, como acompanhar os resultados dos testes e o que fazer com as informações do público-alvo. Para um teste rápido e bem-sucedido, todos os grupos envolvidos no teste (desenvolvedores, criadores, especialistas em testes e outros) precisam estar cientes de seu papel antes do lançamento do teste.

+++

+++ Antes de iniciar um teste, verifique se a empresa suporta impulsionar o vencedor

As organizações de otimização bem-sucedidas acreditam no conceito de teste e entendem que as opiniões profissionais sobre qual experiência ganhará um teste nem sempre são verdadeiras. Eles determinam o vencedor com base em uma sólida base de dados, e estão ansiosos e dispostos a impulsionar a experiência vencedora em tempo real depois que os resultados forem divulgados, mesmo que não esteja em conformidade com as expectativas ou pareça contraintuitivo.

Por exemplo, um cliente de serviços da área de saúde da Adobe demonstrou recentemente o valor do teste, mostrando que um banner principal que a equipe considerara certo para o sucesso afetou negativamente a conversão. Se uma organização ainda não tiver adotado totalmente os testes, é melhor realizar testes de escopo mais simples e menores para que as alterações nos resultados dos testes possam ser feitas de forma incremental.

+++

+++ Anunciar a inicialização de um teste para evitar preocupações quando o site mudar

Um dos benefícios de configurar atividades para usar parâmetros de controle de qualidade é que os links podem ser compartilhados com todos na equipe. Isso torna mais pessoas cientes da atividade e garante que elas não considerem que o site não está funcionando corretamente ao encontrar uma variante de teste.

Após a conclusão dos testes, informar sobre inicializações de campanha, resultados de testes e especialmente as lições aprendidas gera conscientização e interesse pelos resultados do teste. Compartilhar os resultados com todos na organização também evita o reteste de uma hipótese, instrui todos sobre o que funciona e os ajuda a desafiar fundamentalmente suas próprias ideias sobre o que funciona com base nas descobertas. É uma boa ideia preparar um modelo para usar sempre para compartilhar descobertas e aprendizados-chave. Em seguida, considere criar um livro compartilhável ou uma apresentação do Microsoft PowerPoint que capture cumulativamente esses aprendizados.

+++

## Móvel

As dicas a seguir abordam atividades móveis, pesquisa e campanhas.

+++ Aproveite a funcionalidade móvel para criar atividades móveis mais inovadoras

As experiências do usuário do tablet e do smartphone precisam se concentrar em controles orientados por toque como a principal interação do visitante em vez de cliques do mouse e controles do teclado. Aproveite os controles de exibição para dispositivos móveis, incluindo deslizar o dedo, tocar, arrastar, apertar e aplicar zoom. Use botões simples e grandes para designar interações e navegação, como um grande carrinho de compras ou um botão de reprodução de vídeo. Ao projetar para varejo móvel, incorpore uma visualização de produto avançada otimizada para o tipo de dispositivo. Sempre procure oportunidades para mudar o foco da experiência do usuário para visualizadores grandes incorporados ou de tela inteira, zoom e panorâmica interativos, rotação de 360 graus e funcionalidade de vídeo aprimorada.

+++

+++ Ajude os visitantes móveis a encontrar o que desejam, otimizando a pesquisa móvel

Usuários móveis têm alta intenção. A maioria deles usa a pesquisa antes de qualquer ação em sites de comércio eletrônico, o que torna a otimização de pesquisa de site móvel essencial. Para melhorar a SEO (otimização do mecanismo de pesquisa) para dispositivos móveis, use dicas de navegação explícitas para facilitar a navegação. Além disso, implemente a sugestão automática e a correção automática nas caixas de entrada de pesquisa para solucionar a dificuldade de digitação móvel. Forneça resultados de pesquisa relevantes e atraentes, otimizados para o tamanho e o local da tela.

+++

+++ Alcance melhor os públicos-alvo móveis usando a definição de metas de hora do dia para campanhas SEM para dispositivos móveis

Dividir campanhas móveis em diferentes segmentos ao longo do dia ajuda a entender como e quando alcançar o público-alvo e como gerenciar melhor os gastos diários com publicidade.

Muitos profissionais de marketing cometem o erro de não alocar orçamento suficiente para capturar essa participação de voz nas horas em que o uso de dispositivos específicos é mais pesado, o que renuncia a muitas receitas e leads.

Por exemplo, o uso de tablets normalmente apresenta picos no horário noturno e muitos usuários navegam enquanto assistem televisão. Por outro lado, os usuários de smartphone normalmente acessam o conteúdo em qualquer lugar. Os tempos de conversão máximos também variam de acordo com o setor, portanto, é importante entender quando os clientes únicos de uma empresa têm maior probabilidade de agir.

+++

## Lembre-se

As seguintes ideias merecem ser consideradas antes de passar para o [Capítulo 5: Inspiração para atividades de teste e personalização](/help/main/c-intro/target-welcome-kit-5.md).

### Seja intencional ao criar testes

* Controle o fluxo com caminhos intencionais com foco em pontos de conversão.
* Use o imobiliário para obter vantagem.
* Use o foco da imagem para que as imagens funcionem para o teste e não sejam decorações.
* Reduza a desordem, o atrito e o desfoque com uma cópia simplificada.
* Inclua chamadas de ação efetivas quando o usuário precisar tomar uma ação.
* Sempre que possível, adicione credibilidade por meio de conteúdo gerado pelo usuário.

### Simplifique o site

* Não &quot;faça&quot; os clientes lerem. Eles não vão.
* Facilite a verificação do conteúdo.
* Use blocos de cópia com marcadores.
* Certifique-se de que a cópia siga um processo de reflexão sequencial e claro.

### Usar CTAs (chamadas para ação eficazes)

* Considere a perspectiva do cliente.
* Use uma linguagem orientada a ações.
* Considere a motivação para a conversão.
* Aborde o resultado da conversão.
* Verifique se os CTAs são vistos.

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-target-welcome-kit-4.md}}
