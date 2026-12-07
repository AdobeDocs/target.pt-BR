---
keywords: público-alvo, regras de público-alvo, criar público-alvo, criação de público-alvo
description: Saiba como criar públicos-alvo personalizados e salvá-los na biblioteca [!DNL Adobe Target] [!UICONTROL Públicos-alvo] para uso em atividades.
title: Como Construir Públicos?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 59057461-d958-4d38-9725-53aacbe1f7eb
TQID: https://experienceleague.adobe.com/-t5UqbGCl2EwCyScCq1B8X9bWxQQYWSd0e7RBoUoYQg
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '544'
ht-degree: 18%
---
# Criar públicos em [!DNL Target] {#create-audience}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como as regras de público-alvo funcionam e como criar um público-alvo, ou copiar um já existente, e salve-o na biblioteca **[!UICONTROL Públicos-alvo]**.

>[!ENDSHADEBOX]

Públicos personalizados salvos na biblioteca [!DNL Adobe Target] **[!UICONTROL Públicos-alvo]** podem ser reutilizados em qualquer atividade. Um público-alvo existente também pode ser copiado e editado para criar um público-alvo semelhante, e vários públicos-alvo podem ser [combinados](/help/main/c-target/combining-multiple-audiences.md).

## Como as regras de público-alvo funcionam {#audience-rules}

Os públicos-alvo são definidos por regras que determinam quem está incluso ou foi excluído de uma atividade no [!DNL Target]. Uma definição de público-alvo pode incluir diversas regras, e cada uma delas pode incluir vários parâmetros. Definições de público-alvo complexas usam os operadores booleanos AND e OR para combinar regras e parâmetros, o que fornece controle detalhado sobre quais visitantes do site são contados como participantes da atividade.

| Operador | Um membro em potencial do público-alvo é incluído como um participante quando | Exemplo |
| --- | --- | --- |
| E | O visitante atende a *todas* as condições definidas. | Com uma regra de SO E uma regra de navegador, apenas os visitantes que usam o SO definido *e* com o navegador definido são incluídos na atividade. |
| OU | O visitante atende a *qualquer* condição definida única. | Com várias regras móveis conectadas por OR, os visitantes que atendem a *qualquer* dos critérios definidos são incluídos na atividade. |

Ambos os operadores booleanos podem ser misturados para criar regras complexas, mas os operadores no mesmo nível de regra devem corresponder. A interface de usuário aplica o operador correto automaticamente.

Por exemplo, a regra a seguir é direcionada a visitantes que usam [!DNL Chrome] *ou* [!DNL Firefox] em um computador [!DNL Windows]:

![Criar público-alvo](assets/audience_create.png)

>[!NOTE]
>
>Tenha cuidado para evitar criar regras que excluem todos membros em potencial do público-alvo. Por exemplo, não é possível alguém visitar sua página usando [!DNL Chrome] *e* [!DNL Firefox] simultaneamente.

## Criar um público-alvo {#create}

Crie um público-alvo para definir quem deve ver uma experiência e para reutilizar essa definição em outras atividades da biblioteca **[!UICONTROL Públicos-alvo]**.

1. Clique em **[!UICONTROL Públicos-alvo]** na barra de menu superior.

   ![imagem de audiences_list](assets/audiences_list.png)

1. Na lista **[!UICONTROL Públicos-alvo]**, escolha uma das seguintes opções:

   * **Criar um novo público-alvo:** Clique em **[!UICONTROL Criar público-alvo]**.
   * **Copiar um público-alvo existente:** Clique no ícone **[!UICONTROL Mais Ações]** ( ![Ícone Mais Ações](/help/main/assets/icons/MoreSmallListVert.svg) ) para o público-alvo copiar e clique em **[!UICONTROL Duplicar]**. A cópia pode ser editada para criar um público-alvo semelhante.

1. Digite um nome de público-alvo descritivo e exclusivo e uma descrição opcional. Os nomes dos públicos-alvo devem seguir estas regras:

   | Regra | Caracteres |
   | --- | --- |
   | Os nomes não podem começar com | `=  +  -  !  @` |
   | Os nomes não podem conter nenhuma das sequências de caracteres a seguir | `;=  ;+  ;-  ;@  ,=  ,+  ,-  ,@  ["  "]  ['  ]'` |

1. Arraste e solte os atributos desejados da lista **[!UICONTROL Atributos]** à esquerda do painel do audience builder.

   ![Arrastar e soltar atributos](assets/drag-attribute.png)

   Cada tipo de regra tem seus próprios parâmetros. Para obter mais informações, consulte [Categorias para públicos](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Defina os parâmetros da regra.

   Por exemplo, o público-alvo a seguir é direcionado aos visitantes de Utah que usam o sistema operacional [!DNL Macintosh].

   ![Público de Utah/Macintosh](assets/adience-builder.png)

1. (Opcional) Continue adicionando e definindo os atributos desejados.

   Para criar outro contêiner, clique em **[!UICONTROL Adicionar contêiner]** ou arraste outro atributo para o painel do audience builder. Em seguida, ajuste o operador (AND ou OR) na lista suspensa.

1. Clique em **[!UICONTROL Concluído]**.

   Públicos-alvo criados recentemente aparecem na lista após alguns segundos de processamento. Se o público-alvo não for exibido imediatamente, procure-o ou atualize a lista.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre como criar públicos-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-create-audience.md}}
