---
keywords: host;hosts;grupo de hosts;solução de problemas;práticas recomendadas;ubox;redireciona;redirecionar;lista de permissões;incluo na lista de permissões;lista de bloqueios;incluir na lista de bloqueios
description: Saiba como organizar os sites e ambientes de pré-produção para facilitar o gerenciamento e gerar relatórios separados no Adobe [!DNL Target].
title: Hosts
feature: Administration & Configuration
role: Admin
level: Intermediate
exl-id: 31c661c0-686d-440e-ad58-864fb853b1c4
TQID: 'https://experienceleague.adobe.com/xgqNVseu3l-0JjsJuUp74zkyYDAs3klz1YllL64vHWo'
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: c93393a4-e558-47e1-992e-c91ed4d480ce
    internal-label: Implementation
  - id: f69bc5f1-ebdb-4306-a281-f2e77daf734c
    internal-label: Activities and tests
  - id: dfc8a233-f2b5-4811-bf63-b4262aebc5a5
    internal-label: Administration and configuration
subfeature_v2:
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 60553a251a16f32ddc57cdbfb6d53a5d9e5e06b7
workflow-type: tm+mt
source-wordcount: '1016'
ht-degree: 6%
---
# Hosts {#hosts}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como o [!DNL Target] reconhece hosts, como gerenciá-los com classificação, pesquisa, incluis na lista de permissões e exclusão e como solucionar problemas comuns de host.

>[!ENDSHADEBOX]

Organize os sites e ambientes de pré-produção para facilitar o gerenciamento e gerar relatórios separados no [!DNL Adobe Target]. O objetivo principal do gerenciamento de hosts é assegurar que nenhum conteúdo inativo seja exibido acidentalmente nos sites. O gerenciamento de host também separa os dados do relatório por [ambiente](/help/main/administrating-target/environments.md).

Um host é qualquer domínio a partir do qual uma solicitação [!DNL Target] é feita. Em um site, geralmente é a propriedade `location.hostname` da URL que está fazendo a solicitação [!DNL Target].

Por padrão, o [!DNL Target] não limita os hosts que podem fazer [!DNL Target] solicitações e receber [!DNL Target] respostas. Quando novos hosts fazem solicitações, eles funcionam automaticamente. Esse processo também permite testes em domínios diferentes que são desconhecidos ou não podem ser previstos. Para substituir esse comportamento padrão, configure um incluo na lista de permissões ou para limitar com quais hosts funciona [!DNL Target].

{{permissions-update}}

Para gerenciar hosts, clique em **[!UICONTROL Administração]** > **[!UICONTROL Hosts]**.

## Reconhecer hosts {#recognizing-hosts}

>[!NOTE]
>
>O ambiente de **[!UICONTROL Produção]** não pode ser excluído, mesmo se for renomeado. Pressupõe-se que esse ambiente seja onde as atividades finais e ativas e os testes são atendidos. O ambiente padrão não permite que campanhas inativas sejam visualizadas.

Para reconhecer um host e adicioná-lo à lista **[!UICONTROL Hosts]**, as seguintes condições devem ser atendidas:

* Pelo menos uma solicitação [!DNL Target] deve existir no host.
* Uma página no host deve ter uma referência at.js precisa e uma solicitação [!DNL Target] ou uma solicitação [!DNL Target] global gerada automaticamente.
* A página com a solicitação [!DNL Target] deve ser visualizada em um navegador.

Após a visualização da página, o host é listado na lista **[!UICONTROL Hosts]**. Isso permite que o host seja gerenciado em um ambiente e que as atividades e os testes sejam visualizados e iniciados. Isso inclui quaisquer servidores de desenvolvimento pessoal.

Para garantir que um host seja reconhecido após ser adicionado à lista **[!UICONTROL Hosts]**:

1. Clique em **[!UICONTROL Administração]** > **[!UICONTROL Hosts]**.

   ![Menu Host](assets/hosts.png)

1. Se o host não estiver listado, atualize o navegador.

   Por padrão, um host recém-reconhecido é colocado no ambiente **[!UICONTROL Produção]**. O ambiente de **[!UICONTROL Produção]** é o mais seguro porque não permite que atividades inativas sejam visualizadas desses hosts.

1. Se necessário, clique no ícone **[!UICONTROL Mover]** ( ![ícone mover](/help/main/assets/icons/MoveTo.svg) ) para mover o host para o **[!UICONTROL Desenvolvimento]**, **[!UICONTROL Preparo]** ou outro ambiente.

1. Para classificar a lista de **[!UICONTROL Hosts]**, clique em qualquer cabeçalho de coluna (**[!UICONTROL Nome]**, **[!UICONTROL Ambiente]** ou **[!UICONTROL Última Solicitação]**) para classificar a lista em ordem crescente ou decrescente.

1. Para pesquisar a lista **[!UICONTROL Hosts]**, digite um termo de pesquisa na caixa **[!UICONTROL Pesquisar Hosts]**.

1. Na lista **[!UICONTROL Hosts]**, clique no ícone **[!UICONTROL Excluir]** ( ![Ícone Excluir](/help/main/assets/icons/DeleteOutline.svg) ).

