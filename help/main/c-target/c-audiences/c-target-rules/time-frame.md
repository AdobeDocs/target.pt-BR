---
keywords: intervalo de tempo, data inicial, data final, datas inicial/final, intervalo de tempo, agenda do target, divisão de semana, divisão de dia, divisão
description: Saiba como usar datas e horas de início e término para direcionar os usuários que visitam seu site durante um período específico.
title: Posso direcionar visitantes que visitam meu site em horários específicos?
feature: Audiences
role: User
level: Beginner, Intermediate
exl-id: 814d545d-baee-4f8b-a2ed-ed68fceaeb7f
TQID: https://experienceleague.adobe.com/EilEXJtLuzmytW8OmhGbhOTfsVxx4WuTKfT6zgmFYdc
product_v2:
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
feature_v2:
  - id: adee20bd-51f4-461d-b9db-d215f8756eeb
    internal-label: Audiences
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 77951e45ea54ba2e76a0aa87b026feec5fffe2e4
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 26%
---
# [!UICONTROL Intervalo de tempo]

Você pode adicionar datas e horas de início e término em [!DNL Adobe Target] para direcionar os usuários que visitam seu site durante um intervalo de tempo específico. Também é possível definir opções de Divisão de semana e dia para criar padrões recorrentes de direcionamento de público-alvo.

Por exemplo, usando o [recurso de públicos-alvo ad hoc combinados](/help/main/c-target/combining-multiple-audiences.md#concept_A7386F1EA4394BD2AB72399C225981E5), você pode direcionar os usuários com conteúdo específico durante os três dias que antecedem a Black Friday e com outro conteúdo após a Black Friday.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.
1. Nomeie o público-alvo e adicione uma descrição opcional.
1. Arraste e solte **[!UICONTROL Intervalo de tempo]** no painel do construtor de público-alvo.

   ![imagem de target_timeframe_dialog](assets/target_timeframe_dialog.png)

1. Especifique as datas e horas de **[!UICONTROL Início]** e **[!UICONTROL Fim]** para o público-alvo.

   Deixe a data de início em branco para iniciar a segmentação de acordo com a agenda da atividade. Deixe a data de término em branco para continuar a segmentação até a data e hora de término da atividade.

   Você também pode deixar as datas de início ou término em branco. Essa funcionalidade permite usar o mesmo público-alvo em várias atividades (sem fazer uma cópia do público-alvo), enquanto controla as datas de início e término no nível da atividade.

   >[!NOTE]
   >
   >Considere o seguinte:
   >
   >* O fuso horário é exibido para datas de Início/Término como GMT +/- NN:NN, onde NN:NN é o deslocamento de GMT e reflete o fuso horário no nível da conta, em vez do fuso horário do visitante. Por exemplo, o fuso horário da Califórnia seria exibido como GMT -08:00.
   >
   >* [!DNL Target] públicos-alvo não consideram as alterações do horário de verão. Você deve salvar os públicos novamente manualmente para levar em conta as alterações de horário de verão.

1. (Condicional) Clique em **[!UICONTROL Definir frequência]** para definir padrões recorrentes, incluindo dias das semanas e horas.

   ![Divisão de semana e dia](assets/week_and_day_parting.png)

   Você pode usar as opções de **[!UICONTROL Frequência]**, por exemplo, para exibir uma opção de &quot;Conversar Agora&quot; aos visitantes somente durante os dias e horas em que sua central de atendimento está ocupada.

   Selecione um ou mais dias da semana e defina as horas de início e término. Clique em **[!UICONTROL Adicionar frequência]** para especificar os padrões adicionais, conforme desejado.

   >[!NOTE]
   >
   >O fuso horário de **[!UICONTROL Divisão de Semana e Dia]** é exibido como GMT +/- NN:NN, onde NN:NN é o deslocamento de GMT e reflete o fuso horário no nível da conta, em vez do fuso horário do visitante. Por exemplo, o fuso horário da Califórnia para o Horário de verão do Pacífico seria exibido como GMT -07:00.

1. (Opcional) Configure regras adicionais para o público-alvo.

   Se desejar, repita a Etapa 5 para cada regra.

1. Clique em **[!UICONTROL Concluído]**.

## Vídeo de treinamento: Criando públicos-alvo ![Selo de visão geral](/help/main/assets/overview.png)

Este vídeo inclui as informações sobre o uso das categorias de público-alvo.

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
