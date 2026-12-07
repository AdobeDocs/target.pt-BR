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
source-git-commit: 640fcacb1a78002325b19664d5c104b15f8f9028
workflow-type: tm+mt
source-wordcount: '520'
ht-degree: 9%
---
# [!UICONTROL Intervalo de tempo] {#time-frame}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar visitantes que acessam um site durante um período específico e como definir padrões recorrentes com Divisão de Semana e Dia.

>[!ENDSHADEBOX]

A categoria [!UICONTROL Intervalo de tempo] do construtor de público-alvo adiciona datas e horas de início e término em [!DNL Adobe Target] para usuários alvo que visitam um site durante um intervalo de tempo específico. As opções de Divisão de semana e dia criam padrões recorrentes de direcionamento de público-alvo.

## Criar um público-alvo para um intervalo de tempo {#create}

Crie o público-alvo para mostrar o conteúdo somente durante um período específico ou em dias da semana e horários do dia específicos.

1. Na interface [!DNL Target], clique em **[!UICONTROL Públicos-alvo]** > **[!UICONTROL Criar público]**.

1. Nomeie o público-alvo e adicione uma descrição opcional.

1. Arraste e solte **[!UICONTROL Intervalo de tempo]** no painel do construtor de público-alvo.

   ![imagem de target_timeframe_dialog](assets/target_timeframe_dialog.png)

1. Especifique as datas e horas de **[!UICONTROL Início]** e **[!UICONTROL Fim]** para o público-alvo.

   Deixe a data de início vazia para iniciar o direcionamento de acordo com o agendamento da atividade. Deixe a data de término vazia para continuar o direcionamento até a data e a hora de término da atividade.

   As datas de início e término também podem ser deixadas vazias. Essa funcionalidade possibilita usar o mesmo público-alvo em várias atividades (sem fazer uma cópia do público-alvo), enquanto controla as datas de início e término no nível da atividade.

   >[!NOTE]
   >
   >Considere o seguinte:
   >
   >* O fuso horário é exibido para as datas de início e término como GMT +/- NN:NN, onde NN:NN é o deslocamento de GMT e reflete o fuso horário no nível da conta, em vez do fuso horário do visitante. Por exemplo, o fuso horário da Califórnia é exibido como GMT -08:00.
   >
   >* [!DNL Target] públicos-alvo não consideram as alterações do horário de verão. Os públicos-alvo devem ser salvos novamente manualmente para levar em conta as alterações de horário de verão.

1. (Condicional) Clique em **[!UICONTROL Definir frequência]** para definir padrões recorrentes, incluindo dias da semana e horas.

   ![Divisão de semana e dia](assets/week_and_day_parting.png)

   As opções de **[!UICONTROL Frequência]** podem ser usadas, por exemplo, para exibir uma opção de &quot;Conversar Agora&quot; aos visitantes somente durante os dias e horas em que uma central de atendimento é recrutada.

   Selecione um ou mais dias da semana e defina as horas de início e término. Clique em **[!UICONTROL Adicionar frequência]** para especificar padrões adicionais.

   >[!NOTE]
   >
   >O fuso horário de **[!UICONTROL Divisão de Semana e Dia]** é exibido como GMT +/- NN:NN, onde NN:NN é o deslocamento de GMT e reflete o fuso horário no nível da conta, em vez do fuso horário do visitante. Por exemplo, o fuso horário da Califórnia para o Horário de Verão do Pacífico é exibido como GMT -07:00.

1. (Opcional) Configure regras adicionais para o público-alvo.

   A etapa 5 pode ser repetida para cada regra.

1. Clique em **[!UICONTROL Concluído]**.

## Exemplo {#example}

Usando o [recurso de públicos-alvo ad hoc combinados](/help/main/c-target/combining-multiple-audiences.md#combine-audiences), os usuários com pouca despesa podem ser direcionados com conteúdo específico durante os três dias que antecedem a Black Friday e com outro conteúdo após a Black Friday.

## Vídeo de treinamento {#training-video}

+++ Criação de públicos-alvo

Este vídeo inclui informações sobre o uso de categorias de público-alvo:

* Criar públicos-alvo
* Definir categorias de públicos-alvo

>[!VIDEO](https://video.tv.adobe.com/v/3507774?captions=por_br)

+++

{{$include /help/_includes/do-not-localize/c-target/ai-augmented-c-audiences-c-target-rules-time-frame.md}}
