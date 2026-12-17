---
keywords: recommendations;mercado;vários mercados;região;regional;ambiente;coleção;atributo de item;atributo de perfil;backup
description: Saiba como mostrar recomendações de visitantes que correspondem ao mercado no Adobe Target Recommendations.
title: Fornecer recomendações específicas do mercado
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
hide: hide-from-toc
feature: Recommendations
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
subfeature_v2:
  - id: ed58f4a1-16eb-4c8c-b505-be9da766a9ec
    internal-label: Recommendations
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 9278d86974eaa7ae441b4a2f8da62d22f93f1e39
workflow-type: tm+mt
source-wordcount: '2425'
ht-degree: 0%
---
# Fornecer recomendações específicas do mercado

Empresas que vendem em vários países ou regiões geralmente precisam que cada mercado veja seus próprios produtos, classificados de acordo com o que os compradores nesse mercado realmente veem e compram. Sem configuração extra, o [!DNL Adobe Target Recommendations] cria um pool candidato para todo o catálogo, para que um visitante possa receber um produto que não seja vendido localmente ou um slot vazio quando o catálogo local for pequeno.

Você pode resolver isso com os recursos existentes do [!DNL Recommendations]. Esta página ajuda você a decidir qual abordagem se encaixa em seu catálogo e sites e explica como configurá-la e como lidar com mercados com poucos dados.

## Antes de começar

* Sua conta inclui o [!DNL Target Premium], que fornece atividades do **[!UICONTROL Recommendations]**.
* Sua implementação pode informar em qual mercado um visitante está fazendo compras. Baseie isso na vitrine ou na região de remessa que o visitante selecionou, em vez de na localização física.
* O catálogo, os parâmetros de solicitação, os atributos de perfil e as configurações de atividade usam os mesmos valores de mercado. Os exemplos nesta página usam `UK` e `FR`, e os nomes dos atributos são ilustrativos.

Para conhecer os requisitos gerais de implementação, consulte [Planejar e implementar o Recommendations](/help/main/c-recommendations/plan-implement.md).

## Decidir qual abordagem usar

Uma experiência específica de mercado responde a duas perguntas diferentes:

* A qualificação decide quais produtos um visitante pode receber.

* A classificação decide qual desses produtos aparece primeiro e qual comportamento orienta esse pedido.

Cada abordagem abaixo responde a uma ou a ambas.

