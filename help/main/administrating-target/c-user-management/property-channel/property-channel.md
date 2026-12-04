---
keywords: espaços de trabalho;gerenciar propriedade;permissões;configuração do produto;perfil do produto;funções;projeto;observador;editor;aprovador;editor;workspaces;manage property;permissions;product configuration;product profile;roles;project;observer;editor;approver;publisher
description: Saiba como criar espaços de trabalho separados (perfis de produto) e atribuir aos usuários diferentes funções e permissões para páginas, propriedades ou sites individuais.
title: Permissões de usuário empresarial
badgePremium: label="Premium" type="Positive" url="https://experienceleague.adobe.com/docs/target/using/introduction/intro.html?lang=pt-BR#premium newtab=true" tooltip="Consulte o que está incluído no Target Premium."
feature: Administration & Configuration
role: Admin
level: Intermediate, Experienced
exl-id: 838abe87-dba7-4274-97b4-31a7905846dc
TQID: https://experienceleague.adobe.com/-BGfedOu33CmhLMoKT543SebVtnp-H3DiWhmwO9OkCw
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
  - id: c011fe9c-b94b-4a88-93d8-f2acece55112
    internal-label: Administration
  - id: cf6b8469-14d0-4c0e-90ee-fb54066a035e
    internal-label: Roles and permissions
  - id: e22d67ea-317b-44f8-abd1-52e07f636ca8
    internal-label: Reporting
  - id: faed1c89-faf7-4df1-910d-a88263e03b15
    internal-label: Target UI
  - id: fc9c2184-9102-403f-bd6c-0055021e4bea
    internal-label: Overview
  - id: fd0ff162-b6d3-4a11-8aeb-e165a01c0f0a
    internal-label: at.js
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc950ec2e0a310083200c85bfbfa5a8c977b094a
workflow-type: tm+mt
source-wordcount: '2994'
ht-degree: 21%
---
# Permissões de usuário empresarial {#enterprise-permissions}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como as permissões de usuário corporativo funcionam em [!DNL Target Premium]: os termos, o modelo de permissões, exemplos de cenários, avisos e respostas para perguntas comuns.

>[!ENDSHADEBOX]

>[!NOTE]
>
>A funcionalidade **[!UICONTROL Propriedades e Permissões]** está disponível como parte da solução do [!DNL Target] Premium. Elas não estão disponíveis no [!DNL Target] Standard sem uma licença do [!DNL Target] Premium.
>
>A implementação [!DNL Target] pode usar qualquer versão de at.js ou [!DNL Adobe Experience Platform Web SDK].

As permissões de usuários corporativos são um meio de administrar formalmente o acesso de usuários corporativos a [!DNL Adobe Target]. Adicione usuários ao [!DNL Target], atribua permissões com base em suas funções e crie espaços de trabalho para equipes com base em diferentes departamentos, localidades globais, canais e outros agrupamentos lógicos. Podem ser atribuídas aos usuários as funções de **[!UICONTROL Observador]**, **[!UICONTROL Editor]**, **[!UICONTROL Aprovador]** ou **[!UICONTROL Publicador]**.

{{permissions-update}}

[!DNL Target Premium] clientes seguem as instruções neste artigo e em [Configurar permissões corporativas](/help/main/administrating-target/c-user-management/property-channel/properties-overview.md). Para saber qual licença se aplica à organização, consulte [Gerenciar usuários](/help/main/administrating-target/c-user-management/c-user-management/user-management.md).