1. Clique em **[!UICONTROL Excluir]** para confirmar a exclusão.

   >[!NOTE]
   >
   >O host será listado novamente se alguém navegar para uma página que contenha uma solicitação [!DNL Target] no host.

## Criar um incluo na lista de permissões {#allowlist}

Um incluo na lista de permissões especifica os hosts (domínios) autorizados a enviar [!DNL Target] solicitações para [!DNL Target]. Todos os outros hosts que geram solicitações recebem uma resposta comentada de erro de autorização.

Por padrão, qualquer host que contenha uma solicitação [!DNL Target] é registrado com [!DNL Target] no ambiente **[!UICONTROL Produção]** e tem acesso a todas as atividades ativas e aprovadas. Quando essa abordagem não for a desejada, use o incluo na lista de permissões para registrar os hosts específicos que estão qualificados para fazer [!DNL Target] solicitações e receber conteúdo de [!DNL Target]. Todos os hosts continuam a ser exibidos na lista **[!UICONTROL Hosts]**, e os ambientes ainda podem agrupar esses hosts e atribuir diferentes níveis a cada um, como se o host pode ver atividades ativas e inativas.

>[!IMPORTANT]
>
>**Práticas recomendadas de segurança:** Quando a funcionalidade de ubox de [!DNL Target] é usada, este incluo na lista de permissões também controla a lista de domínios para os quais [redirecionadores](https://experienceleague.adobe.com/docs/target-dev/developer/implement-email/working-with-redirectors.html?lang=pt-BR){target=_blank} podem navegar. Adicione todos os domínios para os quais você deseja redirecionamentos quando o ubox fizer parte da implementação. Se o incluo na lista de permissões não for especificado, [!DNL Adobe] não poderá verificar as URLs de redirecionamento e proteger contra possíveis redirecionamentos mal-intencionados.
>
>O incluo na lista de permissões tem prioridade sobre os ambientes. Limpe todos os hosts antes de usar o recurso incluir na lista de permissões, para que somente os hosts permitidos pelo incluo na lista de permissões apareçam na lista de hosts. Os hosts podem então ser movidos para o ambiente desejado.

Para criar um incluo na lista de permissões:

1. Na lista **[!UICONTROL Hosts]**, clique em **[!UICONTROL Autorizar Hosts]**.

   ![Menu Host](assets/host_create.png)

1. Habilite a opção **[!UICONTROL Habilitar hosts autorizados para entrega de conteúdo]**.

1. Adicione os hosts desejados na caixa **[!UICONTROL Host contém]**.

   Vários hosts podem ser listados, cada um na própria linha.

   ![Menu Host](assets/host_create_2.png)

1. Para criar um grupo de hosts (domínios) que não pode enviar [!DNL Target] solicitações para [!DNL Target], adicione os hosts desejados na caixa **[!UICONTROL Host não contém]**.

   Vários hosts podem ser listados, cada um na própria linha.

1. Clique em **[!UICONTROL Salvar]**.

Se uma solicitação [!DNL Target] for feita em um host não autorizado, a chamada responderá com `/* no display - unauthorized mbox host */`.

Quando `mboxHost` é passado em uma chamada de API, a conversão é registrada para o ambiente que é passado. Se nenhum ambiente for passado, o host na chamada assumirá como padrão **[!UICONTROL Produção]**.

>[!NOTE]
>
>A lista **[!UICONTROL Hosts Autorizados]** é usada para hosts [!DNL Target] e hosts de redirecionamento padrão. Adicione todos os domínios existentes aprovados para usar o [!DNL Adobe Target] JavaScript SDK (at.js) *e* todos os domínios usados nas URLs de redirecionamento padrão da ubox. Adicione quaisquer novos domínios semelhantes ao incluo na lista de permissões no futuro.


## Solução de problemas de hosts {#troubleshooting-hosts}

Tente as seguintes dicas de solução de problemas quando ocorrerem problemas com hosts:

* **O host não aparece na lista da conta.**

  * Atualize a página **[!UICONTROL Hosts]** do navegador.
  * Confirme se a solicitação [!DNL Target] está correta, incluindo a referência à at.js.
  * Tente navegar para uma das solicitações [!DNL Target] no host. É possível que nenhuma solicitação [!DNL Target] no host tenha sido renderizada em um navegador.

* **Domínios aleatórios ou desconhecidos aparecem na lista de Hosts.**

  Um domínio aparece na lista quando uma solicitação para [!DNL Target] é feita no domínio, ou seja, quando o domínio chama at.js. Por exemplo, quando alguém copia uma página da Web para outro servidor, esse domínio aparece na lista. Domínios de mecanismos de aranha, sites de tradutores de idiomas ou drives de disco locais também podem ser exibidos. Quando o domínio listado não for um que a equipe usa, clique em **[!UICONTROL Excluir]** para removê-lo.

* **Uma solicitação [!DNL Target] retorna `/* no display - unauthorized mbox host */`.**

  Essa resposta significa que a solicitação foi feita em um host não autorizado. Consulte [Criar um incluo na lista de permissões](#allowlist).

{{$include /help/_includes/do-not-localize/administrating-target/ai-augmented-hosts.md}}
