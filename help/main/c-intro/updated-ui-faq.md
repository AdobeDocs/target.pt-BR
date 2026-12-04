---
keywords: interface do usuário de destino;interface do usuário;perguntas frequentes;faq
description: Perguntas e respostas sobre a interface do usuário do [!DNL Target]t atualizada.
title: Onde posso encontrar perguntas frequentes sobre a interface do usuário atualizada do [!DNL Target]?
feature: Overview
hide: true
hidefromtoc: true
role: User, Admin, Developer
level: Intermediate
exl-id: 75db4791-ca51-472d-99dd-583f7a74b222
TQID: 'https://experienceleague.adobe.com/yMMNq7GL-lvpzJL9nw9mPm8QHmp0A0hgDK3spB1Z2r0'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 5563eeda339546c60472e8edcb3e719f5c51f0b6
workflow-type: tm+mt
source-wordcount: '2010'
ht-degree: 1%
---
# Perguntas frequentes sobre atualização da interface do usuário do [!DNL Target]

Nova em 2025, a interface de usuário reprojetada do [!DNL Adobe Target] oferece uma experiência mais limpa e intuitiva para todos os usuários. Estas Perguntas frequentes abordam as principais atualizações na interface do usuário do [!DNL Target] e do **[!UICONTROL Visual Experience Composer]** (VEC), incluindo alterações de navegação, disposições de recursos e a remoção da alternância da interface temporária. Seja você um profissional de marketing, desenvolvedor ou administrador, este é o seu guia para uma transição suave e fluxos de trabalho mais inteligentes.

## A linha do tempo para a desativação da opção de versão da interface do usuário do Target foi atualizada?

+++Ver detalhes
A equipe do [!DNL Target] está oferecendo um recurso temporário que permite alternar entre a interface atualizada do usuário do [!DNL Target] e a versão herdada usando um botão de alternância. Essa opção está disponível somente durante a fase final de implantação da interface.

![Alternância da versão da interface do usuário de destino](/help/main/r-release-notes/assets/toggle.png)

Quando a implantação for concluída, o botão de alternância será removido e todos os usuários farão a transição permanentemente para a interface atualizada. A [!DNL Adobe] recomenda um planejamento antecipado, pois esse recurso será eliminado em breve.

### Linha do tempo de descontinuação

Devido aos problemas recentes identificados, relacionados principalmente a personalizações complexas de clientes, a equipe do [!DNL Target] ajustou a linha do tempo de desativação:

* **17 de junho de 2025**: todas as Organizações IMS foram habilitadas para a interface do usuário [!DNL Target] atualizada, para usuários específicos ou em toda a organização, para começar a testar a nova experiência.

