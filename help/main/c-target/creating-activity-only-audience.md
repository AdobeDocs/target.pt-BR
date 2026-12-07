---
keywords: público-alvo, regras de público-alvo, criar público-alvo, criação de público-alvo, somente atividade, adhoc
description: Saiba como criar públicos-alvo somente de atividades no Adobe Target que são usados em uma única atividade.
title: Criar um público-alvo com apenas uma atividade
feature: Audiences
role: User
level: Intermediate
exl-id: 5fe0507a-75d1-47bc-a941-8c8eeeaf3b75
TQID: https://experienceleague.adobe.com/IWQT8Lw7uXxY8znUlzOIB-92M2sdjvMj91Ut-gAvZVU
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 15%
---
# Criar um público-alvo com apenas uma atividade {#activity-only-audience}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um público-alvo que seja usado somente em uma atividade e o que considerar ao trabalhar com públicos-alvo somente em atividades.

>[!ENDSHADEBOX]

Públicos somente atividade são criados no fluxo de trabalho guiado de três etapas do [!DNL Adobe Target] ao criar uma atividade. Esses públicos podem ser reutilizados na mesma atividade, mas não são armazenados na **[!UICONTROL Biblioteca de públicos]**, portanto, outras atividades não podem usá-los.

Públicos-alvo somente atividade proporcionam os seguintes benefícios:

* Eles são úteis quando um público-alvo é necessário apenas uma vez. Eles impedem que a **[!UICONTROL Biblioteca de públicos-alvo]** seja desorganizada com públicos-alvo que nunca serão usados novamente.
* Eles não estão visíveis na **[!UICONTROL Biblioteca de Públicos-alvo]**, portanto, estão protegidos contra alterações indesejadas por outros na organização.

## Criar um público-alvo com apenas uma atividade {#create}

Crie um público somente atividade quando o público-alvo for necessário somente em uma atividade, para que ele não seja armazenado na **[!UICONTROL Biblioteca de públicos-alvo]** e não possa ser alterado por outros na organização.

1. Ao criar uma [atividade](/help/main/c-activities/activities.md), na página **[!UICONTROL Direcionamento]**, selecione seu público-alvo e clique em **[!UICONTROL Substituir público-alvo]** no menu do painel direito.

   ![Opção Substituir público-alvo](assets/edit_audience.png)

1. Clique em **[!UICONTROL Criar público-alvo]**.

1. Clique em **[!UICONTROL Somente esta atividade]**.

   ![Opção somente esta atividade](assets/activity-only-aud.png)

1. Digite um nome de público-alvo descritivo.

1. Arraste e solte os atributos desejados no construtor de público-alvo.

   As regras permitem limitar o público-alvo a um subconjunto dos visitantes do site. Cada tipo de regra tem seus próprios parâmetros. Para obter mais informações, consulte [Categorias para públicos](/help/main/c-target/c-audiences/c-target-rules/target-rules.md#get-started-categories).

1. Clique em **[!UICONTROL Concluído]**.

## Considerações {#considerations}

Lembre-se das informações a seguir ao trabalhar com públicos somente atividade.

### Onde públicos-alvo somente de atividades são criados {#where-created}

* Públicos somente atividade podem ser criados no **[!UICONTROL Visual Experience Composer]** (VEC) ou no **[!UICONTROL Experience Composer baseado em formulário]**. Esta funcionalidade substitui as regras de refinamento nas versões anteriores do [!DNL Target].
* Os refinamentos das atividades existentes são migrados para públicos-alvo somente atividade.
* O tipo de público-alvo (biblioteca ou somente atividade) não pode ser alterado depois que o público-alvo é salvo.

### Status e visibilidade {#status}

* Públicos somente atividade têm status de **[!UICONTROL Usados]** ou **[!UICONTROL Não Usados]**. Públicos-alvo somente atividade não utilizados são exibidos até que a atividade seja salva. Se um público-alvo for deixado não utilizado quando a atividade for salva, uma mensagem de aviso informará que públicos-alvo somente de atividades não utilizados serão excluídos.
* Os detalhes da definição do público-alvo podem ser exibidos em um cartão pop-up acessado no seletor de público-alvo, sem abrir o público-alvo.

### Combinar públicos-alvo e excluir regras {#combine-exclude}

* Vários públicos-alvo podem ser [combinados](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) para criar públicos-alvo somente de atividades.
* Públicos somente atividade não são compatíveis com regras de exclusão. As seguintes alternativas permitem o uso de regras de exclusão:

  * [Crie e use um público-alvo de biblioteca](/help/main/c-target/c-audiences/create-audience.md) em vez de um público-alvo somente de atividade.
  * [Combine vários públicos-alvo de biblioteca](/help/main/c-target/combining-multiple-audiences.md#combine-audiences) (até 20) em um público-alvo somente de atividade. Ao combinar públicos-alvo, as regras de inclusão e exclusão em públicos-alvo de biblioteca individuais podem ser usadas mesmo quando o público-alvo combinado é salvo como um público-alvo somente de atividade.

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-creating-activity-only-audience.md}}