| Se sua situação for... | Usar | Controla |
|---|---|---|
| Os produtos têm um atributo que nomeia seu mercado e você deseja produtos populares desse mercado | [Popularidade por atributo de item](#item-attribute) | Classificação em um grupo de produtos |
| Cada mercado tem seus próprios domínios, como `example.co.uk` e `example.fr` | [Ambientes separados](#environments) | Elegibilidade e classificação, pois cada ambiente calcula seus próprios resultados |
| Somente alguns produtos são vendidos em um determinado mercado, e você pode direcionar os visitantes desse mercado | [Coleções com públicos-alvo](#collections) | Somente qualificação |
| Você quer produtos populares entre os compradores de um mercado, de onde quer que os produtos venham | [Popularidade por atributo de perfil](#profile-attribute) | Classificação por mercado de compradores |

As duas abordagens de popularidade diferem no que elas agrupam. Suponha que um produto seja vendido tanto no Reino Unido quanto na França, e os compradores franceses o comprem com muito mais frequência. **[!UICONTROL A popularidade por atributo de item]** pergunta quais produtos no grupo de produtos do Reino Unido são populares em geral, e o comportamento francês ainda é importante. **[!UICONTROL A popularidade por atributo de perfil]** pergunta quais produtos são populares entre os compradores do Reino Unido, portanto, somente o comportamento do Reino Unido é importante. Uma coleção nunca altera a classificação. Só remove produtos que o mercado não deve ver.

Você pode combinar abordagens. Por exemplo, use **[!UICONTROL Popularidade por atributo de perfil]** para classificação e uma coleção para qualificação, para que os compradores vejam os produtos que são populares em seu mercado e estão disponíveis lá.

As abordagens baseadas em atributos se aplicam apenas aos critérios **[!UICONTROL Mais visualizados]** e **[!UICONTROL Mais vendidos]**. Eles não fazem com que outros algoritmos reconheçam o mercado.

## Opção 1: usar popularidade por atributo de item {#item-attribute}

Escolha essa abordagem quando cada produto tiver um atributo que nomeie seu mercado ou região e você quiser os produtos mais vistos ou mais vendidos do mercado do visitante.

Essa abordagem usa:

Um atributo de item de catálogo que representa o mercado do item.
Um atributo de perfil de visitante que representa o mercado selecionado pelo visitante.

1. Preencha o atributo de mercado nos itens do catálogo.

1. Preencha um atributo de perfil do visitante com o mercado, usando os mesmos valores do catálogo.

1. Acesse o menu **[!UICONTROL Recommendations]** > **[!UICONTROL Critérios]** e selecione **[!UICONTROL Criar critérios]**.

   ![](assets/uc-reco-3.png)

1. Escolha **[!UICONTROL Com base em popularidade]** como seu **[!UICONTROL Tipo de algoritmo]**.

1. No menu suspenso **[!UICONTROL Algoritmo]**, selecione **[!UICONTROL Mais Visualizados por Atributo de Item]** ou **[!UICONTROL Mais Vendidos por Atributo de Item]**.

   ![](assets/uc-reco-4.png)

1. Select o **[!UICONTROL Atributo de Item]** do mercado e o **[!UICONTROL Atributo de Perfil a Corresponder]** e conclua as configurações restantes.

   Consulte [Criar critérios](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md).

1. Use os critérios em uma atividade e teste visitantes com valores de mercado diferentes.

Por exemplo, um item cujo atributo de mercado é `UK` é avaliado em relação ao valor de perfil do visitante `UK`. Valide as recomendações resultantes, em vez de depender apenas dos nomes dos atributos.

Lembre-se destes pontos:

* A configuração se aplica somente aos critérios com base em popularidade listados acima. Outros algoritmos permanecem globais.

* Os dois atributos desempenham partes diferentes: o atributo de item rotula o produto e o atributo de perfil fornece o valor que o rótulo deve corresponder.

* O agrupamento segue o mercado do produto, não o mercado do comprador que o viu ou comprou. Para classificar pelo comportamento dos compradores em um mercado, use [popularidade por atributo de perfil](#profile-attribute).

* Confirme com sua equipe de implementação como os produtos que pertencem a vários mercados são armazenados e correspondidos.

* Teste visitantes e itens que têm um valor de mercado ausente ou inesperado e decida o que eles devem receber.

* A classificação cobre a janela de retrospectiva definida e a fonte de dados determina a frequência com que é atualizada. Portanto, um novo comportamento leva algum tempo para alterar a lista.

Para obter mais informações sobre esse tipo de critério, consulte [Basear a recomendação em uma chave de recomendação](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md).

## Opção 2: usar ambientes separados {#environments}

Um [ambiente](/help/main/administrating-target/environments.md) é um grupo nomeado de hosts em sua conta [!DNL Target]. Não é uma conta separada e não copia suas atividades ou públicos. Cada algoritmo calcula suas recomendações separadamente para cada ambiente, o que torna essa a forma mais forte de separação. Ele também acrescenta mais manutenção, já que cada mercado precisa de mapeamento de host, atualizações de catálogo e validação próprios.

Essa abordagem é inadequada quando os mercados compartilham um host e diferem somente pelo caminho do URL ou pela escolha do visitante.

Para configurá-la:

1. Mapear cada host de mercado para um ambiente, incluindo hosts de desenvolvimento e de preparo.

1. Acesse o menu **[!UICONTROL Administração]** > **[!UICONTROL Ambientes]** e selecione **[!UICONTROL Adicionar ambiente]**.

   Para hosts voltados para o cliente, selecione **[!UICONTROL Atividades ativas]** como **[!UICONTROL Modo de atividade]**.

   ![](assets/uc-reco-1.png)

1. Em seguida, atribua os hosts em **[!UICONTROL Administração]** > **[!UICONTROL Hosts]**. Consulte [Hosts](/help/main/administrating-target/hosts.md).

1. Decida como os itens atingem cada ambiente. Novos itens estão disponíveis em todos os grupos de hosts, a menos que você especifique uma ID de ambiente ao criá-los ou atualizá-los. Portanto, trabalhe com a equipe de implementação para configurar a assimilação específica do mercado.

1. Acesse **[!UICONTROL Recommendations]** > **[!UICONTROL Pesquisa no catálogo]**, selecione um ambiente e confirme se ele contém os itens esperados. Consulte [Pesquisa no catálogo](/help/main/c-recommendations/c-products/catalog-search.md).

   ![](assets/uc-reco-2.png)

1. Configure os critérios, as coleções e o direcionamento de atividade para cada mercado. A associação a um ambiente não substitui as regras de qualificação de atividade.

1. Solicite recomendações do host real de cada mercado e confirme se a solicitação é resolvida para o ambiente desejado.

Lembre-se destes pontos:

* A atribuição de host não é uma atribuição de item. Os itens existentes ficam onde estão e nenhum item se torna exclusivo de um ambiente devido aos hosts que você atribui.

* O grupo de hosts padrão define apenas o ambiente que **[!UICONTROL Pesquisa de catálogo]** visualiza. Uma solicitação de delivery ainda usa o ambiente do host que a enviou, portanto, a pré-visualização não confirma o que os visitantes recebem.

* Mover um host existente para um grupo de hosts diferente força uma recriação dos bancos de dados de recomendação e produto. Agende essa alteração com sua equipe de implementação antes de fazê-la.

* Se o site selecionar o ambiente com uma ID na chamada da API de entrega em vez do host, valide esse roteamento por conta própria.

Para conhecer o comportamento do catálogo e da visualização, consulte [Definir configurações para Recommendations](https://experienceleague.adobe.com/pt-br/docs/target-dev/developer/recommendations#configure-recommendations-settings).

## Opção 3: usar coleções com públicos-alvo {#collections}

Escolha essa abordagem quando o catálogo já identificar o mercado de cada produto e você puder reconhecer os visitantes de cada mercado. O público-alvo seleciona quem receberá a experiência. A [coleção](/help/main/c-recommendations/c-products/collections.md) seleciona quais produtos estão qualificados.

1. Identifique o atributo de catálogo que marca um produto como disponível em um mercado e compare a regra com os itens de catálogo reais.

1. Acesse o menu **[!UICONTROL Recommendations]** > **[!UICONTROL Coleções]** e clique em **[!UICONTROL Criar coleção]**.

1. Em seguida, crie uma coleção cujas condições selecionam os produtos do mercado.

1. Visualize-o no ambiente correto e confirme se os produtos de outros mercados estão ausentes.

1. Na atividade **[!UICONTROL Recommendations]**, defina o público-alvo para os visitantes do mercado e selecione a coleção nas opções de atividade. Consulte [Criar uma atividade do Recommendations](/help/main/c-recommendations/t-create-recs-activity/create-recs-activity.md).

1. Adicione as regras de inclusão e as configurações de backup exigidas pelas regras de disponibilidade.

1. Teste com um visitante que pertence ao público-alvo e outro que não pertence.

Lembre-se destes pontos:

* Uma coleção atua nos itens que os critérios retornam. A classificação em si permanece global, de modo que uma coleção pode ocultar produtos de outros mercados, mas não pode fazer com que a classificação reflita apenas o comportamento local.

* A filtragem pode deixar menos itens do que as necessidades do design. Planeje o backup e o comportamento do conteúdo padrão para esse caso.

* A chave **[!UICONTROL Itens visualizados recentemente]** também respeita a coleção selecionada, portanto, a mesma coleção de mercado se aplica a ela. Inclua essa chave em seus testes.

* Uma coleção é atualizada sempre que seus critérios são executados, de modo que um produto que altera a disponibilidade permaneça visível ou oculto até a próxima execução. Compare esse atraso com a frequência com que sua disponibilidade de mercado muda.

* Revise as regras de coleção sempre que o catálogo ou a cobertura do mercado mudar. Para produtos vendidos em vários mercados, verifique como o atributo armazena mais de um valor antes de depender de uma regra que espera um único valor.

## Opção 4: usar popularidade por atributo de perfil {#profile-attribute}

Escolha essa abordagem quando quiser listas de popularidade agrupadas por uma característica do visitante, como o mercado no qual o visitante faz compras.

Ele se baseia nos critérios **[!UICONTROL Mais visualizados pelo atributo de perfil]** e **[!UICONTROL Mais vendidos pelo atributo de perfil]**. [!DNL Target] classifica os produtos separadamente para cada valor do atributo de perfil. No momento do delivery, retorna a lista que corresponde ao valor armazenado para o visitante.

1. Crie e ative um script de perfil que capture o mercado. O nome do script deve começar com `recsAttribute`, por exemplo `recsAttributeRegion`, e [!DNL Target] armazena o resultado como `user.recsAttributeRegion`. O valor pode vir de um parâmetro de solicitação, um cookie ou qualquer outra fonte que o script possa ler. Retornar valores consistentes.

1. Se o valor vier de um parâmetro de solicitação, adapte o exemplo do script em [Algoritmos de atributo de perfil](/help/main/c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md#profile-attribute-algorithms).

1. Acesse o menu **[!UICONTROL Recommendations]** > **[!UICONTROL Critérios]** e selecione **[!UICONTROL Criar critérios]**.

   ![](assets/uc-reco-3.png)

1. Escolha **[!UICONTROL Com base em popularidade]** como seu **[!UICONTROL Tipo de algoritmo]**.

1. No menu suspenso **[!UICONTROL Algoritmo]**, selecione **[!UICONTROL Mais Visualizados pelo Atributo de Perfil]** ou **[!UICONTROL Mais Vendidos por Atributo de Perfil]**.

   ![](assets/uc-reco-4.png)

1. Select o atributo da lista. Seu rótulo não mostra o prefixo `recsAttribute`.

1. Defina a fonte de dados e a janela de lookback, adicione uma coleção ou regras de inclusão para qualificação de produto e configure o comportamento de backup.

1. Teste cada valor de mercado suportado, visitantes que alternam de mercado e visitantes sem valor de mercado.

Lembre-se destes pontos:

* Uma lista que reflete os compradores de um mercado não prova que cada produto é vendido lá, então, emparelhe-o com regras de elegibilidade, como uma coleção.

* Os critérios aceitam apenas atributos que um script de perfil fornece na regra de nomenclatura `recsAttribute`. Um atributo de perfil existente, incluindo um do Adobe Experience Platform, não estará disponível até que você crie esse script.

* Antes de renomear ou copiar um script de perfil de produção, verifique quais atividades e dados de perfil armazenados dependem dele.

* Um mercado com pouco tráfego ou pouco comportamento relevante pode retornar menos itens do que as necessidades do design. Configure o comportamento de fallback e teste-o, em vez de esperar uma lista completa desde o início.

## Lidar com valores de mercado ausentes em regras de elegibilidade

Se você usar regras de inclusão dinâmica para impor a disponibilidade do mercado, configure explicitamente o comportamento para valores vazios. O padrão de **[!UICONTROL Correspondência de atributos de perfil]** e **[!UICONTROL Correspondência de parâmetros]** é **[!UICONTROL Ignorar esta regra de filtragem]** quando o valor correspondente está vazio.

Para uma restrição de mercado necessária, escolha uma alternativa intencional, como **[!UICONTROL Não mostrar resultados para este critério]** ou **[!UICONTROL Usar um valor estático]** que represente um mercado de fallback aprovado. Teste o backup e o comportamento do conteúdo padrão também. Um valor de mercado em falta não deve eliminar silenciosamente uma restrição de elegibilidade.

Consulte [Usar regras de inclusão estática e dinâmica](/help/main/c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md).

## Configurar comportamento de fallback para mercados esparsos

Um mercado pode ter muito pouco conteúdo elegível ou dados comportamentais para preencher o design. Decida o que os visitantes devem ver nessa situação.

### Recomendações de backup

O recurso de backup integrado usa os produtos mais vistos em todo o site. Portanto, as recomendações de backup não são agrupadas por mercado da mesma forma que o algoritmo principal pode ser.

Para manter os backups apropriados para um mercado, aplique as seguintes práticas:

* Use a coleção de mercado onde houver suporte. As recomendações de backup usam a coleção selecionada para a atividade.
* Select **[!UICONTROL Aplique regras de inclusão às recomendações de backup]** quando essas regras impuserem a qualificação de mercado.
* Mantenha as exclusões globais relevantes em vigor.
* Testar quais produtos realmente aparecem como backups para cada mercado. Os backups não devem relaxar uma restrição de mercado necessária apenas para preencher mais slots.

Se as regras de qualificação deixarem poucos itens de backup, o design ainda poderá ser preenchido incorretamente ou voltar ao conteúdo padrão. O conteúdo de backup não garante um conjunto completo de resultados.

### Renderização parcial e conteúdo padrão

A tabela a seguir mostra o resultado de cada combinação das opções **[!UICONTROL Renderização de Design Parcial]** e **[!UICONTROL Mostrar Conteúdo de Backup]**.

| [!UICONTROL Renderização de Design Parcial] | [!UICONTROL Mostrar conteúdo do backup] | Resultado |
|---|---|---|
| Desativado | Desativado | Se as recomendações principais não puderem preencher o design, o conteúdo padrão será exibido. |
| Ativado | Desativado | O design é renderizado com as recomendações disponíveis e pode conter espaço em branco. |
| Ativado | Ativado | Os backups preenchem os slots restantes sempre que possível. Se as regras de inclusão deixarem poucos backups, o design será parcialmente renderizado. Se não houver recomendações principais e as regras de inclusão não deixarem backups, o conteúdo padrão será exibido. |
| Desativado | Ativado | Os backups preenchem os slots restantes sempre que possível. Se as regras de inclusão deixarem poucos backups para preencher o design, o conteúdo padrão será exibido. |

Escolha um design que tolere resultados parciais ou forneça conteúdo padrão para o mercado. Consulte [Criar critérios](/help/main/c-recommendations/c-algorithms/create-new-algorithm.md#content) e [Usar uma recomendação de backup](/help/main/c-recommendations/c-algorithms/backup-recs.md).

## Testar antes de iniciar

Teste a experiência completa em vez de apenas o público-alvo ou a regra de catálogo.

Para cada mercado, confirmar o seguinte:

* Um visitante recebe a experiência esperada e somente os produtos qualificados.
* Um visitante que muda de mercado recebe os resultados do novo mercado.
* Um visitante com um mercado ausente ou não reconhecido recebe um fallback pretendido e nenhum produto do mercado errado.
* Um produto que pertence a vários mercados corresponde conforme esperado.
* Um mercado com poucos dados ou um catálogo pequeno se comporta como configurado para backups, renderização parcial e conteúdo padrão.
* Os backups permanecem qualificados para o mercado quando os critérios principais retornam poucos itens.
* Uma alteração na disponibilidade do produto atende às recomendações no cronograma necessário.
* Para ambientes, o grupo de hosts da solicitação e o ambiente selecionado para visualização estão corretos.

Se um conjunto de resultados estiver vazio ou menor do que o esperado, analise o valor de mercado na solicitação ou perfil, os atributos do catálogo, o ambiente selecionado, a associação da coleção, as regras de inclusão, os dados comportamentais e as configurações de backup. Se nenhuma dessas abordagens se ajustar à sua situação, entre em contato com a equipe de conta ou de implementação da Adobe.