* **30 de junho de 2025**: a [interface atualizada [!DNL Target] 4&rbrace; se tornou a experiência padrão para todas as organizações IMS que habilitaram a alternância de versão da interface do usuário.](/help/main/c-intro/understand-the-target-ui.md)

  * Os clientes que atualmente veem a interface herdada, por padrão, agora veem a interface atualizada ao fazer logon.
  * O botão de alternância da versão da interface do usuário permanece disponível até o final de julho, permitindo que os usuários alternem de volta, se necessário.

  >[!IMPORTANT]
  >
  > A [!DNL Adobe] recomenda o uso da interface atualizada do usuário do [!DNL Target]. Retorne à interface herdada somente se ocorrer um problema de bloqueador devido a [limitações do comportamento de alternância](#limitations).

* **15 de julho a 30 de julho de 2025**: o botão de alternância da versão da interface do usuário será desabilitado permanentemente em fases. As organizações IMS afetadas não podem mais reverter para a interface do usuário herdada.

  * As exceções são analisadas caso a caso.
  * Atrasos na desativação do botão de alternância são concedidos apenas brevemente (alguns dias), enquanto problemas de bloqueador são resolvidos.

Entre em contato com o [Atendimento ao cliente da Adobe](/help/main/cmp-resources-and-contact-information.md#/help/main/cmp-resources-and-contact-information.md) se tiver dúvidas ou se antecipar problemas durante essa transição.

### Limitações do comportamento de alternância da interface {#limitations}

As informações a seguir descrevem as limitações que você deve conhecer ao optar por usar a opção de versão:

* **Visibilidade das novas atividades**: as atividades criadas na interface atualizada não estarão visíveis se você voltar para a interface herdada.
* **Editar atividades existentes**: as alterações feitas nas atividades existentes (originalmente criadas na interface herdada) ao usar a interface atualizada são publicadas no seu site. No entanto, essas atualizações não estarão visíveis na interface herdada se você voltar; somente as últimas atualizações feitas na interface herdada aparecerão lá.
* **Consistência dos detalhes da atividade**: as alterações mais recentes, independentemente da interface do usuário usada, são refletidas em seu site ativo. No entanto, a interface herdada mostra apenas as alterações mais recentes feitas nessa versão. Essa situação pode causar confusão se as atividades editadas na interface atualizada forem diferentes do que você vê na interface herdada.

### Mais recursos para saber mais sobre a interface atualizada

* [[!DNL Target] Perguntas frequentes sobre atualização da interface do usuário](/help/main/c-intro/updated-ui-faq.md): estas perguntas frequentes abordam perguntas comuns sobre a nova interface do usuário do [!DNL Target] e do **[!UICONTROL Visual Experience Composer]** (VEC), incluindo alterações de navegação, locais de recursos e a desativação da opção de versão temporária da interface do usuário. Seja você um profissional de marketing, desenvolvedor ou administrador, essas Perguntas frequentes ajudarão a fazer a transição descomplicada e a aproveitar ao máximo a interface atualizada.
* Notas de versão do [[!DNL Target Standard/Premium] 25.2.1 (17 de fevereiro de 2025)](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-2): fornece um resumo das principais alterações na interface do usuário do [!DNL Target] para **[!UICONTROL Atividades]**, **[!UICONTROL Recomendações]** e o **[!UICONTROL Visual Experience Composer]** (VEC).
* Notas de versão do [[!DNL Target Standard/Premium] 25.1.1 (9 de janeiro de 2025)](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): fornece um resumo das principais alterações na interface do usuário do [!DNL Target] para a **[!UICONTROL Biblioteca de Ofertas]**.
* [Compreender a [!DNL Target] Interface](/help/main/c-intro/understand-the-target-ui.md): fornece uma breve visão geral para ajudá-lo a se familiarizar com o [!DNL Target] e fornece links para informações mais detalhadas e instruções passo a passo.
* [[!UICONTROL Alterações do Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): a versão [!DNL Adobe Target Standard/Premium] 25.2.1 (17 de fevereiro de 2015) apresenta um **[!UICONTROL Visual Experience Composer]** (VEC) atualizado. Este artigo explica as diferenças entre as versões herdadas e atualizadas do VEC.
* [[!UICONTROL Opções do Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): este artigo explica a interface do usuário do VEC atualizada e suas opções.

+++

## Onde posso encontrar mais informações sobre a interface atualizada do usuário do [!DNL Target]?

+++Detalhes
Os recursos a seguir fornecem informações para saber mais sobre a interface do usuário do [!DNL Target] atualizada:

* Notas de versão do [[!DNL Target Standard/Premium] 25.1.1 (9 de janeiro de 2025)](/help/main/r-release-notes/release-notes-for-previous-releases.md#ui-update-1): fornece um resumo das principais alterações na interface do usuário do [!DNL Target] para a **[!UICONTROL Biblioteca de Ofertas]**.

* [Compreender a [!DNL Target] Interface](/help/main/c-intro/understand-the-target-ui.md): fornece uma breve visão geral para ajudá-lo a se familiarizar com o [!DNL Target] e fornece links para informações mais detalhadas e instruções passo a passo.

* [[!UICONTROL Alterações do Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/vec-changes.md): a versão [!DNL Adobe Target Standard/Premium] 25.2.1 (17 de fevereiro de 2015) apresenta um **[!UICONTROL Visual Experience Composer]** (VEC) atualizado. Este artigo explica as diferenças entre as versões herdadas e atualizadas do VEC.

* [[!UICONTROL Opções do Visual Experience Composer]](/help/main/c-experiences/c-visual-experience-composer/viztarget-options.md): este artigo explica a interface do usuário do VEC atualizada e suas opções.

+++

## A interface atualizada está disponível para todos os clientes atuais do [!DNL Target], [!UICONTROL Standard] e [!UICONTROL Premium]?

+++Detalhes
A interface atualizada está disponível para todos os clientes do [!DNL Target], **[!UICONTROL Standard]** e **[!UICONTROL Premium]**. Não é necessária nenhuma licença ou SKU atualizada.

Para obter mais informações sobre a implantação e a desativação da opção de versão temporária da interface, consulte [Atualizações sensíveis ao tempo que você precisa saber](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## A lista atual de bugs será corrigida antes que a interface herdada seja descontinuada?

+++Detalhes
A equipe do [!DNL Target] está ativamente cuidando dos problemas relacionados à nova implantação da interface do usuário. As atualizações e as melhorias contínuas estão detalhadas nas notas de versão.

Para obter mais informações sobre a implantação e a desativação da opção de versão temporária da interface, consulte [Atualizações sensíveis ao tempo que você precisa saber](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Os clientes podem solicitar que a versão da interface do usuário seja alternada para permanecer em suas contas se preferirem permanecer com a interface do usuário herdada?

+++Detalhes
A alternância da versão da interface do usuário é um recurso temporário que permite alternar entre a interface do usuário do [!DNL Target] atualizada e a versão herdada usando um botão de alternância. Essa opção está disponível somente durante a fase final de implantação da interface. Quando a implantação for concluída, o botão de alternância será removido e todos os usuários farão a transição permanente para a interface do usuário atualizada.

Há várias limitações no uso da versão da interface do usuário, incluindo a visibilidade de novas atividades, a edição de atividades existentes e a consistência dos detalhes da atividade.

Para obter mais informações, consulte [Atualizações sensíveis ao tempo que você precisa saber](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## O [!DNL Adobe] pode atrasar nossa migração para a interface do usuário atualizada até que a implantação completa seja concluída?

+++Detalhes
O [!DNL Target] não oferece a opção de atrasar ou personalizar o tempo das migrações da interface. Os clientes passam por fases, e a programação de implantação é gerenciada por [!DNL Adobe]. Para obter as atualizações mais recentes, consulte as notas de versão.

Há várias limitações no uso da versão da interface do usuário, incluindo a visibilidade de novas atividades, a edição de atividades existentes e a consistência dos detalhes da atividade.

Para obter mais informações, consulte [Atualizações sensíveis ao tempo que você precisa saber](/help/main/r-release-notes/release-notes.md#time-sensitive).

+++

## Como o VEC atualizado lida com as opções de reorganizar, redimensionar, mover, ocultar e remover e como essas opções diferem do VEC herdado? {#options}

+++Detalhes
**[!UICONTROL Reorganizar]**: no VEC herdado, a opção reorganizar usou uma sobreposição para permitir que os usuários reposicionassem um elemento em seu grupo irmão. O movimento limitou-se a mudar a ordem entre os elementos irmãos.

No VEC atualizado, essa funcionalidade é simplificada por meio de ações de avançar e retroceder. Esses controles ajustam a posição de um elemento no layout, tanto horizontal quanto verticalmente, deslocando-o para frente ou para trás na ordem de empilhamento.

**Redimensionar**: o recurso **[!UICONTROL Redimensionar]** está localizado no painel **[!UICONTROL Propriedades]**, na seção **[!UICONTROL Tamanho]**. Os usuários podem ajustar diretamente a largura e a altura de um elemento. As configurações avançadas incluem:

* Controles de largura e altura mín./máx.
* Configurações de comportamento de estouro.
* Opções de ajuste de objeto para elementos de mídia

Essas ferramentas fornecem controle preciso sobre as dimensões do elemento e o comportamento do layout.

**Mover**: a opção **[!UICONTROL Mover]** é encontrada no painel **[!UICONTROL Propriedades]** na seção **[!UICONTROL Posição]**. Essa opção permite que os usuários:

* Definir a posição do elemento (por exemplo, absoluta, relativa, fixa)
* Definir o índice z para camadas
* Escolher um tipo de posicionamento

O painel **[!UICONTROL Propriedades]** atualizado também oferece suporte a estilos embutidos personalizados, oferecendo flexibilidade quando as opções predefinidas não atenderem às necessidades de layout.

**[!UICONTROL Hide]**: o recurso **[!UICONTROL Hide]** está localizado no painel **[!UICONTROL Propriedades]**. Depois de selecionar um elemento, clique em **[!UICONTROL Ocultar Elemento]** para removê-lo da exibição sem excluí-lo. Isso é útil para gerenciar a visibilidade durante o design ou a pré-visualização.

**[!UICONTROL Remover]**: o recurso **[!UICONTROL Remover]** pode ser acessado pelo painel **[!UICONTROL Propriedades]**. Depois de selecionar um elemento, clique em Remover elemento para excluí-lo da página. Essa ação remove permanentemente o elemento do layout.

+++

## Posso recolher os painéis [!UICONTROL Componentes], [!UICONTROL Modificações] e [!UICONTROL Propriedades] para ampliar o painel [!UICONTROL Design]? {#collapse}

+++Detalhes

Sim, você pode recolher esses painéis para permitir expandir a tela **[!UICONTROL Design]** para facilitar a edição. Veja como:

>[!NOTE]
>
>O ícone **[!UICONTROL Mostrar Componentes]** ( ![Ícone Mostrar Componentes](/help/main/assets/icons/Add.svg) ) e o ícone **[!UICONTROL Mostrar Modificações]** ( ![Mostrar painel Modificações](/help/main/assets/icons/History.svg) ) atuam como alternadores para mostrar as opções apropriadas.

**Recolher o painel [!UICONTROL Componentes]**

Para recolher o painel **[!UICONTROL Componentes]** e ampliar a tela **[!UICONTROL Design]**, enquanto o painel **[!UICONTROL Componentes]** estiver aberto, clique no ícone ( ![Mostrar Componentes](/help/main/assets/icons/Add.svg) ).

**Recolher o painel [!UICONTROL Modificações]**

Para recolher o painel **[!UICONTROL Modificações]** e ampliar a tela **[!UICONTROL Design]** enquanto o painel **[!UICONTROL Modificações]** estiver aberto, clique no ícone **[!UICONTROL Mostrar Modificações]** ( ![Mostrar painel Modificações](/help/main/assets/icons/History.svg) ).

**Recolher o painel [!UICONTROL Propriedades]**

Para recolher o painel **[!UICONTROL Propriedades]** e ampliar a tela **[!UICONTROL Design]**, clique no ícone **[!UICONTROL Mostrar/Ocultar Propriedades]** ( ![ícone Propriedades](/help/main/assets/icons/Propertie.svg) ) à direita do painel para recolher ou exibir o painel **[!UICONTROL Propriedades]**.

+++

## Os estados [!UICONTROL Salvar como Rascunho] e [!UICONTROL Sincronização] ainda estão disponíveis?

+++Detalhes
Com as últimas atualizações na interface do usuário, os estados **[!UICONTROL Salvar como Rascunho]** e **[!UICONTROL Sincronização]** não estão mais disponíveis. Para obter mais informações, consulte Status em [Aplicar filtros à lista de Atividades](/help/main/c-activities/activities.md#filters).

+++

## Como posso saber se uma atividade foi criada ou editada na interface herdada ou na interface atualizada?

+++Detalhes
As atividades criadas ou editadas na interface atualizada seguem o mesmo fluxo de trabalho guiado de três etapas e podem incluir metadados ou formatações específicos da interface do usuário que não estão presentes nas atividades criadas herdadas. Embora não haja tag ou rótulo visível na interface, diferenças no layout, na estrutura ou nas opções disponíveis (como direcionamento aprimorado ou recursos de pré-visualização) podem indicar qual interface foi usada. Para obter uma identificação detalhada, verifique o histórico de alterações da atividade ou consulte os logs de implementação.

+++

## Quais são as diferenças entre criar ofertas na interface herdada e na interface atualizada? São necessários atributos adicionais?

+++Detalhes
A interface de usuário da **[!UICONTROL Biblioteca de Ofertas]** requer definições de atributo consistentes para todas as ofertas. Ao criar uma oferta somente de atividade (ad-hoc), os usuários também devem especificar um nome de oferta. Estas informações aparecem no **[!UICONTROL Experience Composer baseado em formulário]**, facilitando a identificação de ofertas sem revisar o código ou o conteúdo.

+++

## O que aconteceu com os links de pré-visualização da oferta na interface atualizada?

+++Detalhes
Os links de visualização do **[!UICONTROL Fragmento de experiência]** estão disponíveis no popover **[!UICONTROL Informações rápidas]**, exibido ao clicar no ícone de informações ( ![ícone de informações](/help/main/assets/icons/InfoOutline.svg) ) correspondente ao fragmento selecionado.

+++

## Preciso desabilitar o [!UICONTROL Enhanced Experience Composer] ao editar atividades existentes com a interface atualizada. O [!DNL Adobe] observou comportamento semelhante com outros clientes?

+++Detalhes
Sim. Ao usar o [!DNL Adobe Experience Cloud] [!DNL Visual Editing Helper extension], talvez seja necessário desabilitar o **[!UICONTROL Enhanced Experience Composer]** (EEC).

Para obter mais informações, consulte [Extensão do Auxiliar de edição visual](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/visual-editing-helper-extension.md).

+++

## Você pode me apontar os detalhes dos novos IPs para o incluir na lista de permissões?

+++Detalhes
Para obter mais informações sobre endereços IP que podem ser incluídos na lista de permissões, consulte os seguintes artigos:

* **Enhanced Experience Composer (EEC)**: consulte [O EEC não carregará uma URL interna de controle de qualidade que não esteja acessível no IP público](/help/main/c-experiences/c-visual-experience-composer/r-troubleshoot-composer/troubleshooting-issues-related-to-the-enhanced-experience-composer-eec.md#eec-ip-addresses)
* **[!UICONTROL Recommendations]**: consulte [Endereços IP usados pelos servidores de processamento de feed do Recommendations](/help/main/c-recommendations/c-recommendations-faq/ip-addresses-marketing-cloud.md).

+++

## O ambiente é redefinido para preparo por padrão na nova interface do usuário do Recommendations?

+++Detalhes
Agora, os ambientes assumem o padrão do último ambiente usado pelo cliente. Para alternar ambientes, use o seletor de **[!UICONTROL Ambiente]** no canto superior direito da interface do **[!UICONTROL Pesquisa de Catálogo]**.

![Opção de ambiente](/help/main/c-intro/assets/environmnent.png)

+++

## Quão complexo é conectar [!DNL Adobe Analytics] ou [!DNL Customer Journey Analytics] a [!DNL Target]?

+++Detalhes
Integrar o [!DNL Adobe Analytics] (AA) ou o [!DNL Customer Journey Analytics] (CJA) com o [!DNL Target] pode variar de esforço moderado a avançado, dependendo da sua configuração atual. Se você estiver usando o [!DNL Adobe Experience Platform] e tiver implementado o [!DNL Platform Web SDK], a integração será mais simples. No entanto, as implementações herdadas que usam at.js ou AppMeasurement podem exigir configuração adicional, incluindo:

* Habilitar a [integração do Analytics for Target (A4T)](/help/main/c-integrating-target-with-mac/a4t/a4t.md)
* Integrar [[!DNL Target] relatórios em [!DNL Adobe Customer Journey Analytics]](/help/main/c-integrating-target-with-mac/cja/target-reporting-in-cja.md).
* Mapear conjuntos de relatórios e visualizações de dados
* Garantir uma resolução de identidade consistente (ECID)
* Validar configurações de atribuição e coleção de dados

+++

{{$include /help/_includes/do-not-localize/c-intro/ai-augmented-updated-ui-faq.md}}