>[!IMPORTANT]
>
>Leia a seção [Avisos](#caveats) antes de prosseguir com as permissões da empresa.

## Termos e definições {#terms}

Os termos a seguir são usados em todo este artigo e podem ser novidade para os usuários que desejam usar a funcionalidade Propriedades e Permissões no [!DNL Target] Premium.

| Termo | Definição |
|---|---|
| Propriedade | As propriedades têm natureza semelhante às propriedades em [!DNL Adobe Experience Platform], na medida em que usam um trecho de código exclusivo para diferenciá-las. Uma propriedade da Web é uma biblioteca de regras e um código integrado, e pode ser qualquer agrupamento de um ou mais domínios e subdomínios.<br><br>As propriedades são habilitadas adicionando um par nome/valor específico como parâmetro com qualquer chamada (chamada do Target, chamada da API e assim por diante) para [!DNL Target]. As propriedades pertencem a canais específicos (Web, celular, email ou API/Outros). |
| Espaço de trabalho (perfil do produto) | Um espaço de trabalho permite que uma organização atribua um conjunto específico de usuários a um conjunto específico de propriedades. De muitas formas, um espaço de trabalho é semelhante a um conjunto de relatórios no [!DNL Adobe Analytics]. Os espaços de trabalho são conhecidos como **[!UICONTROL Perfis de Produto]** no [!DNL Adobe Admin Console for Enterprise].<br><br>Os usuários podem fazer parte de vários espaços de trabalho e podem até ter funções diferentes em cada um deles. Os usuários podem ter diferentes modos de exibição do [!DNL Adobe Target] ao se moverem entre espaços de trabalho, de modo semelhante a como [!DNL Analytics] usuários têm diferentes modos de exibição do [!DNL Analytics] ao se moverem entre Conjuntos de Relatórios. Os espaços de trabalho podem incluir públicos completamente diferentes, ofertas de código e atividades.<br><br>Todos os públicos-alvo e atividades criados antes da migração para o novo modelo de Permissões empresariais são agrupados no &quot;Workspace padrão&quot;. Todas as atividades criadas por meio do [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] e [!DNL Adobe Target Classic] também fazem parte do &quot;Workspace Padrão&quot;. |
| Espaço de trabalho padrão | Todos os espaços de trabalho existentes (perfis de produto) no [!DNL Admin Console] são mesclados em um único espaço de trabalho chamado &quot;Workspace Padrão&quot; durante a migração de uma organização para o novo modelo de Permissões empresariais. Todas as funções de usuário e o acesso a todas as funcionalidades do [!DNL Target] permanecem inalterados como estavam antes da migração. |
| Grupos de usuários | Grupos de usuários, como Desenvolvedores, Analistas, Profissionais de marketing e Executivos, podem ser criados e os privilégios podem ser atribuídos a vários produtos e espaços de trabalho da Adobe. Atribuir a um novo membro da equipe todos os privilégios apropriados em diferentes produtos da Adobe pode ser tão fácil quanto adicionar o membro da equipe a um grupo de usuários específico. |
| Funções e permissões | As funções e permissões determinam os níveis de acesso que os usuários têm para criar e gerenciar atividades na implementação do [!DNL Target]. As funções estão descritas na tabela a seguir. |
| Canal | Canal refere-se ao tipo de conteúdo onde as atividades do [!DNL Target] são entregues: páginas da Web, aplicativos móveis, mensagens de email e assim por diante. Uma atividade é criada no espaço de trabalho selecionado no momento, e a primeira caixa de diálogo oferece opções de seleção de canal para escolher o canal desejado para a atividade: Web, Aplicativo móvel, Email ou Outro/API. |

>[!IMPORTANT]
>
>Não exclua o Espaço de trabalho padrão.

Em [!DNL Target], as funções incluem:

| Função | Descrição |
|---|---|
| **[!UICONTROL Aprovador]** | Pode criar, editar, ativar ou parar atividades. |
| **[!UICONTROL Editor]** | Pode criar e editar atividades antes que elas entrem ao vivo, mas não pode aprovar a inicialização de uma atividade. |
| **[!UICONTROL Observador]** | Pode exibir atividades, mas não pode criá-las ou editá-las. |
| **[!UICONTROL Publicador]** | Semelhante à função **[!UICONTROL Observador]** (pode exibir atividades, mas não pode criá-las ou editá-las). No entanto, a função **[!UICONTROL Editor]** tem a permissão adicional para ativar atividades. |

## Visão geral de permissões {#permissions-overview}

As informações a seguir explicam a forma como as permissões eram aplicadas anteriormente no [!DNL Target] e como são aplicadas com a funcionalidade **[!UICONTROL Propriedades]** e **[!UICONTROL Permissões]**.

O modelo [!DNL Target] **[!UICONTROL Permissões]** tem as seguintes funções de permissão: Observador, Editor e Aprovador. A função de Observador não é mostrada nas ilustrações deste artigo.

![permissões_1 imagem](assets/permissions_1.png)

Cada função tem diferentes níveis de permissões, conforme descrito em [Termos e definições](#terms).

### Anteriormente {#permissions-previous}

A função de cada usuário aplicada a cada página, propriedade ou site na conta que inclui [!DNL Target] tags, conforme mostrado abaixo:

![permissões_2 imagem](assets/permissions_2.png)

### Agora {#permissions-now}

A nova funcionalidade de **[!UICONTROL Permissões]** permite a criação de projetos diferentes (chamados de &quot;Perfis de Produtos&quot; no [!DNL Adobe Admin Console for Enterprise]). Os projetos permitem atribuir permissões diferentes a um único usuário que determina os direitos de acesso desse usuário para cada projeto. Esses projetos distintos podem ser comparados à maneira como os conjuntos de relatórios funcionam no [!DNL Adobe Analytics]. Cada projeto pode ter usuários específicos com funções específicas que se aplicam a um conjunto de propriedades. O resultado é que os clientes podem restringir o acesso de exibição, edição e aprovação de seus usuários com base na região, no ambiente (desenvolvimento/preparo/produção), no canal ou em outros critérios personalizados, conforme mostrado abaixo:

![imagem de permissões](assets/permissions.png)

Por exemplo, um usuário específico pode ter acesso de &quot;aprovação&quot; nos sites das Américas, mas apenas de &quot;visualização&quot; no aplicativo móvel Europeu. Esse mesmo usuário pode não ter acesso para ver as atividades oferecidas nas propriedades da Web e de dispositivos móveis na região APAC.

O novo modelo [!DNL Target] **[!UICONTROL Permissões]** tem as mesmas três funções de permissão (Observador, Editor e Aprovador). No entanto, as funções de permissão de um usuário podem ser atribuídas separadamente para páginas, propriedades ou sites individuais, conforme mostrado abaixo:

![permissões_3 imagem](assets/permissions_3.png)

Neste exemplo, Jan tem permissões de Aprovador para a página inicial dos EUA e o site dos EUA, bem como permissões de Observador para o site da França.

Além disso, Jan não pode ver as páginas, propriedades ou sites em [!DNL Target] para os quais não tem permissão, conforme mostrado abaixo:

![permissões_4 imagem](assets/permissions_4.png)

Neste exemplo, Jan não pode ver as páginas do produto, o site da Rússia e o site de carreiras.

## Cenários de caso de uso {#use-cases}

Os seguintes casos de uso podem ser úteis para entender como as propriedades, projetos, funções e permissões podem ajudar a atingir as metas de marketing com o [!DNL Target]:

### Organização multinacional

Uma organização multinacional pode ter um espaço de trabalho para suas páginas da Web, propriedades ou sites na Europa e outro espaço de trabalho para suas páginas, propriedades ou sites da Web nos EUA. Após uma reorganização, usando as personalidades nas ilustrações acima, os espaços de trabalho e as permissões podem ser configurados de forma semelhante ao seguinte:

* **Jan:** Jan é a responsável pela otimização no Centro de excelência das páginas, propriedades e sites dos Estados Unidos de sua organização. Ela provavelmente tem direitos de administrador do sistema no [!DNL Adobe Experience Cloud].

  Em sua função, ela tem permissões de Aprovador para a página inicial dos EUA e o site dos EUA. Com a permissão do Aprovador, ela pode criar, editar e ativar ou parar atividades.

  Jan também consulta a equipe de otimização na França e, portanto, tem permissões de Observador para o site da França, que lhe dão acesso somente leitura às atividades. Jan pode exibir atividades, mas não pode criá-las ou editá-las.

  Como Jan não tem nenhuma função que exija que ela veja as Páginas dos produtos, o site da Rússia ou o site de carreiras, ela não consegue ver as atividades desses sites.

* **Ernie:** Ernie é gerente de marketing da organização e encarregado pelo marketing nos Estados Unidos.

  Como Ernie é relativamente novo na organização e inexperiente com o [!DNL Target], ele tem permissões de Editor para a página inicial dos EUA, o site dos EUA e as páginas dos produtos. Com permissões de Editor, Ernie pode criar e editar atividades antes que elas entrem ao vivo. Ele não pode aprovar o lançamento de uma atividade. Alguém com permissão de Aprovação, como Jan, deve aprovar a atividade antes que ela possa ser colocada em produção.

  Como Ernie não tem nenhuma função que exija que ele veja o site da Rússia, o site da França ou o site de carreiras, ele não consegue ver as atividades desses sites.

* **Diana:** Diana agora é Analista da organização e recebeu permissões de Observador para a página inicial dos EUA, o site dos EUA, as páginas dos produtos, o site da Rússia e o site da França, que lhe dão acesso somente leitura às atividades. Diana pode exibir atividades, mas não pode criá-las ou editá-las.

  Como Diana não tem nenhuma função que a exija ver o site de carreiras, ela não pode ver as atividades desse site.

### Organização multimarcas

Uma organização multimarca pode ter um espaço de trabalho separado para as páginas da Web, propriedades ou sites de cada marca. Após uma reorganização, usando as personalidades nas ilustrações acima, os projetos e as permissões podem ser configurados de forma semelhante à seguinte:

* **Jan:** Jan é a Chefe de Otimização no Centro de Excelência de uma organização de cuidados de saúde que opera nos ramos de produtos hospitalares e de consumo. Ela provavelmente tem direitos de administrador do sistema no [!DNL Adobe Experience Cloud].

  Em sua função, ela tem permissões de Aprovador para o site do Hospital. Com a permissão do Aprovador, ela pode criar, editar e ativar ou parar atividades.

  Jan também consulta a equipe de otimização no espaço consumidor-produtos e, portanto, tem permissões de Observador para esse site, que lhe dão acesso somente leitura às atividades. Jan pode exibir atividades, mas não pode criá-las ou editá-las.

* **Ernie:** Ernie é gerente de marketing da organização e encarregado pelo marketing no ramo de produtos para o consumidor.

  Como Ernie é relativamente novo na organização e inexperiente com [!DNL Target], ele tem permissão de Editor para o Site do Consumidor. Com permissões de Editor, Ernie pode criar e editar atividades antes que elas entrem ao vivo. Ele não pode aprovar o lançamento de uma atividade. Alguém com permissões de Aprovação para o Site do consumidor, mas não Jan neste cenário, deve aprovar a atividade antes que ela possa ser colocada em produção.

  Como Ernie não tem nenhuma função que exija que ele veja o site do hospital, ele não consegue ver as atividades desse site.

* **Diana:** Diana agora é uma analista da organização e recebeu permissões de observador para o site do hospital e do consumidor, o que lhe dá acesso somente leitura às atividades. Diana pode exibir atividades, mas não pode criá-las ou editá-las.

## Pontos de contato da interface do [!DNL Target] para propriedades e permissões {#touch-points}

A nova funcionalidade de Permissões pode ser vista em vários locais na interface do usuário do [!DNL Target]:

* **Lista suspensa Espaço de trabalho (Perfil do produto):** a lista suspensa Espaço de trabalho é exibida na parte superior das páginas **[!UICONTROL Atividades]**, **[!UICONTROL Públicos]** e **[!UICONTROL Ofertas]**. Select o espaço de trabalho desejado para filtrar a lista e exibir apenas os itens nesse espaço de trabalho.
* **Criação da atividade:** uma atividade foi criada no espaço de trabalho selecionado no momento. A primeira caixa de diálogo oferece opções de seleção de canal para escolher o canal desejado para a atividade: Web, Aplicativo móvel, Email ou Outro/API.
* **Criação de público-alvo:** um público-alvo foi criado no espaço de trabalho selecionado no momento.
* **Lista de públicos-alvo:** os públicos-alvo podem ser movidos entre espaços de trabalho usando a opção **[!UICONTROL Mais Ações]** > [!DNL Move] na página **[!UICONTROL Públicos-alvo]**.
* **Criação da oferta:** uma oferta foi criada no espaço de trabalho selecionado no momento.
* Página **Propriedades (Administração > Propriedades):** Use a caixa **[!UICONTROL Pesquisa]** para pesquisar a lista **[!UICONTROL Propriedade]**.

## Avisos {#caveats}

Considere o seguinte ao usar ou configurar propriedades e permissões no [!DNL Target] Premium.

**Espaços de trabalho**

* **Importante:** não exclua espaços de trabalho com atividades. Se um espaço de trabalho com atividades do for excluído, trabalhe com o Atendimento ao cliente para recuperar essas atividades.
* Os usuários não podem mover recursos de um espaço de trabalho (perfil do produto) para outro. Entretanto, é possível copiar.
* Ao utilizar a exibição Todos os espaços de trabalho:

  * Atividades, públicos e ofertas estão visíveis para todos os espaços de trabalho aos quais o usuário tem as funções e permissões adequadas para acessar o.
  * Selecionar a exibição **[!UICONTROL Todos os meus espaços de trabalho]** adiciona uma coluna às páginas Atividades, Públicos-alvo e Ofertas. Essa coluna lista o espaço de trabalho do item e a permissão de usuário associada a esse item (Observador, Editor ou Aprovador).
  * Ao criar uma atividade, público ou oferta na visualização Todos os meus espaços de trabalho, o espaço de trabalho onde o item será criado deve ser selecionado. Somente espaços de trabalho para os quais o usuário tem a permissão Editor ou Aprovador podem ser selecionados.
  * Ao copiar uma atividade, público ou oferta na visualização Todos os meus espaços de trabalho, o espaço de trabalho para onde o item deve ser copiado deve ser selecionado. Somente espaços de trabalho para os quais o usuário tem a permissão Editor ou Aprovador podem ser selecionados.

**Configurações de administração**

* Qualquer configuração nas páginas **[!UICONTROL Administração]** a seguir pode ser controlada por qualquer **[!UICONTROL Aprovador]** em qualquer espaço de trabalho: **[!UICONTROL Visual Experience Composer]**, **[!UICONTROL Relatórios]**, **[!UICONTROL Configuração do Scene7]**, **[!UICONTROL Implementação]**, **[!UICONTROL Propriedades]**, **[!UICONTROL Hosts]**, **[!UICONTROL Ambientes]**, **[!UICONTROL Tokens de Resposta]** e **[!UICONTROL Usuários]**.

**Recursos no modelo de Permissões Empresariais**

* Atividades, públicos-alvo e ofertas de código criadas em [!DNL Target Standard] ou [!DNL Target Premium] estarão disponíveis para uso depois que o cliente for habilitado para permissões. Os clientes devem ter direito a [!DNL Target Premium].
* As propriedades podem ser adicionadas às atividades existentes no Workspace padrão. No entanto, esta abordagem está sujeita a alterações.
* Somente os novos recursos (como atividades, ofertas de código e públicos-alvo) criados em [!DNL Target Premium] após a habilitação das Permissões empresariais podem ser restritos por permissões.
* Os recursos externos estão disponíveis somente para os usuários do Espaço de trabalho padrão. A função de um usuário no Workspace padrão se aplica globalmente (a todas as solicitações [!DNL Target] e todos os recursos [!DNL Target]).

**Recursos fora do modelo de Permissões Empresariais**

* Ofertas de imagem. O Assets armazenado em `https://[tenantName].marketing.adobe.com/content/mac/[tenantName]/target/offers.html#image-library` não pode ser controlado atualmente pelo modelo de Permissões Empresariais.
* Todos os recursos do Recommendations, incluindo Biblioteca de critérios, Biblioteca de design, Catálogo e Configuração de recomendações.
* Os recursos existentes (como atividades, ofertas de código e públicos-alvo) criados em [!DNL Target Premium] antes da habilitação das Permissões empresariais podem ser copiados, mas não podem ser movidos para outros espaços de trabalho.
* Atividades, públicos, ofertas de código, ofertas de imagem ou qualquer outro recurso criado com as seguintes soluções ou métodos não podem ser controlados pelo modelo de Permissões empresariais, mas fazem parte do Workspace Padrão: [!DNL Target Classic], [!DNL Adobe Experience Manager] (AEM), [!DNL Adobe Mobile Services] e recursos criados por meio da API. Os recursos criados por meio da API incluem atividades, públicos-alvo, ofertas de código e ofertas de imagem.
* A funcionalidade Permissões de usuário do Enterprise não é compatível com chamadas de API do Adobe Developer.

**Rastreamento de cliques e redirecionamentos**

* O `clickTracking` e os redirecionamentos funcionam quando o link ou a página de destino fazem parte de uma propriedade incluída na atividade. Além disso, `clickTracking` pode não funcionar ao usar a função `targetPageParams()`. A função `targetPageParamsAll()` é recomendada.
* Atualmente, o [!DNL Target] exige que um token `at_property` esteja presente nas páginas em que ocorre o rastreamento. Se o token for (1) não presente, (2) não detectado no momento da configuração da atividade (no VEC) ou (3) não passado para a chamada `clickTracking` [!DNL Target] por meio da função `targetPageParamsAll()`, a métrica não será aumentada e exibida como &quot;0&quot;.
* O mesmo se aplica a atividades que usam redirecionamentos. A página de destino deve ter um token `at_property` e ser reconhecida no momento da configuração dentro do VEC.
* Em uma versão futura, o [!DNL Target] funcionará em páginas em que nenhum token `at_property` está presente ou páginas em que um token `at_property` diferente estiver presente.

**Problema conhecido**

* Ao visualizar os públicos-alvo da página **[!UICONTROL Públicos-alvo]**, a página é carregada mais lentamente do que o esperado. Interagir com a barra de pesquisa de qualquer maneira faz com que os públicos-alvo sejam exibidos mais rapidamente. Esse problema é conhecido e será corrigido em uma atualização futura. Isso não afeta a seleção de públicos-alvo durante o fluxo de trabalho de criação da atividade.

## Perguntas frequentes {#faqs}

+++ O que acontece se um usuário tiver várias funções e permissões? {#multiple-roles}

Se um usuário tiver várias funções e permissões, a função com a permissão mais alta será aplicada. Por exemplo, se um usuário tiver as funções **[!UICONTROL Observador]** e **[!UICONTROL Aprovador]**, a função **[!UICONTROL Aprovador]** será aplicada.

+++

+++ Posso mover uma atividade de um espaço de trabalho para outro?

As atividades não podem ser movidas de um espaço de trabalho para outro. No entanto, uma atividade pode ser copiada para qualquer espaço de trabalho, mas os dados de relatórios não são transferidos. Para obter mais informações, consulte [Copiar/Editar uma atividade ao usar espaços de trabalho](/help/main/c-activities/edit-activity.md#section_45A92E1DD3934523B07E71EF90C4F8B6).

As atividades criadas antes da migração continuam sendo executadas da mesma maneira no Espaço de trabalho padrão, a menos que sejam editadas e atribuídas a propriedades. As atividades em um espaço de trabalho específico respeitam a propriedade atribuída a esse espaço de trabalho e, portanto, o comportamento pode não permanecer o mesmo de antes da migração.

+++

+++ Posso mover um público-alvo de um espaço de trabalho para outro? {#move-audience}

Sim, os públicos-alvo podem ser movidos entre espaços de trabalho usando a opção **[!UICONTROL Mais Ações]** na página **[!UICONTROL Públicos-alvo]**.

1. Clique no botão **[!UICONTROL Mais Ações]** (as três elipses) e clique em **[!UICONTROL Mover]**.

   ![Mais Ações > Mover](/help/main/administrating-target/c-user-management/property-channel/assets/move-audience.png)

1. Select o espaço de trabalho desejado na lista suspensa **[!UICONTROL Workspace]** e clique em **[!UICONTROL Mover]**.

   ![Selecione o público desejado para mover para o novo espaço de trabalho](/help/main/administrating-target/c-user-management/property-channel/assets/workspace-move.png)

>[!NOTE]
>
>O usuário deve ter os direitos apropriados para editar um público-alvo. Além disso, o público-alvo não deve ser usado em outras atividades. Se o público-alvo for usado em outras atividades e ainda precisar ser movido para outro espaço de trabalho, remova o público-alvo das outras atividades em que é usado.

+++

+++ Por que recebo uma mensagem de erro indicando que nenhuma propriedade está associada a essa atividade, mesmo que haja uma propriedade atribuída?

Se [!DNL Target] foi implementado com marcas em [!DNL Adobe Experience Platform] e uma mensagem de erro indica que não há propriedade associada à atividade, passe o parâmetro `at_property` com a função `targetPageParams`.

+++

+++ As conversões de rastreamento de cliques são registradas se uma página redirecionada e o URL da atividade pertencerem a propriedades diferentes?

O rastreamento de cliques não é registrado nas páginas em que a página e o URL da atividade pertencem a propriedades diferentes.

Considere a seguinte situação

* A página 1 pertence à Propriedade 1.
* A página 2 pertence à Propriedade 2.
* Na atividade, a Página 1 redireciona para a Página 2, que contém rastreamento de cliques.

Quando um visitante abre a Página 1 em um navegador, ele é redirecionado para a Página 2. Como a Página 2 não está qualificada para fornecer a atividade, sua chamada [!DNL Target] não terá rastreamentos de cliques na resposta.

Se a página de redirecionamento e o URL da atividade pertencerem à mesma propriedade, o rastreamento de cliques funcionará como esperado. Para obter mais informações, consulte [Rastreamento de cliques](/help/main/c-activities/r-success-metrics/click-tracking.md).

+++

## Vídeos de treinamento {#training-videos}

Os vídeos a seguir contêm mais informações sobre os conceitos discutidos neste artigo.

+++ Vídeo de treinamento de permissões empresariais

Objetivos de aprendizagem:

* Os três níveis de função que [!DNL Adobe Target] usuários podem ter
* Os conceitos de Propriedades e Espaços de Trabalho e como esses limites e agrupamentos funcionam para permitir o controle sobre os níveis de acesso dos usuários
* Exemplos de propriedades diferentes a serem considerados por uma organização

>[!VIDEO](https://video.tv.adobe.com/v/19042/)

+++

+++ Horário comercial: espaços de trabalho do Target Premium

Este vídeo é uma gravação de &quot;No expediente&quot;, uma iniciativa da equipe de Atendimento ao cliente da Adobe. Abrange os seguintes tópicos:

* Criação de um espaço de trabalho (perfil do produto)
* Criação de propriedades
* Adição de usuários
* Atualização da implementação

A interface do usuário do menu [!DNL Target] **[!UICONTROL Administração]** (antiga **[!UICONTROL Configuração]**) foi reprojetada para fornecer desempenho aprimorado, reduzir o tempo de manutenção necessário ao lançar novos recursos e melhorar a experiência do usuário em todo o produto. As informações do vídeo a seguir estão corretas, mas as opções podem estar em locais um pouco diferentes.

>[!VIDEO](https://video.tv.adobe.com/v/23643/)

+++

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-c-user-management-property-channel-property-channel.md}}
